---
layout: post
title: "VideoStore — Part 1: The Plan"
subtitle: "A small video rental system, built one layer at a time and written up as I go."
description: "Why I'm rebuilding VideoStore from scratch, what it will look like, and the order I'm building it in."
date: 2026-11-28
category: Overview
series: VideoStore
series_part: 1
next_title: "VideoStore — Part 2: Building the Database"
next_url: /videostore-database/
---

*Part 1 of the [VideoStore series](/videostore/).*

## Why VideoStore

I built a version of this before, but I leaned too heavily on AI and course code to get it working. It ran, but when something broke I didn't really know why. This time I'm writing the code myself, keeping it small, and going back over each part to explain what it does. If I can't explain it here, I don't understand it yet.

A video rental shop is a good size for this. Everyone knows how it works (films, copies on a shelf, members, rentals, payments), so I can spend my effort on the technology rather than the domain.

## The big picture

<div class="arch-strip">
  <span class="arch-node">Blazor / WPF</span>
  <span class="arch-arrow">→</span>
  <span class="arch-node">API</span>
  <span class="arch-arrow">→</span>
  <span class="arch-node">Library (Dapper)</span>
  <span class="arch-arrow">→</span>
  <span class="arch-node">Stored procedures</span>
  <span class="arch-arrow">→</span>
  <span class="arch-node">SQL Server</span>
</div>

- **Database:** SQL Server, with six tables (film, inventory, customer, employee, rental, payment) and stored procedures for all data access.
- **Library:** a C# class library using Dapper to call the stored procedures. Models, a general data access class, and one data class (repository) per table.
- **API:** an ASP.NET Core API on top of the library, tested from the outside with Postman and Newman.
- **Front ends:** a simple Blazor web app and a WPF desktop app, both talking to the same API.

## Decisions

- **Monolith first, vertical slices.** One solution, everything on one laptop so it's all testable in one place. No clean architecture yet.
- **Dapper and stored procedures, not Entity Framework.** I want to know exactly what SQL is running and be able to debug it.
- **Database-neutral design.** SQL Server first, then the same schema in PostgreSQL behind an unchanged API.
- **Write it when I need it.** Each stored procedure, library method and endpoint gets written when the next feature needs it, not as a list to fill in.

## The roadmap

1. Database basics: design, tables, test data, stored procedures
2. Class library, tested against the real database
3. API with Postman and Newman tests, on GitHub
4. Front ends and integration testing
5. Docker containers locally
6. Swappable SQL Server / PostgreSQL, pagination, light authentication
7. Jenkins CI, deploy to my homelab, then the cloud

## Where it stands

The database is built: all six tables, test data, and the first stored procedures. The class library is returning films from the database through a console app. Next up is inserting films through the library, then the first API endpoints.
