# Task 3 (task 33): SQL Challenge E-Commerce Analysis — Interview Questions & Answers

---

## 1. What is the difference between `WHERE` and `HAVING`?

Both filter data, but at different stages of query execution:

- **`WHERE`** filters **individual rows before** `GROUP BY` and aggregation; it cannot use `SUM()`, `COUNT()`, or `AVG()`.
- **`HAVING`** filters **grouped results after** `GROUP BY` has been applied (e.g., `HAVING COUNT(oi.order_item_id) >= 10`).

---

## 2. What are the different types of joins?

- **`INNER JOIN`**: Matching rows from both tables only (e.g., `customers JOIN orders USING (customer_id)`).
- **`LEFT JOIN`**: All left rows + matched right rows (`NULL` if unmatched) — used for zero-order customers and lead conversion (`leads_qualified LEFT JOIN leads_closed`).
- **`RIGHT JOIN`**: All right rows + matched left rows (`NULL` if unmatched; native in SQLite 3.39+) — used to spot unsold products.
- **`FULL OUTER JOIN`**: All rows from both tables.
- **`CROSS JOIN`**: Cartesian product of both tables.
- **`SELF JOIN`**: Table joined to itself — used in our **Product Affinity** query (`order_items oi1 JOIN order_items oi2 ON oi1.order_id = oi2.order_id AND oi1.product_id < oi2.product_id`).

---

## 3. How do you calculate Average Revenue Per User (ARPU) in SQL?

Aggregate delivered `payment_value` by `customer_unique_id` in a derived table, then divide by paying users (or all unique users):

```sql
SELECT
    ROUND(SUM(total_spend), 2) AS total_delivered_revenue,
    COUNT(customer_unique_id) AS paying_unique_users,
    (SELECT COUNT(DISTINCT customer_unique_id) FROM customers) AS total_unique_users,
    ROUND(AVG(total_spend), 2) AS arpu_paying_users,
    ROUND(SUM(total_spend) / (SELECT COUNT(DISTINCT customer_unique_id) FROM customers), 2) AS arpu_all_users
FROM (
    SELECT c.customer_unique_id, SUM(p.payment_value) AS total_spend
    FROM customers c
    INNER JOIN orders o         USING (customer_id)
    INNER JOIN order_payments p USING (order_id)
    WHERE o.order_status = 'delivered'
    GROUP BY c.customer_unique_id
);
```

Our database shows **R$ 37,052.25** delivered revenue across **44 paying unique users** (50 total unique), yielding **R$ 842.10** ARPU (paying) and **R$ 741.04** (all users).

---

## 4. What are subqueries?

A **subquery** is a `SELECT` statement nested inside another query (`SELECT`, `FROM`, `WHERE`, or `HAVING`):
- **Scalar subquery**: Single value (e.g., `(SELECT COUNT(*) FROM orders)` for share percentages).
- **Multi-row subquery**: Multiple rows with `IN` / `EXISTS`.
- **Derived table**: Temporary inline table inside `FROM` (used in `Q08a` order price stats and `Q08b` ARPU/CLV).
- **Correlated subquery**: References outer-query columns and runs per outer row.

---

## 5. How do you optimize a SQL query?

1. **Create targeted indexes** on `WHERE`, `JOIN`, and `ORDER BY` columns (e.g., `idx_orders_status_purchase(order_status, order_purchase_timestamp)`).
2. **Verify with `EXPLAIN QUERY PLAN`** to replace `SCAN` + `USE TEMP B-TREE FOR ORDER BY` with index `SEARCH`.
3. **Avoid `SELECT *`** — select only required columns.
4. **Filter early** with `WHERE` and avoid wrapping indexed columns in functions.
5. **Replace slow correlated subqueries** with `JOIN`s or `EXISTS`.

---

## 6. What is a view in SQL?

A **view** is a saved virtual table defined by a `SELECT` query (e.g., `v_order_analytics`). It computes results dynamically without duplicating storage, improving **reusability, readability, security, and maintainability**.

---

## 7. How would you handle NULL values in SQL?

- **Filter with `IS NULL` / `IS NOT NULL`** (never `= NULL`).
- **Substitute defaults with `COALESCE()`**: e.g., `COALESCE(origin, 'unknown')` in lead conversion and `COALESCE(customer_state, 'Unknown')` in city/state analysis.
- **Remember aggregate rules**: `COUNT(*)` includes `NULL`s; `COUNT(col)`, `SUM(col)`, and `AVG(col)` ignore `NULL`s.
- **Use `NOT NULL` constraints** in table schemas where missing values are invalid.
