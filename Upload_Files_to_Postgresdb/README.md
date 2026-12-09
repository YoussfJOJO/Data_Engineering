# CSV to PostgreSQL Loader

## Overview
A Python project intended to load chunked CSV data into PostgreSQL using Pandas and SQLAlchemy. Dataset column names are described in a JSON schema file, and connection settings are supplied through environment variables.

## Configuration
Create a local `.env` file based on [`.env.example`](.env.example) and configure:

- `SRC_DIR` — directory containing the source datasets and schema metadata expected by the script.
- `DB_HOST` — PostgreSQL host.
- `DB_PORT` — PostgreSQL port.
- `DB_NAME` — target database.
- `DB_USER` — database role.
- `DB_PASS` — database password.

Never commit the real `.env` file or share database credentials.

## Technologies
- Python
- Pandas
- SQLAlchemy
- PostgreSQL
- python-dotenv

## Current status and validation
The repository contains the loader script and sample order data. The current script needs a code review and execution test before it can be described as a working end-to-end pipeline. In particular, verify source-file discovery, schema/dataset naming, target table naming, chunk loading, and error handling. The README does not claim that the current implementation has passed an end-to-end test.
