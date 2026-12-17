# Cycling & Retail Data Warehouse — Power BI Dashboard (PBIP)

A 5-page Power BI Project (`.pbip`, built with **TMDL** + **PBIR**) connected in **Import Mode** to the SQL Server **`DataWarehouse`** (`gold` schema), featuring both **Desktop (`1280×720`)** and **Mobile (`324px`)** layouts.

---

## Project Structure

- `DataWarehouse_Dashboard.pbip` — Power BI Project entry point (open this file in Power BI Desktop).
- `DataWarehouse_Dashboard.SemanticModel/` — TMDL semantic model (`fact_sales`, `dim_customers`, `dim_products`, `report_customers`, `report_products`, `dim_date`, and `_Measures`).
- `DataWarehouse_Dashboard.Report/` — Enhanced PBIR report with custom `MintForestTheme.json`, 5 interactive pages, `Reset Filters` bookmarks, mobile layouts (`mobile.json`), and `hero_cycling.png`.

---

## Dashboard Pages

All 5 pages include interactive navigation tabs, a **Reset Filters** button (which clears slicer selections without breaking view filters), and a dedicated **Mobile Layout View** (`View → Mobile layout`):

1. **Executive Performance** — Core KPI cards with dynamic green (`▲`) / red (`▼`) YoY trend indicators (`Total Sales`, `Gross Profit`, `Total Cost (COGS)`, `Order Counts`, `Average Order Value`), drill-down `Year > Quarter > Month` sales & margin trend, `Product Line` donut, `Category > Subcategory` margin bars, country sales & margin combo chart, and a native **Margin Analysis** panel (`START → FINAL` bridge, stacked `barChart`, product-line breakdown table, and retention callout).
2. **Product Performance** — `Category > Subcategory > Product Line` margin drill-down, subcategory profitability table, clean vertical list slicers (`Year`, `Category`), `Volume vs Profitability` scatter plot across all 17 subcategories, and SKU-level contribution table.
3. **Customer Analytics** — Customer segment donut (`VIP`, `Regular`, `New`), age-group & gender breakdown, slicers (`Segment`, `Gender`, `Marital Status`), segment value vs. per-customer revenue combo chart, and a fast **Top 50 Customers Leaderboard**.
4. **Regional & Time Analysis** — Chronological monthly sales trajectory with 3-month rolling average, country sales & margin comparison, `Year` / `Coverage` slicers, `Year × Quarter` seasonality matrix, and `$2.5M` market target scorecard.
5. **Insights Summary** — Executive summary page with live DAX mini-KPI cards, Polaroid-framed cycling artwork, color-coded KPI benchmark status, verified findings, and strategic recommendations (covering ELT data hygiene and growth opportunities).

---

## Dashboard Preview

### 1. Executive Performance
![Executive Performance](./screenshots/01_executive_performance.png)

### 2. Product Performance
![Product Performance](./screenshots/02_product_performance.png)

### 3. Customer Analytics
![Customer Analytics](./screenshots/03_customer_analytics.png)

### 4. Regional & Time Analysis
![Regional & Time Analysis](./screenshots/04_regional_time_analysis.png)

### 5. Insights Summary
![Insights Summary](./screenshots/05_insights_summary.png)

---

## Prerequisites

- **Microsoft SQL Server** (Express, Developer, or Standard) + **SSMS** (SQL Server Management Studio)
- **Microsoft Power BI Desktop** (2025/2026 or newer with PBIP / PBIR support enabled)

---

## Setup & How to Run (After Cloning)

### Step 1: Build & Populate the `DataWarehouse` Database
If you have not already created the `DataWarehouse` database on your local SQL Server instance, run the ELT scripts from the repository root in order:

1. `scripts/int_database.sql` — creates the `DataWarehouse` database and `bronze`, `silver`, `gold` schemas.
2. `scripts/bronze/ddl_bronze.sql` — creates Bronze tables.
3. `scripts/bronze/proc_load_bronze.sql` — update the `BULK INSERT` CSV paths inside the procedure to match your local clone folder (`datasets/source_crm/` & `datasets/source_erp/`), then run `EXEC bronze.load_bronze;`.
4. `scripts/silver/ddl_silver.sql` — creates Silver tables.
5. `scripts/silver/proc_load_silver.sql` — creates and runs `EXEC silver.load_silver;`.
6. `scripts/gold/ddl_gold.sql` — creates the `gold` Star Schema views (`dim_customers`, `dim_products`, `fact_sales`), and ensure the reporting views (`gold.report_customers`, `gold.report_products`) exist in the `gold` schema.

### Step 2: Open the Power BI Project
Open **`powerbi/DataWarehouse_Dashboard.pbip`** in **Microsoft Power BI Desktop**.

### Step 3: Point the Connection to Your SQL Server Instance
The semantic model connects to SQL Server database `DataWarehouse`. Update the server name to match your machine using either method:

- **Option A — Inside Power BI Desktop (Recommended):**
  1. Go to **Home → Transform data → Data source settings**.
  2. Select the SQL Server source and click **Change Source...**.
  3. Enter your local SQL Server instance name in **Server** (for example: `localhost\SQLEXPRESS`, `.\SQLEXPRESS`, or `YOUR_PC_NAME\SQLEXPRESS`) and keep **Database** as `DataWarehouse`.
  4. Click **OK → Close**.
- **Option B — Before Opening (TMDL Text Replace):**
  - Search and replace the server name in `Sql.Database("<YOUR_SERVER>", "DataWarehouse")` across the `.tmdl` files inside `DataWarehouse_Dashboard.SemanticModel/definition/tables/`.

### Step 4: Authenticate & Refresh Data
1. Click **Refresh** on the **Home** ribbon.
2. When prompted for credentials, select **Windows → Use my current credentials** (or **Database** credentials if you use SQL Server authentication) and click **Connect**.
3. Wait for all tables in the `gold` schema to load into Import Mode.

### Step 5: View Mobile Layout or Export `.pbix` (Optional)
- **Mobile View:** Click **View → Mobile layout** in Power BI Desktop to preview the `324px` phone layout across all 5 pages.
- **Standalone `.pbix`:** Click **File → Save as → `.pbix`** after refreshing if you want a single self-contained file with cached data.

---

## Data & Metric Notes

- **Currency:** USD (`$`).
- **Full Operating Years:** **2011–2013**. Year-over-Year (YoY) KPI indicators compare complete full years (`2012 vs 2011` and `2013 vs 2012`), while partial periods (`Dec 29–31, 2010` and `Jan 1–28, 2014`) are clearly labeled to avoid misleading growth percentages.
- **Null Dates:** 19 sales rows with `NULL` `order_date` are retained in total KPIs and excluded from time-series visuals and `Year` slicers.
