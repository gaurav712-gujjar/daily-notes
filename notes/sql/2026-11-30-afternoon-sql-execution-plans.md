# SQL Execution Plans

**Category:** SQL  
**Date:** 2026-11-30 (afternoon)

---

# SQL Execution Plans

An **execution plan** (also called a query plan) is the roadmap the database engine follows to retrieve, join, sort, and return data for a given SQL statement. The optimizer evaluates many possible strategies—different join orders, index usage, and access methods—and selects the one it estimates to be cheapest based on statistics. The plan can be inspected with `EXPLAIN` (or `EXPLAIN ANALYZE` in PostgreSQL) which returns a tree of operations, their estimated costs, row counts, and whether indexes are used.

**Why it matters**  
- **Performance tuning** – Spotting full‑table scans, missing indexes, or costly sorts helps you rewrite queries or add indexes.  
- **Capacity planning** – Understanding I/O and CPU demands guides hardware provisioning.  
- **Debugging** – When a query returns unexpected results or hangs, the plan shows where the engine spends time.

**Example (PostgreSQL)**  

```sql
-- Show the estimated plan
EXPLAIN
SELECT o.id, c.name
FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE o.order_date >= '2024-01-01';

-- Show the actual runtime statistics
EXPLAIN ANALYZE
SELECT o.id, c.name
FROM orders o
JOIN customers c ON o.customer_id = c.id
WHERE o.order_date >= '2024-01-01';
```

The output lists nodes such as `Hash Join`, `Index Scan`, and their costs (e.g., `cost=0.00..12.34`). By comparing estimated vs. actual rows you can detect stale statistics and trigger `ANALYZE` to refresh them.

---
