# Olist E-Commerce Data Engineering Project

## Overview

An end-to-end data engineering project built using Microsoft Fabric and PySpark, based on the Brazilian Olist e-commerce public dataset.

The project implements a Medallion Architecture (Bronze, Silver and Gold) to ingest, process, validate and transform raw e-commerce data into business-oriented analytical tables.

## Technologies

- Microsoft Fabric
- Fabric Lakehouse
- PySpark
- Python
- Delta Lake
- OneLake
- Microsoft Fabric Data Pipelines

## Architecture

The project follows a three-layer Medallion Architecture.

For a detailed view of the project architecture, see [Architecture Documentation](documentation/architecture.md).

[Data Quality and Validation](documentation/data-quality.md)

### 1. Bronze Layer — Raw Data

The original Olist CSV datasets are ingested into the Fabric Lakehouse and stored as Delta tables.

Nine datasets are ingested:

- Orders
- Customers
- Order Items
- Order Payments
- Order Reviews
- Products
- Sellers
- Geolocation
- Product Category Translation

Data profiling and validation checks are performed, including record counts, null analysis, duplicate detection, primary key checks and foreign key checks.

### 2. Silver Layer — Cleaned Data

Bronze datasets are transformed into Silver Delta tables.

Processing includes:
- Preserving the data types defined during Bronze ingestion.
- Removing exact duplicate geolocation records.
- Creating cleaned Delta tables.
- Validating record counts and schemas.
- Checking data quality and relationships.

### 3. Gold Layer — Business-Ready Data

The Gold layer contains three analytical tables.

**gold_sales**

Order-level sales information, including:
- Customer and order information.
- Total item value.
- Total freight.
- Total order value.
- Total payment value.
- Payment methods.

**gold_products**

Product-level performance information, including:
- Units sold.
- Total revenue.
- Total freight.
- Product category.
- English category name.

**gold_delivery**

Order-level delivery information, including:
- Order and customer identifiers.
- Order status.
- Purchase and delivery timestamps.
- Actual delivery duration.
- Delivery delay compared with the estimated date.

## Pipeline Orchestration

A Microsoft Fabric Data Pipeline orchestrates six notebooks:

1. 01_Bronze_Ingestion
2. 02_Bronze_Data_Profiling_Validation
3. 03_Silver_Data_Transformation
4. 04_Silver_Data_Validation
5. 05_Gold_Data_Transformation
6. 06_Gold_Data_Validation

All six notebook activities completed successfully in the end-to-end pipeline execution.

### Successful Pipeline Execution

![Successful Fabric Pipeline](screenshots/pipeline-success.png)

### Workspace
![Fabric Workspace](screenshots/workspace.png)

### Lakehouse
![Lakehouse Tables](screenshots/lakehouse.png)

### Gold Sales Preview
![Gold Sales](screenshots/gold_sales.png)

## Power BI Report

A one-page report built on the Gold tables, showing revenue, orders, average delivery time, top categories and payment types. Canceled and unavailable orders are excluded from the sales figures. Average delivery time uses delivered dates from all orders.

![Olist Sales Report](screenshots/report.png)

## Data Quality and Validation

Validation includes:
- Record count checks.
- Null value analysis.
- Primary key uniqueness checks.
- Foreign key relationship checks.
- Duplicate detection.
- Schema validation.
- Sales calculation validation.
- Revenue reconciliation between Silver and Gold.
- Delivery duration checks.
- Notebook 06 uses assert checks to stop the run if gold_sales is empty, has duplicate or canceled orders, or its revenue does not match gold_products.

## Key Data Processing Decisions

- Exact duplicate geolocation records were removed during Silver processing.
- Review records were validated using the composite key (review_id, order_id), rather than review_id alone.
- Orders without associated order items are excluded from gold_sales because the table is built from order item aggregates using an inner join.
- Delivery records are retained at order level, including orders with unavailable delivery timestamps.
- Canceled and unavailable orders are excluded from gold_sales and gold_products, but kept in gold_delivery.

## Repository Structure

```text
Olist-Data-Engineering/
│
├── notebooks/
│   ├── 01_Bronze_Ingestion.ipynb
│   ├── 02_Bronze_Data_Profiling_Validation.ipynb
│   ├── 03_Silver_Data_Transformation.ipynb
│   ├── 04_Silver_Data_Validation.ipynb
│   ├── 05_Gold_Data_Transformation.ipynb
│   └── 06_Gold_Data_Validation.ipynb
│
├── documentation/
│   ├── architecture.md
│   └── data-quality.md
│
├── screenshots/
│   └── pipeline-success.png
│
└── README.md
```

## Project Documentation

- [Architecture](documentation/architecture.md)
- [Data Quality and Validation](documentation/data-quality.md)

## Project Outcome

The project demonstrates an end-to-end data engineering workflow using Microsoft Fabric, including data ingestion, layered transformations, data quality validation, Delta Lake storage and pipeline orchestration.

The resulting Gold tables provide structured data for downstream business analysis and reporting.

## Data Source

This project uses the Brazilian E-Commerce Public Dataset by Olist, available on Kaggle.

**Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains information about orders, customers, products, sellers, payments, reviews, and geolocation.
