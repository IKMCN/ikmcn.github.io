---
layout: post
title: "Dependency Injection"
subtitle: "A class is given what it needs instead of creating it: first by hand, then by ASP.NET."
description: "What dependency injection is, shown three ways in VideoStore: without it, by hand in a console app, and with ASP.NET's container. Plus lifetimes, testing and the traps."
date: 2026-11-29
category: Concepts
---

*A concept page from the [VideoStore series](/videostore/). The code comes from [Part 3](/videostore-class-library/) and [Part 4](/videostore-api/).*

## In one sentence

**A class is given the things it needs, instead of creating them itself.**

The "things it needs" are its **dependencies**. `FilmData` needs something that can run SQL. `FilmsController` needs something that can fetch films. Dependency injection is just a decision about *who creates them*: the class itself, or whoever creates the class.

## 1. Without it

```csharp
public class FilmData
{
    private readonly SqlDataAccess _db = new SqlDataAccess();   // builds its own

    public List<FilmModel> GetAll() { ... }
}
```

This works, but `FilmData` is now welded to `SqlDataAccess`, and through it to SQL Server:

- To use PostgreSQL, you'd have to edit `FilmData`.
- To unit test anything that uses `FilmData`, you'd need a real database running.
- `SqlDataAccess` also needs a connection string, so `FilmData` would have to know where to find that too.

Mark Seemann calls this the **Control Freak** anti-pattern: a class that insists on creating everything it uses.

## 2. With it, by hand

Instead, `FilmData` asks for what it needs in its constructor, and doesn't care which one it gets:

```csharp
public class FilmData : IFilmData
{
    private readonly ISqlDataAccess _db;

    public FilmData(ISqlDataAccess db)    // "give me something that can run SQL"
    {
        _db = db;
    }
}
```

This is **constructor injection**, the most common form. Now whoever creates `FilmData` decides what it gets. In the VideoStore console app, that's done by hand:

```csharp
IConfiguration config = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json")
    .Build();

SqlDataAccess db = new SqlDataAccess(config);   // config handed in
FilmData filmData = new FilmData(db);           // db handed in

List<FilmModel> films = filmData.GetAll();
```

Read it bottom to bottom: each object is built and passed into the next. That's dependency injection with no framework at all. Seemann calls this **Pure DI**, and it's worth doing once by hand, because it makes the next step obvious instead of magic.

## 3. With a container

In the API, ASP.NET does the building. `Program.cs` gives it the rules:

```csharp
builder.Services.AddSingleton<ISqlDataAccess, SqlDataAccess>();
builder.Services.AddSingleton<IFilmData, FilmData>();
```

In words: *when something asks for an `ISqlDataAccess`, give it a `SqlDataAccess`; when something asks for an `IFilmData`, give it a `FilmData`.* The collection of rules is called the **container** (or service collection).

Then, when a request comes in for `/api/films`, ASP.NET works down the chain on its own:

<svg viewBox="0 0 680 480" width="100%" role="img" style="font-family:inherit;max-width:680px;display:block;margin:24px 0;">
<title>How ASP.NET builds the chain</title>
<desc>For a GET request ASP.NET creates FilmsController, which needs IFilmData, so it creates FilmData, which needs ISqlDataAccess, so it creates SqlDataAccess, which needs IConfiguration from appsettings.json. Program.cs holds the rules.</desc>
<rect x="150" y="20" width="260" height="56" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="280.0" y="39.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">HTTP request</text>
<text x="280.0" y="59.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">GET /api/films</text>
<line x1="280.0" y1="76" x2="280.0" y2="109" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<polygon points="275.0,108 285.0,108 280.0,116" style="fill:var(--text-tertiary)"/>
<text x="292.0" y="96.0" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">needs a controller</text>
<rect x="150" y="116" width="260" height="56" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="280.0" y="135.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">FilmsController</text>
<text x="280.0" y="155.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">constructor asks for IFilmData</text>
<line x1="280.0" y1="172" x2="280.0" y2="205" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<polygon points="275.0,204 285.0,204 280.0,212" style="fill:var(--text-tertiary)"/>
<text x="292.0" y="192.0" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">needs IFilmData</text>
<rect x="150" y="212" width="260" height="56" rx="8" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="280.0" y="231.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:14px;font-weight:500">FilmData</text>
<text x="280.0" y="251.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">constructor asks for ISqlDataAccess</text>
<line x1="280.0" y1="268" x2="280.0" y2="301" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<polygon points="275.0,300 285.0,300 280.0,308" style="fill:var(--text-tertiary)"/>
<text x="292.0" y="288.0" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">needs ISqlDataAccess</text>
<rect x="150" y="308" width="260" height="56" rx="8" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="280.0" y="327.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:14px;font-weight:500">SqlDataAccess</text>
<text x="280.0" y="347.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">constructor asks for IConfiguration</text>
<line x1="280.0" y1="364" x2="280.0" y2="397" style="stroke:var(--text-tertiary);stroke-width:1.5"/>
<polygon points="275.0,396 285.0,396 280.0,404" style="fill:var(--text-tertiary)"/>
<text x="292.0" y="384.0" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">needs IConfiguration</text>
<rect x="150" y="404" width="260" height="56" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="280.0" y="423.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">appsettings.json</text>
<text x="280.0" y="443.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">connection string "SqlDb"</text>
<rect x="440" y="116" width="220" height="248" rx="8" style="fill:none;stroke:var(--border-mid);stroke-dasharray:4 4"/>
<text x="550.0" y="138" text-anchor="middle" style="fill:var(--text-primary);font-size:14px;font-weight:500">Program.cs</text>
<text x="550.0" y="158" text-anchor="middle" style="fill:var(--text-secondary);font-size:12px">the rules ASP.NET follows</text>
<text x="464" y="190" style="fill:var(--text-secondary);font-size:12px;font-family:'DM Mono',monospace">IFilmData</text>
<text x="464" y="208" style="fill:var(--text-secondary);font-size:12px;font-family:'DM Mono',monospace">  → FilmData</text>
<text x="464" y="244" style="fill:var(--text-secondary);font-size:12px;font-family:'DM Mono',monospace">ISqlDataAccess</text>
<text x="464" y="262" style="fill:var(--text-secondary);font-size:12px;font-family:'DM Mono',monospace">  → SqlDataAccess</text>
<text x="464" y="298" style="fill:var(--text-secondary);font-size:12px;font-family:'DM Mono',monospace">IConfiguration</text>
<text x="464" y="316" style="fill:var(--text-secondary);font-size:12px;font-family:'DM Mono',monospace">  → loaded for you</text>
</svg>

1. The request needs a `FilmsController`. Its constructor asks for an `IFilmData`.
2. The rules say `IFilmData` means `FilmData`. Its constructor asks for an `ISqlDataAccess`.
3. The rules say that means `SqlDataAccess`. Its constructor asks for an `IConfiguration`.
4. ASP.NET already has that, loaded from `appsettings.json`.

It builds from the bottom up and hands each piece in. I never write `new` for any of them. It's exactly what the console app did, with ASP.NET doing the `new`.

`Program.cs` is what Seemann calls the **Composition Root**: the one place where the whole application is wired together. Everywhere else, classes just ask for what they need.

## Why it matters

**Swapping.** Moving to PostgreSQL is one line in `Program.cs`:

```csharp
builder.Services.AddSingleton<ISqlDataAccess, PostgresDataAccess>();
```

Nothing else in the application changes.

**Testing.** A unit test can hand a class a fake instead of the real thing. Here the controller gets a `FakeFilmData` (from the [repository pattern page](/repository-pattern/)) that returns two made-up films, so the test runs in milliseconds with no database:

```csharp
[Fact]
public void GetAll_ReturnsAllFilms()
{
    var controller = new FilmsController(new FakeFilmData());

    var result = controller.GetAll();

    var ok = Assert.IsType<OkObjectResult>(result.Result);
    var films = Assert.IsType<List<FilmModel>>(ok.Value);
    Assert.Equal(2, films.Count);
}
```

That `new FilmsController(new FakeFilmData())` is dependency injection by hand again, this time choosing the fake.

**One place for wiring.** All the decisions about which implementation to use live in `Program.cs`, not scattered through the code.

## Lifetimes

When registering a class, you also say how long each instance lives:

| Registration | Instances | Good for |
|---|---|---|
| `AddSingleton` | One for the whole life of the app | Classes that hold no state, like `SqlDataAccess` and `FilmData` |
| `AddScoped` | One per web request | Things that should be shared within one request but not between users |
| `AddTransient` | A new one every time it's asked for | Lightweight classes with no shared state |

VideoStore uses `AddSingleton` because neither class remembers anything between calls: each method opens a connection, uses it and closes it again.

The trap to know about is the **captive dependency**: a singleton that asks for a scoped class. The singleton lives forever, so it keeps hold of the first scoped instance it was given, long after that request has finished. A safe rule: a class should only depend on things that live **at least as long** as it does.

## Traps

- **Service Locator.** Asking the container for things from inside a class (`serviceProvider.GetService<IFilmData>()`) instead of declaring them in the constructor. It hides what a class depends on. If it needs something, put it in the constructor.
- **Too many constructor parameters.** If a constructor asks for six things, the class is probably doing too much. That's a design hint, not a DI problem.
- **Injecting concrete classes.** Asking for `SqlDataAccess` instead of `ISqlDataAccess` works, but throws away the swapping and testing benefits.

## Further reading

- Mark Seemann, *Dependency Injection in .NET* (2011), and the second edition with Steven van Deursen, *Dependency Injection Principles, Practices, and Patterns* (2019). Chapters 1–4 are the core; the second edition also covers Microsoft's built-in container.
- Microsoft's documentation page *Dependency injection in .NET*, for the container used in `Program.cs`.
