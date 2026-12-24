# Findings and business recommendations

## Verified Excel audit findings

The original Excel PivotTable grand total (3,964.72%) summed row-level percentages, producing a misleading number. The corrected aggregate measure gives **178.59% achievement**, reflecting ₹64,292 sales versus ₹36,000 target. Sales exceeded the target by ₹28,292 (78.59%).

A date-level check on 20 March 2023 gives ₹8,013 / ₹4,000 ≈ 200.33%, not the incorrectly summed 461.32%.

**Recommendation:** Use explicit ratio-of-totals measures for achievement KPIs; separate achievement from above-target percentages and reconcile grand totals with source data before distributing reports.

## Retail SQL research questions

The retail scripts enable analysis of regional and category performance, top customers, discount-margin groups and calendar trends. The underlying dataset is not committed, and no verified output tables are available here. Re-run queries against the linked dataset before writing concrete retail insights or prescribing interventions.
