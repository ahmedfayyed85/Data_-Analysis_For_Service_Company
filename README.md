# Service Company Data Analysis

A data analysis project combining SQL data checks and a Power BI report for a service company. The project explores service revenue, hours, clients, departments, service types, and branch geography.

## Project Files

- `service.sql` — SQL Server queries for data quality checks, revenue validation, and an analysis view.
- `SERVICE_PROJECT.pbix` — Power BI report.
- `SQL Full Project (1)/DATA/Services_data.csv` — service transaction records.
- `SQL Full Project (1)/DATA/Branch_data.csv` — branch location lookup with country and region.

## Data Overview

The services file includes fields such as service ID, service type, client, hours, service date and time, hourly rate, total revenue, branch ID, department, and service description. The branch file maps branch IDs to countries and regions.

## Requirements

- Microsoft SQL Server or another SQL engine that supports the syntax used in `service.sql` (including `CONVERT` and `CREATE VIEW`).
- A SQL client such as SQL Server Management Studio (SSMS) or Azure Data Studio.
- Microsoft Power BI Desktop to open the `.pbix` report.

## Set Up the Data

1. Create or select a database in SQL Server.
2. Import `Services_data.csv` as a table named `service_data`.
3. Import `Branch_data.csv` as a table named `Branchw_data`.
4. Confirm that the imported column names match those used in `service.sql`. In particular, the branch file's `Branch ID` column may need to be renamed to `Branch_ID` (or the join in the SQL script adjusted).
5. Open `service.sql` in your SQL client and run the statements against the database containing these tables.

The script first checks for missing key fields, displays service records, and finds rows where `total_revenue` differs from `hours * hourly_rate`. It then creates `V_FACT_SERVICES_ANALYSIS`, joining services to branch country and region, and selects from the view.

## Open the Power BI Report

1. Open `SERVICE_PROJECT.pbix` in Power BI Desktop.
2. If prompted, configure the data source connection for your local SQL Server/database or the source used by the report.
3. Refresh the data if needed, then explore the report visuals and filters.

## Notes

- The SQL script uses SQL Server style naming and date conversion (`CONVERT(DATE, service_date, 103)`).
- The branch CSV headers contain spaces and differ in capitalization from the column identifiers in the SQL join. Check or rename the imported columns as described above before running the view creation statement.
- The SQL view uses a `LEFT JOIN`, so service records remain in the analysis view even if a matching branch record is missing.
