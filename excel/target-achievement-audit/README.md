# Excel KPI Audit — Correcting Target Achievement

**Tools:** Excel · PivotTables · Power Pivot · DAX  
**Deliverables:** [Excel workbook](target-achievement-audit.xlsx) · [Before screenshot](images/before.png) · [After screenshot](images/after.png)

## Business question

How did total sales perform against the sales target, and can stakeholders rely on the dashboard's Grand Total?

## Problem: a misleading percentage

The original PivotTable aggregated individual row percentages using **SUM**. Percentages with different denominators are not additive, so the displayed **3,964.72%** was not the true overall achievement rate.

| Validation | Value |
|---|---:|
| Sales across all records | ₹64,292.00 |
| Total target | ₹36,000.00 |
| Original PivotTable result | 3,964.72% |
| Correct aggregate achievement | **178.59%** |
| Amount over target | ₹28,292.00 |
| Percentage above target | **78.59%** |

**Formula:**

```text
Target achievement = SUM(Sales) / SUM(Target)
                   = 64,292 / 36,000
                   = 178.59%
```

The correct interpretation is that sales reached **178.59% of target**, not that performance increased by 178.59%.

## Root cause and fix

- **Root cause:** Summing row-level achievement percentages in the PivotTable's Values area.
- **Correction:** Define a measure in the Power Pivot Data Model that first aggregates numerator and denominator.
- **Validation:** Compare the measure with independent arithmetic and spot-check a date containing multiple orders.

```dax
Target Achievement % :=
DIVIDE(
    SUM(Sales[Sales]),
    SUM(Sales[Target])
)
```

The `DIVIDE` function handles a zero denominator without creating a misleading numeric ratio. The measure responds to PivotTable filter context.

### Spot check: 20 March 2023

| Check | Value |
|---|---:|
| Sales | ₹8,013 |
| Target | ₹4,000 |
| Correct daily achievement | 200.33% |
| Incorrect summed row percentages | 461.32% |

The daily check supports the same aggregation fix as the Grand Total.

## Visual evidence

### Before — incorrect total
![Original PivotTable](images/before.png)

### After — corrected measure
![Corrected PivotTable](images/after.png)

## Reproduce the audit

1. Download [target-achievement-audit.xlsx](target-achievement-audit.xlsx) and open it in desktop Excel with the appropriate Data Model / Power Pivot features.
2. Open the `sales data table` worksheet to inspect the 20 underlying records.
3. Open `Target_Achievement_By_Date` and inspect the PivotTable.
4. Inspect the DAX measure, verify that it uses total sales divided by total target, and check the Grand Total.
5. Spot-check 20 March 2023: 8,013 / 4,000 ≈ 200.33%.

## Business impact and limitation

The correction prevents a dashboard from overstating sales-target performance. It also establishes a reusable approach for ratios such as margin percentage and conversion rate.

**Scope:** This is a calculation-quality audit of a small workbook, not proof of future sales growth or causal business impact. The results above refer to the supplied workbook only.

[← Back to the portfolio](../../README.md)
