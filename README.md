# NIH Research Grants Dashboard (Power BI)

A Power BI dashboard of NIH research funding at three Midwest research universities — **University of Illinois Urbana-Champaign, Purdue University, and the University of Iowa** — for fiscal years **2019–2025**, built on a star-schema data model with DAX time intelligence and **row-level security** by institution.

> 🚧 **Work in progress.** Sections marked _TODO_ are filled in as the build progresses.

![Dashboard overview](screenshots/01_overview.png)
<!-- TODO: add screenshot -->

## Why this project

Research administration offices track sponsored awards across institutions, departments, investigators, and funding agencies, and they need each unit to see only its own data. This project rebuilds that scenario on public NIH data: a clean dimensional model, measures a research office would actually use (funding trends, year-over-year change, indirect cost rates), and security roles that restrict each institution to its own awards.

## Data

| | |
|---|---|
| **Source** | [NIH RePORTER](https://reporter.nih.gov) advanced search export (public data) |
| **Scope** | UIUC, Purdue, University of Iowa · fiscal years 2019–2025 |
| **Size** | 6,548 rows · 6,468 unique awards (application IDs) |
| **File** | [`data/raw/nih_reporter_export_fy2019_2025.csv`](data/raw/nih_reporter_export_fy2019_2025.csv) |

Details on the columns used and a data-quality issue found during profiling: [`docs/data-notes.md`](docs/data-notes.md).

### Key data-quality finding: co-funded awards

Some awards are funded by more than one NIH institute (IC). The export lists these awards **once per funding institute**, and the `Total Cost` column repeats the **full award amount on every row**. Summing `Total Cost` would therefore double-count co-funded awards. This model uses `Total Cost IC` (each institute's share), which sums correctly.

## Data model

_TODO: model diagram screenshot_ → `screenshots/02_model.png`

Star schema with one fact table and conformed dimensions:

| Table | Grain / contents |
|---|---|
| **FactFunding** | One row per award × fiscal year × funding institute; Total / Direct / Indirect cost for that institute |
| **DimInstitution** | Organization ID, name, city, state |
| **DimPI** | Contact PI person ID, name, department |
| **DimProject** | Project number, title, activity code (R01, U19, …), start/end dates |
| **DimIC** | NIH Institute/Center code and name |
| **DimDate** | Fiscal year |

Relationships: one-to-many from each dimension to `FactFunding`, single-direction filtering.

_TODO: note any modeling decisions (e.g., how multi-PI awards are handled)._

## DAX measures

Full list in [`dax/measures.md`](dax/measures.md).

_TODO: highlight 3–4 measures here, e.g.:_
- Total Funding
- Funding Prior Year / YoY % (time intelligence)
- % of Total Funding (`CALCULATE` + `ALL`)
- Indirect Cost (F&A) Rate = Indirect ÷ Direct

## Row-level security

_TODO: describe roles and filter expressions; add "View as" screenshots._

- Static roles: one per institution, filtering `DimInstitution`
- Dynamic RLS (design): a user→institution mapping table filtered with `USERPRINCIPALNAME()`

Screenshots: `screenshots/03_rls_roles.png`, `screenshots/04_view_as_uiuc.png`, `screenshots/05_view_as_purdue.png`

## Report pages

_TODO_
1. Overview — KPIs and funding trend
2. Institution comparison
3. Investigators & institutes

## Repository structure

```
├── data/raw/            NIH RePORTER export (unmodified)
├── dax/                 DAX measure definitions
├── docs/                Data notes and dictionary
├── screenshots/         Report, model and RLS screenshots
└── nih_grants_dashboard.pbix   (TODO)
```

## Tools

Power BI Desktop · Power Query · DAX · NIH RePORTER
