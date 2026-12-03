# Cross Apply Operator

**Category:** SQL  
**Date:** 2026-12-03 (afternoon)

---

# CROSS APPLY and OUTER APPLY

`CROSS APPLY` and `OUTER APPLY` are table‑valued operators that let a row from the left‑hand table invoke a table‑valued function (or a subquery) for each row, returning the function’s result set.  

* **CROSS APPLY** behaves like an inner join: only rows where the right‑hand expression produces at least one row are kept.  
* **OUTER APPLY** mimics a left outer join: rows from the left side are preserved even if the right side returns no rows (NULL‑filled columns).

These operators are especially handy when the right‑hand side depends on columns from the left side, something a regular join cannot express. Common scenarios include:
- Expanding JSON or XML columns into relational rows.
- Implementing row‑wise top‑N queries (`SELECT TOP 3 … FROM … ORDER BY …` per customer).
- Invoking user‑defined table‑valued functions that need parameters from each outer row.

```sql
-- Find the three most recent orders for each customer
SELECT c.CustomerID, o.OrderID, o.OrderDate
FROM dbo.Customers AS c
CROSS APPLY (
    SELECT TOP (3) OrderID, OrderDate
    FROM dbo.Orders AS o
    WHERE o.CustomerID = c.CustomerID
    ORDER BY o.OrderDate DESC
) AS o;
```

If we wanted to keep customers without orders, replace `CROSS APPLY` with `OUTER APPLY`. This yields NULLs for the order columns while still listing every customer.

**When to use:** Choose `APPLY` when the right‑hand query must be evaluated per left‑hand row, offering clearer intent and often better performance than correlated subqueries.
