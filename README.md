<div align="center">

# 🗃️ SQL Reference Guide

<img src="https://skillicons.dev/icons?i=mysql,postgres,sqlite,mongodb,dynamodb" width="260"/>

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/oracle/oracle-original.svg" width="60"/>



### A clean, practical reference for everyday SQL — from SELECT to window functions and indexing

![SQL](https://img.shields.io/badge/SQL-Queries-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Database](https://img.shields.io/badge/Database-Reference-00758F?style=for-the-badge&logo=mysql&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

</div>

---

## 📖 About

This repository is a hands-on reference for **SQL** — covering filtering and joins, grouping and aggregation, data modification, subqueries, CTEs, window functions, ranking, and indexing. Each command includes a short explanation of *what it does* and *why you'd use it*.

Useful for students, beginners writing their first queries, or anyone who needs a quick lookup instead of digging through database docs.

---

## 📑 Table of Contents

- [Selecting & Filtering Data](#-selecting--filtering-data)
- [Combining Tables with JOIN](#-combining-tables-with-join)
- [Grouping & Aggregating](#-grouping--aggregating)
- [Adding, Changing, Removing Data](#️-adding-changing-removing-data)
- [How a Query Actually Runs](#️-how-a-query-actually-runs)
- [Subqueries](#-subqueries)
- [CTEs — Common Table Expressions](#-ctes--common-table-expressions)
- [Window Functions](#-window-functions)
- [Ranking & Positional Functions](#-ranking--positional-functions)
- [Indexing & Query Performance](#-indexing--query-performance)
- [CASE, Sets & Full Syntax Reference](#-case-sets--full-syntax-reference)
- [Quick Reference Table](#-quick-reference-table)

---

## 🔎 Selecting & Filtering Data

### 1. Select specific columns
```sql
SELECT first_name, last_name FROM employees;

-- get everything
SELECT * FROM employees;

-- unique values only
SELECT DISTINCT department FROM employees;
```
Pulls only the columns you ask for. Use `*` to return every column, or `DISTINCT` to drop duplicate values.

### 2. Filter rows with WHERE
```sql
SELECT * FROM employees
WHERE department = 'Sales' AND salary > 50000;
```
Keeps only the rows that match the condition. Runs before any grouping or sorting happens.

| Operator | Meaning |
|---|---|
| `=` | equal to |
| `!=` or `<>` | not equal to |
| `>` / `<` | greater than / less than |
| `BETWEEN` | within a range |
| `IN (...)` | matches a list |
| `LIKE` | pattern match |
| `IS NULL` | empty value check |

### 3. Sort results with ORDER BY
```sql
SELECT name, age FROM users ORDER BY age DESC;

LIMIT 10;                  -- MySQL / PostgreSQL
TOP 10;                    -- SQL Server
FETCH FIRST 10 ROWS ONLY;  -- Oracle
```
Sorts the output. Default order is ascending (smallest to largest).

> 💡 **Tip:** Use `LIMIT 10` to cap how many rows come back.

---

## 🔗 Combining Tables with JOIN

### 4. Join two tables
```sql
SELECT orders.id, customers.name
FROM orders
JOIN customers ON orders.customer_id = customers.id;
```
Pulls related data from two tables at once by matching a shared column — usually an ID.

| Join Type | Behavior |
|---|---|
| **INNER JOIN** | Only rows that match in both tables |
| **LEFT JOIN** | All rows from the left table, matched where possible |
| **RIGHT JOIN** | All rows from the right table, matched where possible |
| **FULL OUTER JOIN** | Every row from both tables, matched or not |

### 5. Keep unmatched rows with LEFT JOIN
```sql
-- keep all customers, even with no orders
SELECT c.name, o.order_id
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id;
```
Returns every row from the left table, filling in `NULL` where there's no match on the right.

> 💡 **Tip:** Always alias your tables (`c`, `o`) once you join more than one — it keeps queries readable.

---

## 📊 Grouping & Aggregating

| Function | Returns |
|---|---|
| `COUNT(*)` | number of rows |
| `SUM(*)` | total of a numeric column |
| `AVG(*)` | average value |
| `MIN()` / `MAX()` | smallest / largest value |

### 6. Bucket rows with GROUP BY
```sql
SELECT department, COUNT(*) AS total_emp
FROM employees
GROUP BY department;
```
Groups rows that share a value, so aggregate functions calculate per-group instead of across the whole table.

### 7. Filter groups with HAVING
```sql
SELECT department, COUNT(*) AS total_emp
FROM employees
GROUP BY department
HAVING COUNT(*) > 10;
```
`WHERE` filters rows before grouping. `HAVING` filters groups after aggregation.

> 💡 **Tip:** Rule of thumb — filter rows with `WHERE`, filter groups or aggregates with `HAVING`.

---

## ✏️ Adding, Changing, Removing Data

### 8. Add new rows with INSERT
```sql
INSERT INTO employees (name, department, salary)
VALUES ('Asha', 'Marketing', 45000);
```
Adds a new row to the table with the specified column values.

### 9. Change existing rows with UPDATE
```sql
UPDATE employees SET salary = 55000 WHERE id = 12;
```
Always pair with `WHERE` — without it, every row in the table gets updated.

### 10. Remove rows with DELETE
```sql
DELETE FROM employees WHERE id = 12;
```
Same rule applies — `DELETE` without `WHERE` wipes the whole table.

### 11. Define structure with CREATE TABLE
```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(50),
    salary DECIMAL(10,2)
);
```
Creates a new table with the given columns and data types.

> ⚠️ **Caution:** Before running `UPDATE` or `DELETE` in production, run the same `WHERE` clause inside a `SELECT` first to confirm which rows are affected.

---

## ⚙️ How a Query Actually Runs

### 12. The real execution order
```
FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```
You write a query top to bottom, but the database executes it in a different order:

- **FROM / JOIN** — figures out which table(s) to pull data from and combines them
- **WHERE** — rows that don't match get thrown out, before any grouping happens
- **GROUP BY** — remaining rows are bucketed by the column(s) you specify
- **HAVING** — entire groups are filtered out based on aggregate conditions
- **SELECT** — only now does it decide which columns or expressions to return
- **ORDER BY** — the remaining result set gets sorted
- **LIMIT** — finally, the row count is capped

> 💡 **Tip:** This is why a column alias from `SELECT` never works inside `WHERE` — `WHERE` runs before `SELECT` even exists yet.

---

## 🪆 Subqueries

### 13. Scalar subquery — returns one value
```sql
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
A query nested inside another query — here, used to compare each row against a single computed value.

### 14. Subquery with IN / EXISTS
```sql
-- IN: customer ids that appear in orders
SELECT * FROM customers
WHERE id IN (SELECT customer_id FROM orders);

-- EXISTS: often faster on large tables
SELECT * FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.id
);
```
Both check for matching related rows in another table — `EXISTS` typically performs better at scale.

### 15. Correlated subquery
```sql
SELECT e.name, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(salary) FROM employees
    WHERE department = e.department
);
```
Runs once per outer row, referencing a column from that row — here, comparing each employee to their own department's average.

> 💡 **Tip:** A subquery answers a question once. If you find yourself repeating the same subquery, a CTE is usually cleaner.

---

## 🧩 CTEs — Common Table Expressions

### 16. Basic CTE syntax
```sql
WITH high_earners AS (
    SELECT * FROM employees WHERE salary > 80000
)
SELECT department, COUNT(*)
FROM high_earners
GROUP BY department;
```
Defines a named, temporary result set with `WITH` that you can reference later in the query like a table.

Why a CTE over a subquery:
- Readable top-to-bottom, instead of nested inside-out
- Can be referenced more than once in the same query
- Easy to build step-by-step, testing each piece

### 17. Multiple CTEs
```sql
WITH a AS (
    SELECT ...
),
b AS (
    SELECT ... FROM a
)
SELECT * FROM b;
```
Chains multiple named result sets together, each one able to reference the ones defined before it.

### 18. Recursive CTE — for hierarchies
```sql
WITH RECURSIVE org_chain AS (
    SELECT id, name, manager_id FROM employees
    WHERE manager_id IS NULL          -- anchor: top of chain
    UNION ALL
    SELECT e.id, e.name, e.manager_id
    FROM employees e
    JOIN org_chain o ON e.manager_id = o.id   -- recursive step
)
SELECT * FROM org_chain;
```
A CTE that references itself — used for org charts, category trees, or any parent-child structure.

> 💡 **Tip:** A recursive CTE always needs an anchor query (the base case) and a recursive query joined back to itself.

---

## 🪟 Window Functions

### 19. The anatomy of OVER()
```sql
FUNCTION() OVER (
    PARTITION BY column   -- splits rows into groups
    ORDER BY column        -- orders rows within each group
)
```
Calculates across a set of rows related to the current row — without collapsing them, the way `GROUP BY` does.

| GROUP BY | Window Function |
|---|---|
| Collapses rows into one per group | Keeps every original row |
| Can't see individual row detail | Shows detail and aggregate together |
| SELECT limited to grouped columns | SELECT any column, plus the window calc |

> 💡 **Tip:** `PARTITION BY` is the window-function version of `GROUP BY` — except rows aren't collapsed.

### 20. Department average alongside each employee
```sql
SELECT name, department, salary,
    AVG(salary) OVER (PARTITION BY department) AS dept_avg
FROM employees;
```
Shows each employee's row plus their department's average, side by side.

---

## 🏆 Ranking & Positional Functions

| Function | Behavior on Ties |
|---|---|
| `ROW_NUMBER()` | always unique, no ties — 1, 2, 3, 4 |
| `RANK()` | ties share a rank, then skips — 1, 2, 2, 4 |
| `DENSE_RANK()` | ties share a rank, no skip — 1, 2, 2, 3 |

### 21. Rank employees by salary, per department
```sql
SELECT name, department, salary,
    RANK() OVER (
        PARTITION BY department
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```
Assigns a rank within each department based on salary, highest first.

### 22. Look at neighboring rows with LAG() & LEAD()
```sql
SELECT order_date, amount,
    LAG(amount, 1) OVER (ORDER BY order_date) AS prev_amount,
    amount - LAG(amount, 1) OVER (ORDER BY order_date) AS change
FROM orders;
```
Pulls a value from a previous (`LAG`) or following (`LEAD`) row, without needing a self-join.

### 23. Top N per group
```sql
WITH ranked AS (
    SELECT *, ROW_NUMBER() OVER (
        PARTITION BY department ORDER BY salary DESC
    ) AS rn
    FROM employees
)
SELECT * FROM ranked WHERE rn <= 3;
```
A common pattern combining a CTE with `ROW_NUMBER()` to grab the top 3 (or N) rows per group.

---

## ⚡ Indexing & Query Performance

### 24. Create an index
```sql
CREATE INDEX idx_customer_email ON customers (email);

-- composite index, for queries filtering on both columns
CREATE INDEX idx_orders_cust_date ON orders (customer_id, order_date);
```
Builds a separate, sorted data structure that lets the database find rows without scanning the whole table.

Good candidates for an index:
- Columns used in `WHERE` clauses often
- Columns used to `JOIN` tables
- Columns in `ORDER BY` on large tables
- Foreign key columns

The tradeoff:
- ✅ Faster `SELECT` queries
- ⚠️ Slower `INSERT` / `UPDATE` / `DELETE` — every index has to update too
- ⚠️ Extra storage space used

### 25. See how the query runs with EXPLAIN
```sql
EXPLAIN SELECT * FROM orders WHERE customer_id = 42;
```
Shows whether the database used an index ("index scan") or read the whole table ("sequential / full table scan").

> ⚠️ **Caution:** An index only helps if the database actually uses it. Functions wrapped around an indexed column (e.g. `LOWER(email)`) usually stop the index from being used.

---

## 🧠 CASE, Sets & Full Syntax Reference

### 26. Conditional logic with CASE
```sql
SELECT name, salary,
    CASE
        WHEN salary >= 80000 THEN 'Senior'
        WHEN salary >= 50000 THEN 'Mid'
        ELSE 'Junior'
    END AS level
FROM employees;
```
Returns different values per row based on conditions — SQL's version of if/else.

| Operator | Behavior |
|---|---|
| `UNION` | combines, removes duplicates |
| `UNION ALL` | combines, keeps duplicates |
| `INTERSECT` | rows in both queries |
| `EXCEPT` | in first, not in second |

### 27. Handle NULLs with COALESCE
```sql
SELECT name,
    COALESCE(phone, 'N/A') AS phone
FROM customers;
```
Returns the first non-null value in the list — here, falling back to `'N/A'` when `phone` is empty.

### 28. The full SELECT statement, in writing order
```sql
SELECT column1, AGG_FUNC(column2)
FROM table_name
JOIN other_table ON table_name.id = other_table.id
WHERE condition
GROUP BY column1
HAVING aggregate_condition
ORDER BY column1 ASC | DESC
LIMIT n;
```
Every clause covered in this guide, assembled in the order you actually write them.

`DISTINCT` · `AS` · `AND` · `OR` · `NOT` · `IN` · `EXISTS` · `CASE` · `WHEN` · `COALESCE` · `WITH` · `OVER()` · `PARTITION BY` · `CREATE INDEX`

> 💡 **Tip:** You've gone from `SELECT` to window functions and indexing — that's the full range most data roles use day to day.

---

## ⚡ Quick Reference Table

| # | Command | Purpose |
|---|---------|---------|
| 1 | `SELECT col1, col2` | Choose specific columns |
| 2 | `WHERE` | Filter rows by condition |
| 3 | `ORDER BY ... LIMIT` | Sort and cap results |
| 4 | `JOIN ... ON` | Combine rows from two tables |
| 5 | `LEFT JOIN` | Keep all left-table rows, matched or not |
| 6 | `GROUP BY` | Bucket rows for aggregation |
| 7 | `HAVING` | Filter groups after aggregation |
| 8 | `INSERT INTO ... VALUES` | Add a new row |
| 9 | `UPDATE ... SET ... WHERE` | Modify existing rows |
| 10 | `DELETE FROM ... WHERE` | Remove rows |
| 11 | `CREATE TABLE` | Define a new table's structure |
| 12 | Execution order | FROM → WHERE → GROUP BY → SELECT → ORDER BY |
| 13 | Scalar subquery | Compare against one computed value |
| 14 | `IN` / `EXISTS` | Check for matches in another table |
| 15 | Correlated subquery | Re-evaluated per outer row |
| 16 | `WITH ... AS` | Define a named CTE |
| 17 | `WITH RECURSIVE` | Query hierarchical/parent-child data |
| 18 | `OVER (PARTITION BY ...)` | Window calc without collapsing rows |
| 19 | `RANK()` / `DENSE_RANK()` | Rank rows, with or without skips |
| 20 | `LAG()` / `LEAD()` | Read neighboring row values |
| 21 | `ROW_NUMBER()` + CTE | Get top N rows per group |
| 22 | `CREATE INDEX` | Speed up lookups on a column |
| 23 | `EXPLAIN` | See whether an index was used |
| 24 | `CASE WHEN ... END` | Conditional logic in a query |
| 25 | `UNION` / `INTERSECT` / `EXCEPT` | Combine or compare result sets |
| 26 | `COALESCE` | Fall back when a value is NULL |

---

<div align="center">

### 🤝 Contributing

Found an issue or want to add more queries? Pull requests are welcome!

**⭐ If this helped you, consider starring the repo!**

</div>
