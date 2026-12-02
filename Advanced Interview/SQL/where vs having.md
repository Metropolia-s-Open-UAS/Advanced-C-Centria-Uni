# Difference Between WHERE and HAVING

## 1. The Short Answer

- **`WHERE`** filters **individual rows** *before* grouping.
- **`HAVING`** filters **groups** *after* grouping and aggregation.

> **In one line**: `WHERE` filters rows; `HAVING` filters groups. You can't use aggregate functions in `WHERE` — that's what `HAVING` is for.

---

## 2. Side-by-Side Comparison

| Aspect | `WHERE` | `HAVING` |
|---|---|---|
| **Filters** | Individual **rows** | **Groups** (aggregate results) |
| **Runs** | **Before** `GROUP BY` | **After** `GROUP BY` |
| **Aggregate functions?** | ❌ Not allowed (`SUM`, `COUNT`, …) | ✅ Allowed |
| **Requires `GROUP BY`?** | ❌ No | ⚠️ Usually yes (without it, the whole result is one group) |
| **Operates on** | Raw column values | Aggregated values |
| **Performance** | ✅ Cheaper — reduces rows early | ❌ More expensive — rows already grouped |
| **Aliases from `SELECT`?** | ❌ No (not computed yet) | ⚠️ Some databases allow it |

---

## 3. The Execution Order (Why It Matters)

```
1. FROM / JOIN     ← get the rows
2. WHERE           ← filter ROWS          ← WHERE runs here
3. GROUP BY        ← group rows
4. HAVING          ← filter GROUPS        ← HAVING runs here
5. SELECT          ← compute columns/aggregates
6. ORDER BY        ← sort
7. LIMIT / TOP     ← limit
```

> `WHERE` runs at step 2 (before grouping), `HAVING` at step 4 (after grouping). This is why `WHERE` **cannot** see aggregates — they don't exist yet.

---

## 4. Code Examples

### a) `WHERE` — filter rows before grouping

```sql
SELECT CustomerId, SUM(Total) AS TotalSpent
FROM Orders
WHERE Status = 'Completed'          -- only completed orders are considered
GROUP BY CustomerId;
```

Here, `WHERE` removes non-completed orders **before** they're summed.

---

### b) `HAVING` — filter groups after aggregation

```sql
SELECT CustomerId, SUM(Total) AS TotalSpent
FROM Orders
GROUP BY CustomerId
HAVING SUM(Total) > 500;            -- only customers who spent > 500
```

Here, `HAVING` removes **groups** whose total doesn't exceed 500.

---

### c) Both together — the common pattern

```sql
SELECT CustomerId,
       COUNT(*)   AS OrderCount,
       SUM(Total) AS TotalSpent
FROM Orders
WHERE Status = 'Completed'          -- 1. filter rows
GROUP BY CustomerId                 -- 2. group
HAVING SUM(Total) > 500             -- 3. filter groups
ORDER BY TotalSpent DESC;           -- 4. sort
```

**Read it as**: *"Among completed orders, group by customer, and keep only customers who spent more than 500."*

---

## 5. What Fails and Why

### ❌ Aggregate in `WHERE`

```sql
SELECT CustomerId, SUM(Total)
FROM Orders
WHERE SUM(Total) > 500              -- 💥 ERROR: aggregates not allowed in WHERE
GROUP BY CustomerId;
```

**Why**: `WHERE` runs **before** `GROUP BY` — the sum doesn't exist yet.

**Fix**: use `HAVING`.

```sql
SELECT CustomerId, SUM(Total)
FROM Orders
GROUP BY CustomerId
HAVING SUM(Total) > 500;            -- ✅
```

---

### ❌ Non-aggregated column in `HAVING`

```sql
SELECT CustomerId, SUM(Total)
FROM Orders
GROUP BY CustomerId
HAVING Status = 'Completed';        -- 💥 ERROR (usually): Status isn't grouped or aggregated
```

**Why**: `HAVING` operates on groups — `Status` isn't part of the grouping key or an aggregate.

**Fix**: move it to `WHERE`.

```sql
SELECT CustomerId, SUM(Total)
FROM Orders
WHERE Status = 'Completed'          -- ✅ filter rows first
GROUP BY CustomerId;
```

---

## 6. When to Use Which — Decision Guide

| You want to filter… | Use |
|---|---|
| A raw column value (`Status = 'Completed'`) | **`WHERE`** |
| A date range on individual rows (`OrderDate > '2024-01-01'`) | **`WHERE`** |
| A non-aggregated column | **`WHERE`** |
| An aggregate (`SUM(Total) > 500`) | **`HAVING`** |
| A count (`COUNT(*) > 3`) | **`HAVING`** |
| An average (`AVG(Price) < 100`) | **`HAVING`** |
| Both row-level and group-level conditions | **Both** — `WHERE` for rows, `HAVING` for groups |

> **Performance tip**: put as much filtering as possible in **`WHERE`** — it reduces the number of rows that need to be grouped, making the query faster.

---

## 7. `HAVING` Without `GROUP BY`

`HAVING` can be used without `GROUP BY` — in that case, the **entire result set is one group**:

```sql
SELECT SUM(Total) AS GrandTotal
FROM Orders
HAVING SUM(Total) > 10000;          -- returns the row only if grand total > 10000
```

> Rarely useful, but valid. Without `GROUP BY`, there's only one group (all rows), so `HAVING` filters whether that single group is returned.

---

## 8. Aliases in `HAVING` / `ORDER BY`

| Clause | Can use `SELECT` alias? |
|---|---|
| **`WHERE`** | ❌ No — alias not computed yet |
| **`GROUP BY`** | ⚠️ Some databases allow it |
| **`HAVING`** | ⚠️ Some databases allow it (SQL Server: no; MySQL/PostgreSQL: yes) |
| **`ORDER BY`** | ✅ Yes — alias is computed by then |

```sql
SELECT CustomerId, SUM(Total) AS TotalSpent
FROM Orders
GROUP BY CustomerId
HAVING SUM(Total) > 500             -- ✅ portable — repeat the expression
-- HAVING TotalSpent > 500          -- ⚠️ works in MySQL/PostgreSQL, not SQL Server
ORDER BY TotalSpent DESC;           -- ✅ alias allowed
```

> For **portability**, repeat the aggregate expression in `HAVING` rather than relying on the alias.

---

## 9. Quick Summary

> **`WHERE`** = filters **rows** *before* `GROUP BY` — no aggregates allowed.
> **`HAVING`** = filters **groups** *after* `GROUP BY` — aggregates required/allowed.
> **Execution order**: `FROM` → **`WHERE`** → `GROUP BY` → **`HAVING`** → `SELECT` → `ORDER BY` → `LIMIT`.
> **Rule of thumb**: row-level conditions → `WHERE`; group-level (aggregate) conditions → `HAVING`. Use both when you have both kinds of conditions, and push as much as possible into `WHERE` for performance.
