---
layout: page
title: Projects
permalink: /projects/
---

<div class="hero">
  <div class="hero-tag">Projects</div>
  <h1 class="hero-title">Built, tested, <em>understood</em>.</h1>
  <p class="hero-body">
    Small end-to-end projects, each built step by step and written up as I go. Code is on GitHub.
  </p>
</div>

<div class="divider"></div>

<p class="section-label">Current</p>

<div class="featured-card">
  <div class="card-meta">
    <span class="card-status">In progress</span>
    <span class="card-date mono">2026 – present</span>
  </div>
  <div class="card-title"><a href="/videostore/" style="color:inherit;">VideoStore</a></div>
  <p class="card-body">A small video rental system built from scratch and written up one step at a time: SQL Server with hand-written tables and stored procedures, a Dapper class library, an ASP.NET Core API tested with Postman and Newman, and Blazor and WPF front ends.</p>
  <div class="arch-strip">
    <span class="arch-node">Blazor / WPF</span>
    <span class="arch-arrow">→</span>
    <span class="arch-node">API</span>
    <span class="arch-arrow">→</span>
    <span class="arch-node">Dapper</span>
    <span class="arch-arrow">→</span>
    <span class="arch-node">SQL Server</span>
  </div>
  <div class="card-tags">
    <span class="tag">sqlserver</span>
    <span class="tag">dapper</span>
    <span class="tag">dotnet</span>
    <span class="tag">aspnetcore</span>
    <span class="tag">testing</span>
  </div>
  <p class="card-body" style="margin-top:12px;"><a href="/videostore/">Follow the series →</a></p>
</div>

<div class="divider"></div>

<p class="section-label">Personal projects</p>

<div class="featured-card">
  <div class="card-meta">
    <span class="card-status">In progress</span>
    <span class="card-date">2025 – present</span>
  </div>
  <div class="card-title">Launderette IoT Platform</div>
  <div class="card-body">A multi-tenant IoT management platform: .NET API, PostgreSQL, Mosquitto MQTT broker, Zabbix monitoring, Jenkins CI/CD, and a WPF load simulator. Physical hardware via WT32-ETH01.</div>
  <div class="arch-strip">
    <span class="arch-node">ESP32</span>
    <span class="arch-arrow">→</span>
    <span class="arch-node">MQTT</span>
    <span class="arch-arrow">→</span>
    <span class="arch-node">API</span>
    <span class="arch-arrow">→</span>
    <span class="arch-node">PostgreSQL</span>
    <span class="arch-arrow">→</span>
    <span class="arch-node">K3s HA</span>
  </div>
  <div class="card-tags">
    <span class="tag">mqtt</span>
    <span class="tag">dotnet</span>
    <span class="tag">k3s</span>
    <span class="tag">iot</span>
  </div>
</div>

<div style="height:16px;"></div>

<div class="featured-card">
  <div class="card-meta">
    <span class="card-status">In progress</span>
    <span class="card-date">2026</span>
  </div>
  <div class="card-title">Solar Hub</div>
  <div class="card-body">IoT platform for monitoring solar generation, battery state and consumption. MQTT message broker, real hardware integration, time-series data. Flagship project.</div>
  <div class="arch-strip">
    <span class="arch-node">Hardware</span>
    <span class="arch-arrow">→</span>
    <span class="arch-node">MQTT Broker</span>
    <span class="arch-arrow">→</span>
    <span class="arch-node">API</span>
    <span class="arch-arrow">→</span>
    <span class="arch-node">Dashboard</span>
  </div>
  <div class="card-tags">
    <span class="tag">csharp</span>
    <span class="tag">mqtt</span>
    <span class="tag">iot</span>
    <span class="tag">aspnetcore</span>
    <span class="tag">postgresql</span>
  </div>
</div>

<div class="divider"></div>

<p class="section-label">Earlier work</p>

<div class="card-grid">

  <a class="small-card" href="https://github.com/ikmcn/csharp-car-management-api" target="_blank">
    <div class="small-card-title">Car Management API</div>
    <div class="small-card-body">ASP.NET Core Web API with repository pattern, service layer, Dapper, PostgreSQL, unit testing and GitHub Actions CI/CD.</div>
    <div class="small-card-meta">#aspnetcore #postgresql #dapper #testing #cicd</div>
  </a>

  <a class="small-card" href="https://github.com/IKMCN/CSharpAcademy-MathGame/blob/main/README.md" target="_blank">
    <div class="small-card-title">Math Game</div>
    <div class="small-card-body">A console maths game covering the four operations. Random number generation, input validation, score tracking and game loop design.</div>
    <div class="small-card-meta">#csharp #console #basics</div>
  </a>

  <a class="small-card" href="https://github.com/IKMCN/CSharpAcademy-Calculator/blob/main/README.md" target="_blank">
    <div class="small-card-title">Calculator</div>
    <div class="small-card-body">Console calculator built with Microsoft documentation. Basic arithmetic operations with input validation.</div>
    <div class="small-card-meta">#csharp #console</div>
  </a>

</div>
