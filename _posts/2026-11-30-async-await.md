---
layout: post
title: "Async and Await"
subtitle: "What changed when VideoStore's data access went async, what it actually does, and why an API benefits."
description: "What async and await do in C#, why they matter for an ASP.NET Core API that talks to a database, how async spreads through every layer, and the mistakes I made converting VideoStore."
date: 2026-11-30
category: Concepts
---

*A concept page from the [VideoStore series](/videostore/). It follows on from [Part 4: The API](/videostore-api/).*

## In one sentence

**`await` lets a method pause while it waits for something slow, and hands the thread back so it can do other work in the meantime.**

The "something slow" in VideoStore is SQL Server. Every call to the database means sending a request over a connection and waiting for the answer. That wait is short, but to a computer it's an eternity, and without async the thread just sits there doing nothing until the answer arrives.

## What a thread is, and why it matters

A **thread** is a worker that runs your code. ASP.NET Core keeps a pool of them, and every incoming HTTP request is handled by one. The pool isn't endless.

Without async, a thread that calls the database is **blocked**: it can't do anything else until SQL Server answers. With async, the thread starts the database call, then is **handed back** to the pool to handle other requests. When the answer arrives, a thread picks the work up again from the line after the `await`.

<svg viewBox="0 0 680 356" width="100%" role="img" style="font-family:inherit;max-width:680px;display:block;margin:24px 0;">
<title>Synchronous versus asynchronous database calls</title>
<desc>Without async, one thread runs request A then sits blocked while SQL Server works, so request B is queued. With async, the thread starts A, hands itself back while the query runs, starts B, then finishes each when its query returns.</desc>
<text x="20" y="24" style="fill:var(--text-primary);font-size:14px;font-weight:500">Without async</text>
<text x="20" y="44" style="fill:var(--text-secondary);font-size:12px">the thread sits waiting while SQL Server works</text>
<text x="118" y="76.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">Thread</text>
<rect x="130.0" y="62" width="42.4" height="28" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="151.2" y="76.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">A</text>
<rect x="172.4" y="62" width="212.0" height="28" rx="4" style="fill:none;stroke:var(--text-tertiary);stroke-width:1;stroke-dasharray:4 3"/>
<text x="278.4" y="76.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:12px">A waits for the database</text>
<rect x="384.4" y="62" width="42.4" height="28" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="405.6" y="76.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">A</text>
<rect x="426.8" y="62" width="42.4" height="28" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="448.0" y="76.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">B</text>
<rect x="469.2" y="62" width="148.4" height="28" rx="4" style="fill:none;stroke:var(--text-tertiary);stroke-width:1;stroke-dasharray:4 3"/>
<text x="543.4" y="76.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:12px">B waits…</text>
<text x="118" y="112.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">Request B</text>
<rect x="130.0" y="98" width="296.8" height="28" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="278.4" y="112.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">queued: no free thread</text>
<text x="20" y="176" style="fill:var(--text-primary);font-size:14px;font-weight:500">With async</text>
<text x="20" y="196" style="fill:var(--text-secondary);font-size:12px">the thread is handed back while SQL Server works</text>
<text x="118" y="228.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">Thread</text>
<rect x="130.0" y="214" width="42.4" height="28" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="151.2" y="228.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">A</text>
<rect x="172.4" y="214" width="42.4" height="28" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="193.6" y="228.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">B</text>
<rect x="214.8" y="214" width="169.6" height="28" rx="4" style="fill:none;stroke:none"/>
<text x="299.6" y="228.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:12px">free for other requests</text>
<rect x="384.4" y="214" width="42.4" height="28" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="405.6" y="228.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">A</text>
<rect x="426.8" y="214" width="42.4" height="28" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="448.0" y="228.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">B</text>
<text x="118" y="264.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">SQL Server</text>
<rect x="172.4" y="250" width="212.0" height="13" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="278.4" y="256.5" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">A's query</text>
<rect x="214.8" y="265" width="212.0" height="13" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="320.8" y="271.5" text-anchor="middle" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">B's query</text>
<line x1="130" y1="300" x2="652.0" y2="300" style="stroke:var(--text-tertiary);stroke-width:1"/>
<polygon points="651.0,296 651.0,304 659.0,300" style="fill:var(--text-tertiary)"/>
<text x="118" y="300" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:12px">time</text>
<rect x="130" y="324" width="22" height="14" rx="3" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/><text x="160" y="331" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">running your code</text>
<rect x="300" y="324" width="22" height="14" rx="3" style="fill:none;stroke:var(--text-tertiary);stroke-width:1;stroke-dasharray:4 3"/><text x="330" y="331" dominant-baseline="central" style="fill:var(--text-secondary);font-size:12px">blocked, doing nothing</text>
</svg>

Each request takes about the same time either way: the database is no faster. The difference is what the thread does while it waits. Without async, a busy API runs out of free threads and new requests queue up, even though most of the threads are only waiting. With async, the same number of threads can serve far more requests.

## Why it suits an API

- **More requests with the same server.** Threads aren't tied up waiting on the database, so the API copes with more users at once before slowing down.
- **It's what the libraries expect.** Dapper (`QueryAsync`, `ExecuteAsync`), `Microsoft.Data.SqlClient`, `HttpClient` and ASP.NET Core itself are all built around async. Going async means working *with* them.
- **It costs almost nothing to write.** A few extra keywords, done once, in a predictable pattern.

For one person testing in Postman, there's no visible difference. It matters when the API is under load, which is exactly when you don't want to be rewriting it.

## What changed in VideoStore

### SqlDataAccess: the bottom layer

```csharp
public async Task<List<T>> LoadData<T, U>(string storedProcedure,
                                          U parameters,
                                          string connectionStringName)
{
    string connectionString = _config.GetConnectionString(connectionStringName);

    using IDbConnection connection = new SqlConnection(connectionString);

    var rows = await connection.QueryAsync<T>(storedProcedure, parameters,
        commandType: CommandType.StoredProcedure);

    return rows.ToList();
}

public async Task SaveData<T>(string storedProcedure,
                              T parameters,
                              string connectionStringName)
{
    string connectionString = _config.GetConnectionString(connectionStringName);

    using IDbConnection connection = new SqlConnection(connectionString);

    await connection.ExecuteAsync(storedProcedure, parameters,
        commandType: CommandType.StoredProcedure);
}
```

Three things changed:

- **`Query` became `QueryAsync`**, and `Execute` became `ExecuteAsync`. These are Dapper's async versions.
- **`await`** in front of them: pause here until the database answers.
- **`async Task<List<T>>`** instead of `List<T>`. A method that uses `await` must be marked `async`, and it returns a `Task`: a promise of a result that will arrive later.

### The keywords

| Code | Means |
|---|---|
| `async` | This method contains `await`. Required wherever `await` is used. |
| `await` | Pause this method until the task finishes, freeing the thread meanwhile. |
| `Task` | A promise of work that will finish later, with no result (the async version of `void`). |
| `Task<T>` | A promise of a `T` later. `Task<List<FilmModel>>` is "a list of films, when it's ready". |

### It spreads upwards

Once the bottom layer returns a `Task`, every layer above has to deal with a `Task` too. Async spreads up through the code, all the way to the controller:

```csharp
// ISqlDataAccess
Task<List<T>> LoadData<T, U>(string storedProcedure, U parameters, string connectionStringName);
Task SaveData<T>(string storedProcedure, T parameters, string connectionStringName);

// IFilmData
Task<List<FilmModel>> GetAll();
Task<FilmModel?> CreateFilm(FilmModel film);

// FilmData: passes the task straight up, nothing to wait for here
public Task<List<FilmModel>> GetAll()
{
    return _db.LoadData<FilmModel, dynamic>("dbo.spFilm_GetAll",
                                            new { },
                                            connectionStringName);
}

// FilmsController: awaits it
[HttpGet]
public async Task<ActionResult<List<FilmModel>>> GetAll()
{
    var films = await _filmData.GetAll();
    return Ok(films);
}
```

`FilmData.GetAll` has no `async` or `await`: it doesn't *use* the films, it only hands the task up to whoever asked. Only a method that needs the actual result has to `await` it.

The easy order to convert is **bottom to top**: `ISqlDataAccess` and `SqlDataAccess`, then `IFilmData` and `FilmData`, then the controller. Build after each step and the compiler errors lead you up through the layers.

## What caught me out

### A `using` without an `await`

The most important line in the new `SqlDataAccess` is the `await` in `SaveData`. Without it:

```csharp
using IDbConnection connection = new SqlConnection(connectionString);
connection.ExecuteAsync(...);   // no await
```

the method starts the insert, then carries straight on to its end. `using` closes the connection on the way out, possibly *before the insert has finished*. The result is a save that sometimes works and sometimes fails, which is the worst kind of bug.

### Forgetting `await` in the controller

```csharp
public IActionResult Insert([FromBody] FilmModel film)
{
    _filmData.CreateFilm(film);     // no await
    return StatusCode(201);
}
```

This compiles, with a warning (**CS4014**: *"Because this call is not awaited, execution of the current method continues before the call is completed"*). The controller returns 201 Created immediately, whether the insert worked or not. If it fails, the error is lost and Postman still reports success. Treat that warning as an error.

The fix:

```csharp
public async Task<IActionResult> Insert([FromBody] FilmModel film)
{
    var created = await _filmData.CreateFilm(film);

    if (created is null)
    {
        return Problem("The film could not be created.");
    }

    return StatusCode(201, created);
}
```

### Awaiting something that isn't a task

> 'List&lt;FilmModel&gt;' does not contain a definition for 'GetAwaiter'

This came from updating the controller to `await _filmData.GetAll()` before updating `IFilmData`. The method still returned a plain `List<FilmModel>`, and you can only `await` a `Task`. Converting bottom to top avoids it.

## Things async doesn't do

- **It doesn't make a single request faster.** The database takes as long as it takes. Async improves how many requests the server can handle, not how quickly each one finishes.
- **It doesn't run things in parallel by itself.** Two `await`s in a row still run one after the other. (Running them side by side is a separate tool, `Task.WhenAll`.)
- **It doesn't help work that's busy on the processor.** Async pays off when waiting on something *outside*: a database, a file, another API. Heavy calculation doesn't wait on anything, so there's no thread to hand back.

## Rules of thumb

- **If a method calls something async, make it `async` and `await` it.** In an API that means every controller action and every repository method.
- **Return `Task` or `Task<T>`, never `async void`.** An `async void` method can't be awaited and its errors can't be caught. The one exception is event handlers in desktop apps like WPF.
- **Don't block on async code with `.Result` or `.Wait()`.** It defeats the point and can freeze the app. Use `await`.
- **Treat warning CS4014 as an error.** A missing `await` almost always means a bug.
- **Optional: name async methods with an `Async` suffix** (`GetAllAsync`). It's a common .NET convention that makes it obvious which methods return tasks; VideoStore currently doesn't, and either is fine as long as it's consistent.
