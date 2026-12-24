# Excel Business Analytics Portfolio

**Excel · PivotTables · Power Pivot · DAX · PostgreSQL**  
By [Mayank Singh Kandari](https://github.com/mayanksinghkandari)

A hands-on business analytics portfolio built around practical reporting problems: fixing misleading performance metrics, exploring retail sales, and documenting reproducible analysis. The repository contains one completed Excel KPI audit and one PostgreSQL retail analysis exercise.

**Repository status:** The Excel workbook, before/after evidence, and three retail SQL scripts are uploaded. The Excel audit has documented validated calculations; retail SQL insights are not yet backed by committed query outputs.

## Results at a glance

| Metric | Result |
|---|---:|
| Excel audit: underlying sales rows | 20 |
| Total sales | ₹64,292 |
| Total target | ₹36,000 |
| Incorrect target achievement grand total | 3,964.72% |
| Correct target achievement | **178.59%** |
| Sales above target | **₹28,292 (78.59%)** |
| SQL analysis questions | 9 (5 basic, 4 advanced) |
| Completed Excel case studies | 1 |

## Business questions

- Did sales really achieve the reported target percentage?
- Why did a PivotTable grand total show an implausibly high result?
- How should percentages and ratios be aggregated in a business dashboard?
- Which retail regions, product categories and customers generate the most sales?
- How can profit, discount patterns and sales trends support better decisions?

## Workflow

```mermaid
flowchart LR
    A["Business question"] --> B["Source data and grain"]
    B --> C["Cleaning and validation"]
    C --> D["PivotTables / SQL analysis"]
    D --> E["DAX measure and KPI checks"]
    E --> F["Evidence and reporting"]
    F --> G["Business interpretation"]
```

**Excel audit:** Inspect the raw sales records, identify incorrect row-percentage aggregation, replace it with a ratio of aggregated values, and cross-check the results.

**Retail SQL project:** Create a PostgreSQL order-line table, import a separate source CSV, run nine analytical queries, and use the outputs to investigate business performance.

## Featured case study — Target Achievement KPI Audit

The original PivotTable showed **3,964.72%** by *summing individual target-achievement percentages*. This figure was not a valid overall achievement rate. Replacing the aggregation with a Power Pivot DAX measure produced **178.59%**, calculated from total sales and total target.

```dax
Target Achievement % :=
DIVIDE(SUM(Sales[Sales]), SUM(Sales[Target]))
```

![Corrected Excel PivotTable after KPI audit](excel/target-achievement-audit/images/after.png)

**See:** [Full audit methodology and evidence](excel/target-achievement-audit/README.md) · [Before screenshot](excel/target-achievement-audit/images/before.png) · [Corrected workbook](excel/target-achievement-audit/target-achievement-audit.xlsx)

## Portfolio projects

| Project | Key question | Tools | Current evidence |
|---|---|---|---|
| [Target Achievement Audit](excel/target-achievement-audit/) | Is the KPI grand total mathematically sound? | Excel, Power Pivot, DAX | Workbook, screenshots, verified calculations |
| [Retail Sales Analysis](sql/retail-sales-analysis/) | Where are revenue and profit generated? | PostgreSQL, pgAdmin | Table definition, basic and advanced SQL scripts |

## Findings and recommended actions

- **The original achievement KPI was misleading.** The correct result is 178.59% of target. Replace summed row percentages with a measure that divides the aggregated numerator by its corresponding aggregated denominator.
- **The target was exceeded by 78.59%, not 178.59%.** Separate *achievement rate* from *percentage above target* in business-facing KPI labels.
- **The date-level calculation also needed correction.** On 20 March 2023, ₹8,013 of sales against ₹4,000 of target gives approximately 200.33%, not the incorrectly summed 461.32%.
- **Retail findings need query results.** The scripts support category, region, customer, discount and trend investigations; no specific winning category or regional performance is claimed without dataset outputs.

The Excel findings describe the supplied workbook and should not be interpreted as evidence of causal sales improvement.

## Repository organization

| Folder or file | Contents |
|---|---|
| [excel/target-achievement-audit/](excel/target-achievement-audit/) | Excel workbook, audit explanation and screenshots |
| [sql/retail-sales-analysis/](sql/retail-sales-analysis/) | PostgreSQL schema, analysis SQL and dataset import instructions |
| [documentation/](documentation/) | Business requirements, KPI definitions and findings |
| [architecture/](architecture/) | Data flow and analysis workflow |
| [testing/](testing/) | Reproducible verification and audit checklist |
| [.gitignore](.gitignore) | Local file exclusions |

## Running the projects

### Excel

1. Download the [Excel workbook](excel/target-achievement-audit/target-achievement-audit.xlsx).
2. Open it in a desktop Excel installation with the required Data Model / Power Pivot functionality.
3. Inspect `sales data table` for the 20 source rows.
4. Open `Target_Achievement_By_Date` and verify the corrected grand total and date-level calculation.
5. Compare with the [before](excel/target-achievement-audit/images/before.png) and [after](excel/target-achievement-audit/images/after.png) evidence.

### PostgreSQL

1. Get the source [Sample Superstore CSV](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final).
2. Run [01_create_table.sql](sql/retail-sales-analysis/01_create_table.sql) and follow its import instructions.
3. Verify row counts and dates after importing.
4. Run [02_basic_analysis.sql](sql/retail-sales-analysis/02_basic_analysis.sql) and [03_advanced_analysis.sql](sql/retail-sales-analysis/03_advanced_analysis.sql) one statement at a time.
5. Record verified output metrics and insights before treating the SQL analysis as a finished case study.

## Testing and evidence

| Check | Expected result | Evidence |
|---|---:|---|
| Total sales | ₹64,292 | [Excel case study](excel/target-achievement-audit/README.md) |
| Total target | ₹36,000 | [Excel case study](excel/target-achievement-audit/README.md) |
| Achievement | 178.59% | DAX measure and [after screenshot](excel/target-achievement-audit/images/after.png) |
| March 20 date-level achievement | 200.33% (rounded) | [Excel case study](excel/target-achievement-audit/README.md) |
| SQL import and analysis | Pending local execution | [SQL project guide](sql/retail-sales-analysis/README.md) |

See the [validation checklist](testing/README.md). The reported audit figures are documented by the existing project; no independent automated workbook recalculation was run as part of this documentation update.

## Limitations

- The Excel case study uses a small dataset (20 rows); conclusions concern KPI correctness, not overall company performance.
- The source of the retail CSV is an external Kaggle dataset; it is not distributed in this repository.
- The retail analysis has SQL scripts but does not yet include a reproducible output summary or verified business insights.
- Excel Desktop is needed to inspect the native Power Pivot behavior.
- More extensive quality tests and a fuller case-study dataset will strengthen future versions.

## Author

**Mayank Singh Kandari** — BCA student at Chandigarh University; building practical experience in data analytics.

[GitHub](https://github.com/mayanksinghkandari) · [LinkedIn](https://www.linkedin.com/in/mayanksinghkandari/)
