# Credit Card Financial Dashboard

This project contains credit card transaction and customer data, SQL scripts, and supporting reports for building a Power BI dashboard.

## Files included
- Credit Card Financial Dashboard-Customer.pdf
- Credit Card Financial Dashboard-Transaction.pdf
- Credit Card Financial Weekly Dashboard Report.pdf
- SQL Query - Financial Dashboard Data.sql
- cc_add.csv
- credit_card.csv
- cust_add.csv
- customer.csv

## What was updated
- Improved project documentation for easier setup.
- Updated the SQL import instructions to use portable psql commands.
- Added clearer notes for loading CSV files from the project folder.

## Quick start
1. Create a PostgreSQL database.
2. Open the SQL script in psql.
3. Run the table creation statements.
4. Import the CSV files from the same folder where the SQL script and CSV files are located.

## Import notes
- Use psql from the project folder so relative paths work correctly.
- If date values cause errors, run:
  ```sql
  SET datestyle TO 'ISO, DMY';
  ```

## Purpose
This dataset can be used to build analytical dashboards showing customer behavior, card usage, transaction trends, and financial performance.
