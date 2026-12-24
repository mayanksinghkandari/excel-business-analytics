# Business requirements

## Excel KPI audit

**Stakeholder question:** Did sales achieve the target, and is the reported total accurate?

**Acceptance criteria:** Derive achievement as `SUM(Sales) / SUM(Target)` at the required filter context; reconcile ₹64,292 sales and ₹36,000 target to 178.59% achievement; validate 20 March 2023 separately.

## Retail SQL exploration

**Stakeholder questions:** Measure total sales, profit and orders; compare category and regional results; detect net loss-making sub-categories; analyze customers, discount bands and monthly/yearly trends.

**Acceptance criteria:** Import a source CSV with the expected 21-column layout; validate row count/date range; run all nine queries without errors and capture an output summary before making dataset-specific claims.
