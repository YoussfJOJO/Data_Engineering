# Dataset Validation Prototype

## Overview
A Python prototype for validating CSV datasets against JSON schema metadata. The checks represented in the project include duplicate-row detection, column data-type comparisons, file checks, and null/missing-value checks.

## Data included
The repository contains sample customer, order, and product datasets with corresponding schema metadata.

## Technologies
- Python
- Pandas
- JSON
- CSV

## Important data note
The customer schema includes a `customer_password` field. Before sharing or publishing any customer dataset, confirm that all records are entirely synthetic and contain no real personal information or credentials. Do not use real customer passwords in a portfolio project.

## Current status and validation
Treat this as a learning prototype, not a verified validation framework. The current script requires repair and testing before execution; review its function indentation, environment-variable usage, file discovery, schema-to-file matching, and dtype checks. No claim of successful test execution is made here.
