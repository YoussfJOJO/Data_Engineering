# Retail Data Processing with PySpark

## Overview
A Databricks project that processes retail datasets with PySpark and exports structured results in Parquet format.

## Data domains
- Customers
- Orders
- Products
- Order items

## Processing approach
- Read source CSV datasets into Spark DataFrames.
- Use a JSON metadata file to map column positions to column names.
- Apply Spark schema inference when reading source data.
- Perform DataFrame transformations and aggregations, including order counts by status.
- Export processed datasets to Parquet for downstream use.
- Organize source and output data using Databricks Unity Catalog Volumes.

## Technologies
- Python
- PySpark
- Databricks
- JSON
- Parquet
- Unity Catalog Volumes

## Running the project
Open the notebook in a Databricks workspace and update the source and destination Volume paths to match your workspace. The project depends on Databricks-specific storage configuration and is not a standalone local script.
