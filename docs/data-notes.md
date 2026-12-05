# Data notes

## Source

NIH RePORTER (reporter.nih.gov) → Advanced Projects Search, exported to CSV on 2026-12-04.

- **Fiscal years:** 2019, 2020, 2021, 2022, 2023, 2024, 2025
- **Organizations:** University of Illinois at Urbana-Champaign, Purdue University, University of Iowa
- **Columns:** all available except Project Abstract
- **Result:** 6,468 projects → 6,548 rows, 55 columns (the last column is empty, an artifact of a trailing comma)

## Row counts by institution and fiscal year

| Institution | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 |
|---|---|---|---|---|---|---|---|
| University of Iowa | 565 | 590 | 564 | 522 | 514 | 497 | 446 |
| UIUC | 239 | 232 | 235 | 226 | 223 | 207 | 179 |
| Purdue | 180 | 183 | 191 | 187 | 197 | 203 | 168 |

## Co-funded awards (double-counting risk)

An award funded by more than one NIH Institute/Center appears on **one row per funding IC**: 157 rows share an `Application ID` with another row.

| Column | Behaviour on co-funded awards | Safe to SUM? |
|---|---|---|
| `Total Cost` | Full award amount, **repeated** on each row | ❌ No |
| `Total Cost IC` | That IC's share only | ✅ Yes |
| `Direct Cost IC` | That IC's direct-cost share | ✅ Yes |
| `Indirect Cost IC` | That IC's indirect (F&A) share | ✅ Yes |

Example: Application ID 9693299 (FY2019) has `Total Cost` = 2,044,953 on both rows; its `Total Cost IC` values are 830,000 and 1,214,953, which add up to the award total.

**Decision:** all funding measures use the `… Cost IC` columns.

## Columns used in the model

| Column | Used in |
|---|---|
| Application ID | FactFunding (award-year key) |
| Fiscal Year | FactFunding → DimDate |
| Organization ID (IPF), Organization Name, City, State | DimInstitution |
| Contact PI Person ID, Contact PI / Project Leader, Department | DimPI |
| Project Number, Project Title, Activity, Project Start/End Date | DimProject |
| Administering IC / IC, Funding IC(s) | DimIC |
| Total Cost IC, Direct Cost IC, Indirect Cost IC | FactFunding (measures) |

## Glossary

- **IC:** NIH Institute or Center (e.g., NCI = National Cancer Institute)
- **Activity code:** grant type (R01 = standard research project, U19 = cooperative research program, K = career development, T = training)
- **Direct costs:** costs charged directly to the project (salaries, supplies, equipment)
- **Indirect (F&A) costs:** Facilities & Administrative costs the institution recovers at its negotiated rate
