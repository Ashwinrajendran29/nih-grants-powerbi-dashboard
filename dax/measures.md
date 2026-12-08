# DAX measures

All measures live in the `FactFunding` table. Each was checked against totals calculated independently from the source CSV.

## Total Funding

```dax
Total Funding = SUM ( FactFunding[Total Cost IC] )
```

Uses `Total Cost IC` (each funding institute's share) rather than `Total Cost`, which repeats the full award amount on every row of a co-funded award.

**Check:** $2,370,270,765 overall.

## Award Count

```dax
Award Count = DISTINCTCOUNT ( FactFunding[Application ID] )
```

`COUNT` would return 6,548, because co-funded awards have one row per institute. `DISTINCTCOUNT` counts each award once.

**Check:** 6,468 overall (UIUC 1,527 · Purdue 1,288 · Iowa 3,653).

## Funding PY

```dax
Funding PY =
CALCULATE (
    [Total Funding],
    DimDate[Fiscal Year] = MAX ( DimDate[Fiscal Year] ) - 1
)
```

`CALCULATE` replaces the current year filter with "current year − 1". The year shown in the visual must come from `DimDate`, not from the fact table, because filters flow from dimension to fact.

## Funding YoY %

```dax
Funding YoY % = DIVIDE ( [Total Funding] - [Funding PY], [Funding PY] )
```

`DIVIDE` returns blank instead of an error when there is no prior year (FY2019).

**Check:** 2020 +7.2% · 2021 −5.0% · 2022 −0.1% · 2023 +2.8% · 2024 +1.3% · 2025 −1.7%

## % of Total Funding

```dax
% of Total Funding =
DIVIDE (
    [Total Funding],
    CALCULATE ( [Total Funding], ALL ( DimInstitution ) )
)
```

`ALL ( DimInstitution )` removes the institution filter for the denominator. Under row-level security it cannot remove the security filter, so a restricted user sees 100%.

**Check:** Iowa 57.16% · UIUC 23.86% · Purdue 18.98%

## Indirect Cost Rate

```dax
Indirect Cost Rate =
DIVIDE (
    CALCULATE ( SUM ( FactFunding[Indirect Cost IC] ), NOT ISBLANK ( FactFunding[Total Cost IC] ) ),
    CALCULATE ( SUM ( FactFunding[Direct Cost IC] ), NOT ISBLANK ( FactFunding[Total Cost IC] ) )
)
```

This is the effective F&A rate. Sub-project rows (blank `Total Cost IC`) are excluded because their costs already roll up into the parent award.

**Check:** 39.0% overall (Purdue 37.8% · UIUC 38.6% · Iowa 39.7%)

## Latest FY YoY %

```dax
Latest FY YoY % =
VAR LatestYear = MAX ( DimDate[Fiscal Year] )
VAR CurrentAmt = CALCULATE ( [Total Funding], DimDate[Fiscal Year] = LatestYear )
VAR PriorAmt = CALCULATE ( [Total Funding], DimDate[Fiscal Year] = LatestYear - 1 )
RETURN DIVIDE ( CurrentAmt - PriorAmt, PriorAmt )
```

On a card with no year selected, `Funding YoY %` compares all seven years combined against the prior year. This version always compares a single year with the year before it.

**Check:** −1.7% overall (FY2025 vs. FY2024) · UIUC +17.3% · Purdue −5.8%
