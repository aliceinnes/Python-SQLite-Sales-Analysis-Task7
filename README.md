# Task 7: Python and SQL Analysis

This project uses Python to perform a basic sales analysis on a small SQLite database.

## Process
1.  **Create Database:** A Python script was used to create a new SQLite database named `sales_data.db`.
2.  **Populate Data:** The script created a `sales` table and inserted sample data (products, quantities, prices).
3.  **Run SQL Query:** A second script connected to the database and ran a SQL query to `GROUP BY` product and `SUM` the quantity and revenue.
4.  **Load to Pandas:** The SQL query results were loaded into a pandas DataFrame.
5.  **Visualize:** The results were displayed using a `print()` statement and a simple bar chart created with `matplotlib`/`pandas`.
6.  **Deliverables:** The final notebook, the database, and the output chart (`sales_chart.png`) are included in this repository.