# Nullable Value Types (`int?`) in C#

## 1. The Short Answer

A **nullable value type** (`T?`) is a value type that can **also hold `null`**. It's built on the generic struct **`System.Nullable<T>`** and is written with the `?` suffix: `int?`, `double?`, `DateTime?`, `bool?`, or any `struct`.

```csharp
int? age = null;      // valid — a nullable int with no value
age = 30;             // now holds a value

DateTime? birthday = null;
bool? isActive = true;
```

> **Why**: Normal value types (`int`, `DateTime`, …) **cannot be `null`** — they always hold a value (default `0`, `default(DateTime)`, etc.). Nullable types bridge that gap, which matters for databases (NULL columns), optional inputs, and "no value yet" scenarios.

---

## 2. Under the Hood — `Nullable<T>`

`T?` is **syntactic sugar** for `System.Nullable<T>`:

```csharp
int? x = 5;
// is exactly:
Nullable<int> x = new Nullable<int>(5);
```

`Nullable<T>` is a **struct** with two members:

| Member | Meaning |
|---|---|
| **`HasValue`** | `bool` — `true` if a value is present |
| **`Value`** | The underlying `T` — throws `InvalidOperationException` if `HasValue` is `false` |
| **`GetValueOrDefault()`** | Returns `Value` if present, else `default(T)` (or a supplied fallback) |

```csharp
int? x = null;

Console.WriteLine(x.HasValue);            // False
// Console.WriteLine(x.Value);            // 💥 InvalidOperationException
Console.WriteLine(x.GetValueOrDefault()); // 0
Console.WriteLine(x.GetValueOrDefault(99)); // 99
```

> **Constraint**: `T` must be a **non-nullable value type** (a `struct`). You **cannot** write `string?` as `Nullable<string>` — `string?` is a **nullable reference type** (a different feature, C# 8+).

---

## 3. Key Operations

### a) Assignment and reading

```csharp
int? a = 10;
int? b = null;

if (a.HasValue)
    Console.WriteLine(a.Value);   // 10

if (b is null)
    Console.WriteLine("b has no value");
```

### b) `??` — null-coalescing (provide a fallback)

```csharp
int? maybe = null;
int result = maybe ?? 0;              // 0
int result2 = maybe ?? DefaultValue(); // calls method only if null
```

### c) `??=` — null-coalescing assignment

```csharp
int? x = null;
x ??= 42;      // x is now 42
```

### d) `?.` — null-conditional (safe member access)

```csharp
int? length = name?.Length;    // null if name is null, else the length
```

### e) Lifted operators — arithmetic works on nullables

Operators are **"lifted"**: if either operand is `null`, the result is `null`.

```csharp
int? a = 5;
int? b = null;

Console.WriteLine(a + b);   // null (not an error)
Console.WriteLine(a * 2);   // 10
Console.WriteLine(a > 3);   // True — but returns bool? 
Console.WriteLine(a > b);   // null (comparison with null → null)
```

> **Important**: comparison operators on nullables return **`bool?`**, not `bool` — because the result can be "unknown" (`null`).

### f) Explicit conversion / casting

```csharp
int? x = 5;
int y = (int)x;              // ✅ works if x has a value; 💥 if null
int z = x.Value;             // same — throws if null
int safe = x ?? 0;           // ✅ safe
```

### g) Implicit conversion

```csharp
int? x = 5;      // int → int?  (implicit, always safe)
// int y = x;    // ❌ compile error — must check or use ??
int y = x ?? 0;  // ✅
```

---

## 4. `HasValue` vs `== null` — Both Work

```csharp
int? x = null;

Console.WriteLine(x.HasValue);   // False
Console.WriteLine(x == null);    // True — lifted == operator
Console.WriteLine(!x.HasValue);  // True
```

> `x == null` is safe because `Nullable<T>` defines `==` to handle null. Both styles are idiomatic; `is null` / `== null` reads naturally.

---

## 5. Nullable Value Types vs Nullable Reference Types

This is a common source of confusion — **they are different features**:

| Feature | `int?` (nullable **value** type) | `string?` (nullable **reference** type, C# 8+) |
|---|---|---|
| **Introduced** | C# 2.0 | C# 8.0 |
| **Underlying type** | `Nullable<T>` struct | Same reference type — **annotation only** |
| **Runtime representation** | A struct with `HasValue` + `Value` | No runtime change — just compiler warnings |
| **Can hold `null`?** | ✅ Yes (by design) | ✅ Yes (references always could) |
| **Compiler enforcement** | Type system enforces `.Value` checks | **Warnings** (nullable analysis), not errors |
| **`HasValue`?** | ✅ Yes | ❌ No |
| **Purpose** | Add `null` to value types | Document/check nullability of references |

```csharp
int? a = null;          // nullable value type — real Nullable<int>
string? b = null;       // nullable reference type — annotation only
```

> `string?` is **not** `Nullable<string>` (which is illegal). It's a **compiler annotation** enabled by `<Nullable>enable</Nullable>`.

---

## 6. Common Use Cases

### a) Database columns (NULL allowed)

```csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public DateTime? TerminationDate { get; set; }  // null = still employed
}
```

### b) Optional parameters / "not set yet"

```csharp
public void UpdateAge(int? newAge)
{
    if (newAge.HasValue)
        _age = newAge.Value;
}
```

### c) Parsing / Try-pattern results

```csharp
int? parsed = int.TryParse(input, out var n) ? n : null;
```

### d) LINQ aggregates on empty sequences

```csharp
int? max = numbers.Max();   // null if the sequence is empty
```

### e) JSON / API models

```csharp
public class UserDto
{
    public string Name { get; set; } = "";
    public int? Age { get; set; }   // omitted in JSON → null
}
```

---

## 7. Nullable Types in LINQ

```csharp
var scores = new int?[] { 90, null, 75, null, 88 };

var valid = scores.Where(s => s.HasValue).Select(s => s.Value);
var sum   = scores.Sum();            // ignores nulls → 253
var avg   = scores.Average();        // ignores nulls → 84.33
var count = scores.Count(s => s.HasValue);  // 3
```

> LINQ aggregate operators (`Sum`, `Average`, `Min`, `Max`) **skip `null` values** on nullable sequences.

---

## 8. Gotchas & Pitfalls

| Pitfall | Explanation |
|---|---|
| **`.Value` on null** | Throws `InvalidOperationException` — always check `HasValue` or use `??` |
| **Comparisons return `bool?`** | `a > b` where either is null → `null`, not `false`. `if (a > b)` won't compile — need `== true` or `?? false` |
| **Boxing** | Boxing a `null` `int?` produces `null`; boxing a valued `int?` produces a boxed `int` |
| **`GetType()` on null nullable** | `((object)nullableNull).GetType()` throws `NullReferenceException` — boxing yields `null` |
| **`int?` is not `int`** | You can't pass `int?` to an `int` parameter — must unwrap (`??`, `.Value`, cast) |
| **Overflow in `checked` context** | `(int?)int.MaxValue + 1` throws `OverflowException` if `checked` is on |
| **`Nullable<T>` is a struct** | It has value-type semantics — copying copies the `HasValue` + `Value` pair |

---

## 9. Summary Table

| Aspect | Detail |
|---|---|
| **Syntax** | `T?` (e.g., `int?`, `DateTime?`) |
| **Underlying type** | `System.Nullable<T>` (a struct) |
| **Key members** | `HasValue`, `Value`, `GetValueOrDefault()` |
| **Operators** | `??`, `??=`, `?.`, lifted arithmetic/comparison |
| **Implicit conversion** | `T` → `T?` (always safe) |
| **Explicit conversion** | `T?` → `T` (throws if null — use `??` or check) |
| **Constraint** | `T` must be a non-nullable **value type** (`struct`) |
| **Not the same as** | `string?` — nullable **reference** type (C# 8+, annotation only) |
| **Common uses** | DB NULL columns, optional params, "not set yet", parse results, JSON models |
| **LINQ** | Aggregates skip `null` values automatically |

---

## 10. Quick Summary

> **`int?`** = `Nullable<int>` — a value type that can **also be `null`**.
> Use **`HasValue`** to check, **`.Value`** to read (throws if null), **`??`** for a fallback, **`?.`** for safe access.
> Operators are **lifted** — `null` propagates; comparisons return `bool?`.
> **Don't confuse** `int?` (nullable **value** type, runtime struct) with `string?` (nullable **reference** type, compiler annotation only).
> Ideal for **database NULLs, optional values, and "not set yet"** scenarios.
