# 🌿 GreenMarket Connect
### Vendor & Farmers Market Operations | No-code / Low-code Portfolio Project

![Status](https://img.shields.io/badge/status-prototype-1C866B) ![Platform](https://img.shields.io/badge/platform-Airtable-333333) ![Focus](https://img.shields.io/badge/focus-nonprofit%20operations-DB8A35)

**GreenMarket Connect** is an independent portfolio prototype inspired by firsthand experience supporting community farmers markets. It explores a more organized way to manage vendors, coordinate market dates and locations, assign booths, and review participation history.

> **Independent project disclaimer:** This is not an official GrowNYC product, is not affiliated with or endorsed by GrowNYC, and must not be used to store real vendor or customer information without authorization. Illustrative information in this repository is fictional.

## 🎯 Problem & objective
Market coordination involves many moving parts: which businesses participate, where each market operates, who attends on a given date, and which booths are available. Information scattered across messages and spreadsheets is harder to review and can create scheduling conflicts.

**Objective:** Model these relationships in Airtable and explore a consistent, searchable operations workflow suitable for nonprofit and community-serving organizations.

## 🧩 Proposed solution
| Module | Purpose |
|---|---|
| **Vendors** | Central directory of businesses, contacts, and product categories |
| **Markets** | Market locations, operating days, and site coordination |
| **Market Dates** | A dated occurrence at a particular location |
| **Participation** | Join records connecting a vendor to an individual market date; attendance and cancellation status |
| **Booths** | Booth capacity and layout by location |
| **Assignments** | Vendor-to-booth assignments for a specific date; conflict checks |
| **Dashboard** | Views for upcoming attendance, capacity, and participation history |

See [data model](docs/DATA_MODEL.md), [workflow design](docs/WORKFLOWS.md), and [product roadmap](docs/ROADMAP.md).

## 🗂️ Data relationships
```text
Vendors ──< Participation >── Market Dates >── Markets
                 │                │
                 └──< Assignments >── Booths
```
The Participation table is the key: one row corresponds to **one vendor attending one market date**, allowing attendance history without duplicating vendor details.

## 🛠️ Technology
- **Airtable** — relational tables, linked records, views, forms, and interfaces
- **Airtable automation** — proposed reminders and status notifications
- **GitHub** — public project documentation, reproducible fictional sample data, and project showcase
- **HTML/CSS/JavaScript** — lightweight standalone project showcase page

## 🖼️ Project preview
[Open the interactive GitHub Pages overview](https://shahariarfahimdev.github.io/GreenMarket-Connect/) — a **read-only portfolio explainer**, not the Airtable database itself.

**Airtable demo:** Not publicly linked yet. An approved, sanitized demo/share link can be added later.

## ✅ Current scope vs. planned work
- [x] Project concept and data-model documentation
- [x] Sample *fictional* data for demonstration
- [x] Public GitHub documentation and landing-page source
- [ ] Verify Airtable base structure against documentation
- [ ] Verify active automations, interfaces, and dashboards
- [ ] Add sanitized screenshots of the actual Airtable prototype
- [ ] Publish an approved, non-sensitive Airtable demonstration

Features in the design documents are **proposed** unless specifically verified in the actual Airtable base. This repository does **not** claim production usage or measurable time savings.

## 🔎 Walkthrough
1. Select a market and date.
2. Review the expected participating vendors.
3. Identify an available booth and assign a vendor.
4. Record attendance, late arrival, or cancellation.
5. Review participation history and event-level totals.

## 📂 Repository
```text
├── index.html                 # Static public portfolio showcase
├── README.md                  # Project overview
├── LICENSE                    # MIT license for original repository content
├── .gitignore
├── docs/
│   ├── DATA_MODEL.md          # Relational design
│   ├── WORKFLOWS.md           # Automation proposals
│   ├── ROADMAP.md             # Work completed vs. future milestones
│   └── SECURITY.md            # Privacy & responsible demonstration
└── examples/
    └── fictional-sample-data.csv
```

## 👨‍💻 Project author
**Shahariar Fahim** — Computer Systems Technology, Software Development  
[GitHub](https://github.com/shahariarfahimdev) · [LinkedIn](https://www.linkedin.com/in/shahariarfahimdev/)

---
**Built independently as a nonprofit technology portfolio case study.**

## Portfolio navigation

**Applied prototype · Project 9 of 27.** Independent nonprofit operations and relational data-model case study.

[Browse projects in recommended order](https://github.com/shahariarfahimdev/ShahariarFahimDev-Studio#project-index--recommended-viewing-order).
