# Null-Related Operators: `?.`, `??`, and `??=`

## 1. Quick Overview

| Operator | Name | Purpose | Returns |
|---|---|---|---|
| **`?.`** | Null-conditional (null-safe navigation) | Access a member only if the object isn't null | The member value, or `null` if the object is null |
| **`??`** | Null-coalescing | Provide a fallback when the left side is null | Left side if non-null, otherwise right side |
| **`??=`** | Null-coalescing assignment | Assign only if the left side is null | The (possibly newly assigned) value |

> These three operators are the **core tools** for writing null-safe code in C# — they eliminate most `if (x != null)` boilerplate.

---

## 2. `?.` — Null-Conditional Operator

### What it does

Accesses a member (property, method, indexer, event) **only if the object is not null**. If the object **is** null, the whole expression evaluates to **`null`** — **no `NullReferenceException`**.

```csharp
string? name = GetName();          // might be null

int? length = name?.Length;        // null if name is null; otherwise the length
```

Without `?.`:
```csharp
int? length = name != null ? name.Length : (int?)null;   // verbose
```

### Forms

| Form | Example | Meaning |
|---|---|---|
| **Member access** | `obj?.Property` | Property if `obj` isn't null |
| **Method call** | `obj?.Method()` | Call only if `obj` isn't null |
| **Indexer** | `arr?[0]` | Index only if `arr` isn't null |
| **Chaining** | `a?.B?.C?.D` | Stops at the first null |
| **Event invocation** | `Clicked?.Invoke(...)` | Fire only if there are subscribers |
| **Combined with `??`** | `obj?.Name ?? "unknown"` | Safe access + fallback |

### Examples

```csharp
// Property
string? upper = person?.Name?.ToUpper();   // null if person or Name is null

// Method
logger?.Log("message");                    // no-op if logger is null

// Indexer
int? first = list?[0];                     // null if list is null

// Event (the classic use)
OrderPlaced?.Invoke(this, args);           // safe if no subscribers

// Chaining
int? len = a?.B?.C?.Length;                // short-circuits at first null
```

### Important: Short-Circuiting

`?.` **short-circuits** the rest of the chain as soon as it hits `null`:

```csharp
// If 'a' is null, neither B nor C is evaluated — no exception
var result = a?.B?.C?.D;
```

### Return Type

`?.` **changes the result to nullable** when the member is a value type:

```csharp
string? s = null;
int? len = s?.Length;      // int? — because the result can be null
```

> If the member is already a reference type, the result is that type (but the compiler treats it as possibly null).

### ⚠️ Caution with Method Calls

```csharp
// ⚠️ This does NOT protect the method's arguments
obj?.Method(GetValue());    // GetValue() is ALWAYS evaluated
```

`?.` only guards the **receiver** (`obj`), not the arguments. If `GetValue()` can throw or is expensive, evaluate it separately.

---

## 3. `??` — Null-Coalescing Operator

### What it does

Returns the **left operand** if it's **not null**; otherwise returns the **right operand**. It's a concise "if null, use this instead."

```csharp
string? name = GetName();
string display = name ?? "Unknown";   // "Unknown" if name is null
```

### Chaining

You can chain multiple `??` — the **first non-null** wins:

```csharp
string result = firstName ?? lastName ?? nickname ?? "Anonymous";
```

Evaluation is **left to right**, short-circuiting at the first non-null value.

### With Method Calls (Lazy Evaluation)

The right side is evaluated **only if** the left is null:

```csharp
string value = cache ?? LoadFromDatabase();   // Load only if cache is null
```

This is a common **lazy initialization** pattern.

### Type Rules

The result type is the **common type** of both operands:

```csharp
int? a = null;
int b = a ?? 0;              // int (both int)

string? s = null;
object o = s ?? new object(); // object (common base)
```

### With `throw` (C# 7+)

```csharp
string name = GetName() ?? throw new InvalidOperationException("Name required");
```

### `??` vs Ternary

```csharp
// These are equivalent:
var x = value ?? fallback;
var y = value != null ? value : fallback;
```

`??` is shorter and **evaluates `value` only once** (important if it's a method call).

---

## 4. `??=` — Null-Coalescing Assignment (C# 8+)

### What it does

Assigns the **right operand** to the **left variable only if the left is null**. Otherwise, does nothing.

```csharp
string? name = null;
name ??= "Unknown";       // name is now "Unknown"

name ??= "Other";         // name is NOT null → no change (still "Unknown")
```

### Equivalent to:

```csharp
if (name == null)
    name = "Unknown";
```

### Common uses

**a) Lazy initialization**

```csharp
private List<Order>? _orders;
public List<Order> Orders => _orders ??= LoadOrders();
// Loads once, caches forever
```

**b) Default values**

```csharp
config.Timeout ??= TimeSpan.FromSeconds(30);
```

**c) Ensuring non-null collections**

```csharp
_items ??= new List<Item>();
_items.Add(item);
```

### Evaluation

The **left side is evaluated once**, and the right side **only if** the left is null:

```csharp
cache ??= ExpensiveLoad();   // ExpensiveLoad() runs only if cache is null
```

---

## 5. Side-by-Side Comparison

| Operator | Expression | Returns | Evaluates right side? |
|---|---|---|---|
| **`?.`** | `obj?.Member` | Member value or `null` | N/A (no right side) |
| **`??`** | `a ?? b` | `a` if non-null, else `b` | Only if `a` is null |
| **`??=`** | `a ??= b` | `a` (possibly assigned `b`) | Only if `a` is null |

---

## 6. Combining Them — Idiomatic Patterns

### a) Safe access + fallback

```csharp
string name = person?.Name ?? "Unknown";
```

### b) Safe nested access with default

```csharp
int port = config?.Server?.Port ?? 8080;
```

### c) Lazy property with fallback

```csharp
public string DisplayName => _displayName ??= _name ?? "Anonymous";
```

### d) Event invocation

```csharp
OrderPlaced?.Invoke(this, EventArgs.Empty);
```

### e) Safe collection access

```csharp
var first = items?.FirstOrDefault() ?? defaultValue;
```

### f) Guard with throw

```csharp
var service = _service ?? throw new InvalidOperationException("Not initialized");
```

### g) Ensure a collection is initialized

```csharp
_handlers ??= new List<Action>();
_handlers.Add(handler);
```

---

## 7. What They Do NOT Do

| Operator | Misconception | Reality |
|---|---|---|
| `?.` | "Protects everything in the expression" | Only the **receiver** — arguments are still evaluated |
| `?.` | "Works on value types directly" | Value types can't be null — use `T?` first |
| `??` | "Checks for empty strings" | Only checks for **`null`** — `"" ?? "x"` returns `""` |
| `??` | "Both sides always evaluated" | Right side is **lazy** — only if left is null |
| `??=` | "Works on properties with only a getter" | Requires a **settable** target |
| `??=` | "Thread-safe" | ❌ Not atomic — use `Interlocked` or locks for concurrency |

> **Note**: `??` does **not** treat empty strings, `0`, or `false` as "null" — only actual `null` triggers the fallback. For empty-string checks, use `string.IsNullOrEmpty(x) ? fallback : x`.

---

## 8. Precedence & Grouping

`?.`, `??`, and `??=` have specific precedence — when in doubt, **use parentheses**:

```csharp
// Ambiguous — add parentheses
var x = a ?? b ?? c;              // left-associative: (a ?? b) ?? c

var y = obj?.Value ?? 0;          // (obj?.Value) ?? 0

var z = (a ?? b)?.ToString();     // parenthesize for clarity
```

`?.` binds tighter than `??` — `obj?.Value ?? 0` is `(obj?.Value) ?? 0`.

---

## 9. Summary Table

| Operator | Name | Short description | Example |
|---|---|---|---|
| **`?.`** | Null-conditional | Access member only if not null; returns `null` otherwise | `person?.Name` |
| **`??`** | Null-coalescing | Fallback if left is null | `name ?? "Unknown"` |
| **`??=`** | Null-coalescing assignment | Assign only if left is null | `cache ??= Load()` |

---

## 10. Quick Summary

> **`?.`** — "if not null, access; else `null`." Guards the **receiver** only (not arguments). Chains short-circuit at the first null.
> **`??`** — "use left if not null, else right." Right side is **lazy** (evaluated only if needed). Chains left-to-right.
> **`??=`** — "assign right to left **only if** left is null." Perfect for **lazy initialization** and **default values**.
> Together they eliminate most `if (x != null)` boilerplate and make null-handling **concise, safe, and readable**.
