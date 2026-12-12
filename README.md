# Data Warehouse and Analytics Project

[![Built with Data With Baraa](https://img.shields.io/badge/Built_with-Data_With_Baraa-F5B301?style=for-the-badge)](https://github.com/DataWithBaraa/sql-data-warehouse-project)

Building a modern data warehouse in SQL Server from two source systems—a **CRM** and an **ERP**—through **Bronze**, **Silver**, and **Gold** layers to deliver clean, analytics-ready data.

---

## 🧠 Key Concepts & Skills Learned

While building this end-to-end data warehouse project (guided by the *Data With Baraa* SQL Data Warehouse curriculum), I applied the following core data engineering and SQL concepts:

- **Medallion Architecture:** Implemented a multi-hop data architecture separating raw ingestion (**Bronze**), cleansed/standardized tables (**Silver**), and business-ready analytical views (**Gold**).
- **ETL & Stored Procedures:** Built automated T-SQL stored procedures using `TRUNCATE` and `BULK INSERT` to ingest and transform CSV datasets from CRM and ERP source systems.
- **Data Cleansing & Normalization:** Resolved duplicate records, handled missing (`NULL`) values, standardized inconsistent text/date formats, and mapped raw codes into readable business attributes.
- **Dimensional Modeling (Star Schema):** Modeled business entities into **Fact** and **Dimension** views (`fact_sales`, `dim_customers`, `dim_products`) with surrogate keys for BI and analytics readiness.
- **Data Integration:** Unified customer and product records across separate CRM and ERP sources using SQL joins and business logic rules.
- **Data Quality & Testing:** Developed validation scripts in the `tests/` directory to check for primary key integrity, unwanted spaces, invalid date ranges, and cross-layer consistency.
  
---

## 🏗️ Data Architecture

The data architecture for this project follows the **Medallion Architecture** with **Bronze**, **Silver**, and **Gold** layers:

1. **Bronze Layer:** Stores raw data as-is from the source systems. Data is ingested from CSV files into the SQL Server database.
2. **Silver Layer:** Performs data cleansing, standardization, and normalization processes to prepare the data for analytical modeling.
3. **Gold Layer:** Houses business-ready data modeled into a star schema (facts and dimensions) required for reporting and analytics.


---

## 📖 Project Overview

In this project, I:
1. **Designed the architecture:** Built a modern data warehouse using a three-layer Medallion framework (Bronze, Silver, and Gold).
2. **Built the ETL pipelines:** Extracted data from CRM and ERP CSV files and loaded/transformed it across layers using T-SQL stored procedures.
3. **Modeled the data:** Designed a star schema with fact and dimension tables optimized for analytical queries.
4. **Validated data quality:** Implemented SQL quality checks to verify data integrity across the Silver and Gold layers.

---

## 📂 Repository Structure

```text
SQL_Data_Warehouse_Project/
├── datasets/               # Raw source files (CRM and ERP CSV datasets)
│   ├── source_crm/         # Customer, product, and sales records from CRM
│   └── source_erp/         # Customer demographics, locations, and product categories from ERP
├── docs/                   # Data architecture, data flow, data integration diagrams, and data catalog
├── scripts/                # SQL scripts for database initialization and ETL pipelines
│   ├── init_database.sql   # Creates the database and bronze/silver/gold schemas
│   ├── bronze/             # DDL and stored procedures to load raw CSV data
│   ├── silver/             # DDL and stored procedures for data cleansing & standardization
│   └── gold/               # DDL views for star schema dimensions and fact tables
└── tests/                  # Data quality and validation scripts for Silver and Gold layers
```
---

## 🚀 Project Requirements

### Building the Data Warehouse (Data Engineering)
* **Objective:** Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.
* **Data Sources:** Import data from two source systems (ERP and CRM) provided as CSV files.
* **Data Quality:** Cleanse and resolve data quality issues prior to analysis.
* **Integration:** Combine both sources into a single, user-friendly data model designed for analytical queries.
* **Scope:** Focus on the latest dataset only; historization of data is not required.
* **Documentation:** Provide clear documentation of the data model and data catalog to support both business stakeholders and analytics teams.

### BI: Analytics & Reporting (Data Analysis)
* **Objective:** Develop SQL-based analytics to deliver detailed insights into:
  * **Customer Behavior**
  * **Product Performance**
  * **Sales Trends**

---

## 🛠️ Tools & Technologies

* **Database Engine:** SQL Server & SQL Server Management Studio (SSMS)
* **Language:** T-SQL
* **Architecture & Modeling:** Draw.io (Architecture, Data Flow, Integration & Star Schema diagrams)
* **Version Control:** Git & GitHub

---

## 🛡️ License

This project is licensed under the [MIT License](LICENSE). Inspired by the [Data With Baraa SQL Data Warehouse Project](https://github.com/DataWithBaraa/sql-data-warehouse-project).
