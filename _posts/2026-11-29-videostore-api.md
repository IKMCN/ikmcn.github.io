---
layout: post
title: "VideoStore — Part 4: The API"
subtitle: "An ASP.NET Core API on top of the library: GET and POST for films, tested in Postman."
description: "Building the first vertical slice end to end: an ASP.NET Core Web API with dependency injection, a FilmsController with GET and POST, and testing it with Postman."
date: 2026-11-29
category: Architecture
series: VideoStore
series_part: 4
---

*Part 4 of the [VideoStore series](/videostore/). [Part 3](/videostore-class-library/) built the class library.*

## The vertical slice

The obvious way to build this would be layer by layer: write every stored procedure, then every library method, then every endpoint. I didn't. I took **one feature, films, through every layer** before going wide:

```
Postman  →  API  →  FilmData  →  SqlDataAccess  →  stored procedure  →  Film table
```

That's a **vertical slice**: a thin cut through the whole system rather than a full layer at a time.

Why it's worth it:

- **Wiring problems show up early.** Connection strings, dependency injection and JSON all get tested on day one, not after weeks of stored procedures.
- **There's always something that works** end to end, and it can be shown, tested and committed.
- **Each piece gets written when it's needed.** Writing a stored procedure because an endpoint needs it beats writing twenty of them from a list.

Once film works top to bottom, it becomes the template for customer, inventory and the rest.

More on this, including the *other* thing people mean by the name: [Vertical Slices](/vertical-slice/).

## The project

An **ASP.NET Core Web API** project, `Videstore.Api`, in the same solution, with a reference to the class library:

```xml
<ItemGroup>
  <ProjectReference Include="..\VideoStore.ClassLibrary\VideoStore.ClassLibrary.csproj" />
</ItemGroup>
```

The API has its own `appsettings.json`, with the same connection string the console app used. The library reads it from whichever app is running it:

```json
"ConnectionStrings": {
  "SqlDb": "Server=(localdb)\\MSSQLLocalDB;Database=Videostore;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

## Program.cs: dependency injection done for me

`Program.cs` is where the API starts. Most of it came from the project template; the two lines that matter for VideoStore are the `AddSingleton` ones:

```csharp
using VideoStore.ClassLibrary.Data;
using VideoStore.ClassLibrary.Databases;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddOpenApi();

builder.Services.AddSingleton<ISqlDataAccess, SqlDataAccess>();
builder.Services.AddSingleton<IFilmData, FilmData>();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

In Part 3's console app I wired everything by hand:

```csharp
SqlDataAccess db = new SqlDataAccess(config);
FilmData filmData = new FilmData(db);
```

The two `AddSingleton` lines are the same wiring, written as rules for ASP.NET to follow:

- "When something asks for an `ISqlDataAccess`, give it a `SqlDataAccess`."
- "When something asks for an `IFilmData`, give it a `FilmData`."

When a request arrives, ASP.NET sees that `FilmsController` wants an `IFilmData`. It sees `FilmData` wants an `ISqlDataAccess`, and `SqlDataAccess` wants an `IConfiguration`, which ASP.NET already has loaded from `appsettings.json`. It builds the whole chain and hands it in. I never write `new` for any of them.

This is **dependency injection with a container**. `Program.cs` is what Mark Seemann's *Dependency Injection in .NET* calls the **Composition Root**: the one place where the application is wired together.

More on this: [Dependency Injection](/dependency-injection/).

### Singleton, scoped or transient

`AddSingleton` creates one instance for the life of the app. That's safe here because neither class holds any state between calls: each method opens its own connection and closes it again. The alternatives are `AddScoped` (one per web request) and `AddTransient` (a new one every time it's asked for).

## The controller

```csharp
[Route("api/[controller]")]
[ApiController]
public class FilmsController : ControllerBase
{
    private readonly IFilmData _filmData;

    public FilmsController(IFilmData filmData)
    {
        _filmData = filmData;   // handed in by ASP.NET from Program.cs
    }

    // GET /api/films
    [HttpGet]
    public ActionResult<List<FilmModel>> GetAll()
    {
        var films = _filmData.GetAll();
        return Ok(films);       // 200 + JSON list
    }

    // POST /api/films
    [HttpPost]
    public IActionResult Insert([FromBody] FilmModel film)
    {
        _filmData.CreateFilm(film);
        return StatusCode(201); // 201 Created
    }
}
```

- **`[Route("api/[controller]")]`** builds the address from the class name: `FilmsController` becomes `/api/films`.
- **`[ApiController]`** switches on API behaviour, such as automatically returning a 400 Bad Request if the incoming JSON doesn't fit `FilmModel`.
- **The constructor** asks for an `IFilmData`, which is how dependency injection hands it in.
- **`[HttpGet]`** answers `GET /api/films`. `Ok(films)` sends back status 200 with the list turned into JSON.
- **`[HttpPost]`** answers `POST /api/films`. `[FromBody]` turns the JSON in the request into a `FilmModel`, and `201` means "created".

There are no rules or decisions in the controller. It receives the request, calls the library, and sends back the answer.

## Testing it in Postman

Run the API (it listens on `https://localhost:7101` and `http://localhost:5154`), then in Postman:

**GET** `https://localhost:7101/api/films` returns `200 OK` and the films as JSON:

```json
[
  {
    "id": 1,
    "title": "Test Title1",
    "genre": "Horror",
    "rating": "18",
    "releaseYear": 1970,
    "runningTimeMins": 112,
    "rentalPrice": 3.99
  }
]
```

**POST** `https://localhost:7101/api/films`, with **Body → raw → JSON**:

```json
{
  "title": "The Matrix",
  "genre": "Sci-Fi",
  "rating": "15",
  "releaseYear": 1999,
  "runningTimeMins": 136,
  "rentalPrice": 2.99
}
```

returns `201 Created`. A second GET shows The Matrix in the list.

- The JSON names start lowercase (`title`), the C# properties uppercase (`Title`). ASP.NET matches them regardless.
- There's no `id` in the POST: the database's `IDENTITY` creates it.
- Because `Title`, `Genre` and `Rating` are `required` in `FilmModel`, leaving one out gets a 400 Bad Request before the code even runs.

## What caught me out

- **`CreateFilm` wanted six values, not a film.** It was first written as `CreateFilm(string, string, string, int, int, decimal)`, so passing it a `FilmModel` gave *"There is no argument given that corresponds to the required parameter 'Genre'"*. C# took the whole film as the first argument and found nothing for the rest. Changing it to `CreateFilm(FilmModel film)` fixed it, and means the controller won't need to change when a column is added.
- **A missing `()`.** `var films = _filmData.GetAll;` without brackets doesn't *run* the method; it refers to the method itself. The API then tried to turn that into JSON and threw *``Serialization and deserialization of 'System.Func`1[...]' instances is not supported``*. `var` hid the mistake; writing `List<FilmModel> films = ...` would have caught it at compile time.
- **Postman's "error in evaluating the test script".** Not the API at all: an old test from another project was sitting in the request's **Scripts** tab and ran after every request. The JSON body belongs in **Body**; the Scripts tab is for tests, which is where the Postman and Newman tests will go.

## What's next

- **GetById**, so `POST` can return the new film and its address properly with `CreatedAtAction` instead of a bare 201.
- **Update and Delete**, to complete film CRUD.
- A saved **Postman collection** with tests on each request, ready to run with Newman.

Then customer and inventory follow the same pattern, and rentals bring the first real business rules.
