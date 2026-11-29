---
layout: post
title: "VideoStore — Part 3: The Class Library"
subtitle: "Models, a general data access class, and a repository: C# calling the stored procedures with Dapper."
description: "Building the class library that sits between the app and the database: FilmModel, SqlDataAccess, FilmData as a repository, interfaces, and trying it all from a console app."
date: 2026-11-29
category: Architecture
series: VideoStore
series_part: 3
next_title: "VideoStore — Part 4: The API"
next_url: /videostore-api/
---

*Part 3 of the [VideoStore series](/videostore/). [Part 2](/videostore-database/) built the database and the first stored procedures.*

## What the library is for

The database can store films and the stored procedures can insert and list them, but nothing in C# can use them yet. The class library is the layer in between: the API (and anything else, like a console app or a WPF front end) asks the library for films, and the library talks to SQL Server.

Keeping this in its own project means the data access code is written once and shared. The API doesn't know or care that there's SQL Server, Dapper or a stored procedure underneath.

I based the structure on Tim Corey's approach from his C# Mastercourse hotel app, then wrote my own version for VideoStore.

## The project

A Class Library project on .NET 10 with three packages:

```xml
<PackageReference Include="Dapper" Version="2.1.100" />
<PackageReference Include="Microsoft.Data.SqlClient" Version="8.0.0" />
<PackageReference Include="Microsoft.Extensions.Configuration" Version="11.0.0" />
```

- **Dapper** runs SQL (or a stored procedure) and turns the rows that come back into C# objects.
- **Microsoft.Data.SqlClient** is the driver that actually connects to SQL Server. It replaces the older `System.Data.SqlClient` used in a lot of tutorials.
- **Microsoft.Extensions.Configuration** lets the library read the connection string from whichever app is running it.

And three folders, each with one job:

```
VideoStore.ClassLibrary/
  Models/      FilmModel             what a film looks like in C#
  Databases/   ISqlDataAccess,       general plumbing: run any stored procedure
               SqlDataAccess
  Data/        IFilmData, FilmData   film-specific: which stored procedure, which parameters
```

## Models: FilmModel

```csharp
public class FilmModel
{
    public int Id { get; set; }
    public required string Title { get; set; }
    public required string Genre { get; set; }
    public required string Rating { get; set; }
    public int ReleaseYear { get; set; }
    public int RunningTimeMins { get; set; }
    public decimal RentalPrice { get; set; }
}
```

One property per column in the Film table. **The names must match the column names exactly.** Dapper maps columns to properties by name, and if one doesn't match, that property just comes back empty: no error, no warning.

`required` means a `FilmModel` can't be created without a title, genre and rating, which mirrors the `NOT NULL` columns in the database.

## Databases: SqlDataAccess

This is the general-purpose class. It knows how to run a stored procedure and nothing about films.

```csharp
public class SqlDataAccess : ISqlDataAccess
{
    private readonly IConfiguration _config;

    public SqlDataAccess(IConfiguration config)
    {
        _config = config;
    }

    public List<T> LoadData<T, U>(string sqlStatement,
                                  U parameters,
                                  string connectionStringName,
                                  bool isStoredProcedure = false)
    {
        string connectionString = _config.GetConnectionString(connectionStringName);
        CommandType commandType = CommandType.Text;

        if (isStoredProcedure == true)
        {
            commandType = CommandType.StoredProcedure;
        }

        using (IDbConnection connection = new SqlConnection(connectionString))
        {
            List<T> rows = connection.Query<T>(sqlStatement, parameters, commandType: commandType).ToList();
            return rows;
        }
    }

    public void SaveData<T>(string sqlStatement,
                            T parameters,
                            string connectionStringName,
                            bool isStoredProcedure = false)
    {
        // same set-up as LoadData, then:
        using (IDbConnection connection = new SqlConnection(connectionString))
        {
            connection.Execute(sqlStatement, parameters, commandType: commandType);
        }
    }
}
```

Two methods cover everything:

- **`LoadData`** is for anything that returns rows (`SELECT`). `connection.Query<T>` runs it, and Dapper builds a `T` (here a `FilmModel`) from each row.
- **`SaveData`** is for anything that changes data (`INSERT`, `UPDATE`, `DELETE`). `connection.Execute` runs it and returns nothing.

The pieces worth understanding:

- **`<T, U>`** are generics: placeholders for types. `T` is what comes back (`FilmModel`), `U` is the parameters going in. One method works for films, customers or anything else.
- **`connectionStringName`** is a *name*, like `"SqlDb"`, not the connection string itself. The real string is looked up in `appsettings.json` of whatever app is running. The library never contains a server name or password.
- **`isStoredProcedure`** tells SQL Server whether the text is a stored procedure name or a raw SQL statement. Forget to pass `true` and SQL Server tries to run `dbo.spFilm_GetAll` as a SQL statement and fails.
- **`using`** opens the connection and guarantees it's closed again when the block ends, even if something throws.

## Data: FilmData, the repository

`FilmData` is the film-specific layer. It decides *which* stored procedure to call and *what* to pass it, and leaves the *how* to `SqlDataAccess`.

```csharp
public class FilmData : IFilmData
{
    private readonly ISqlDataAccess _db;
    private const string connectionStringName = "SqlDb";

    public FilmData(ISqlDataAccess db)
    {
        _db = db;
    }

    public void CreateFilm(FilmModel film)
    {
        _db.SaveData("dbo.spFilm_Insert",
                     new
                     {
                         film.Title,
                         film.Genre,
                         film.Rating,
                         film.ReleaseYear,
                         film.RunningTimeMins,
                         film.RentalPrice
                     },
                     connectionStringName,
                     true);
    }

    public List<FilmModel> GetAll()
    {
        return _db.LoadData<FilmModel, dynamic>("dbo.spFilm_GetAll",
                                                new { },
                                                connectionStringName,
                                                true);
    }
}
```

- `new { film.Title, film.Genre, ... }` is an **anonymous object**. Dapper turns each property into a stored procedure parameter of the same name: `Title` becomes `@Title`. So these names have to match the `@` parameters in `spFilm_Insert`.
- `new { }` means "no parameters", for `spFilm_GetAll`.

### This is the repository pattern

`FilmData` is a **repository**: one class per table whose only job is getting data in and out. It makes no decisions about whether something *should* happen; that will be the job of a service layer (rentals will be the first). Tim Corey calls these "Data" classes; most books and job adverts call them "Repository". They're the same thing.

More on this, with diagrams: [The Repository Pattern](/repository-pattern/).

The pattern comes from Martin Fowler's *Patterns of Enterprise Application Architecture*. The idea underneath it is "program to an interface, not an implementation", the first principle in *Head First Design Patterns*.

## The interfaces

Both classes sit behind an interface:

```csharp
public interface ISqlDataAccess
{
    List<T> LoadData<T, U>(string sqlStatement, U parameters,
                           string connectionStringName, bool isStoredProcedure = false);
    void SaveData<T>(string sqlStatement, T parameters,
                     string connectionStringName, bool isStoredProcedure = false);
}

public interface IFilmData
{
    void CreateFilm(FilmModel film);
    List<FilmModel> GetAll();
    FilmModel GetFilm(int id);
    FilmModel GetFilm(string title);
}
```

An interface is a list of what a class promises to do, with no code. `FilmData` asks for an `ISqlDataAccess`, not a `SqlDataAccess`. That gives two things later on:

- **Swapping databases.** A `PostgresDataAccess` that implements the same interface can be dropped in without touching `FilmData`.
- **Testing.** A unit test can hand a service a fake `IFilmData` that returns made-up films, with no database at all.

(The two `GetFilm` methods are written ahead of time; their stored procedures come in the next round of CRUD.)

## Trying it from a console app

A class library can't run on its own, so a small console app was the quickest way to see films come back from the database. It has its own `appsettings.json` with the connection string:

```json
{
  "ConnectionStrings": {
    "SqlDb": "Server=(localdb)\\MSSQLLocalDB;Database=Videostore;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

and builds everything up by hand:

```csharp
// 1. Load appsettings.json
IConfiguration config = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json")
    .Build();

// 2. General database access, given the config
SqlDataAccess db = new SqlDataAccess(config);

// 3. Film-specific methods, given the database access
FilmData filmData = new FilmData(db);

// 4. Use it
List<FilmModel> films = filmData.GetAll();

foreach (var film in films)
{
    Console.WriteLine($"{film.Id}: {film.Title}");
}
```

Each piece is **handed** the thing it needs: the config goes into `SqlDataAccess`, which goes into `FilmData`. None of them creates its own dependencies. That's **dependency injection**, done by hand. In Part 4 ASP.NET does exactly this wiring for me, and having written it out once, the API version isn't magic.

More on this: [Dependency Injection](/dependency-injection/).

## What caught me out

- **`SetBasePath` didn't exist.** It lives in a separate NuGet package. `AddJsonFile` needs `Microsoft.Extensions.Configuration.Json` in the app that runs, and by default it already looks in the folder the program runs from, so `SetBasePath` can simply be left out.
- **The connection string name didn't match.** The JSON said `"Default"` and `FilmData` asked for `"SqlDb"`, so `GetConnectionString` returned nothing. Both now say `SqlDb`.
- **"Cannot open database Videostore… Login failed."** Windows login was fine; it was connecting to the *wrong server*. My database is in **LocalDB**, which SSMS shows as `(localdb)\MSSQLLocalDB`, not `localhost`. The fix was copying the server name from SSMS into the connection string, with the backslash doubled because it's JSON.

Two more worth knowing before they bite:

- **`appsettings.json` has to be copied next to the program** when it builds: set the file's **Copy to Output Directory** to *Copy if newer*, or the app can't find it.
- **`TrustServerCertificate=True`** is needed for a local server. The newer `Microsoft.Data.SqlClient` encrypts connections by default and refuses a local server's self-signed certificate without it.

## What's next

With the library returning films, Part 4 puts an API on top of it.
