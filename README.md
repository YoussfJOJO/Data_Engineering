# Data Engineering Portfolio

A collection of hands-on projects exploring data ingestion, processing, validation, storage, and analytics using Python, SQL, PostgreSQL, PySpark, and Databricks.

## Projects

| Project | Focus | Technologies |
|---|---|---|
| [API Processing Project](./API_Processing_Project/) | Extracting data from APIs and processing it for downstream use. | Python, REST APIs, Databricks |
| [Find CSV Files Project](./Find_csv_files_Porject/) | Working with file discovery and local data ingestion. | Python |
| [Retail Data Processing Pipeline](./Retail%20Data%20Processing%20Pipeline%20%7C%20PySpark%20%26%20Databricks/) | Processing retail data and exporting it in a columnar format. | PySpark, Parquet |
| [Retail Pipeline — Medallion Architecture](./Retail%20Pipeline%20%7C%20PySpark%2C%20Databricks%20%26%20SQL/) | Exploring a Bronze, Silver, and Gold data-layer design for retail analytics. | PySpark, Databricks, SQL |
| [Upload Files to PostgreSQL](./Upload_Files_to_Postgresdb/) | Loading local files into a PostgreSQL database in batches. | Python, PostgreSQL |
| [Validate Data Project](./Validate_Data_Project/) | Practicing data-quality checks and schema-based validation. | Python |

## Repository structure

Each project lives in its own directory. Open the project folder for its scripts, notebooks, sample inputs, and project-specific notes.

## Getting started

1. Clone the repository.
2. Open the folder for the project you want to run.
3. Create and activate a Python virtual environment.
4. Install the dependencies required by that project.
5. Configure credentials and connection details through environment variables. Do not commit real credentials or local `.env` files.

For projects that use environment variables, create a local `.env` file based on the relevant `.env.example` file when provided.

## Security

- Keep credentials, API keys, database passwords, and local environment files out of version control.
- Use least-privilege database accounts for development.
- If a credential has ever been committed to a public repository, rotate it. Removing the file in a later commit does not erase it from Git history.

## Notes

These are learning and portfolio projects. Their implementation, dependencies, and setup requirements may differ; review each project before running it.
