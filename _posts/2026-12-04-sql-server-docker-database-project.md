---
layout: post
title: "SQL Server in Docker with a Database Project"
subtitle: "Building the VideoStore database from files and publishing it into a Docker container: the same way CI will."
description: "Running SQL Server 2022 in Docker, turning the database into an SDK-style database project, publishing it with SqlPackage, and pointing the API at it. Every step, and everything that went wrong."
date: 2026-12-04
category: Tooling
---

*A how-to from the [VideoStore series](/videostore/), written so I can do it again from scratch.*

## Why move off LocalDB

VideoStore's database started life in **LocalDB**, built by running scripts by hand in SSMS. That worked, but it had problems:

- **LocalDB only exists on Windows.** GitHub Actions runs on Linux, so CI could never use it.
- **The database only existed on my PC.** The `.sql` files in the repo were a record of what I'd run, not a reliable way to rebuild it. Some had drifted from the real database.
- **Re-running scripts failed.** `CREATE PROCEDURE` errors with "already exists"; I had to remember to switch to `CREATE OR ALTER`.

The fix is two pieces that work together:

```
Docker container    →  an empty SQL Server 2022, same as CI will use
Database project    →  the database as files; build → .dacpac → publish into the container
```

## What you need

- **Docker Desktop**, running (on Windows it uses WSL 2, and SQL Server wants about 2 GB of RAM).
- **The .NET SDK**, fully up to date (this matters: see "What caught me out").
- **SSMS**, to look at the result.

Everything below is run in **cmd**, one command at a time.

## 1. Run SQL Server in a container

```
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourStrong!Passw0rd" -p 1435:1433 -v videostore-sqldata:/var/opt/mssql --name videostore-sql -d mcr.microsoft.com/mssql/server:2022-latest
```

| Part | Means |
|---|---|
| `-e "ACCEPT_EULA=Y"` | Accept the SQL Server licence |
| `-e "MSSQL_SA_PASSWORD=..."` | Password for the `sa` admin login. Needs 8+ characters with upper case, lower case, a number and a symbol, or the container stops |
| `-p 1435:1433` | Port **1435 on my PC** goes to port 1433 (SQL Server's normal port) **inside the container** |
| `-v videostore-sqldata:/var/opt/mssql` | Keep the data in a Docker volume, so it survives the container stopping or being recreated |
| `--name videostore-sql` | A name to refer to it by |
| `-d` | Run in the background |
| `mcr.microsoft.com/mssql/server:2022-latest` | The image: SQL Server 2022 on Linux |

The first run downloads about 1.5 GB. Then check it started:

```
docker ps
docker logs videostore-sql
```

Wait for **"SQL Server is now ready for client connections"** in the log.

Why 1435 and not the usual 1433? I already had SQL Server installed on Windows, listening on 1433. More on that below.

### Day-to-day container commands

| Command | Does |
|---|---|
| `docker stop videostore-sql` | Stop it (data kept in the volume) |
| `docker start videostore-sql` | Start it again |
| `docker logs videostore-sql` | See what it's doing |
| `docker ps -a` | List containers, including stopped ones |
| `docker rm -f videostore-sql` | Delete the container (the volume and its data stay) |

## 2. Connect from SSMS

**Connect → Database Engine:**

| Field | Value |
|---|---|
| Server name | `localhost,1435` (a **comma**, not a colon) |
| Authentication | SQL Server Authentication |
| Login | `sa` |
| Password | the one from `docker run` |
| Options >> → Connection Properties | tick **Trust server certificate** |

The container uses a self-signed certificate, so without that tick SSMS refuses it. In older SSMS the box is hidden under **Options >>**.

## 3. Create the database project

This uses Microsoft's newer **SDK-style** SQL project (`Microsoft.Build.Sql`). It builds with plain `dotnet build` on Windows or Linux, which is what makes it usable in GitHub Actions. Tim Corey's hotel app uses the older Visual Studio-only kind; the ideas are the same.

From the solution folder:

```
dotnet new install Microsoft.Build.Sql.Templates
```
```
dotnet new sqlproj -n VideoStore.Database
```
```
dotnet sln add VideoStore.Database\VideoStore.Database.sqlproj
```
```
mkdir VideoStore.Database\Tables
mkdir VideoStore.Database\StoredProcedures
mkdir VideoStore.Database\Scripts
```
```
dotnet build VideoStore.Database
```

The build produces `VideoStore.Database\bin\Debug\VideoStore.Database.dacpac`: the compiled database, a package describing every table and stored procedure.

### Set the SQL Server version

The template targets **SQL Server 2025** by default, and SqlPackage refuses to publish that to a 2022 server. In `VideoStore.Database.sqlproj`, change `170` to `160` (160 = SQL Server 2022) in whichever of these lines is there:

```xml
<SqlServerVersion>Sql160</SqlServerVersion>
```
```xml
<DSP>Microsoft.Data.Tools.Schema.Sql.Sql160DatabaseSchemaProvider</DSP>
```

If neither exists, add the first one inside the first `<PropertyGroup>`. Rebuild after changing it: the version is baked into the `.dacpac`.

## 4. Add the tables and stored procedures

```
VideoStore.Database/
  VideoStore.Database.sqlproj
  Tables/
    Film.sql, Customer.sql, Employee.sql, Inventory.sql, Rental.sql, Payment.sql
  StoredProcedures/
    spFilm_GetAll.sql, spFilm_GetById.sql, spFilm_Insert.sql, spFilm_Update.sql, spFilm_Delete.sql
  Scripts/
    Script.PostDeployment.sql
```

**The big change from SSMS:** these files are not run. Each one **describes one object as it should exist**, and publishing makes the real database match. So each file is just the `CREATE`:

```sql
CREATE TABLE dbo.Inventory
(
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Barcode NVARCHAR(20) NOT NULL UNIQUE,
    FilmId INT NOT NULL,
    RentalStatus NVARCHAR(20) NOT NULL,
    CONSTRAINT FK_Inventory_Film FOREIGN KEY (FilmId) REFERENCES dbo.Film(Id),
    CONSTRAINT CK_Inventory_RentalStatus CHECK (RentalStatus IN ('Available', 'Rented', 'Lost', 'Damaged'))
);
```

The rules:

- **No `USE`**: publishing chooses the database.
- **No `INSERT`s**: test data goes in the post-deployment script.
- **No `ALTER`, `DROP` or `CREATE OR ALTER`**: publishing works out what to change.
- **Order doesn't matter.** In SSMS, Film had to exist before Inventory. The project reads every file and works out the order itself.
- **Any `.sql` file in the project folders is picked up automatically.** Nothing to register.

The build now **checks the SQL like C#**: a foreign key pointing at a table that doesn't exist, or a missing comma, fails the build instead of failing at runtime. (Try changing `dbo.Film(Id)` to `dbo.Films(Id)` and building.)

## 5. Test data: the post-deployment script

`Scripts/Script.PostDeployment.sql` runs **after every publish**, so it has to be safe to run again. Each section checks first, and rows are linked by natural keys (title, barcode, member number) rather than hard-coded Ids:

```sql
IF NOT EXISTS (SELECT 1 FROM dbo.Film)
BEGIN
    INSERT INTO dbo.Film (Title, Genre, Rating, ReleaseYear, RunningTimeMins, RentalPrice)
    VALUES
    ('Jaws',         'Thriller', '12', 1975, 124, 2.50),
    ('Aliens',       'Sci-Fi',   '15', 1986, 137, 2.99),
    ('Ghostbusters', 'Comedy',   'PG', 1984, 105, 1.99);   -- no copies: can be deleted
END

IF NOT EXISTS (SELECT 1 FROM dbo.Inventory)
BEGIN
    INSERT INTO dbo.Inventory (Barcode, FilmId, RentalStatus)
    SELECT v.Barcode, f.Id, v.RentalStatus
    FROM (VALUES
        ('0100000001', 'Jaws',   'Available'),
        ('0100000002', 'Jaws',   'Rented'),
        ('0100000003', 'Aliens', 'Available')
    ) AS v (Barcode, Title, RentalStatus)
    JOIN dbo.Film f ON f.Title = v.Title;
END
```

The data is chosen to test the API: Jaws has copies (DELETE should return 409), Ghostbusters has none (DELETE should return 204).

Tell the project it's a post-deployment script, not part of the schema, inside `<Project>` in the `.sqlproj`:

```xml
<ItemGroup>
  <Build Remove="Scripts\**" />
  <PostDeploy Include="Scripts\Script.PostDeployment.sql" />
</ItemGroup>
```

## 6. Publish into the container

SqlPackage is the tool that publishes a `.dacpac`. Install it once:

```
dotnet tool install -g microsoft.sqlpackage
```

Then, every time the database changes, build and publish (two separate commands):

```
dotnet build VideoStore.Database
```
```
sqlpackage /Action:Publish /SourceFile:"VideoStore.Database\bin\Debug\VideoStore.Database.dacpac" /TargetConnectionString:"Server=localhost,1435;Database=Videostore;User Id=sa;Password=YourStrong!Passw0rd;TrustServerCertificate=True"
```

The first publish creates the database. Later publishes **compare** the `.dacpac` with the live database and apply only the differences: add a column to a table file, publish, and SqlPackage writes the `ALTER TABLE` for you.

Check in SSMS (`localhost,1435` → Databases → Refresh):

```sql
USE Videostore;
EXEC dbo.spFilm_GetAll;
SELECT * FROM dbo.Inventory;
```

## 7. Point the API at the container

The connection string now holds a password, so it goes in **user secrets** (stored in my Windows profile, outside the repo), not `appsettings.json`. From the API project folder:

```
dotnet user-secrets init
```
```
dotnet user-secrets set "ConnectionStrings:SqlDb" "Server=localhost,1435;Database=Videostore;User Id=sa;Password=YourStrong!Passw0rd;TrustServerCertificate=True"
```

When the API runs in Development (as it does from Visual Studio), user secrets **override** `appsettings.json`. The code still asks for `"SqlDb"`, so nothing else changes.

Then in Postman: `GET /api/films` should return the seeded films, which proves the API is reading from Docker, not LocalDB.

## What caught me out

**"Wouldn't connect" on port 1433.** The container started fine, but SSMS couldn't log in. The clue was in `docker logs`: there was **no** "Login failed for user 'sa'" line, so SSMS's attempts weren't reaching the container at all. My Windows SQL Server install already owned port 1433 and was answering instead. Mapping the container to **1435** (`-p 1435:1433`) fixed it. I avoided 1434 because SQL Server's own tools traditionally use it.

**Trust server certificate was hidden.** In older SSMS it's under **Options >> → Connection Properties**, not on the main screen.

**Two commands pasted as one.** Copying two commands together lost the line break, so `dotnet build VideoStore.Database` and `sqlpackage ...` ran as `dotnet build VideoStore.Databasesqlpackage ...` and failed with *MSB1001: Unknown switch*. Run one command at a time.

**`'sqlpackage' is not recognized`.** A newly installed global .NET tool isn't found until cmd is reopened. `dotnet tool list -g` shows whether it's installed; failing that, run it by full path: `%USERPROFILE%\.dotnet\tools\sqlpackage`.

**"You must install or update .NET to run this application."** SqlPackage was built for .NET 10.0.15 and the newest runtime installed was 10.0.9. A tool can run on a newer patch than it was built for, never an older one. Updating .NET fixed it:

```
winget upgrade Microsoft.DotNet.SDK.10
```

`dotnet --list-runtimes` confirms the version.

**"A project which specifies SQL Server 2025 ... cannot be published to SQL Server 2022."** The project template defaults to SQL Server 2025. Setting `Sql160` in the `.sqlproj` (step 3) and rebuilding fixed it. It's also a useful reminder: the target version is written in the project, so CI needs a SQL Server 2022 container to match.

## Fixes the move flushed out

Rebuilding from files exposed differences between my saved scripts and the real database:

- `Rental.RentalReturnDate` was `NOT NULL` in the script, but a rental that's still out has no return date. Now `NULL`.
- A missing comma in the Rental script.
- `Inventory.Barcode` was an `INT`, which drops leading zeros and can't hold a 13-digit barcode. Now `NVARCHAR(20) UNIQUE`.
- `Customer` had no `NOT NULL`s at all.

## What's next

The same three steps run in GitHub Actions: start a SQL Server 2022 container, publish the `.dacpac` into it, then start the API and run the tests against it. My PC and the pipeline now build the database the same way.
