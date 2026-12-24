# Retail Sales Analysis — PostgreSQL

**Tools:** PostgreSQL · pgAdmin · SQL  
**Status:** Reproducible analysis scripts provided; final dataset-specific insights are **pending execution and verification**.

## Business objective

Help a retail manager identify where sales and profit are generated, which sub-categories may be losing money, and how revenue changes over time.

## Data source and grain

The project uses the [Sample Superstore dataset on Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final). Each row represents **one order line**, not necessarily one order. The schema contains 21 columns covering dates, customer and product identifiers, location, sales, quantity, discount, and profit.

**Data availability:** The source CSV is not committed to this repository. Download it from the dataset owner and verify its column order and date formats before importing. Results can differ by source revision.

## Run locally

1. Install PostgreSQL and optionally pgAdmin.
2. Create a database and execute the `CREATE TABLE` statement in [01_create_table.sql](01_create_table.sql).
3. Download and inspect the dataset CSV. Import it using the detailed pgAdmin instructions in the setup script. Use unambiguous **YYYY-MM-DD** values for dates, preserving postal codes as text.
4. Execute the import validation query at the bottom of the setup script.
5. Run [02_basic_analysis.sql](02_basic_analysis.sql) one query at a time.
6. Run [03_advanced_analysis.sql](03_advanced_analysis.sql) one query at a time.

**Important:** Running the script creates the table only; **it does not automatically import data**.

## Questions answered

| ID | Analysis | SQL features |
|---|---|---|
| B1 | Total sales, profit and unique orders | `SUM`, `COUNT(DISTINCT)` |
| B2 | Performance by region | `GROUP BY` |
| B3 | Performance by category | `GROUP BY` |
| B4 | Loss-making sub-categories | `HAVING` |
| B5 | Top 10 customers by sales | `ORDER BY`, `LIMIT` |
| A1 | Monthly sales trend | `DATE_TRUNC` |
| A2 | Top-ranked products per category | CTE, `RANK()` |
| A3 | Profit margin by discount band | `CASE`, `NULLIF` |
| A4 | Calendar-year sales growth | CTE, `LAG()` |

## Metric definitions

- **Sales:** `SUM(sales)` across order lines.
- **Profit:** `SUM(profit)` across order lines.
- **Order count:** `COUNT(DISTINCT order_id)`.
- **Profit margin (%):** `100 * SUM(profit) / NULLIF(SUM(sales), 0)`.
- **YoY growth (%):** percentage change from the immediately preceding calendar year's sales, subject to comparable period coverage.

## Results and interpretation

**Not yet verified:** This repository does not include a committed query-results export or verified total values. Avoid presenting expected values as observed findings.

After running the scripts, add a dated output table or screenshots showing: overall sales and profit; most/least profitable categories; loss-making sub-categories; monthly peaks; and discount-band margins. Check each finding against its query and note dataset coverage.

## Decision guidance

- Investigate loss-making sub-categories before proposing category expansion (**B3–B4**).
- Compare product demand and profitability together before restocking top sellers (**A1–A2**).
- Review promotion performance within comparable products and regions before changing discount policy (**A3**).
- Confirm both years cover equivalent periods before interpreting year-over-year growth (**A4**).

These are **investigation recommendations**, not claims that a particular region, category, or discount caused a result.

## File index

- [01_create_table.sql](01_create_table.sql): schema, CSV import, row-count/date checks.
- [02_basic_analysis.sql](02_basic_analysis.sql): five core business queries.
- [03_advanced_analysis.sql](03_advanced_analysis.sql): four advanced queries.

## Further analysis

A useful next step is to add data quality tests for duplicates, missing values, invalid dates and negative sales; then commit a lightweight, verified result summary without redistributing restricted source data.

[← Back to portfolio](../../README.md)
