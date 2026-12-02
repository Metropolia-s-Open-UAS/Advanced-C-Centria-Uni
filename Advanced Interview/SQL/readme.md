# What Are JOINs For?

## 1. The Short Answer

**JOINs** combine rows from **two or more tables** based on a **related column** between them — usually a **foreign key**. They let you reconstruct meaningful, complete information from data that has been **normalized** (split across tables to avoid duplication).

> **In one line**: A JOIN answers the question *"give me data from multiple tables that belong together."*

---

## 2. Why Do We Need JOINs? (Normalization)

Relational databases avoid duplication by splitting data into separate tables:

**Without normalization** (everything in one table — redundant):

| OrderId | CustomerName | CustomerEmail | ProductName | ProductPrice |
|---|---|---|---|---|
| 1 | Ali | ali@x.com | Pen | 2.5 |
| 2 | Ali | ali@x.com | Book | 15 |
| 3 | Sara | sara@x.com | Pen | 2.5 |

Problems: Ali's email repeated, product prices repeated — update anomalies, wasted space.

**Normalized** (split into tables):

```
Customers:  Id | Name | Email
Orders:     Id | CustomerId | ProductId | Qty
Products:   Id | Name | Price
```

Now to see "which customer ordered which product at what price," you **JOIN** the tables:

```sql
SELECT c.Name, p.Name, p.Price, o.Qty
FROM Orders o
JOIN Customers c ON o.CustomerId = c.Id
JOIN Products  p ON o.ProductId  = p.Id;
```

> **JOINs are the mechanism that reconnects normalized data.**

---

## 3. The Main Types of JOINs

### a) `INNER JOIN` — Only Matching Rows

Returns rows that have a match in **both** tables.

```sql
SELECT c.Name, o.Id
FROM Customers c
INNER JOIN Orders o ON c.Id = o.CustomerId;
```

**Result**: only customers **who have orders**. Customers without orders are excluded; orders without customers (orphans) are excluded.

```
Customers: Ali, Sara, Omar (no orders)
Orders:    Ali→#1, Sara→#2

Result: Ali #1, Sara #2   (Omar excluded)
```

> **Most common JOIN.** `JOIN` alone = `INNER JOIN`.

---

### b) `LEFT JOIN` (LEFT OUTER JOIN) — All Left + Matches

Returns **all rows from the left table**, plus matching rows from the right — `NULL` where no match.

```sql
SELECT c.Name, o.Id
FROM Customers c
LEFT JOIN Orders o ON c.Id = o.CustomerId;
```

**Result**: **every customer**, with order info or `NULL` if they have none.

```
Result: Ali #1, Sara #2, Omar NULL
```

> Use when you want **all parents, even those without children**.

---

### c) `RIGHT JOIN` (RIGHT OUTER JOIN) — All Right + Matches

Mirror of LEFT JOIN — all rows from the **right** table, `NULL` on the left where no match.

```sql
SELECT c.Name, o.Id
FROM Customers c
RIGHT JOIN Orders o ON c.Id = o.CustomerId;
```

> Rarely used — you can almost always rewrite it as a `LEFT JOIN` by swapping table order.

---

### d) `FULL OUTER JOIN` — All Rows from Both

Returns **all rows from both tables**, `NULL` where there's no match on either side.

```sql
SELECT c.Name, o.Id
FROM Customers c
FULL OUTER JOIN Orders o ON c.Id = o.CustomerId;
```

**Result**: customers without orders **and** orders without customers.

> Useful for **data reconciliation** — finding orphans on both sides. Not supported in MySQL (emulate with `UNION` of LEFT + RIGHT).

---

### e) `CROSS JOIN` — Cartesian Product

Returns **every combination** of rows from both tables (no `ON` condition).

```sql
SELECT s.Size, c.Color
FROM Sizes s
CROSS JOIN Colors c;
```

**Result**: 3 sizes × 4 colors = 12 rows. Used for generating **combinations** (e.g., product variants).

> ⚠️ Dangerous on large tables — result size = rows(A) × rows(B).

---

### f) `SELF JOIN` — Table Joined to Itself

Joining a table to itself — useful for **hierarchies** (employee → manager).

```sql
SELECT e.Name AS Employee, m.Name AS Manager
FROM Employees e
LEFT JOIN Employees m ON e.ManagerId = m.Id;
```

---

## 4. Visual Summary

```
INNER JOIN          LEFT JOIN           RIGHT JOIN          FULL OUTER JOIN
  A ∩ B               A (all) + B∩A       B (all) + A∩B       A ∪ B
  ┌───┬───┐           ┌───┬───┐           ┌───┬───┐           ┌───┬───┐
  │ A │ B │           │ A │ B │           │ A │ B │           │ A │ B │
  │   │███│           │███│███│           │███│███│           │███│███│
  │   │███│           │███│   │           │   │███│           │███│███│
  └───┴───┘           └───┴───┘           └───┴───┘           └───┴───┘
```

| JOIN | Returns | Rows without match? |
|---|---|---|
| **INNER** | Only matches | ❌ Excluded |
| **LEFT** | All left + matches | ✅ Left kept, right = NULL |
| **RIGHT** | All right + matches | ✅ Right kept, left = NULL |
| **FULL OUTER** | All from both | ✅ Both kept, NULLs on both sides |
| **CROSS** | All combinations | N/A (no condition) |

---

## 5. JOIN Syntax — Two Styles

### a) Explicit `JOIN ... ON` (recommended)

```sql
SELECT c.Name, o.Id
FROM Customers c
INNER JOIN Orders o ON c.Id = o.CustomerId;
```

### b) Implicit (old-style, comma + WHERE)

```sql
SELECT c.Name, o.Id
FROM Customers c, Orders o
WHERE c.Id = o.CustomerId;
```

> **Prefer explicit `JOIN`** — clearer, separates join logic from filtering, and avoids accidental cross joins.

---

## 6. Joining Multiple Tables

```sql
SELECT c.Name AS Customer, p.Name AS Product, o.Qty, p.Price
FROM Orders o
JOIN Customers c ON o.CustomerId = c.Id
JOIN Products  p ON o.ProductId  = p.Id
WHERE o.Qty > 0
ORDER BY c.Name;
```

Each `JOIN` adds another table to the result. Chain as many as needed.

---

## 7. JOINs in C# / LINQ

### Query syntax

```csharp
var result = from o in orders
             join c in customers on o.CustomerId equals c.Id
             join p in products  on o.ProductId  equals p.Id
             select new { c.Name, p.ProductName, o.Qty, p.Price };
```

### Method syntax

```csharp
var result = orders
    .Join(customers, o => o.CustomerId, c => c.Id,
          (o, c) => new { o, c })
    .Join(products, x => x.o.ProductId, p => p.Id,
          (x, p) => new { x.c.Name, p.ProductName, x.o.Qty, p.Price });
```

### GroupJoin (LEFT JOIN equivalent)

```csharp
var result = customers
    .GroupJoin(orders,
        c => c.Id,
        o => o.CustomerId,
        (c, os) => new { c.Name, Orders = os.DefaultIfEmpty() })
    .SelectMany(x => x.Orders, (x, o) => new { x.Name, OrderId = o?.Id });
```

> In **EF Core**, `Include`/`ThenInclude` often replace explicit joins for navigation properties.

---

## 8. Common JOIN Pitfalls

| Pitfall | Explanation | Fix |
|---|---|---|
| **Accidental CROSS JOIN** | Forgetting the `ON` condition → Cartesian product | Always specify `ON` |
| **INNER vs LEFT confusion** | INNER silently drops unmatched rows | Use LEFT when parents may have no children |
| **Fan-out / duplicate rows** | One-to-many join multiplies rows | `DISTINCT`, `GROUP BY`, or aggregate |
| **NULL comparison** | `NULL = NULL` is `UNKNOWN`, not true | Use `IS NULL`, `COALESCE` |
| **Joining on non-indexed columns** | Slow queries | Index foreign keys |
| **Multi-column joins** | Need all key columns | `ON a.x = b.x AND a.y = b.y` |
| **Filtering in `WHERE` vs `ON`** | `WHERE` on the right table of a LEFT JOIN turns it into INNER | Put the condition in `ON` to preserve LEFT semantics |

### The LEFT JOIN + WHERE trap

```sql
-- ❌ Turns into INNER JOIN: filters out NULLs from the LEFT JOIN
SELECT c.Name, o.Id
FROM Customers c
LEFT JOIN Orders o ON c.Id = o.CustomerId
WHERE o.Status = 'Shipped';   -- NULL status rows are excluded!

-- ✅ Keep LEFT semantics: move the condition to ON
SELECT c.Name, o.Id
FROM Customers c
LEFT JOIN Orders o ON c.Id = o.CustomerId AND o.Status = 'Shipped';
```

---

## 9. Quick Summary

> **JOINs** combine rows from multiple tables based on a related column — they **reconnect normalized data** and let you query across relationships.
> **Types**:
> - **INNER** — only matches (most common).
> - **LEFT** — all left + matches (parents without children).
> - **RIGHT** — all right + matches (mirror of LEFT).
> - **FULL OUTER** — all from both (reconciliation).
> - **CROSS** — Cartesian product (combinations).
> - **SELF** — table joined to itself (hierarchies).
> **Rule**: use explicit `JOIN ... ON`; index foreign keys; watch for fan-out and the LEFT JOIN + WHERE trap. In LINQ/EF Core, `join` and `Include` express the same relationships.
