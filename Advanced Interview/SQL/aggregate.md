# Aggregate Functions in SQL (and LINQ)

## 1. The Short Answer

**Aggregate functions** perform a calculation on a **set of rows** and return a **single value**. Instead of returning every row, they **collapse** many rows into one summary result — counts, totals, averages, extremes.

```sql
SELECT COUNT(*)   AS TotalOrders,
       SUM(Total) AS Revenue,
       AVG(Total) AS AvgOrder,
       MIN(Total) AS Smallest,
       MAX(Total) AS Largest
FROM Orders;
```

> **In one line**: Aggregate functions answer *"how many / how much / what's the average / what's the min or max"* across many rows.

---

## 2. The Standard Aggregate Functions

| Function | Returns | Ignores `NULL`? | Example |
|---|---|---|---|
| **`COUNT(*)`** | Number of **rows** | ❌ Counts all rows | `COUNT(*)` → 100 |
| **`COUNT(column)`** | Number of **non-NULL** values | ✅ Yes | `COUNT(Email)` → 87 |
| **`COUNT(DISTINCT column)`** | Number of **unique non-NULL** values | ✅ Yes | `COUNT(DISTINCT Country)` → 5 |
| **`SUM(column)`** | Total of numeric values | ✅ Yes | `SUM(Total)` → 12,450.00 |
| **`AVG(column)`** | Average of numeric values | ✅ Yes | `AVG(Total)` → 124.50 |
| **`MIN(column)`** | Smallest value | ✅ Yes | `MIN(Total)` → 9.99 |
| **`MAX(column)`** | Largest value | ✅ Yes | `MAX(Total)` → 999.00 |

### Important `NULL` behavior

```sql
-- Table: [10, 20, NULL, 30]
SELECT COUNT(*)          -- 4  (counts rows)
     , COUNT(value)      -- 3  (ignores NULL)
     , SUM(value)        -- 60 (ignores NULL)
     , AVG(value)        -- 20 (60 / 3 — ignores NULL, NOT 60/4!)
     , MIN(value)        -- 10
     , MAX(value)        -- 30
FROM t;
```

> **Gotcha**: `AVG` divides by the count of **non-NULL** values — a single `NULL` changes the denominator. Use `COALESCE(value, 0)` if `NULL` should count as zero.

---

## 3. Aggregate Functions with `GROUP BY`

Aggregates become truly powerful when combined with `GROUP BY` — computing a summary **per group**.

```sql
SELECT CustomerId,
       COUNT(*)   AS OrderCount,
       SUM(Total) AS TotalSpent,
       AVG(Total) AS AvgOrder,
       MAX(Total) AS BiggestOrder
FROM Orders
GROUP BY CustomerId;
```

**Result** — one row **per customer**:

| CustomerId | OrderCount | TotalSpent | AvgOrder | BiggestOrder |
|---|---|---|---|---|
| 1 | 5 | 620.00 | 124.00 | 300.00 |
| 2 | 2 | 89.98 | 44.99 | 49.99 |
| 3 | 1 | 15.00 | 15.00 | 15.00 |

> **Rule**: every column in `SELECT` must be either **aggregated** or **listed in `GROUP BY`**. Otherwise the query is invalid (or returns arbitrary values in MySQL).

---

## 4. Aggregate Functions with `HAVING`

`WHERE` filters **rows before** grouping; `HAVING` filters **groups after** aggregation.

```sql
SELECT CustomerId, SUM(Total) AS TotalSpent
FROM Orders
WHERE Status = 'Completed'          -- filter rows first
GROUP BY CustomerId
HAVING SUM(Total) > 500;            -- filter groups after
```

| Clause | Filters | Runs |
|---|---|---|
| **`WHERE`** | Individual rows | Before `GROUP BY` |
| **`HAVING`** | Groups (aggregate results) | After `GROUP BY` |

> You **cannot** use aggregate functions in `WHERE` — use `HAVING`.

---

## 5. Execution Order (Why It Matters)

SQL clauses run in this logical order:

```
1. FROM / JOIN     ← get the rows
2. WHERE           ← filter rows
3. GROUP BY        ← group rows
4. HAVING          ← filter groups
5. SELECT          ← compute columns/aggregates
6. ORDER BY        ← sort
7. LIMIT / TOP     ← limit
```

> This is why `WHERE` can't see aggregates (step 2 < step 3) but `HAVING` can (step 4 > step 3), and why `ORDER BY` can use `SELECT` aliases.

---

## 6. Other Useful Aggregates (Vendor-Specific)

| Function | Purpose | Support |
|---|---|---|
| **`STRING_AGG(col, ',')`** | Concatenate strings | SQL Server 2017+, PostgreSQL |
| **`GROUP_CONCAT(col)`** | Concatenate strings | MySQL |
| **`ARRAY_AGG(col)`** | Collect into an array | PostgreSQL |
| **`STDDEV(col)`** | Standard deviation | Most databases |
| **`VAR(col)`** | Variance | Most databases |
| **`MEDIAN(col)`** | Median | Some (PostgreSQL via `PERCENTILE_CONT`) |
| **`COUNT(*) FILTER (WHERE ...)`** | Conditional count | PostgreSQL (standard SQL) |
| **`SUM(CASE WHEN ... THEN 1 ELSE 0 END)`** | Conditional count (portable) | All |

```sql
-- Conditional aggregation: count per status in one row
SELECT
    COUNT(*)                                          AS Total,
    SUM(CASE WHEN Status = 'Completed' THEN 1 ELSE 0 END) AS Completed,
    SUM(CASE WHEN Status = 'Pending'   THEN 1 ELSE 0 END) AS Pending
FROM Orders;
```

> Conditional aggregation (the `SUM(CASE ...)` pattern) is a **portable** way to pivot counts — works on every database.

---

## 7. Aggregate Functions in LINQ (C#)

LINQ provides the same aggregates as **extension methods**:

| SQL | LINQ |
|---|---|
| `COUNT(*)` | `list.Count()` |
| `COUNT(x)` | `list.Count(x => x != null)` |
| `COUNT(DISTINCT x)` | `list.Select(x => x.Prop).Distinct().Count()` |
| `SUM(x)` | `list.Sum(x => x.Amount)` |
| `AVG(x)` | `list.Average(x => x.Amount)` |
| `MIN(x)` | `list.Min(x => x.Amount)` / `list.MinBy(x => x.Amount)` |
| `MAX(x)` | `list.Max(x => x.Amount)` / `list.MaxBy(x => x.Amount)` |
| `GROUP BY` + aggregates | `list.GroupBy(x => x.CustomerId).Select(g => new { g.Key, Total = g.Sum(x => x.Amount) })` |
| `HAVING` | `.Where(g => g.Sum(...) > 500)` **after** `GroupBy` |

### Example — group + aggregate + having

```csharp
var report = orders
    .Where(o => o.Status == "Completed")          // WHERE
    .GroupBy(o => o.CustomerId)                    // GROUP BY
    .Where(g => g.Sum(o => o.Total) > 500)         // HAVING
    .Select(g => new
    {
        CustomerId = g.Key,
        OrderCount = g.Count(),
        TotalSpent = g.Sum(o => o.Total),
        AvgOrder   = g.Average(o => o.Total),
        Biggest    = g.Max(o => o.Total)
    })
    .OrderByDescending(x => x.TotalSpent)          // ORDER BY
    .ToList();
```

> **Note**: `MinBy`/`MaxBy` (.NET 6+) return the **element** with the min/max key, not the key itself — very handy.

---

## 8. Common Pitfalls

| Pitfall | Explanation | Fix |
|---|---|---|
| **`COUNT(*)` vs `COUNT(col)`** | `COUNT(*)` counts rows; `COUNT(col)` skips NULLs | Choose deliberately |
| **`AVG` ignores NULLs** | Denominator is non-NULL count | `AVG(COALESCE(col, 0))` if NULL = 0 |
| **Aggregate in `WHERE`** | Invalid — aggregates not available yet | Use `HAVING` |
| **Non-aggregated column in `SELECT`** | Invalid without `GROUP BY` | Add to `GROUP BY` or aggregate |
| **`SUM` of no rows** | Returns `NULL`, not `0` | `COALESCE(SUM(x), 0)` |
| **`COUNT` of no rows** | Returns `0` (safe) | — |
| **`MAX`/`MIN` on strings** | Lexicographic, not numeric | Cast or use proper types |
| **Fan-out from JOINs** | Joining one-to-many inflates `SUM`/`COUNT` | Aggregate before joining, or use `DISTINCT` |
| **Integer division in `AVG`** | `AVG(int)` may truncate | Cast to decimal: `AVG(CAST(x AS decimal))` |

### The `SUM` of empty set trap

```sql
-- ❌ Returns NULL when no rows match
SELECT SUM(Total) FROM Orders WHERE CustomerId = 999;

-- ✅ Returns 0
SELECT COALESCE(SUM(Total), 0) FROM Orders WHERE CustomerId = 999;
```

### The JOIN fan-out trap

```sql
-- ❌ SUM inflated: each order is counted once per order-item
SELECT SUM(o.Total)
FROM Orders o
JOIN OrderItems i ON o.Id = i.OrderId;

-- ✅ Aggregate the child table separately, or use DISTINCT
SELECT SUM(o.Total)
FROM Orders o
WHERE EXISTS (SELECT 1 FROM OrderItems i WHERE i.OrderId = o.Id);
```

---

## 9. Quick Reference

| Goal | SQL |
|---|---|
| Count rows | `COUNT(*)` |
| Count non-null | `COUNT(col)` |
| Count unique | `COUNT(DISTINCT col)` |
| Total | `SUM(col)` |
| Average | `AVG(col)` |
| Smallest / largest | `MIN(col)` / `MAX(col)` |
| Per-group summary | `GROUP BY col` + aggregates |
| Filter groups | `HAVING aggregate > x` |
| Conditional count | `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` |
| Safe sum of empty | `COALESCE(SUM(col), 0)` |

---

## 10. Summary

> **Aggregate functions** collapse many rows into **one value** — `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`.
> They **ignore `NULL`** (except `COUNT(*)`), which affects `AVG` denominators and `SUM` results.
> Combined with **`GROUP BY`** they produce **per-group summaries**; **`HAVING`** filters those groups; **`WHERE`** filters rows *before* grouping.
> In **LINQ**, the same operations are `Count()`, `Sum()`, `Average()`, `Min()`, `Max()`, and `GroupBy(...).Select(...)`.
> **Watch out for**: NULL semantics, empty-set `SUM` (returns `NULL`), aggregate-in-`WHERE`, and JOIN fan-out inflating sums.
