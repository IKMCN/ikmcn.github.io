---
layout: post
title: "VideoStore — Part 2: Building the Database"
subtitle: "From a paper diagram to six hand-written tables, test data and the first stored procedures."
description: "Designing the VideoStore database on paper, writing the CREATE TABLE scripts by hand in SSMS, loading test data, and writing the first stored procedures."
date: 2026-11-29
category: Database
series: VideoStore
series_part: 2
next_title: "VideoStore — Part 3: The Class Library"
next_url: /videostore-class-library/
---

*Part 2 of the [VideoStore series](/videostore/). [Part 1](/videostore-overview/) covers the plan and the big picture.*

## Starting on paper

Before opening SQL Server I talked the whole system through and drew it on paper. What does a video shop actually have?

- **Films:** the titles in the catalogue.
- **Copies of those films:** the physical discs on the shelf, each with its own barcode.
- **Customers:** members only for now. No guest rentals, in store or online.
- **Employees:** store workers and managers.
- **Rentals:** a customer takes a copy out, served by an employee.
- **Payments:** money taken for a rental. For now this will sit behind a mock payment, not a real one.

The biggest lesson from the paper stage was splitting **film** from **inventory**. My first instinct was one "video" table, but *Jaws* is one film and the shop might own three copies of it. Each copy has its own barcode and can be on the shelf, rented out or lost, while the title, genre and running time belong to the film. So the barcode lives on inventory, not on film.

Online customers, admin users and authentication are parked for later.

## The design

Six tables:

| Table | Holds | Links to |
|---|---|---|
| Film | Title, genre, rating, year, running time, rental price | — |
| Inventory | One row per physical copy: barcode, status | Film |
| Customer | Members: member number, name, email, balance | — |
| Employee | Name, role, email | — |
| Rental | Who rented which copy, when, served by whom | Customer, Inventory, Employee |
| Payment | Amount, date, method | Customer, Rental |

Every link is **one-to-many**: one film has many copies, one customer has many rentals, one rental can have payments against it.

![VideoStore database diagram in SSMS](/assets/images/videostore-ssms-diagram.png)

## Writing the tables by hand

SSMS has a table designer that writes the SQL for you, but the script it generates is long and full of settings I didn't understand. I wrote each `CREATE TABLE` by hand instead, then used the SSMS diagram to check the result matched my paper design.

Tables have to be created in order: a table can only point at a table that already exists. Film, Customer and Employee come first, then Inventory (needs Film), then Rental (needs Customer, Inventory and Employee), then Payment (needs Customer and Rental).

### Film

```sql
CREATE TABLE Film(
Id INT IDENTITY (1,1) PRIMARY KEY,
Title NVARCHAR(200) NOT NULL,
Genre NVARCHAR(50)  NOT NULL,
Rating NVARCHAR(10) NOT NULL,
ReleaseYear INT NOT NULL,
RunningTimeMins INT NOT NULL,
RentalPrice DECIMAL(5,2) NOT NULL
);
```

- `IDENTITY (1,1)` makes SQL Server number the rows itself: start at 1, go up by 1. I never insert an `Id`.
- `NVARCHAR` holds text, with the number as the maximum length.
- `DECIMAL(5,2)` is money: up to 5 digits, 2 of them after the decimal point, so up to 999.99.
- `NOT NULL` means the column must have a value.

### Customer

```sql
CREATE TABLE Customer (
Id INT IDENTITY(1,1) PRIMARY KEY,
MemberNumber INT,
Balance DECIMAL(5,2),
FirstName NVARCHAR(50),
LastName NVARCHAR(50),
Email NVARCHAR(50),
);
```

### Employee

```sql
USE Videostore;
CREATE TABLE dbo.Employee
	(
	Id INT IDENTITY (1,1) PRIMARY KEY,
	FirstName nvarchar(50) NOT NULL,
	LastName nvarchar(50) NOT NULL,
	Role nvarchar(50) NOT NULL,
	Email nvarchar(100) NOT NULL
	);
```

### Inventory: the first foreign key

```sql
CREATE TABLE Inventory (
Id INT IDENTITY (1,1) PRIMARY KEY,
Barcode INT NOT NULL,
FilmId INT NOT NULL,
RentalStatus VARCHAR(20) NOT NULL,
CONSTRAINT FK_Inventory_Film FOREIGN KEY (FilmId) REFERENCES dbo.Film(Id)
);
```

The `CONSTRAINT` line is the foreign key. It says every `FilmId` in Inventory must match an `Id` that exists in Film, so SQL Server won't let me add a copy of a film that isn't in the catalogue. In the SSMS diagram it shows as a line with a key at the Film end (the "one") and an infinity sign at the Inventory end (the "many").

### Rental

```sql
CREATE TABLE Rental (
Id INT IDENTITY (1,1) PRIMARY KEY,
CustomerId INT NOT NULL,
InventoryId INT NOT NULL,
RentalStartDate DATE NOT NULL,
RentalDueDate DATE NOT NULL,
RentalReturnDate DATE NULL,
PricePaid DECIMAL(5,2) NOT NULL,
EmployeeId INT NOT NULL,
CONSTRAINT FK_Rental_Customer FOREIGN KEY (CustomerId) REFERENCES dbo.Customer(Id),
CONSTRAINT FK_Rental_Inventory FOREIGN KEY (InventoryId) REFERENCES dbo.Inventory(Id),
CONSTRAINT FK_Rental_Employee FOREIGN KEY (EmployeeId) REFERENCES dbo.Employee(Id)
);
```

Three foreign keys: a rental ties a customer, a copy and an employee together. `RentalReturnDate` allows `NULL`, because a film that's still out hasn't been returned yet. An empty return date *means* "still out".

### Payment

```sql
CREATE TABLE Payment (
Id INT IDENTITY (1,1) PRIMARY KEY,
CustomerId INT NOT NULL,
RentalId INT NULL,
PaymentDate DATE NOT NULL,
AmountPaid DECIMAL(5,2) NOT NULL,
PaymentMethod NVARCHAR(10) NOT NULL,
CONSTRAINT FK_Payment_CustomerId FOREIGN KEY (CustomerId) REFERENCES dbo.Customer(Id),
CONSTRAINT FK_Payment_RentaId FOREIGN KEY (RentalId) REFERENCES dbo.Rental(Id)
);
```

`RentalId` allows `NULL` so a payment doesn't have to belong to a rental. A customer could pay off their balance, for example.

## Test data

With the tables in place, I loaded a few rows into each so there was something to query:

```sql
INSERT INTO dbo.Film(
Title , Genre, Rating,ReleaseYear, RunningTimeMins, RentalPrice)
VALUES
('Test Title1', 'Horror', '18', 1970, 112, 3.99),
('Test Title2', 'Horror', '18', 1971, 112, 3.99),
('Test Title3', 'Horror', '18', 1972, 112, 3.99);
```

```sql
USE Videostore;
INSERT INTO dbo.Inventory
(Barcode, FilmId,RentalStatus)
VALUES
(123456789, 2, 'Rented'),
(987654321, 2, 'Available'),
(123456788, 3, 'Available'),
(123456799, 3, 'Rented');
```

```sql
USE Videostore;
INSERT INTO dbo.Rental
(CustomerId, InventoryId, EmployeeId, RentalStartDate, RentalDueDate, PricePaid)
VALUES
(1, 1, 1, '2026-11-24', '2026-11-27', 1.50),
(2, 3, 2, '2026-11-24', '2026-11-27', 2.51),
(3, 4, 3, '2026-11-24', '2026-11-27', 3.89);
```

One `INSERT` can add several rows: each bracketed set after `VALUES` is a row. The `Id` column is never listed, because `IDENTITY` fills it in. The foreign keys check the data as it goes in: an inventory row pointing at a film that doesn't exist is refused. That's also why the order matters for data, just as it did for the tables: films before copies, copies before rentals.

I also practised `UPDATE` and `DELETE` by hand, including adding a "Lost" copy and deleting it again:

```sql
DELETE FROM dbo.Inventory
WHERE Id = 8;
```

Always with a `WHERE`. Without one, `DELETE` empties the whole table.

## Delete or keep?

Deleting a row isn't always the right thing in a database with history. If a copy is lost, deleting it would break every old rental that points at it, and the foreign key won't allow that anyway. The better answer is a **soft delete**: keep the row and change its status, so `RentalStatus` becomes `'Lost'`. The same idea will apply to customers who leave and employees who move on.

## The first stored procedures

All the application's data access goes through stored procedures rather than SQL written inside the C# code. That keeps the SQL in one place where I can test it directly, and means I always know exactly what runs against the database.

The first two were for film: insert one, and get them all.

### spFilm_Insert

```sql
CREATE PROCEDURE [dbo].[spFilm_Insert]
@Title NVARCHAR(200),
@Genre NVARCHAR(50),
@Rating NVARCHAR(10),
@ReleaseYear INT,
@RunningTimeMins INT,
@RentalPrice DECIMAL(5,2)
AS
BEGIN
SET NOCOUNT ON;
INSERT INTO dbo.Film(Title , Genre, Rating,ReleaseYear, RunningTimeMins, RentalPrice)
VALUES (@Title , @Genre, @Rating, @ReleaseYear, @RunningTimeMins, @RentalPrice);
END
```

- The lines starting with `@` are **parameters**, the values passed in each time the procedure runs. Their types match the Film table's columns.
- The `INSERT` uses those parameters instead of fixed values, so the same procedure adds any film.
- There's no `@Id`: `IDENTITY` still numbers the row.

### spFilm_GetAll

```sql
CREATE PROCEDURE [dbo].[spFilm_GetAll]
AS
BEGIN
SET NOCOUNT ON;
SELECT ID, Title, Genre, Rating, ReleaseYear, RunningTimeMins, RentalPrice FROM dbo.Film;
END
```

No parameters this time. It lists the columns by name rather than using `SELECT *`, so if a column is ever added to the table, what the procedure returns doesn't change without me deciding it should.

`SET NOCOUNT ON` in both stops SQL Server sending back a "1 row affected" message with every statement. It's a small saving, and a common habit at the top of every procedure.

When SSMS exports a procedure to a file, it adds a few lines of its own at the top (`USE [Videostore]`, `SET ANSI_NULLS ON`, `SET QUOTED_IDENTIFIER ON` and some `GO` separators). They're harmless and left in the saved files; I've trimmed them here to show just the procedure.

Each one was tested on its own in SSMS before any C# touched it:

```sql
USE VideoStore;
EXEC dbo.spFilm_Insert 'Jaws', 'Thriller', '12', 1975, 124, 2.50;
EXEC dbo.spFilm_GetAll;
```

The values in the `EXEC` line go in the same order as the procedure's parameters. Once a procedure exists, running `CREATE PROCEDURE` again fails with "already exists"; `CREATE OR ALTER PROCEDURE` creates it or updates it, whichever is needed.

## What caught me out

- **Tables created in `master`.** SSMS runs queries against whichever database is selected in the dropdown, and it defaults to `master`, the system database. My first tables went in there. The fix is `USE Videostore;` at the top of every script.
- **Red squiggles that weren't errors.** After creating Film, SSMS still underlined `dbo.Film` in the Inventory script as an invalid table. IntelliSense just hadn't caught up: **Ctrl+Shift+R** refreshes it.
- **Switching on `IDENTITY` after the fact.** I created one table without `IDENTITY` and you can't simply switch it on later. Because other tables pointed at it, I had to drop the foreign key, recreate the table, then add the foreign key back:
  ```sql
  ALTER TABLE dbo.Rental ADD CONSTRAINT FK_Rental_Employee
  FOREIGN KEY (EmployeeId) REFERENCES dbo.Employee(Id);
  ```
- **Renaming the database.** It started life as "Videstore". Renaming needs everyone else disconnected first:
  ```sql
  USE master;
  ALTER DATABASE Videstore SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
  ALTER DATABASE Videstore MODIFY NAME = Videostore;
  ALTER DATABASE Videostore SET MULTI_USER;
  ```

## Keeping the scripts

Every script is saved as a `.sql` file in the repository, in `Database\Tables`, `Database\Queries` and `Database\StoredProcedures`. The database itself lives in SQL Server, but the files are the record of how it was built, and running them in order rebuilds it from nothing.

## What's next

The database is ready to be used from C#. Part 3 builds the class library that calls these stored procedures with Dapper.
