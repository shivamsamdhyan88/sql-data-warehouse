# SQL Data Warehouse (Bronze / Silver / Gold) — SQL Server

### Why I built this
I built this project to practice **real-world data warehousing fundamentals in SQL Server**: loading raw extracts, cleaning/standardizing them, and publishing a small **star schema** that can be queried for analytics.

### What this project does
This repository implements the common **Bronze → Silver → Gold** warehouse pattern:

- **Bronze (`bronze` schema)**: raw tables loaded from CSV extracts (CRM + ERP)
- **Silver (`silver` schema)**: cleansed + standardized tables (data quality rules, formatting, fixes)
- **Gold (`gold` schema)**: analytics-ready **star schema** exposed as **views**

### Skills demonstrated
- **T-SQL ELT** using DDL + stored procedures
- **Warehouse layering** (Bronze/Silver/Gold)
- **Dimensional modeling** (dimensions + fact)
- **Data quality checks** (uniqueness, nulls, date validity, referential integrity)

### Tech stack
- **SQL Server** (Microsoft free edition such as Express/Developer)
- **SSMS** (SQL Server Management Studio)

---

## Repository structure
- **`scripts/`**: database init, DDL, and load procedures
  - `scripts/init_database.sql`
  - `scripts/bronze/ddl_bronze.sql`, `scripts/bronze/proc_load_bronze.sql`
  - `scripts/silver/ddl_silver.sql`, `scripts/silver/proc_load_silver.sql`
  - `scripts/gold/ddl_gold.sql`
- **`datasets/`**: source CSV extracts
  - `datasets/source_crm/`
  - `datasets/source_erp/`
- **`tests/`**: data quality checks
  - `tests/quality_checks_silver.sql`
  - `tests/quality_checks_gold.sql`
- **`docs/`**: diagrams + conventions + catalog
  - `docs/naming_conventions.md`
  - `docs/data_catalog.md`
  - `docs/*.drawio`

---

## Data model (Gold layer)
Gold is the business-ready star schema (created as views in `scripts/gold/ddl_gold.sql`):
- `gold.dim_customers`
- `gold.dim_products`
- `gold.fact_sales`

---

## How to run (SSMS)

### 0) Prerequisites
- Install **SQL Server** (Express/Developer) locally
- Install **SSMS**

### 1) Create database + schemas
Run:
- `scripts/init_database.sql`

> **Warning:** `init_database.sql` drops and recreates the `DataWarehouse` database if it already exists.

### 2) Create Bronze/Silver tables and Gold views
Run in this order:
- `scripts/bronze/ddl_bronze.sql`
- `scripts/silver/ddl_silver.sql`
- `scripts/gold/ddl_gold.sql`

### 3) Load Bronze (CSV → Bronze)
Run:
- `scripts/bronze/proc_load_bronze.sql`

Then execute:

```sql
EXEC bronze.load_bronze;
```

### 4) Load Silver (Bronze → Silver)
Run:
- `scripts/silver/proc_load_silver.sql`

Then execute:

```sql
EXEC silver.load_silver;
```

### 5) Run data quality checks
Run:
- `tests/quality_checks_silver.sql`
- `tests/quality_checks_gold.sql`

---

## Key transformations (examples)
Some of the transformations I implemented in Silver/Gold include:
- **Deduping customers**: keep the most recent customer record per `cst_id`
- **Standardizing codes**: map marital status and gender codes to readable values
- **Fixing dates**: convert `YYYYMMDD` integer dates to proper `DATE` and null invalid values
- **Sales consistency**: recalculate sales/price when source values are missing or incorrect
- **Gold joins**: enrich CRM entities using ERP lookup tables and publish a small star schema

---

## Important notes (so it works on your machine)

### BULK INSERT file paths
Paths in `proc_load_bronze.sql` point to this project's `datasets/` folder.

If you cloned elsewhere, edit paths in the proc to match your project root. CSV filenames now match the repo.

### BULK INSERT permissions
Depending on your SQL Server setup, `BULK INSERT` may require additional permissions/configuration (and the SQL Server service account must be able to read the CSV folder). If you hit an access error, start by verifying the SQL Server service account can read the `datasets/` directory you reference.

---

## Example analytics queries (Gold layer)

### Top products by total sales
```sql
SELECT TOP 10
  p.product_name,
  SUM(f.sales_amount) AS total_sales
FROM gold.fact_sales f
JOIN gold.dim_products p ON p.product_key = f.product_key
GROUP BY p.product_name
ORDER BY total_sales DESC;
```

### Sales by country
```sql
SELECT
  c.country,
  SUM(f.sales_amount) AS total_sales
FROM gold.fact_sales f
JOIN gold.dim_customers c ON c.customer_key = f.customer_key
GROUP BY c.country
ORDER BY total_sales DESC;
```

---

## Portfolio checklist (recommended)
- Add screenshots/exports of the `docs/*.drawio` diagrams as PNG in `docs/` for easy viewing on GitHub.
- Add a short “Project summary” and “Results” section (what the model enables: product/customer sales reporting).
- Keep the repo clean (avoid committing backups, database files, or secrets).

---

## Next improvements (if I extend this)
- Parameterize `BULK INSERT` paths (or switch to a staging approach that’s easier to run on any machine)
- Add incremental loads (instead of truncating every run)
- Add more Gold metrics (monthly revenue, customer lifetime value, product category rollups)
- Add automated checks (e.g., run quality checks as a repeatable script)

---

## About
Author: Shivam
- LinkedIn: https://www.linkedin.com/in/shivam-samdhyan-6858811a6/
- GitHub:  https://github.com/shivamsamdhyan88

