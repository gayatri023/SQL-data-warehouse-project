# SQL Data Warehouse and Analytics Project

## Overview

This project demonstrates the development of a modern data warehouse using Microsoft SQL Server. It covers the end-to-end data warehousing process, including data ingestion, transformation, data modelling, and preparation of data for analytics.

The warehouse follows the **Medallion Architecture**, organizing data into three layers: Bronze, Silver, and Gold.

## Architecture

The project follows a structured data flow:

**Bronze → Silver → Gold**

| Layer | Description |
|---|---|
| **Bronze** | Stores raw data ingested from the source systems, preserving the original data for further processing. |
| **Silver** | Handles data cleansing, standardization, and transformation to improve data quality and consistency. |
| **Gold** | Contains refined, integrated, and analytics-ready data organized for reporting and analysis. |

## Project Structure

```text
SQL-data-warehouse-project/
│
├── SQL-datawarehouse/
│   └── scripts/
│       ├── bronze_layer/
│       ├── silver_layer/
│       └── gold_layer/
│
├── LICENSE
└── README.md
```

## Technology Stack

- **Database:** Microsoft SQL Server
- **Query Language:** T-SQL
- **Development Environment:** SQL Server Management Studio (SSMS)
- **Architecture:** Medallion Architecture

## Workflow

The data warehouse is developed through three sequential stages:

1. **Data Ingestion:** Raw source data is loaded into the Bronze Layer.
2. **Data Transformation:** Data is cleaned, standardized, and validated in the Silver Layer.
3. **Data Modelling:** Processed data is organized in the Gold Layer to support analytical queries and reporting.

## Objective

The project demonstrates practical implementation of SQL-based data warehousing concepts, ETL processes, data quality management, and analytical data modelling using Microsoft SQL Server.
