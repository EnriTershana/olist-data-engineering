# Data Quality and Validation

This document summarizes the data quality checks performed throughout the Olist data engineering project.

## 1. Bronze Layer

The Bronze layer stores the source data in Delta tables.

Validation included:
- Checking that all nine source datasets were ingested.
- Inspecting table schemas and data types.
- Checking row counts.
- Identifying null values.
- Checking duplicate records.

## 2. Silver Layer

The Silver layer contains cleaned and standardized datasets.

Validation included:
- Checking primary key uniqueness.
- Checking for null values in important columns.
- Validating foreign key relationships between datasets.
- Checking duplicate records.
- Verifying expected data types.

### Data quality observations

- Geolocation contained 1,000,163 source records. Removing exact duplicate rows resulted in 738,332 records.
- Eight delivered orders had missing customer delivery timestamps.
- Some optional review fields contained null values; these were retained because they are not required for every review.

## 3. Gold Layer

The Gold layer contains analytical tables prepared for reporting.

Validation included:
- Checking row counts.
- Checking duplicate business keys.
- Checking null values.
- Validating order value calculations.
- Comparing product revenue between Silver and Gold.
- Checking for negative delivery durations.

### Business and transformation decisions

- `gold_sales` contains 98,199 orders. Canceled and unavailable orders are excluded, as are orders without order items.
- `gold_products` also excludes canceled and unavailable orders. `gold_delivery` keeps all orders.
- `gold_products` aggregates purchased quantities and revenue by product.
- `gold_delivery` retains orders even when delivery timestamps are missing. Consequently, some delivery metrics are null.

## 4. Pipeline Execution

All six notebooks completed successfully in the end-to-end Microsoft Fabric pipeline.

The validation process helps ensure that the resulting Gold tables are consistent and suitable for analytical use.
