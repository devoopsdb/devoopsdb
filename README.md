<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Murad Hajizada — Forward-Deployed Engineer">
</picture>

<p align="center">
  <a href="mailto:devoopsdb@gmail.com"><img src="https://img.shields.io/badge/Email-devoopsdb%40gmail.com-1f6feb?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/murad-h/"><img src="https://img.shields.io/badge/LinkedIn-Murad%20Hajizada-0a66c2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Baku,%20Azerbaijan-Remote%20%C2%B7%20Travel%20ready-2ea043?style=flat-square&logo=googlemaps&logoColor=white" alt="Location">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1200&color=58A6FF&center=true&vCenter=true&width=600&lines=Forward-Deployed+Engineer;Industrial+operations+%E2%86%92+working+software;.NET+%C2%B7+Rust+%C2%B7+Python+%C2%B7+TypeScript" alt="Forward-Deployed Engineer">
</p>

## Hi, I'm Murad

I work inside a manufacturing plant. I see how production data moves: from the ERP BOM to the recipe, to the workstation, to the schedule on the line. Then I build the software that carries it.

Most of what I ship runs offline on Windows, next to the machines, where there is no cloud and no room for downtime. I also put AI where it removes real work: candidate screening, document extraction, retrieval over technical documentation.

Hand me a messy operation. I will learn it, ship a tool the team actually uses, and leave documentation behind.

## What I do

- **Learn the process.** I sit with operators, engineers and managers, map how work really happens, and write the rules down before writing code.
- **Build the tool.** Desktop, web or a service. Offline-first when the plant needs it: SQLite, local models, no cloud dependency.
- **Ship to production.** Installers, signed auto-updates, release pipelines, changelogs, tests. Software that survives a shift.
- **Put AI to work.** RAG over technical documentation, resume screening, OCR and VLM extraction pipelines, measured by the work they remove.

## Selected work

### CableFlow
**Production planning and scheduling for cable plants** · `private`

Desktop app that turns ERP recipes into a real production schedule. Imports recipes and operations, builds a multi-line plan, and recalculates it on every edit.

- **Gantt with real constraints.** Workstation queues, shift and calendar views, critical path, capacity and collision checks, drag-and-drop edits with undo/redo, schedule optimization.
- **Data in and out.** ERP recipe and operation import (XML, Excel), MRP demand, plan-vs-fact, Excel export.
- **Production-grade delivery.** Signed auto-updates, release automation, 4 locales (AZ / EN / RU / TR), Argon2id auth.

<img src="assets/cableflow-gantt.png" width="100%" alt="CableFlow Gantt chart with an operation card">
<img src="assets/cableflow-plan.png" width="100%" alt="CableFlow planning view in Russian">

`Tauri 2` · `Rust` · `Svelte 5` · `TypeScript` · `SQLite` · `sea-orm`

### STP-Agent
**AI screening for recruiters** · `private`

Screens resumes against vacancy requirements and builds an evidence-backed shortlist. Runs as a desktop app with a FastAPI backend.

- Resume ingestion (PDF, DOCX, TXT), evidence extraction, candidate deduplication, vacancy metadata.
- Outlook import, screening results, shortlist workflow.
- 260+ test files, CI, release pipeline, auto-update.

<img src="assets/stp-agent-screen.png" width="100%" alt="STP-Agent resume upload screen: 110 uploaded, 93 accepted, 17 rejected">

`Python` · `FastAPI` · `SQLAlchemy` · `React 19` · `Tauri 2`

### med
**Offline medical office for a school** · `private`

A school nurse's office in one desktop app: visits, medicine dispensing, temperature, diagnosis, first aid and "sent home" tracking.

- Reports with KPIs, top medicines and students, temperature buckets, activity by weekday and hour — aggregated in Rust.
- Excel export, Chart.js charts, 80+ test files, CI, signed auto-update.

<img src="assets/med-reports.png" width="100%" alt="med reports: medicine usage, visits, reasons, temperature, dynamics, activity">

`Tauri 2` · `Rust` · `Svelte 5` · `SQLite` · `Chart.js`

### Rack
**Inventory and distribution of marketing materials** · `public` · [repo](https://github.com/devoopsdb/Rack)

Offline stock management for journals, brochures, posters and branded gifts. Built to replace the legacy StockDesk app.

- Catalog with cover images (validated, resized, thumbnails), low-stock and out-of-stock status, search and filters.
- Atomic stock movements: replenish, issue to a recipient, over-issue blocked in the UI and the backend.
- 70+ test files, CI, signed auto-update.

<img src="assets/rack-reports.png" width="100%" alt="Rack reports: most issued items, top recipients, stock by category, movement dynamics">

`Tauri 2` · `Rust` · `Svelte 5` · `TypeScript` · `SQLite`

## More work

- **StockDesk** — offline warehouse and stock management · .NET 10, WPF, SQLite, `az-Latn-AZ` localization · [public](https://github.com/devoopsdb/StockDesk)
- **Cable Reels Calculator** — reel capacity, net/gross weights, bending radius and transport feasibility · Django, Bootstrap · [public](https://github.com/devoopsdb/Cable-Reels-Calculator)
- **Cablonix** — cable construction and layer calculations · Python, Streamlit
- **catalite** — multi-tenant product catalogs for social-media sellers · .NET 10, PostgreSQL, Redis, Telegram and WhatsApp bots, transactional outbox
- **commit-vault** — VS Code extension: Conventional Commits from local Ollama models with secret sanitization · TypeScript · [public](https://github.com/devoopsdb/commit-vault)

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=cs,dotnet,rust,tauri,python,fastapi,ts,react,svelte,angular,tailwind,postgres,sqlite,docker,git,githubactions,linux&perline=6" alt="Stack">
</p>

## How I work

- **Spec first.** Requirements, design and tasks are written before code: `openspec/`, `AGENTS.md`, design docs.
- **Test where it pays.** 700+ test files across the projects: xUnit, cargo test, Vitest, pytest.
- **Release discipline.** Keep a Changelog, SemVer, release scripts, signed auto-updates.
- **AI-assisted engineering.** Every repo ships with agent instructions; local models where data cannot leave the machine.

## Contact

- **Email** · [devoopsdb@gmail.com](mailto:devoopsdb@gmail.com)
- **LinkedIn** · [linkedin.com/in/murad-h](https://www.linkedin.com/in/murad-h/)
- **Location** · Baku, Azerbaijan · Remote · Travel ready

Private repositories: I will walk through the code, architecture and decisions live on a call.
