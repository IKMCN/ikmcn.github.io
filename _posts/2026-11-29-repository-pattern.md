---
layout: post
title: "The Repository Pattern"
subtitle: "One class per table whose only job is getting data in and out, and why it sits behind an interface."
description: "What the repository pattern is, where it sits between the controller, service and database, and how VideoStore uses it, with diagrams and code."
date: 2026-11-29
category: Concepts
---

*A concept page from the [VideoStore series](/videostore/). The code comes from [Part 3: The Class Library](/videostore-class-library/).*

## In one sentence

A **repository** is a class that handles getting one kind of thing in and out of storage, so the rest of the application never has to know how or where it's stored.

The rest of the app asks for films the way it would ask a list: *give me all of them*, *give me number 3*, *add this one*. The repository knows that underneath there's SQL Server, a stored procedure called `spFilm_GetAll` and a connection string. Nothing above it does.

## Where it sits

Each layer has one job, and only talks to the layer directly below it:

<svg viewBox="0 0 680 506" width="100%" role="img" style="font-family:inherit;max-width:680px;display:block;margin:24px 0;">
<title>Layers in VideoStore</title>
<desc>A request flows down from FilmsController to RentalService, through the IFilmData interface to the FilmData repository, then SqlDataAccess, then SQL Server.</desc>
<rect x="170" y="20" width="340" height="56" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="340.0" y="39.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">FilmsController</text>
<text x="340.0" y="59.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">receives the request, sends the response</text>
<text x="154" y="48.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:12px">API</text>
<line x1="340.0" y1="76" x2="340.0" y2="95" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<polygon points="335.0,94 345.0,94 340.0,102" style="fill:var(--text-tertiary)"/>
<rect x="170" y="102" width="340" height="56" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="340.0" y="121.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">RentalService</text>
<text x="340.0" y="141.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">business rules: is this allowed?</text>
<text x="154" y="130.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:12px">Service</text>
<line x1="340.0" y1="158" x2="340.0" y2="177" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<polygon points="335.0,176 345.0,176 340.0,184" style="fill:var(--text-tertiary)"/>
<rect x="170" y="184" width="340" height="56" rx="8" style="fill:var(--bg);stroke:var(--success-text);stroke-width:1.5;stroke-dasharray:5 4"/>
<text x="340.0" y="203.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:14px;font-weight:500">IFilmData</text>
<text x="340.0" y="223.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">interface: what can be asked for</text>
<text x="154" y="212.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:12px">Contract</text>
<line x1="340.0" y1="240" x2="340.0" y2="259" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<polygon points="335.0,258 345.0,258 340.0,266" style="fill:var(--text-tertiary)"/>
<rect x="170" y="266" width="340" height="56" rx="8" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="340.0" y="285.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:14px;font-weight:500">FilmData</text>
<text x="340.0" y="305.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">repository: which stored procedure</text>
<text x="154" y="294.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:12px">Repository</text>
<line x1="340.0" y1="322" x2="340.0" y2="341" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<polygon points="335.0,340 345.0,340 340.0,348" style="fill:var(--text-tertiary)"/>
<rect x="170" y="348" width="340" height="56" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="340.0" y="367.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">SqlDataAccess</text>
<text x="340.0" y="387.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">Dapper: connections, running SQL</text>
<text x="154" y="376.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:12px">Plumbing</text>
<line x1="340.0" y1="404" x2="340.0" y2="423" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<polygon points="335.0,422 345.0,422 340.0,430" style="fill:var(--text-tertiary)"/>
<rect x="170" y="430" width="340" height="56" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="340.0" y="449.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">SQL Server</text>
<text x="340.0" y="469.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">tables and stored procedures</text>
<text x="154" y="458.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:12px">Database</text>
<path d="M524 184 h8 v138 h-8" fill="none" style="stroke:var(--success-text);stroke-width:1"/>
<text x="540" y="244.0" text-anchor="start" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">the repository</text>
<text x="540" y="262.0" text-anchor="start" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">pattern</text>
</svg>

| Layer | In VideoStore | Its job | Never does |
|---|---|---|---|
| Controller | `FilmsController` | Receive the HTTP request, call something, send the response | Business rules, SQL |
| Service | `RentalService` *(coming)* | Business rules: is this allowed, and what has to happen? | SQL, HTTP |
| Interface | `IFilmData` | The list of what can be asked for | Anything; it has no code |
| Repository | `FilmData` | Which stored procedure, which parameters | Decide whether something *should* happen |
| Data access | `SqlDataAccess` | Open connections, run SQL with Dapper | Know what a film is |
| Database | SQL Server | Store the data | — |

The repository pattern is really the pair in the middle: **the interface and the class that implements it**.

## The interface: the promise

```csharp
public interface IFilmData
{
    void CreateFilm(FilmModel film);
    List<FilmModel> GetAll();
    FilmModel GetFilm(int id);
    FilmModel GetFilm(string title);
}
```

An interface is a list of what a class promises to do, with no code in it. Notice what's *not* here: no SQL, no stored procedure names, no connection strings. Reading it, you couldn't tell whether films live in SQL Server, PostgreSQL or a text file. That's the point.

## The repository: keeping the promise

```csharp
public class FilmData : IFilmData
{
    private readonly ISqlDataAccess _db;
    private const string connectionStringName = "SqlDb";

    public FilmData(ISqlDataAccess db)
    {
        _db = db;
    }

    public List<FilmModel> GetAll()
    {
        return _db.LoadData<FilmModel, dynamic>("dbo.spFilm_GetAll",
                                                new { },
                                                connectionStringName,
                                                true);
    }

    public void CreateFilm(FilmModel film)
    {
        _db.SaveData("dbo.spFilm_Insert",
                     new { film.Title, film.Genre, film.Rating,
                           film.ReleaseYear, film.RunningTimeMins, film.RentalPrice },
                     connectionStringName,
                     true);
    }
}
```

Every method is the same shape: pick the stored procedure, pass the parameters, hand it to `SqlDataAccess`. There are no `if` statements deciding anything. If a repository method starts to grow rules ("only insert if the price is above zero"), those rules belong in a service.

## Why bother: one promise, several implementations

Everything above the repository depends on `IFilmData`, the interface, never on `FilmData` itself. So anything that keeps the same promise can be swapped in:

<svg viewBox="0 0 680 226" width="100%" role="img" style="font-family:inherit;max-width:680px;display:block;margin:24px 0;">
<title>One interface, several implementations</title>
<desc>IFilmData can be implemented by FilmData for SQL Server, FakeFilmData for tests, or PostgresFilmData later.</desc>
<rect x="230.0" y="20" width="220" height="56" rx="8" style="fill:var(--bg);stroke:var(--success-text);stroke-width:1.5;stroke-dasharray:5 4"/>
<text x="340.0" y="39.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:14px;font-weight:500">IFilmData</text>
<text x="340.0" y="59.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">the promise</text>
<line x1="340.0" y1="76" x2="340.0" y2="110" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<line x1="125.0" y1="110" x2="555.0" y2="110" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<line x1="125.0" y1="110" x2="125.0" y2="143" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<polygon points="120.0,142 130.0,142 125.0,150" style="fill:var(--text-tertiary)"/>
<rect x="30" y="150" width="190" height="56" rx="8" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="125.0" y="169.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:14px;font-weight:500">FilmData</text>
<text x="125.0" y="189.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">SQL Server, today</text>
<line x1="340.0" y1="110" x2="340.0" y2="143" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<polygon points="335.0,142 345.0,142 340.0,150" style="fill:var(--text-tertiary)"/>
<rect x="245" y="150" width="190" height="56" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="340.0" y="169.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">FakeFilmData</text>
<text x="340.0" y="189.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">made-up films, for tests</text>
<line x1="555.0" y1="110" x2="555.0" y2="143" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<polygon points="550.0,142 560.0,142 555.0,150" style="fill:var(--text-tertiary)"/>
<rect x="460" y="150" width="190" height="56" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="555.0" y="169.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">PostgresFilmData</text>
<text x="555.0" y="189.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">PostgreSQL, later</text>
</svg>

- **`FilmData`** is the real one today: SQL Server through stored procedures.
- **`FakeFilmData`** is for unit tests: it returns a hard-coded list of films, so a service can be tested without a database.
- **`PostgresFilmData`** comes later in the roadmap, when the same API runs on PostgreSQL. The controller and services won't change at all.

A fake really is this simple:

```csharp
public class FakeFilmData : IFilmData
{
    private readonly List<FilmModel> _films = new()
    {
        new FilmModel { Id = 1, Title = "Jaws",   Genre = "Thriller", Rating = "12" },
        new FilmModel { Id = 2, Title = "Aliens", Genre = "Sci-Fi",   Rating = "15" }
    };

    public List<FilmModel> GetAll() => _films;
    public FilmModel GetFilm(int id) => _films.FirstOrDefault(f => f.Id == id);
    public FilmModel GetFilm(string title) => _films.FirstOrDefault(f => f.Title == title);
    public void CreateFilm(FilmModel film) => _films.Add(film);
}
```

## Repository versus service

This is the distinction that took me longest to see.

- A **repository** answers *how do I get this in and out of storage?* One per table, no decisions.
- A **service** answers *is this allowed, and what has to happen?* It holds the business rules and uses one or more repositories to do the saving.

Renting a film shows the difference. The rules (customer must be active, copy must be on the shelf, no overdue rentals) live in `RentalService`. It asks `ICustomerData`, `IInventoryData` and `IRentalData` for what it needs, decides, and only then tells `IRentalData` to save the rental:

```csharp
public class RentalService
{
    private readonly ICustomerData _customers;
    private readonly IInventoryData _inventory;
    private readonly IRentalData _rentals;

    // constructor takes all three

    public void RentFilm(int customerId, int inventoryId)
    {
        // rules first: customer active? copy available?
        // then: _rentals.Insert(...)
    }
}
```

For film, customer and employee there are no real rules yet, so the controller calls the repository directly. A service that only passes calls straight through would be a layer for nothing. Rentals will be the first service.

## Naming

Tim Corey calls these classes `FilmData`; most books and job adverts call them `FilmRepository` and `IFilmRepository`. They're the same thing. Pick one style and use it everywhere.

## Where it comes from

The pattern was named by Martin Fowler in *Patterns of Enterprise Application Architecture* (2002), and made popular by Eric Evans' *Domain-Driven Design* (2003). It isn't in *Head First Design Patterns*, which covers the older "Gang of Four" patterns, but the idea underneath it is chapter 1 of that book: **program to an interface, not an implementation**.

## What to watch for

- **Rules creeping into the repository.** If `FilmData` starts making decisions, move them to a service.
- **The "generic repository".** A single `Repository<T>` with `GetAll`, `GetById`, `Add` for every table looks tidy but usually ends up fighting the real queries each table needs. One repository per table, with methods named for what they actually do, is easier to read and test.
- **Leaking the database upwards.** A repository method that takes a SQL string, or returns a Dapper-specific type, has broken the promise.
