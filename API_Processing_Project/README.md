# API Data Processing with Python and Databricks

## Overview
This project extracts data from six public DummyJSON endpoints, prepares the JSON responses for analytics, and loads the resulting datasets into Databricks as Delta tables.

## Data sources
- Products
- Users
- Carts
- Posts
- Comments
- Todos

The source API is [DummyJSON](https://dummyjson.com/).

## Workflow
1. Send HTTP GET requests to the endpoints using Python's `requests` library.
2. Convert the JSON responses into tabular DataFrames.
3. Flatten nested objects and separate list-valued attributes into related child datasets.
4. Retain parent identifiers in child datasets to preserve relationships.
5. Load the prepared datasets into Databricks as Delta tables.
6. Compare source and destination row counts as a basic load check.

## Technologies
- Python
- Requests
- Pandas
- Databricks
- Delta Lake

## Notes
The notebook is the implementation reference. Workspace paths, catalog/schema names, and credentials are environment-specific and must be configured in your own Databricks workspace. No credentials should be committed to this repository.
