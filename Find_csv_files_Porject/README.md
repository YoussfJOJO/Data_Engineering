# CSV File Discovery Utility

## Overview
A small Python utility that searches a configured base directory for CSV files.

## Configuration
Set the `src_base_dir` environment variable to the directory that should be searched. Keep machine-specific paths out of source control.

## Implementation
The script is located at `Find_csv_project/find_csv.py`.

## Technologies
- Python
- Environment variables
- File-system path handling

## Notes
This is a focused utility rather than a full ETL pipeline. Review the script's directory traversal behavior and add tests for nested folders, empty directories, and non-CSV files before relying on it in a production workflow.
