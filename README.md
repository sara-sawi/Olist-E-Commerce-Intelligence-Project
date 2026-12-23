<div align="center">

# Olist E-Commerce Data Warehouse

### From raw Brazilian e-commerce data to clear business insights

A data management project featuring a SQL Server data warehouse, an ETL workflow, and an interactive Power BI dashboard built around the public Olist dataset.


</div>

---

## Dashboard Preview

### Overview

<img width="1222" height="682" alt="Overview" src="https://github.com/user-attachments/assets/12c9ae80-2eab-42ff-b8b5-aec126a726d9" />

### Sales Analysis

<img width="1220" height="705" alt="Sales Analysis" src="https://github.com/user-attachments/assets/cf70ee74-8ade-4762-952d-397a63aa9225" />

### Customer Insights

<img width="1222" height="703" alt="Customers" src="https://github.com/user-attachments/assets/853fc80a-75e5-4cb9-9629-69f51aa268ac" />




---

## Project Overview

This project transforms Olist's Brazilian e-commerce data into an analytical warehouse that supports reporting on orders, products, customers, payments, reviews, and delivery performance.

The solution brings together three parts:

- **SQL Server data warehouse** — structured schemas for raw ingestion, relational data, analytics, and ETL auditing.
- **ETL workflow** — packages and documentation for loading and transforming the source files.
- **Power BI dashboard** — interactive views for exploring customer and sales performance.

## Architecture

| Layer | Purpose |
|---|---|
| `raw` | Keeps source values in their original form for traceability. |
| `core` | Stores typed, relational entities with documented keys and relationships. |
| `mart` | Provides dimensional tables and facts for reporting. |
| `audit` | Records ETL runs, row errors, and source-column metadata. |

The analytical model includes dimensions for date, customer, seller, product, product category, order status, and payment type. Its fact tables cover order items, payments, reviews, and delivery.

## Repository Contents

```text
Project/
├── Olist_ECommerce_DW-main/
│   ├── 01_Source_Data/                 Source CSV files
│   ├── 04_Documentation/               Data dictionary, profiling, design, and ERDs
│   ├── 05_Scripts/                     DDL validation and ERD generation tools
│   └── README.md                       Detailed warehouse documentation
├── Olist_ETLFINISHED.zip               ETL deliverables
├── OlistDW_BACKUP.zip                  Database backup
├── Olist_ECommerce_Dashboard.pbix      Power BI report
├── Documentation.pdf                   Project documentation
├── Overview.png                        Dashboard overview
├── Customers.png                       Customer dashboard
└── Sales Analysis.png                  Sales dashboard
```

Dashboard images are included in [`assets/dashboard`](assets/dashboard/) for convenient preview in this README.

## Source Data

The project uses nine CSV files from the public [Olist Brazilian E-Commerce dataset on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce):

- Customers and geolocation
- Orders and order items
- Payments and reviews
- Products and sellers
- Product category translations

## Technology Stack

- Microsoft SQL Server and T-SQL
- SQL Server Integration Services (SSIS)
- Power BI
- CSV source files

## Getting Started

1. Extract the main project archive and the `Olist_ECommerce_DW-main.zip` repository.
2. To use the supplied database, restore `OlistDW_BACKUP.zip` in SQL Server. To build a fresh database, create an empty database first.
3. For a fresh setup, run `04_Documentation/Olist_SQL_Server_Implementation_v2.sql` against the target database in SQL Server Management Studio. The script creates the warehouse schemas and tables; it does not create the database itself.
4. Open the SSIS deliverables from `Olist_ETLFINISHED.zip`. Update SQL Server connections and CSV file paths for your environment, then run the packages according to the implementation plan in `04_Documentation`.
5. Open `Olist_ECommerce_Dashboard.pbix` in Power BI Desktop, configure its data connection if prompted, and refresh the report.

## Data Modeling Notes

- The order-item fact has one row per order line. The source does not provide a separate quantity field, so `order_item_id` must not be treated as quantity.
- Payments and reviews can have multiple rows per order. They are modeled as separate facts to prevent inflated totals when reporting alongside order items.
- Source geolocation data contains duplicate records and is not treated as a uniquely keyed entity in the core model.
- Delivery metrics depend on source timestamps; confirm their timezone and meaning before treating time-based results as final.

## Project Status

The repository includes warehouse design documentation, a SQL Server implementation script, static validation materials, ETL deliverables, and a Power BI report. Check the detailed documentation for implementation status and remaining design decisions. The presence of scripts or a backup file alone does not confirm that a database has been restored or that an ETL run has completed successfully in your environment.

---

<div align="center">

**Data Management Final Project · Olist E-Commerce**

</div>
