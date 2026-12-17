# Data Warehouse and Analytics project

welcome to the **Data Warehouse and Analytics project** repository!
This project demonstrates a comperehansive data warehousing and analytics solution, from building a data warehouse to generating actionable insights. Designed as a protofolio project highlights industry best parctices in data engineering and analytics.

---
##  Data Architecture
The data architecture for this project follows Medallion Architecture **Bronze**, **Silver**, and **Gold** layers:
<img width="1287" height="687" alt="data_architecture drawio" src="https://github.com/user-attachments/assets/8c01a455-de93-4619-b8bd-02948237c32c" />
1. **Bronze Layer**: Stores raw data as-is from the source systems. Data is ingested from CSV Files into SQL Server Database.
2. **Silver Layer**: This layer includes data cleansing, standardization, and normalization processes to prepare data for analysis.
3. **Gold Layer**: Houses business-ready data modeled into a star schema required for reporting and analytics.

---
## Project Overview

This project involves:

1. **Data Architecture**: Designing a Modern Data Warehouse Using Medallion Architecture **Bronze**, **Silver**, and **Gold** layers.
2. **ELT Pipelines**: Extracting, transforming, and loading data from source systems into the warehouse.
3. **Data Modeling**: Developing fact and dimension tables optimized for analytical queries.
4. **Analytics & Reporting**: Creating SQL-based reports and dashboards for actionable insights.


## Project Requirements
---
### Building the Data Warehouse (Data Engineering)

#### Objective
Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

#### Specifications
- **Data Sources**: Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality**: Cleanse and resolve data quality issues prior to analysis.
- **Integration**: Combine both sources into a single, user-friendly data model designed for analytical queries.
-**Scope**: Focus on the latest dataset only; historization of data is not required.
- **Documentation**: Provide clear documentation of the data model to support both business stakeholders and analytics teams.
---
### BI: Analytics & Reporting (Data Analytics)

#### Objective
Develop SQL-based analytics to deliver detailed insights into:
- **Customer Behavior**
- **Product Performance**
- **Sales Trends**
These insights empower stakeholders with key business metrics, enabling strategic decision-making.

---
## Power BI Dashboard

An interactive 5-page **Power BI Project (`.pbip`, TMDL + PBIR)** connected in **Import Mode** to the SQL Server `gold` layer (`fact_sales`, `dim_customers`, `dim_products`, `report_customers`, `report_products`), with both **Desktop (`1280×720`)** and **Mobile (`324px`)** layouts.

### Executive Performance
![Executive Performance](./powerbi/screenshots/01_executive_performance.png)

### Insights Summary
![Insights Summary](./powerbi/screenshots/05_insights_summary.png)

> See all 5 dashboard pages (`Product Performance`, `Customer Analytics`, `Regional & Time Analysis`) and full setup/refresh instructions in **[powerbi/README.md](./powerbi/README.md)**.

---

## Repository Structure
```
data-warehouse-project/
│
├── datasets/                           # Raw datasets used for the project (ERP and CRM data)
│
├── docs/                               # Project documentation and architecture details
│   ├── data_architecture.drawio        # Draw.io file shows the project's architecture
│   ├── data_catalog.md                 # Catalog of datasets, including field descriptions and metadata
│   ├── data_flow.drawio                # Draw.io file for the data flow diagram
|   ├── data_integration_model.drawio   # Draw.io file shows the data integrationmodel 
│   ├── data_models.drawio              # Draw.io file for data models (star schema)
│   ├── naming-conventions.md           # Consistent naming guidelines for tables, columns, and files
│
├── powerbi/                            # Power BI Project (.pbip), TMDL model, PBIR report & screenshots
│   ├── DataWarehouse_Dashboard.pbip    # Power BI Project entry point
│   ├── DataWarehouse_Dashboard.SemanticModel/
│   ├── DataWarehouse_Dashboard.Report/
│   ├── screenshots/                    # Dashboard page previews
│   └── README.md                       # Power BI setup and usage guide
│
├── scripts/                            # SQL scripts for ELT and transformations
│   ├── bronze/                         # Scripts for extracting and loading raw data
│   ├── silver/                         # Scripts for cleaning and transforming data
│   ├── gold/                           # Scripts for creating analytical models
│
├── tests/                              # Test scripts and quality files
│
├── README.md                           # Project overview and instructions
└── LICENSE                             # License information for the repository
```

---

## License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and share this project with proper attribution.

## About Me

Hi there! I'm **Ahmed Maghrabi**, a Data Engineer/Analyst passionate about continuously developing my skills and building impactful data solutions. 



