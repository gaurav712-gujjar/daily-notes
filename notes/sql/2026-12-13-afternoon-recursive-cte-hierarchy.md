# Recursive CTE Hierarchy

**Category:** SQL  
**Date:** 2026-12-13 (afternoon)

---

# Recursive CTE for Hierarchical Data

A **Recursive Common Table Expression (CTE)** lets a query reference its own result set, enabling traversal of self‑referencing tables such as org charts, file systems, or bill‑of‑materials. The CTE is defined in two parts:  

1. **Anchor** – selects the root rows.  
2. **Recursive** – joins the CTE back to the base table to fetch the next level, repeating until no new rows appear.

**Why use it?**  
- Retrieves an entire hierarchy with a single statement, avoiding procedural loops.  
- Works across major RDBMS (SQL Server, PostgreSQL, Oracle, MySQL 8+).  
- Enables depth‑first or breadth‑first traversals, path concatenation, and level calculations useful for reporting, access control, or cascading deletes.

### Example: Employee manager hierarchy

```sql
-- Employees table: id, name, manager_id (self‑reference)
WITH RECURSIVE emp_hierarchy AS (
    -- Anchor: top‑level managers (no manager_id)
    SELECT id,
           name,
           manager_id,
           1 AS lvl,
           CAST(name AS VARCHAR(200)) AS path
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive step: attach direct reports
    SELECT e.id,
           e.name,
           e.manager_id,
           h.lvl + 1,
           CONCAT(h.path, ' > ', e.name)
    FROM employees e
    JOIN emp_hierarchy h ON e.manager_id = h.id
)
SELECT * FROM emp_hierarchy
ORDER BY path;
```

The query returns every employee, their depth (`lvl`), and a readable chain (`path`) from the top manager down to each individual.

---
