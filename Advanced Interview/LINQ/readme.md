# LINQ — Complete Guide

## 1. What Is LINQ?

**LINQ (Language Integrated Query)** is a set of features in C# that lets you write **queries against any data source** — arrays, lists, XML, databases, in-memory objects — using a **uniform, strongly-typed syntax** integrated directly into the language.

Instead of writing loops and manual filtering, you express **what** you want, and LINQ handles **how**:

```csharp
// Without LINQ
var result = new List<int>();
foreach (var n in numbers)
    if (n % 2 == 0 && n > 10)
        result.Add(n * 2);

// With LINQ
var result = numbers.Where(n => n % 2 == 0 && n > 10)
                    .Select(n => n * 2)
                    .ToList();
```

**Key benefits**:
- **Uniform syntax** across data sources (objects, SQL, XML, JSON).
- **Strongly typed** — compiler checks queries, IntelliSense works.
- **Composable** — chain operators to build complex queries.
- **Declarative** — describe *what* you want, not *how* to compute it.

> LINQ lives in `System.Linq`. It works on any `IEnumerable<T>` (and `IQueryable<T>` for remote sources).

---

## 2. Query Syntax vs Method Syntax

C# offers **two equivalent ways** to write LINQ queries.

### a) Query Syntax (SQL-like)

```csharp
var result = from p in products
             where p.Price > 100
             orderby p.Name
             select new { p.Name, p.Price };
```

### b) Method Syntax (fluent/lambda)

```csharp
var result = products
    .Where(p => p.Price > 100)
    .OrderBy(p => p.Name)
    .Select(p => new { p.Name, p.Price });
```

### Comparison

| Aspect | Query Syntax | Method Syntax |
|---|---|---|
| **Style** | SQL-like (`from … where … select`) | Fluent chaining (`.Where().Select()`) |
| **Readability** | Better for complex joins/multiple `from` | Better for simple queries |
| **Operators supported** | Only a subset (`where`, `select`, `orderby`, `group`, `join`, `let`, `into`) | **All** operators (`Count`, `First`, `Distinct`, `Aggregate`, …) |
| **Compilation** | Translated to method syntax by the compiler | Direct |
| **Preferred in modern C#** | Complex `join`/`group` queries | Most day-to-day code |

> **They are 100% equivalent** — query syntax compiles to method calls. Use whichever is clearer. Many teams standardize on method syntax for consistency; query syntax shines for multi-source joins.

---

## 3. Deferred vs Immediate Execution

This is the **most important concept** in LINQ.

### a) Deferred Execution (Lazy)

The query is **not executed** when you define it — only when you **enumerate** it (e.g., `foreach`, `ToList`, `Count`). Each enumeration **re-executes** the query.

**Deferred operators** (return `IEnumerable<T>`): `Where`, `Select`, `OrderBy`, `Take`, `Skip`, `Distinct`, `GroupBy`, `Join`…

```csharp
var numbers = new List<int> { 1, 2, 3, 4, 5 };

// Query defined — nothing runs yet
var evens = numbers.Where(n => n % 2 == 0);

// Now it executes
foreach (var n in evens)
    Console.WriteLine(n);   // 2, 4

// Modifying the source affects future enumeration!
numbers.Add(6);
Console.WriteLine(evens.Count());   // 3 (2, 4, 6) — re-executed
```

### b) Immediate Execution (Eager)

The query runs **immediately** and materializes a result (a list, a single value, a number…).

**Immediate operators**: `ToList`, `ToArray`, `ToDictionary`, `Count`, `Sum`, `Average`, `Min`, `Max`, `First`, `FirstOrDefault`, `Single`, `Any`, `All`…

```csharp
var evensList = numbers.Where(n => n % 2 == 0).ToList();  // executes NOW
numbers.Add(8);
Console.WriteLine(evensList.Count);   // 3 — snapshot, not affected
```

### Comparison

| Aspect | Deferred | Immediate |
|---|---|---|
| **When executed** | On enumeration | Immediately |
| **Return type** | `IEnumerable<T>` | Concrete (`List<T>`, `int`, `T`, `bool`…) |
| **Re-executes on re-enumeration?** | ✅ Yes | ❌ No (result is materialized) |
| **Sees later source changes?** | ✅ Yes | ❌ No (snapshot) |
| **Examples** | `Where`, `Select`, `OrderBy`, `Take` | `ToList`, `Count`, `First`, `Any`, `Sum` |

### ⚠️ Common Pitfall: Multiple Enumeration

```csharp
var query = db.Users.Where(u => u.IsActive);   // deferred

var count = query.Count();      // executes query #1
var list  = query.ToList();     // executes query #2 (again!)

// ✅ Better: materialize once
var users = db.Users.Where(u => u.IsActive).ToList();
var count2 = users.Count;
```

> **Rule of thumb**: if you'll use the result more than once, materialize it with `ToList()`/`ToArray()`. For one-shot pipelines, keep it deferred.

---

## 4. Common LINQ Operators

### a) Filtering — `Where`

```csharp
var expensive = products.Where(p => p.Price > 100);
```

### b) Projection — `Select` (and `SelectMany`)

```csharp
var names = products.Select(p => p.Name);

// SelectMany flattens nested collections
var allItems = orders.SelectMany(o => o.Items);
```

### c) Sorting — `OrderBy`, `ThenBy`, `OrderByDescending`

```csharp
var sorted = products
    .OrderBy(p => p.Category)
    .ThenByDescending(p => p.Price);
```

### d) Grouping — `GroupBy`

```csharp
var byCategory = products.GroupBy(p => p.Category);

foreach (var group in byCategory)
{
    Console.WriteLine($"{group.Key}: {group.Count()} items");
    foreach (var p in group) Console.WriteLine($"  {p.Name}");
}
```

### e) Joining — `Join`, `GroupJoin`

```csharp
// Inner join
var result = from o in orders
             join c in customers on o.CustomerId equals c.Id
             select new { c.Name, o.Total };

// Method syntax
var result2 = orders.Join(
    customers,
    o => o.CustomerId,
    c => c.Id,
    (o, c) => new { c.Name, o.Total });
```

### f) Element Operators — `First` vs `FirstOrDefault`

| Operator | Empty sequence? | No match? | Throws? |
|---|---|---|---|
| `First()` | 💥 `InvalidOperationException` | 💥 `InvalidOperationException` | ✅ Yes |
| `FirstOrDefault()` | Returns `default(T)` (`null` for ref types, `0` for `int`) | Returns `default(T)` | ❌ No |
| `Single()` | 💥 Throws | 💥 Throws | ✅ Yes |
| `SingleOrDefault()` | Returns `default` | 💥 Throws (if >1 match) | Sometimes |

```csharp
var p1 = products.First(p => p.Price > 1000);           // 💥 if none
var p2 = products.FirstOrDefault(p => p.Price > 1000);  // null if none
```

> Use `FirstOrDefault` when "not found" is a **normal** case; use `First` when it's a **bug**.

### g) Quantifiers — `Any`, `All`, `Contains`

```csharp
bool hasExpensive = products.Any(p => p.Price > 1000);   // any match?
bool allInStock   = products.All(p => p.InStock);         // all match?
bool hasPen       = products.Contains(pen);               // specific item?

// Any() with no predicate = "is the sequence non-empty?"
if (!products.Any()) Console.WriteLine("Empty!");
```

> **Performance tip**: `Any()` is faster than `Count() > 0` — it stops at the first element.

### h) Aggregation — `Count`, `Sum`, `Average`, `Min`, `Max`, `Aggregate`

```csharp
int count     = products.Count();
decimal total = products.Sum(p => p.Price);
decimal avg   = products.Average(p => p.Price);
var cheapest  = products.MinBy(p => p.Price);   // .NET 6+
```

### i) Other Useful Operators

| Operator | Purpose |
|---|---|
| `Distinct()` | Remove duplicates |
| `Take(n)` / `Skip(n)` | Paging |
| `TakeWhile` / `SkipWhile` | Conditional paging |
| `Concat` / `Union` / `Intersect` / `Except` | Set operations |
| `Reverse()` | Reverse order |
| `Zip()` | Pair elements from two sequences |
| `Chunk(n)` | Split into batches (.NET 6+) |
| `ToList` / `ToArray` / `ToDictionary` | Materialize |

---

## 5. Quick Reference Table

| Operator | Type | Executes | Purpose |
|---|---|---|---|
| `Where` | Deferred | On enumerate | Filter |
| `Select` | Deferred | On enumerate | Project |
| `OrderBy` | Deferred | On enumerate | Sort |
| `GroupBy` | Deferred | On enumerate | Group |
| `Join` | Deferred | On enumerate | Combine sources |
| `Take`/`Skip` | Deferred | On enumerate | Paging |
| `ToList`/`ToArray` | Immediate | Now | Materialize |
| `Count`/`Sum`/`Average` | Immediate | Now | Aggregate |
| `First`/`FirstOrDefault` | Immediate | Now | Get one element |
| `Any`/`All` | Immediate | Now | Quantify |
| `Single`/`SingleOrDefault` | Immediate | Now | Get exactly one |

---

## 6. Summary

> **LINQ** = unified, strongly-typed query syntax over any data source.
> **Query syntax** (`from … where … select`) ≈ **method syntax** (`.Where().Select()`) — identical semantics; pick the clearer one.
> **Deferred execution** = query runs on enumeration (lazy, re-executes, sees source changes). **Immediate execution** = runs now and materializes (`ToList`, `Count`, `First`…). Materialize when reusing results.
> **Key operators**: `Where` (filter), `Select` (project), `OrderBy` (sort), `GroupBy` (group), `Join` (combine), `First` vs `FirstOrDefault` (throw vs default), `Any`/`All` (quantifiers).
