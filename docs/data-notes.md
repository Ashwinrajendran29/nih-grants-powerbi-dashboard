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

## Sub-project rows (blank costs)

877 rows have a single space instead of a number in `Total Cost IC`. Of these, 711 are under the "Research Centers" funding mechanism, mostly sub-projects of P30, P50 and P01 center grants. Their costs already roll up into the parent award: for P01CA217797 in FY2019, the parent row shows $1,884,922, and its sub-projects' direct plus indirect costs add up to exactly $1,884,922.

When Power BI converts these columns to whole numbers, the blank cells become errors.

**Decision:** the errors are replaced with null (`Table.ReplaceErrorValues`), not deleted, so the rows stay in the data without adding money twice. The Indirect Cost Rate measure excludes rows where `Total Cost IC` is blank.

## Line breaks inside quoted fields

A few text fields, mainly in `Study Section`, contain line breaks inside quotes. The default CSV import split those records, loading 6,566 rows with 10 errors.

**Decision:** set the source step to ignore quoted line breaks (`QuoteStyle.Csv`), then confirmed the loaded row count (6,548) matched the file.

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
