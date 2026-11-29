---
layout: post
title: "Vertical Slices"
subtitle: "Build one feature through every layer before going wide. And the other thing people mean by the name."
description: "What a vertical slice is, why VideoStore was built one feature at a time through every layer, and how that differs from Vertical Slice Architecture."
date: 2026-11-29
category: Concepts
---

*A concept page from the [VideoStore series](/videostore/). The slice itself is built in [Part 4: The API](/videostore-api/).*

## Two ways to build the same thing

Picture VideoStore as a grid. Across the top are the **features**: films, customers, inventory, rentals. Down the side are the **layers**: tables, stored procedures, the class library, the API. Every feature needs a piece in every layer.

There are two ways to fill in that grid:

<svg viewBox="0 0 680 238" width="100%" role="img" style="font-family:inherit;max-width:680px;display:block;margin:24px 0;">
<title>Layer by layer versus a vertical slice</title>
<desc>Left: building one whole layer first, all tables before anything else. Right: building one feature, films, through every layer from tables to API.</desc>
<text x="202.0" y="18" text-anchor="middle" style="fill:var(--text-primary);font-size:14px;font-weight:500">Layer by layer</text>
<text x="202.0" y="38" text-anchor="middle" style="fill:var(--text-secondary);font-size:12px">all tables first, then all procedures</text>
<text x="112.0" y="72" text-anchor="middle" style="fill:var(--text-tertiary);font-size:11px">Films</text>
<text x="172.0" y="72" text-anchor="middle" style="fill:var(--text-tertiary);font-size:11px">Customers</text>
<text x="232.0" y="72" text-anchor="middle" style="fill:var(--text-tertiary);font-size:11px">Inventory</text>
<text x="292.0" y="72" text-anchor="middle" style="fill:var(--text-tertiary);font-size:11px">Rentals</text>
<text x="74" y="99.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:11px">API</text>
<rect x="84" y="84" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="144" y="84" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="204" y="84" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="264" y="84" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="74" y="133.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:11px">Library</text>
<rect x="84" y="118" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="144" y="118" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="204" y="118" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="264" y="118" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="74" y="167.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:11px">Stored procs</text>
<rect x="84" y="152" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="144" y="152" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="204" y="152" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="264" y="152" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="74" y="201.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:11px">Tables</text>
<rect x="84" y="186" width="56" height="30" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="112.0" y="201.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">✓</text>
<rect x="144" y="186" width="56" height="30" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="172.0" y="201.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">✓</text>
<rect x="204" y="186" width="56" height="30" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="232.0" y="201.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">✓</text>
<rect x="264" y="186" width="56" height="30" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="292.0" y="201.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">✓</text>
<text x="544.0" y="18" text-anchor="middle" style="fill:var(--text-primary);font-size:14px;font-weight:500">Vertical slice</text>
<text x="544.0" y="38" text-anchor="middle" style="fill:var(--text-secondary);font-size:12px">one feature through every layer</text>
<text x="454.0" y="72" text-anchor="middle" style="fill:var(--text-tertiary);font-size:11px">Films</text>
<text x="514.0" y="72" text-anchor="middle" style="fill:var(--text-tertiary);font-size:11px">Customers</text>
<text x="574.0" y="72" text-anchor="middle" style="fill:var(--text-tertiary);font-size:11px">Inventory</text>
<text x="634.0" y="72" text-anchor="middle" style="fill:var(--text-tertiary);font-size:11px">Rentals</text>
<text x="416" y="99.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:11px">API</text>
<rect x="426" y="84" width="56" height="30" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="454.0" y="99.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">✓</text>
<rect x="486" y="84" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="546" y="84" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="606" y="84" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="416" y="133.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:11px">Library</text>
<rect x="426" y="118" width="56" height="30" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="454.0" y="133.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">✓</text>
<rect x="486" y="118" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="546" y="118" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="606" y="118" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="416" y="167.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:11px">Stored procs</text>
<rect x="426" y="152" width="56" height="30" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="454.0" y="167.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">✓</text>
<rect x="486" y="152" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="546" y="152" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="606" y="152" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<text x="416" y="201.0" text-anchor="end" dominant-baseline="central" style="fill:var(--text-tertiary);font-size:11px">Tables</text>
<rect x="426" y="186" width="56" height="30" rx="4" style="fill:var(--success-bg);stroke:var(--success-text);stroke-width:1"/>
<text x="454.0" y="201.0" text-anchor="middle" dominant-baseline="central" style="fill:var(--success-text);font-size:12px">✓</text>
<rect x="486" y="186" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="546" y="186" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
<rect x="606" y="186" width="56" height="30" rx="4" style="fill:var(--bg-secondary);stroke:var(--border-strong);stroke-width:1"/>
</svg>

**Layer by layer** (left) means finishing a whole row before starting the next: every table, then every stored procedure, then every library method, then every endpoint. It feels organised, but nothing actually *works* until the last row is done.

**A vertical slice** (right) means finishing one column first: one feature, all the way through every layer, before starting the next.

## The VideoStore slice

The first slice was films, and only two operations: list them and add one.

```
Postman  →  FilmsController  →  FilmData  →  SqlDataAccess  →  spFilm_GetAll / spFilm_Insert  →  Film table
```

That meant writing:

| Layer | Piece |
|---|---|
| Table | `Film` |
| Stored procedures | `spFilm_GetAll`, `spFilm_Insert` |
| Library | `FilmModel`, `IFilmData`, `FilmData` (and `SqlDataAccess` once) |
| API | `FilmsController` with GET and POST |
| Test | Two Postman requests |

Customers, inventory, rentals, updates and deletes all waited. The slice is thin, but it's complete: a request goes in at the top and real data comes back from the bottom.

## Why it's worth it

**Problems surface on day one.** Most of what went wrong in VideoStore had nothing to do with films: the connection string name not matching, LocalDB versus `localhost`, `appsettings.json` not being found, a missing `()` that broke the JSON. Those are wiring problems, and they only show up when every layer is connected. With layer-by-layer, I'd have hit them all at once, weeks in, with no idea which layer was at fault.

**There's always something that works.** After the first slice, VideoStore could genuinely list and add films. That's something to test, commit and write up, rather than a pile of unconnected parts.

**Each piece is written when it's needed.** Writing stored procedures from a list was the most tedious part of the project. Writing one because an endpoint needs it is quicker, and it can't end up unused or slightly wrong for the code that calls it.

**The first slice becomes the template.** The second feature is mostly copying the shape of the first: a model, an interface, a repository, a controller, the stored procedures. Customers should take a fraction of the time films did.

## How to choose a slice

- **Thin.** The smallest thing that's still useful end to end. "List films" beats "full film management".
- **Real.** It must actually touch every layer, including the real database. Faking the bottom layer defeats the point.
- **Visible.** You should be able to show it working: a Postman request, a page, a test.

The first slice of a brand-new project is sometimes called a **walking skeleton**: the thinnest possible version of the whole system that runs end to end, which later slices put flesh on.

## The other "vertical slice": an architecture

The same name is used for something different, and it's easy to mix them up.

**Vertical Slice Architecture**, popularised by Jimmy Bogard, is a way of *organising the code*. Instead of folders per layer, there's a folder per feature, holding everything that feature needs:

```
Layered (VideoStore today)        Vertical Slice Architecture
--------------------------        ---------------------------
Controllers/                      Features/
  FilmsController.cs                Films/
Data/                                 GetAllFilms.cs     endpoint + query together
  FilmData.cs                         CreateFilm.cs      endpoint + insert together
Models/                             Rentals/
  FilmModel.cs                        RentFilm.cs
                                      ReturnFilm.cs
```

In that style, each feature file contains its own endpoint, its own data access and its own rules, and features share as little as possible. Adding a feature means adding a file, not touching five layers.

So there are two separate ideas:

| | Vertical slice (delivery) | Vertical Slice Architecture |
|---|---|---|
| What it's about | The **order** you build things in | How the **code is organised** |
| Question it answers | What do I build next? | Where does this code live? |
| VideoStore | Yes: films first, through every layer | No: VideoStore keeps classic layers (controller, repository, data access) |

VideoStore uses the first and not the second. It's built one slice at a time, but the code is organised in layers, because seeing the layers clearly (and the repository pattern and dependency injection that connect them) is part of what I'm learning. Rebuilding one feature in Vertical Slice Architecture later, to compare the two, is on the list.
