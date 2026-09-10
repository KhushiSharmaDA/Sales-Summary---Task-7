# Product Sales Summary (SQLite + Python)

Sales summary analysis using SQL inside Python to aggregate product-wise quantity and revenue from transaction-level data.

## Objective

Identify total quantity sold and total revenue per product by aggregating transaction-level sales data, then visualize the results for quick business insights.

## Tools & Technologies

- Python
- SQLite (`sqlite3`)
- Pandas
- Matplotlib
- Jupyter Notebook

## What This Project Does

1. Creates a SQLite database and a `sales` table
2. Inserts sample sales transaction data
3. Runs a SQL query with `SUM()` and `GROUP BY` to calculate:
   - Total quantity sold per product
   - Total revenue per product
4. Loads the SQL results into a pandas DataFrame
5. Visualizes product-wise sales with a bar chart

## Example Query

```sql
SELECT
    product,
    SUM(quantity) AS total_quantity,
    SUM(quantity * price) AS total_revenue
FROM sales
GROUP BY product
```

## Key Learning Outcomes

- Writing and executing SQL queries inside Python
- Aggregating transactional data for business analysis
- Integrating a database directly with pandas (`pd.read_sql_query`)
- Building basic visualizations for decision-making

## Files

- `sales_task.ipynb` — full notebook (creates DB, runs query, plots chart)
- `sales_task.pdf` — rendered PDF version of the notebook

## How to Run

```bash
pip install pandas matplotlib
jupyter notebook sales_task.ipynb
```
Runs end-to-end — no external data file needed, the notebook creates its own sample database.
