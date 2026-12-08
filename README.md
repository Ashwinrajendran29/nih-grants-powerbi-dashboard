# NIH Research Grants Dashboard: UIUC vs. Big Ten Peers (Power BI)

A Power BI dashboard of NIH research funding at the **University of Illinois Urbana-Champaign, Purdue University, and the University of Iowa** for fiscal years **2019–2025**. It is built on a star-schema model with DAX time intelligence and **row-level security** by institution.

![Dashboard](screenshots/01_dashboard.png)

## Why this project

University research offices track sponsored awards across institutions, investigators, and funding agencies, and each unit should see only its own data. This project recreates that scenario with public NIH data: a clean dimensional model, the measures a research office uses (funding trends, year-over-year change, share of funding, indirect cost rates), and security roles that limit each institution to its own awards.

## Key findings

| | |
|---|---|
| **Total NIH funding** (3 universities, FY2019–2025) | **$2.37bn** across **6,468** awards |
| **Share of funding** | Iowa **57.2%** · UIUC **23.9%** · Purdue **19.0%** |
| **FY2025 vs. FY2024** | All three combined **−1.7%**, but **UIUC +17.3%** and Purdue −5.8% |
| **Effective indirect cost (F&A) rate** | **39.0%** overall (Purdue 37.8%, UIUC 38.6%, Iowa 39.7%) |
| **Largest funding institutes** | NIGMS, NIAID, NCI |

The effective F&A rate is actual indirect ÷ actual direct costs. It is not the negotiated rate, which is usually higher because some costs are excluded and some award types have capped rates.

## Data

| | |
|---|---|
| **Source** | [NIH RePORTER](https://reporter.nih.gov) advanced search export (public data) |
| **Scope** | UIUC, Purdue, University of Iowa · fiscal years 2019–2025 |
| **Size** | 6,548 rows · 6,468 unique awards |
| **File** | [`data/raw/nih_reporter_export_fy2019_2025.csv`](data/raw/nih_reporter_export_fy2019_2025.csv) |

### Data-quality issues found and fixed

1. **Line breaks inside quoted fields.** The first import loaded 6,566 rows with 10 errors instead of 6,548. Line breaks inside quoted text (mainly in `Study Section`) were splitting records. **Fix:** set the CSV source to ignore quoted line breaks, then confirmed the row count matched the source.
2. **Co-funded awards.** An award funded by more than one NIH institute appears once per institute, and `Total Cost` repeats the full award amount on each row. **Fix:** all measures use `Total Cost IC` (each institute's share), and award counts use `DISTINCTCOUNT`.
3. **Sub-project rows.** 877 rows (sub-projects of center grants such as P30, P50, and P01) have blank costs. Their costs already roll up into the parent award. For example, P01CA217797 in FY2019 shows $1,884,922 on the parent row, and its sub-projects add up to exactly the same amount. **Fix:** blanks are converted to null rather than deleted or counted twice, and the indirect-cost measure excludes sub-project rows.

Every measure was checked against totals calculated independently from the source CSV.

More detail: [`docs/data-notes.md`](docs/data-notes.md)

## Data model

![Model](screenshots/02_model.png)

A star schema with one fact table and four dimensions:

| Table | Contents |
|---|---|
| **FactFunding** | One row per award × fiscal year × funding institute: Total, Direct, and Indirect Cost IC, activity code, funding mechanism |
| **DimInstitution** | NIH organization ID (IPF), name, city, state |
| **DimPI** | Contact PI person ID and name |
| **DimIC** | NIH administering institute or center |
| **DimDate** | Fiscal year |

- Relationships are **one-to-many, single direction**, from each dimension to the fact table.
- Tables are joined on **IDs, not names**.
- Foreign keys in the fact table are **hidden**, so report visuals always use dimension columns. This matters for time intelligence: prior-year logic breaks if the year comes from the fact table instead of `DimDate`.
- `Raw_NIH` is a staging query with load disabled. All tables are built from it as references.

## DAX measures

Full definitions: [`dax/measures.md`](dax/measures.md)

| Measure | Technique |
|---|---|
| Total Funding | `SUM` |
| Award Count | `DISTINCTCOUNT` (avoids double-counting co-funded awards) |
| Funding PY | `CALCULATE` with a shifted year filter |
| Funding YoY % | `DIVIDE` (safe division) |
| % of Total Funding | `CALCULATE` + `ALL` |
| Indirect Cost Rate | `CALCULATE` with a filter condition (excludes sub-project rows) |
| Latest FY YoY % | `VAR` / `RETURN` (correct on cards with no year selected) |

## Row-level security

![Roles](screenshots/03_rls_roles.png)

Three static roles (**UIUC**, **Purdue**, **Iowa**) each filter `DimInstitution[Organization ID (IPF)]`. The filter flows through the relationships to all funding rows. Each role was tested with **View as**:

| Viewing as UIUC | Viewing as Purdue |
|---|---|
| ![UIUC](screenshots/04_view_as_uiuc.png) | ![Purdue](screenshots/05_view_as_purdue.png) |

Under a role, `% of Total Funding` shows 100%. `ALL()` removes report filters but **cannot** remove security filters, so a user cannot use DAX to see another institution's data.

In production this would use **dynamic RLS**: a user-to-institution mapping table filtered with `USERPRINCIPALNAME()`, so one role serves every user.

## Repository structure

```
├── data/raw/      NIH RePORTER export (unmodified)
├── dax/           DAX measure definitions
├── docs/          Data notes and glossary
├── screenshots/   Dashboard, model and RLS screenshots
└── nih_grants_dashboard.pbix   Power BI file (open in Power BI Desktop)
```

## Tools

Power BI Desktop · Power Query · DAX · NIH RePORTER
