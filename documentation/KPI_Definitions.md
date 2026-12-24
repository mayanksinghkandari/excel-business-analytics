# KPI definitions

| KPI | Definition | Notes |
|---|---|---|
| Excel total sales | Sum of `Sales[Sales]` | ₹64,292 in the audited workbook |
| Excel total target | Sum of `Sales[Target]` | ₹36,000 in the audited workbook |
| Target achievement % | `DIVIDE(SUM(Sales[Sales]), SUM(Sales[Target]))` | 178.59%; ratio of totals, not sum of individual percentages |
| Percentage above target | `(Sales - Target) / Target × 100` | 78.59% in the audited workbook |
| Retail sales | `SUM(sales)` | PostgreSQL order-line data; output not yet committed |
| Retail profit | `SUM(profit)` | PostgreSQL order-line data |
| Retail order count | `COUNT(DISTINCT order_id)` | Avoid counting each order line as a separate order |
| Retail profit margin % | `100 × SUM(profit) / NULLIF(SUM(sales), 0)` | Ratio of totals; handles zero sales |
| Retail YoY growth % | `(this-year sales − previous-year sales) / previous-year sales × 100` | Compare contiguous calendar years and equivalent coverage |

Numbers labelled retail are metric definitions, not verified reported outputs.
