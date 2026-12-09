# Retail Analytics Pipeline — PySpark, Databricks and SQL

## Overview
A retail data engineering project organized around the Medallion Architecture. The intended flow moves source retail data through Bronze, Silver, and Gold layers to produce analytics-ready datasets.

## Architecture
| Layer | Purpose |
|---|---|
| Bronze | Ingest raw CSV data and persist it as Delta tables. |
| Silver | Clean and transform data types and prepare consistent datasets. |
| Gold | Build business-facing analytical tables. |

## Gold datasets
- `daily_sales` — daily revenue, order counts, and average order value.
- `sales_by_category` — sales performance by category.
- `top_products` — product sales performance.

## Source data
Customers, orders, order items, products, categories, and departments.

## Technologies
- Python and PySpark
- Databricks
- Delta Lake
- SQL
- Unity Catalog

## Running the notebook
Import the notebook into a Databricks workspace and review its input paths, catalog/schema names, and table destinations before execution.

## Project status
This README describes the intended architecture and outputs. Validate the notebook end-to-end in a clean workspace before treating the pipeline as production-ready or quoting performance/results.
