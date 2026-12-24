# Data Analytics Portfolio | Mayank Singh Kandari

**Excel · Power Pivot / DAX · PostgreSQL · Business Reporting**

A collection of hands-on analytics case studies focused on answering business questions, verifying KPI calculations, and communicating findings. Each project includes its own methodology, reproducible files, and documented limitations.

[![Excel](https://img.shields.io/badge/Excel-Power%20Pivot-217346?logo=microsoftexcel&logoColor=white)](excel/target-achievement-audit/)
[![SQL](https://img.shields.io/badge/SQL-PostgreSQL-4169E1?logo=postgresql&logoColor=white)](sql/retail-sales-analysis/)
[![Portfolio](https://img.shields.io/badge/GitHub-Portfolio-181717?logo=github)](https://github.com/mayanksinghkandari)

## Featured case study: Fixing a misleading KPI

### [Excel Target Achievement Audit](excel/target-achievement-audit/)

**Business question:** How much did actual sales exceed the target?

A PivotTable incorrectly summed row-level achievement percentages, displaying **3,964.72%** as the grand total. The correct aggregated measure divides total sales by total target.

| Metric | Result |
|---|---:|
| Total sales | ₹64,292 |
| Total target | ₹36,000 |
| Original, misleading grand total | 3,964.72% |
| Correct target achievement | **178.59%** |
| Above-target performance | **78.59%** |

**Core lesson:** Ratios should normally be calculated from appropriately aggregated numerators and denominators, not by summing percentages.

![Before: incorrect KPI](excel/target-achievement-audit/images/before.png)
*Before: the original PivotTable displayed an incorrect grand total.*

![After: corrected KPI](excel/target-achievement-audit/images/after.png)
*After: the KPI was recalculated using a DAX measure.*

[**View the complete Excel audit →**](excel/target-achievement-audit/)

---

## Project directory

| Project | Business focus | Tools | Evidence |
|---|---|---|---|
| [Target Achievement KPI Audit](excel/target-achievement-audit/) | Fix percentage aggregation, verify totals | Excel, PivotTables, Power Pivot, DAX | [Workbook](excel/target-achievement-audit/target-achievement-audit.xlsx) · [Before / after](excel/target-achievement-audit/images/) |
| [Retail Sales Analysis](sql/retail-sales-analysis/) | Sales, profit, customer and category performance; monthly and annual trends | PostgreSQL, pgAdmin | [SQL scripts](sql/retail-sales-analysis/) · [Setup guide](sql/retail-sales-analysis/README.md) |

> **Project status:** The Excel audit has documented measured results. The retail SQL project contains executable queries and a dataset import guide; dataset-wide insights have **not** yet been independently reproduced in this repository, so no results are invented.

## Repository layout

```text
excel-business-analytics/
├── README.md
├── .gitignore
├── excel/
│   └── target-achievement-audit/
│       ├── README.md
│       ├── target-achievement-audit.xlsx
│       └── images/
│           ├── before.png
│           └── after.png
└── sql/
    └── retail-sales-analysis/
        ├── README.md
        ├── 01_create_table.sql
        ├── 02_basic_analysis.sql
        └── 03_advanced_analysis.sql
```

## How to explore the projects

**Excel audit:** Download the [workbook](excel/target-achievement-audit/target-achievement-audit.xlsx), open it in a desktop version of Excel with Power Pivot support, and compare the PivotTable with the raw data and DAX measure. See the [audit README](excel/target-achievement-audit/README.md) for the calculations and evidence.

**SQL retail analysis:** Obtain the source dataset using the [link documented in the SQL project](sql/retail-sales-analysis/README.md). Follow the PostgreSQL table creation and CSV import guide; then execute the basic and advanced scripts. A dataset copy is not bundled here, so query results depend on the specific source version you import.

## Analytical approach

1. **Define the business question** and the calculation's grain.
2. **Inspect source data** for missing, duplicated, or inconsistent rows.
3. **Build the metric** using the right aggregation logic.
4. **Validate results** against totals and spot checks.
5. **Communicate findings**, caveats, and practical next steps.

## About

I'm **Mayank Singh Kandari**, a BCA student at Chandigarh University, building experience in data analytics and business reporting.

- **GitHub:** [mayanksinghkandari](https://github.com/mayanksinghkandari)
- **LinkedIn:** [Mayank Singh Kandari](https://www.linkedin.com/in/mayanksinghkandari/)

This repository demonstrates work in Excel and SQL; tool proficiency continues to develop through additional projects.
