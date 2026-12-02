<div align="center">

# Rota Studio

### Automated Bilingual Website Generator & Local CRM / Audit Panel for Small Businesses

🇬🇧 **English** | [🇹🇷 Türkçe](README.tr.md)

[![Status](https://img.shields.io/badge/Source_Code-Private-1f2937?style=for-the-badge&logo=github)](https://github.com/MEmretoprak)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tests](https://img.shields.io/badge/Unit_%26_HTTP_Tests-19%2F19_Passing-16a34a?style=for-the-badge)](https://github.com/MEmretoprak)
[![Responsive](https://img.shields.io/badge/Responsive-Mobile_%26_Desktop-0ea5e9?style=for-the-badge)](https://github.com/MEmretoprak)

</div>

---

> [!NOTE]
> **Showcase Repository:** The complete source code for **Rota Studio** is kept private. This public repository documents the software architecture, verification rules, template generation engine, and automated test coverage.

---

## Overview

**Rota Studio** is a local Python web application designed to generate tailored, responsive **Turkish & English** websites for small businesses (such as automotive service centers and boutique bungalow retreats) while managing lead discovery, website audits, proposal drafts, and outreach tracking from a unified panel.

Built with strict **content-verification guards**, the generator prevents fabricated or unverified business data from entering production demos and validates every generation path through an automated suite of **19 unit and HTTP tests** alongside mobile (`390×844`) and desktop (`1440×900`) browser layout checks.

---

## Key Features

- **Multi-Architecture Template Engine (`site_template.py` & `bungalov_template.py`):**
  - Generates standalone, responsive HTML/CSS/JS websites across **5 distinct design architectures**: `Atelier`, `Editorial`, `Garage`, `Lodge`, and `Retreat`.
  - Native **Turkish & English** content support with modular component styling.
- **Strict Content Verification Gate (`eligible()`):**
  - Every generation path (including quick-generate and batch builds) requires verified business metadata: real business source, actual services, valid contact channel, and concrete observations.
  - Incomplete or unverified leads are safely skipped with explicit reasons instead of auto-filling placeholder claims.
- **Local CRM & Sales Workflow Panel (`http://127.0.0.1:8765`):**
  - Lead discovery & CSV import/export.
  - Site audit notes, proposal draft builder, and follow-up tracking.
  - Human-in-the-loop WhatsApp / Email launch buttons (opens drafts without automated spam sending).
- **Automated Testing & Responsive QA:**
  - `19/19` unit & HTTP tests passing via Python `unittest` (`test_app.py`) verifying eligibility guards, HTTP routes, and batch skipping behavior.
  - Browser verification across `390×844` mobile and `1440×900` desktop viewports with zero console errors and zero horizontal overflow.

---

## System Architecture

```mermaid
flowchart LR
    UI["Local Web Panel (HTML / CSS / JS)"] -->|HTTP REST| App["Python Web Server & Controller (app.py)"]
    App --> Gate["Verification & Eligibility Gate"]
    Gate -->|Verified Business Data| Tpl["Template Generators (site_template.py & bungalov_template.py)"]
    Gate -->|Incomplete Record| Skip["Structured Skip Report"]
    App --> DB[("Local SQLite Data Store")]
    Tpl --> Out["Responsive Bilingual Sites (5 Design Architectures)"]
    Tests["19 Unit & HTTP Tests (test_app.py)"] -.-> App
    Tests -.-> Gate
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Server** | Python 3.10+, Local HTTP Server, SQLite |
| **Template & Frontend** | Modular HTML5 / CSS3 / Vanilla JS, 5 Responsive Layout Architectures |
| **Data & Workflow** | CSV Import/Export, Structured Lead & Audit Persistence |
| **Quality Assurance** | Python `unittest` (`19/19` Unit & HTTP Tests), Mobile/Desktop Viewport Audits |

---

## Contact & Demo

Interested in a walkthrough or technical details? Connect via [GitHub (@MEmretoprak)](https://github.com/MEmretoprak).
