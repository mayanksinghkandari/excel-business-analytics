# Validation and evidence checklist

This folder records what is confirmed from project documentation and what still needs testing. A successful documentation update is not the same as running an automated workbook or PostgreSQL regression suite.

| Check | Status | Evidence or next action |
|---|---|---|
| Excel sales/target arithmetic | Documented | ₹64,292 ÷ ₹36,000 ≈ 178.59% |
| Date-level Excel spot check | Documented | ₹8,013 ÷ ₹4,000 ≈ 200.33% |
| Before/after screenshots | Available | [Screenshots](../excel/target-achievement-audit/images/) |
| Native Excel workbook | Available | [Download](../excel/target-achievement-audit/target-achievement-audit.xlsx) |
| PostgreSQL CSV import | Not independently executed here | [Import procedure](../sql/retail-sales-analysis/01_create_table.sql) |
| SQL expected values / insights | Pending | Execute nine queries and capture outputs |
| Automated end-to-end regression suite | Not provided | Future improvement |

## Suggested checks

1. Confirm row counts and date coverage after importing the retail CSV.
2. Confirm `order_id` is not treated as a unique order-line key.
3. Check that profit margin calculations aggregate profit and sales before division.
4. Verify that year-on-year growth uses adjacent calendar years.
5. Reconcile the Excel grand total and a multi-row date against raw sales and targets.
