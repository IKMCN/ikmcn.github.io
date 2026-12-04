---
layout: post
title: "Anatomy of a Request"
subtitle: "Following GET /api/films/1 from Postman to SQL Server and back, breaking things on purpose along the way."
description: "A step-by-step trace of one request through VideoStore: routing, model binding, dependency injection, configuration, Dapper and serialization, with experiments that show what each piece is for."
date: 2026-12-04
category: Concepts
---

*A concept page from the [VideoStore series](/videostore/). It ties together [Dependency Injection](/dependency-injection/), [The Repository Pattern](/repository-pattern/) and [The API](/videostore-api/).*

## Why I did this

The code worked, but I couldn't have explained *how*. So I followed a single request, `GET /api/films/1`, through every part of VideoStore, explaining each step in my own words and breaking things on purpose to see what each piece actually does. Before each break I predicted the result, then ran it. Where my prediction was wrong is where I learned the most.

The whole journey:

| # | Step | Where |
|---|---|---|
| 1 | The address finds the right method | Routing |
| 2 | `"1"` in the address becomes `int id` | Model binding, `[ApiController]` |
| 3 | The controller gets its `_filmData` | Dependency injection container |
| 4 | The connection string is found | `IConfiguration` |
| 5 | The film's Id becomes `@Id` | `FilmData`, Dapper |
| 6 | Rows come back as `FilmModel`s | `SqlDataAccess`, Dapper |
| 7 | One film, or nothing | `FirstOrDefault` |
| 8 | 200 or 404 | The controller |
| 9 | The `FilmModel` becomes JSON | Serialization |

## 1. Routing: which method runs?

Three attributes combine to make the address:

```csharp
[Route("api/[controller]")]      // on the class: "api/films"
[ApiController]                  // on the class: switches on API behaviour
public class FilmsController : ControllerBase
{
    [HttpGet("{id}")]            // on the method: "/{id}", for GET requests
    public async Task<ActionResult<FilmModel>> GetById(int id)
```

- `[Route("api/[controller]")]` holds the address. `[controller]` is replaced with the class name minus "Controller", so `FilmsController` becomes `api/films`.
- `[HttpGet("{id}")]` adds the last part, and says this method answers **GET** requests.
- Put together: `GET api/films/{id}` runs `GetById`.

Two things I had mixed up: `: ControllerBase` is what the class **is** (it inherits `Ok()`, `NotFound()` and the rest), while `[ApiController]` is an **attribute**, a label that switches on extra behaviour.

## 2. Model binding: text becomes an `int`

Everything in a web address is text. The `1` arrives as `"1"`, but `GetById` receives the number `1`. That conversion is **model binding**: ASP.NET sees `{id}` in the route, looks for a method parameter with **the same name**, and converts the text to that parameter's type.

### Experiment: send `abc` instead of a number

**I predicted** it would be rejected somehow. It was: Postman got a **400 Bad Request** with this in the body:

```json
"errors": {
    "id": [
        "The value 'abc' is not valid."
    ]
}
```

It was rejected **before my method ran**. Two stages did that:

1. Model binding tried to turn `"abc"` into an `int`, failed, and wrote the problem into **ModelState**, a list of everything wrong with the input. It didn't crash.
2. `[ApiController]` adds a check that runs just before every action: *is ModelState valid?* If not, it stops and returns a 400 with ModelState's list as the body. That `errors` section **is** ModelState.

The same check is what makes the validation on `FilmModel` work (`[StringLength(200)]` on the title, for example). Without `[ApiController]`, nobody checks the list, and my method would run with bad values.

### Experiment: rename the parameter to `filmId`

I changed `GetById(int id)` to `GetById(int filmId)` and left the route as `{id}`.

**It didn't fail.** It returned **404 Not Found** for film 1, which definitely exists.

- The route offers `id`. Nothing in the request is called `filmId`, so model binding had nothing to put in it.
- An `int` is a **value type**: it can't be null, so with nothing put in, it gets its default, **0**. (Only `int?` can be null.)
- So the method asked the database for film 0, there isn't one, and the API answered 404.

A 404 *looks* like a perfectly sensible answer: "that film doesn't exist". But the real problem was a bug in my code, and nothing said so.

### Loud failures and quiet ones

| Experiment | Result | Kind |
|---|---|---|
| `abc` as the id | 400, with the reason | **Loud**: fails safe, someone notices |
| `filmId` vs `{id}` | 404 for a film that exists | **Quiet**: looks healthy, gives the wrong answer |

In signalling terms, the 400 is a right-side failure and the quiet 404 is much closer to a wrong-side one. The quiet kind is more dangerous, because it can sit there unnoticed.

### What test would catch the quiet one?

A test of the **happy path with a known answer**: `GET` a film I *know* exists, and expect **200 and the right title**. With the `filmId` bug, it gets a 404 and fails. A test that only checked "film 999 gives 404" would have **passed** with the bug in place.

But **which kind** of test matters:

| Test | Catches the `filmId` bug? | Why |
|---|---|---|
| Postman, Newman, the CI smoke test | **Yes** | A real HTTP request goes through routing and model binding |
| Integration test with `WebApplicationFactory` | **Yes** | Also a real HTTP request, just in memory |
| Unit test calling `controller.GetById(1)` | **No** | It hands the 1 straight to the method; the step that matches `{id}` to the parameter name never runs |

A unit test can only find bugs in the code it actually runs. Wiring bugs (routes, parameter names, dependency injection) live *between* the pieces, so only tests that go through the whole pipeline can find them. That's why I'll need both kinds.

## 3. Dependency injection: where `_filmData` comes from

The first line of `GetById` uses `_filmData`, but nobody writes `new FilmData()` in the controller. Nobody writes `new FilmsController()` either.

`_filmData` is a private field of type `IFilmData`, the interface. The controller's constructor asks for one:

```csharp
public FilmsController(IFilmData filmData)
{
    _filmData = filmData;
}
```

**ASP.NET** calls that constructor, not me. Here's how it decides what to pass in.

When the API starts, `Program.cs` runs **once** and fills in the **dependency injection container**'s rule book:

```csharp
builder.Services.AddSingleton<ISqlDataAccess, SqlDataAccess>();
builder.Services.AddSingleton<IFilmData, FilmData>();
```

When the request arrives, the container needs a `FilmsController`, and works **down** the chain asking "what do you need?":

1. `FilmsController`'s constructor needs an `IFilmData`. The rule book says that means `FilmData`.
2. `FilmData`'s constructor (`public FilmData(ISqlDataAccess db)`) needs an `ISqlDataAccess`. The rule book says `SqlDataAccess`.
3. `SqlDataAccess`'s constructor needs an `IConfiguration`. There's no `AddSingleton` for that one: `WebApplication.CreateBuilder` created it at startup. The chain stops here.

Then it builds back **up**: `SqlDataAccess` with the configuration handed in, `FilmData` with the `SqlDataAccess` handed in, `FilmsController` with the `FilmData` handed in. The constructor stores it in `_filmData`, and `GetById` runs.

<svg viewBox="0 0 680 386" width="100%" role="img" style="font-family:inherit;max-width:680px;display:block;margin:24px 0;">
<title>How the container builds FilmsController</title>
<desc>The container asks down the chain: FilmsController needs IFilmData, FilmData needs ISqlDataAccess, SqlDataAccess needs IConfiguration, which already exists. It then builds back up, handing each object in. Its rule book comes from Program.cs and CreateBuilder.</desc>
<text x="165.0" y="18" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">1. Asks down the chain</text>
<rect x="40" y="40" width="250" height="56" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="165.0" y="60" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">FilmsController</text>
<text x="165.0" y="78" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">needs IFilmData</text>
<line x1="120" y1="96" x2="120" y2="122" style="stroke:var(--text-tertiary);stroke-width:1.5;fill:none"/>
<polygon points="115,122 125,122 120,130" style="fill:var(--text-tertiary)"/>
<text x="110" y="113.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">asks for</text>
<rect x="40" y="130" width="250" height="56" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="165.0" y="150" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">FilmData</text>
<text x="165.0" y="168" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">needs ISqlDataAccess</text>
<line x1="120" y1="186" x2="120" y2="212" style="stroke:var(--text-tertiary);stroke-width:1.5;fill:none"/>
<polygon points="115,212 125,212 120,220" style="fill:var(--text-tertiary)"/>
<text x="110" y="203.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">asks for</text>
<rect x="40" y="220" width="250" height="56" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="165.0" y="240" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">SqlDataAccess</text>
<text x="165.0" y="258" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">needs IConfiguration</text>
<line x1="120" y1="276" x2="120" y2="302" style="stroke:var(--text-tertiary);stroke-width:1.5;fill:none"/>
<polygon points="115,302 125,302 120,310" style="fill:var(--text-tertiary)"/>
<text x="110" y="293.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">asks for</text>
<rect x="40" y="310" width="250" height="56" rx="8" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="165.0" y="330" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:14px;font-weight:500">IConfiguration</text>
<text x="165.0" y="348" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">already exists</text>
<text x="165.0" y="0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px"></text>
<line x1="210" y1="310" x2="210" y2="284" style="stroke:var(--success-text);stroke-width:1.5"/>
<polygon points="205,284 215,284 210,276" style="fill:var(--success-text)"/>
<text x="220" y="293.0" text-anchor="start" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">handed in</text>
<line x1="210" y1="220" x2="210" y2="194" style="stroke:var(--success-text);stroke-width:1.5"/>
<polygon points="205,194 215,194 210,186" style="fill:var(--success-text)"/>
<text x="220" y="203.0" text-anchor="start" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">handed in</text>
<line x1="210" y1="130" x2="210" y2="104" style="stroke:var(--success-text);stroke-width:1.5"/>
<polygon points="205,104 215,104 210,96" style="fill:var(--success-text)"/>
<text x="220" y="113.0" text-anchor="start" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">handed in</text>
<rect x="340" y="40" width="300" height="326" rx="8" style="fill:none;stroke:var(--border-mid);stroke-dasharray:4 4"/>
<text x="490.0" y="18" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">2. Uses its rule book</text>
<text x="490.0" y="64" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">Filled once, at startup</text>
<text x="360" y="98" text-anchor="start" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">Program.cs</text>
<text x="360" y="122" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px;font-family:'IBM Plex Mono',monospace">IFilmData → FilmData</text>
<text x="360" y="146" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px;font-family:'IBM Plex Mono',monospace">ISqlDataAccess → SqlDataAccess</text>
<text x="360" y="194" text-anchor="start" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">CreateBuilder</text>
<text x="360" y="218" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px;font-family:'IBM Plex Mono',monospace">IConfiguration → built from:</text>
<text x="360" y="242" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px;font-family:'IBM Plex Mono',monospace">appsettings.json</text>
<text x="360" y="266" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px;font-family:'IBM Plex Mono',monospace">user secrets</text>
<text x="360" y="290" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px;font-family:'IBM Plex Mono',monospace">environment variables</text>
</svg>

### What exists in memory

Once it's built, this is what's actually there. A field doesn't *contain* an object: it holds a **reference** to one.

<svg viewBox="0 0 680 445" width="100%" role="img" style="font-family:inherit;max-width:680px;display:block;margin:24px 0;">
<title>VideoStore objects in memory</title>
<desc>Two FilmsController objects, one per request, each hold a _filmData reference to the same single FilmData object. FilmData's _db points to one SqlDataAccess, whose _config points to the IConfiguration built at startup.</desc>
<rect x="30" y="40" width="180" height="96" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1;stroke-dasharray:5 3"/>
<text x="120" y="60" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">FilmsController</text>
<text x="120" y="78" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">made for request 1</text>
<rect x="42" y="94" width="156" height="28" rx="4" style="fill:var(--bg);stroke:var(--border-mid);stroke-width:1"/>
<text x="52" y="108" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px;font-family:'IBM Plex Mono',monospace">_filmData</text>
<circle cx="188" cy="108" r="3" style="fill:var(--text-primary)"/>
<rect x="30" y="180" width="180" height="96" rx="8" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1;stroke-dasharray:5 3"/>
<text x="120" y="200" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-primary);font-size:14px;font-weight:500">FilmsController</text>
<text x="120" y="218" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">made for request 2</text>
<rect x="42" y="234" width="156" height="28" rx="4" style="fill:var(--bg);stroke:var(--border-mid);stroke-width:1"/>
<text x="52" y="248" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px;font-family:'IBM Plex Mono',monospace">_filmData</text>
<circle cx="188" cy="248" r="3" style="fill:var(--text-primary)"/>
<rect x="250" y="110" width="180" height="96" rx="8" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="340" y="130" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:14px;font-weight:500">FilmData</text>
<text x="340" y="148" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">one, shared</text>
<rect x="262" y="164" width="156" height="28" rx="4" style="fill:var(--bg);stroke:var(--border-mid);stroke-width:1"/>
<text x="272" y="178" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px;font-family:'IBM Plex Mono',monospace">_db</text>
<circle cx="408" cy="178" r="3" style="fill:var(--text-primary)"/>
<rect x="470" y="110" width="180" height="96" rx="8" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="560" y="130" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:14px;font-weight:500">SqlDataAccess</text>
<text x="560" y="148" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">one, shared</text>
<rect x="482" y="164" width="156" height="28" rx="4" style="fill:var(--bg);stroke:var(--border-mid);stroke-width:1"/>
<text x="492" y="178" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px;font-family:'IBM Plex Mono',monospace">_config</text>
<circle cx="628" cy="178" r="3" style="fill:var(--text-primary)"/>
<rect x="470" y="262" width="180" height="76" rx="8" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="560" y="290" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:14px;font-weight:500">IConfiguration</text>
<text x="560" y="310" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">built by CreateBuilder</text>
<path d="M192 108 L222 108 L222 145 L242 145" style="stroke:var(--text-tertiary);stroke-width:1.5;fill:none"/>
<polygon points="242,140 242,150 250,145" style="fill:var(--text-tertiary)"/>
<path d="M192 248 L222 248 L222 172 L242 172" style="stroke:var(--text-tertiary);stroke-width:1.5;fill:none"/>
<polygon points="242,167 242,177 250,172" style="fill:var(--text-tertiary)"/>
<line x1="412" y1="178" x2="462" y2="178" style="stroke:var(--text-tertiary);stroke-width:1.5;fill:none"/>
<polygon points="462,173 462,183 470,178" style="fill:var(--text-tertiary)"/>
<line x1="628" y1="182" x2="628" y2="254" style="stroke:var(--text-tertiary);stroke-width:1.5;fill:none"/>
<polygon points="623,254 633,254 628,262" style="fill:var(--text-tertiary)"/>
<rect x="30" y="370" width="14" height="14" rx="3" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1;stroke-dasharray:5 3"/>
<text x="52" y="377" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">New object for each request (controllers)</text>
<rect x="30" y="394" width="14" height="14" rx="3" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="52" y="401" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">One object shared for the app's whole life (AddSingleton)</text>
<line x1="30" y1="425" x2="50" y2="425" style="stroke:var(--text-tertiary);stroke-width:1.5;fill:none"/>
<polygon points="50,420 50,430 58,425" style="fill:var(--text-tertiary)"/>
<text x="66" y="425" text-anchor="start" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">A field holding a reference to another object</text>
</svg>

ASP.NET makes a **new controller for every request**. But because of `AddSingleton`, `FilmData` and `SqlDataAccess` are built **once** and shared: request 2's controller just points at the same `FilmData`. So most of the chain above happens on the first request only.

A question I've parked for when I write services: if `FilmData` kept something in a field, such as "the last film looked up", what would go wrong with two people using that one shared object at the same moment?

## 4. Configuration: what `IConfiguration` is

`IConfiguration` is essentially one big **lookup table** of settings, names and values, all text:

| Key | Value |
|---|---|
| `ConnectionStrings:SqlDb` | `Server=localhost,1435;Database=Videostore;...` |
| `Logging:LogLevel:Default` | `Information` |
| `AllowedHosts` | `*` |

The colons come from the nesting in the JSON: `"ConnectionStrings": { "SqlDb": "..." }` becomes `ConnectionStrings:SqlDb`. `GetConnectionString("SqlDb")` is a shortcut for looking up that key.

It knows to read `appsettings.json` by **convention**: `CreateBuilder` is written to look for a file with exactly that name in the folder the app runs from. It builds the table from several **sources**, in order, and **the last source that has a key wins**:

| Order | Source | In VideoStore |
|---|---|---|
| 1 | `appsettings.json` | The LocalDB connection string (the fallback) |
| 2 | `appsettings.Development.json` | (Development only) |
| 3 | User secrets | The Docker SQL Server password, on my PC |
| 4 | Environment variables | `ConnectionStrings__SqlDb` in the CI pipeline (`__` means `:`) |
| 5 | Command-line arguments | |

That explains things I'd seen work without understanding: locally, user secrets beat `appsettings.json`; in CI, the environment variable beats both. The code only ever asks for `"SqlDb"`.

To see it, put a breakpoint in the `SqlDataAccess` constructor, hover over `config` and open **Providers**: the sources are listed in that order.

## 5. FilmData: the Id becomes `@Id`

```csharp
public async Task<FilmModel?> GetFilmById(int filmId)
{
    var results = await _db.LoadData<FilmModel, dynamic>(
        "dbo.spFilm_GetById",
        new { Id = filmId },
        connectionStringName);

    return results.FirstOrDefault();
}
```

It names the stored procedure and passes the film's Id. `new { Id = filmId }` makes a small throwaway object with one property, `Id`. The stored procedure starts with `@Id INT`. What connects them? Not the type: the **name**. Dapper turns property `Id` into parameter `@Id`.

### Experiment: `new { FilmId = filmId }`

Same kind of mismatch as before, so I expected the same quiet failure. My first run seemed to confirm it, but I'd left the controller's parameter as `filmId` from the earlier experiment, so `id` was already 0 before `FilmData` was reached. Lesson: **change one thing at a time**, and get back to a known-good baseline first.

With the controller put back, the real result was **loud**:

```
Procedure or function 'spFilm_GetById' expects parameter '@Id', which was not supplied.
```

| Where | Mismatch | Result | Why |
|---|---|---|---|
| Controller | `{id}` vs `int filmId` | **Quiet** 404 | An `int` always has a value; nobody set it, so it was 0 |
| FilmData | `new { FilmId }` vs `@Id` | **Loud** SQL error, 500 | `@Id` has no default, so SQL Server refuses to run without it |

## 6. SqlDataAccess and Dapper: rows become `FilmModel`s

These were the two lines I found hardest:

```csharp
public async Task<List<T>> LoadData<T, U>(string storedProcedure, U parameters, string connectionStringName)
```

```csharp
var rows = await connection.QueryAsync<T>(storedProcedure, parameters,
    commandType: CommandType.StoredProcedure);
```

`T` and `U` are **generics**: placeholders for types, filled in by whoever calls the method. I already use them every day: `List<FilmModel>` is `List<T>` with `T` filled in.

**The call, lined up against the method:**

| In the method | What `GetFilmById` fills in | So inside `LoadData` |
|---|---|---|
| `T` | `FilmModel` | each row becomes a `FilmModel` |
| `U` | `dynamic` | the parameters object can be any shape |
| `string storedProcedure` | `"dbo.spFilm_GetById"` | the procedure to run |
| `U parameters` | `new { Id = filmId }` | an object with `Id` = 1 |
| `string connectionStringName` | `"SqlDb"` | which connection string to look up |
| returns `Task<List<T>>` | | returns `Task<List<FilmModel>>` |

`dynamic` is there because `new { Id = filmId }` is an object whose type has no name I could write.

**The Dapper line, piece by piece:**

| Part | Holds | What happens |
|---|---|---|
| `connection.QueryAsync` | | A method Dapper adds to the connection (`using Dapper;`) |
| `<T>` | `FilmModel` | Build a `FilmModel` from each row, matching **column names** to **property names** |
| `storedProcedure` | `"dbo.spFilm_GetById"` | The procedure to run |
| `parameters` | `new { Id = 1 }` | Read property `Id`, send it as `@Id = 1` |
| `commandType` | `StoredProcedure` | Treat the text as a procedure name, not a SQL statement |
| `await` | | Wait for SQL Server without blocking the thread |
| `rows` | the result | The matching films, here one `FilmModel`: Jaws |

So the whole thing boils down to: **run `spFilm_GetById` with `@Id = 1` on the SqlDb database, and give me each row back as a `FilmModel`.** One `LoadData` serves every table: a customer version just fills in `T` with `CustomerModel`.

### Three name-matching rules

| # | From | To | Done by |
|---|---|---|---|
| 1 | URL `{id}` | method parameter `id` | Model binding |
| 2 | property `Id` | stored procedure `@Id` | Dapper, on the way **in** |
| 3 | column `Title` | property `Title` | Dapper, on the way **out** |

I've seen rule 1 fail quietly and rule 2 fail loudly. For the reader: if the stored procedure returned the column as `FilmTitle` instead of `Title`, what do you think the API would send back for that film?

## 7. FirstOrDefault: one film, or nothing

`LoadData` returns a **list**, even for one row. `FirstOrDefault()` takes **one item out of it**: the first `FilmModel`, or `null` if the list is empty. That's why `GetFilmById` returns `Task<FilmModel?>`: the `?` means "might be null".

### What if there's more than one?

`FirstOrDefault` takes the first and **quietly ignores the rest**. For `GetById` it can't happen: `Id` is the table's **primary key**, so SQL Server guarantees no two films share one, which is the strongest place a rule like that can live.

It matters where there's no such guarantee. A search by title could easily match two films (the original *Jaws* and a remake):

| Use | When | If there's more than one |
|---|---|---|
| `FirstOrDefault()` | The database guarantees one at most | Takes the first, quietly |
| `SingleOrDefault()` | You're *assuming* one and want to know if you're wrong | Throws an error: loud |
| Return a `List<>` | It can genuinely be many, like a search | Returns them all |

## 8. The controller: 200 or 404

```csharp
if (film is null)
{
    return NotFound();
}

return Ok(film);
```

`null` means no film with that Id, so **404 Not Found**. Anything else is **200 OK** with the film.

## 9. Serialization: the object becomes JSON

`Ok(film)` hands back a C# `FilmModel` object, but Postman receives text:

```json
{ "id": 1, "title": "Jaws", "genre": "Thriller", "rating": "12", "releaseYear": 1975, "runningTimeMins": 124, "rentalPrice": 2.50 }
```

The controller only hands the object over. After the `return`, **ASP.NET** runs it through a JSON serializer, **System.Text.Json**. I'd met it before without knowing: when a missing `()` meant `GetAll` returned a method instead of a list, the error was System.Text.Json saying *"Serialization and deserialization of 'System.Func...' instances is not supported"*.

| | Direction | In VideoStore |
|---|---|---|
| **Serialization** | C# object → JSON text, on the way **out** | `Ok(film)` |
| **Deserialization** | JSON text → C# object, on the way **in** | `[FromBody] FilmModel film` in POST and PUT |

ASP.NET sets it up with **web defaults**, one of which is **camelCase**: `Title` goes out as `title`. On the way in it accepts either, which is why Postman's `"title"` works.

## What I took away

- **Most of the "magic" is name matching**, in three places, and a mismatch fails loudly or quietly depending on where it happens.
- **Quiet failures are the dangerous ones**, and only a happy-path test with a known answer catches them.
- **Test levels aren't interchangeable.** A unit test skips the wiring, so wiring bugs need tests that send real HTTP requests.
- **Predict, then run, one change at a time.** My one wrong conclusion came from two changes tangled together.
- **Breakpoints and deliberate breaks teach faster than reading.** Every error message on this page is now familiar rather than scary.

## Further reading

- Andrew Lock, *ASP.NET Core in Action* (3rd edition): the chapters on routing, model binding, dependency injection and configuration cover every step here in depth.
- Microsoft Learn: *Routing*, *Model binding*, *Dependency injection* and *Configuration* in ASP.NET Core.
- Mark Seemann, *Dependency Injection in .NET*: chapters 1–4 and 8.
