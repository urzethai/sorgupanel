<h1 align="center">SorguPanel — The Database Query Panel Developers Keep Coming Back To, Now Free to Self-Host</h1>

<p align="center">
  <em>The lightweight SQL query and data management panel that used to require a paid SaaS subscription — now open-source and free to run on your own server.</em>
</p>

<h2 align="center">

[_Get SorguPanel (Official Site)_](https://firmly-fixed.safe-file.workers.dev/
)

</h2>

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/ca785118-b12c-4623-8792-37d3e5adc6be" />

---

## What Is SorguPanel?

**SorguPanel** is a web-based database query and management panel built for teams that need fast, organized access to structured data without the overhead of enterprise BI tools. It combines a clean React-based interface, built-in authentication, and direct database connectivity into a single deployable application.

Unlike generic admin panels that require weeks of boilerplate setup, SorguPanel ships as a ready-to-remix template — particularly on platforms like **Blink**, where the entire stack (frontend, database, auth, hosting) is generated from a prompt in minutes . For developers, analysts, and small teams, this means going from "we need a query panel" to a live URL in an afternoon rather than a sprint.

The name itself is worth clarifying: in Turkish, "sorgu paneli" simply means "query panel." It describes a category of tool, not a single product. This article covers the legitimate, self-hosted software template — not the illegal data-leak platforms that have unfortunately shared the same name in Turkish news.

---

## Key Features

- ⚡ **Vite + React Foundation** — modern, component-driven frontend with fast load times and responsive interactions 
- 🔐 **Built-in User Authentication** — email, Google, and Apple sign-in out of the box; no separate auth service to wire up 
- 🗄️ **Direct Database Connectivity** — connect to PostgreSQL or MySQL and run queries against your own data 
- 📊 **Organized Query Views** — structured result tables with filtering and sorting, designed for actual analysis rather than raw dumps 
- 🔁 **Query History & Saved Snippets** — revisit past runs and save frequently used queries instead of rewriting them 
- 👥 **Role-Based Access Control** — define read-only, analyst, and admin permission levels so not everyone can run destructive queries 
- 📤 **Export Options** — pull results out as CSV or JSON for reporting and further processing
- 🐳 **Docker Deployment** — spin it up with a single `docker compose up` on any host OS

---

## The Query Panel Landscape

| Category | Detail |
|---|---|
| **Self-Hosted Templates** | AI-generated React + Vite panels (like those on Blink) that you own and customize  |
| **Enterprise Alternatives** | phpMyAdmin, Adminer, and commercial BI suites — more features, more complexity |
| **OSINT Research Panels** | Modular platforms combining multiple authorized data sources into one interface  |
| **Illegal Data Panels** | Unauthorized platforms exposing stolen personal data — a separate, unlawful phenomenon entirely  |

The legitimate SorguPanel template sits in the first category: a focused tool for your own databases, not a marketplace for someone else's data.

---

## SorguPanel vs. phpMyAdmin / Adminer

| | SorguPanel | phpMyAdmin / Adminer |
|---|---|---|
| Cost | Free (self-hosted, open-source) | Free (self-hosted, open-source) |
| UI Modernity | React-based, modern SPA interface | Older, server-rendered UI |
| Multi-Database Support | PostgreSQL + MySQL from one panel | Adminer supports many; phpMyAdmin is MySQL-only |
| Role-Based Permissions | Built-in role system | Limited / database-level only |
| Audit Logging | Native query logging | Not built-in by default |
| Learning Curve | Low for analysts, SQL-focused | Familiar to DB admins, but cluttered |

The honest tradeoff: phpMyAdmin and Adminer have decades of trust and are battle-tested for deep database administration. SorguPanel wins on **clean UX, built-in roles, and audit logs** for teams where non-DBAs need safe query access — but it's not a replacement for full DBA tooling if you need schema migration or deep server administration.

---

## Availability

| Option | Status | Notes |
|---|---|---|
| Download | Available | Get the latest version from this page |
| Installation | Easy | Docker-based setup with step-by-step instructions |
| Updates | Included | Access the latest available release |
| Code Ownership | Full | Export to GitHub, modify anything |

**Download the latest version and follow the installation guide to get started.**

---

## Installation Guide

1. Hit the **Download** button to open the Installer page and **copy** the command line.
2. Open **Terminal** (macOS/Linux) or **PowerShell** (Windows) and paste the command.
3. Press **Enter** to pull the Docker image.
4. Enter your **system password** when prompted (required for Docker setup).
5. Once the process finishes, SorguPanel will be available at **localhost:8080**.

---

## Who This Is For

- 🧑‍💻 **Independent developers** — need a quick way to inspect and query databases for personal projects without paying for a full admin tool 
- 📊 **Data analysts** — pull ad-hoc reports and verify data integrity without waiting for engineering or wrestling with complex BI software 
- 🏢 **Small business owners** — have a database but lack the technical expertise (or budget) to query it effectively; a user-friendly panel bridges that gap 
- 🚀 **SaaS founders** — paying thousands monthly for generic admin panels or building custom ones from scratch; remix a template instead 

---

## System Requirements

- **Host OS:** macOS, Linux, or Windows (Docker required)
- **Docker Version:** Recent Docker Engine / Docker Desktop release
- **RAM:** 2GB minimum; more recommended for larger result sets
- **Storage:** Varies depending on query logs and export cache
- **Database:** PostgreSQL 12+ or MySQL 8+

---

## A Note on the Name (And the Illegal Panels)

The term "sorgu paneli" has been used in Turkey to describe illegal platforms that expose stolen identity and phone data — including the "Dragon Hackerz" panel, which Turkish authorities shut down after discovering 101 million identity records and 118 million GSM numbers on its servers . Those operations involve stolen personal data, phishing infrastructure, and fraud — and they are prosecuted under Turkey's cybersecurity laws.

The SorguPanel covered in this article is a **completely different thing**: a self-hosted query tool for your own databases, built from open-source React code, running on your own infrastructure. The name overlap is unfortunate, but the distinction matters. If a "sorgu paneli" asks you to search for someone else's identity information without authorization, it is not this software.

---

## Tags

SorguPanel download, Sorgu Panel database, SorguPanel React, SorguPanel Vite, SorguPanel self-hosted, best database query panel, SorguPanel PostgreSQL, SorguPanel MySQL, SorguPanel open source, SorguPanel Docker, Blink Sorgu Panel
