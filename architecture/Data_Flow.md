# Analysis workflow

The two case studies use different data sources and processing engines. Their results should not be merged into a single financial dataset.

```mermaid
flowchart TD
  A[Excel sales worksheet] --> B[PivotTable and Power Pivot Data Model]
  B --> C[DAX ratio of totals]
  C --> D[Verified target achievement]
  E[External Sample Superstore CSV] --> F[PostgreSQL retail_sales table]
  F --> G[Basic and advanced SQL queries]
  G --> H[Retail business questions and pending verified findings]
```

## Reproducibility

- [Excel workbook and screenshots](../excel/target-achievement-audit/)
- [SQL table setup and execution](../sql/retail-sales-analysis/)

The Excel case reports verified arithmetic from the uploaded workbook documentation. SQL-specific output validation awaits import of the externally hosted data.
