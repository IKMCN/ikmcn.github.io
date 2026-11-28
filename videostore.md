---
layout: page
title: VideoStore
permalink: /videostore/
---

<div class="hero">
  <div class="hero-tag mono">Project series</div>
  <h1 class="hero-title">VideoStore, <em>one layer at a time</em>.</h1>
  <p class="hero-body">
    A small video rental system built from scratch: SQL Server database, a Dapper class library, an ASP.NET Core API, and Blazor and WPF front ends. Each step is written up as I build it.
  </p>
  <div class="stack-pills">
    <span class="pill">SQL Server</span>
    <span class="pill">Stored procedures</span>
    <span class="pill">C# / .NET</span>
    <span class="pill">Dapper</span>
    <span class="pill">ASP.NET Core</span>
    <span class="pill">Postman / Newman</span>
    <span class="pill">Blazor</span>
    <span class="pill">WPF</span>
  </div>
</div>

<div class="divider"></div>

<p class="section-label mono">The series</p>

{% assign parts = site.posts | where: "series", "VideoStore" | sort: "series_part" %}
<div class="writing-list">
  {% for post in parts %}
  <a class="writing-item" href="{{ post.url }}">
    <div class="writing-item-title">{{ post.title }}</div>
    <p class="writing-item-desc">{{ post.description }}</p>
    <span class="writing-item-meta">{{ post.date | date: "%B %Y" }}{% if post.category %} &middot; {{ post.category }}{% endif %}</span>
  </a>
  {% endfor %}
</div>

<div class="divider"></div>

<p class="section-label mono">Roadmap</p>

<div class="card-grid">
  <div class="small-card">
    <div class="small-card-title">1. Database</div>
    <div class="small-card-body">Design, six tables, test data, stored procedures.</div>
    <div class="small-card-meta mono">in progress</div>
  </div>
  <div class="small-card">
    <div class="small-card-title">2. Class library</div>
    <div class="small-card-body">Dapper, models, data access, repositories.</div>
    <div class="small-card-meta mono">in progress</div>
  </div>
  <div class="small-card" style="opacity:0.5;">
    <div class="small-card-title">3. API</div>
    <div class="small-card-body">ASP.NET Core endpoints, Postman and Newman tests.</div>
    <div class="small-card-meta mono">next</div>
  </div>
  <div class="small-card" style="opacity:0.5;">
    <div class="small-card-title">4. Front ends</div>
    <div class="small-card-body">Blazor and WPF, integration testing.</div>
    <div class="small-card-meta mono">planned</div>
  </div>
  <div class="small-card" style="opacity:0.5;">
    <div class="small-card-title">5. Docker</div>
    <div class="small-card-body">Run the database and API in containers locally.</div>
    <div class="small-card-meta mono">planned</div>
  </div>
  <div class="small-card" style="opacity:0.5;">
    <div class="small-card-title">6. Postgres and auth</div>
    <div class="small-card-body">Swappable database, pagination, tokens.</div>
    <div class="small-card-meta mono">planned</div>
  </div>
  <div class="small-card" style="opacity:0.5;">
    <div class="small-card-title">7. CI and deploy</div>
    <div class="small-card-body">Jenkins, homelab, then the cloud.</div>
    <div class="small-card-meta mono">planned</div>
  </div>
</div>
