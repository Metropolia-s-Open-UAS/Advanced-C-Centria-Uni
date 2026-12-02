# Boxing & Unboxing — and class vs struct vs record

## Part 1: Boxing and Unboxing

### Definitions

- **Boxing**: Converting a **value type** into a **reference type** (`object` or an interface the type implements). A **new object is allocated on the heap**, the value is copied into it, and a reference is returned.
- **Unboxing**: The reverse — extracting the **value type** from a boxed object back onto the stack (or into a variable). Requires an **exact type match**.

```csharp
int x = 42;

object boxed = x;      // Boxing: copy of x on the heap
int y = (int)boxed;    // Unboxing: copy back to the stack

// Aliasing does NOT happen — boxed is a copy
x = 100;
Console.WriteLine((int)boxed); // 42 (unchanged)
```

### What Happens Internally

| Operation | Steps | Where |
|---|---|---|
| **Boxing** | Allocate heap object → copy value into it → return reference | Heap |
| **Unboxing** | Type-check the object → copy value out | Stack |

### Unboxing Requires Exact Type

```csharp
object o = 42;        // boxed int
int i = (int)o;       // ✅ ok
long l = (long)o;     // ❌ InvalidCastException (no implicit conversion here)
```

Safe alternatives: `o is int v`, `o as int?`.

### When Boxing Happens Automatically

| Scenario | Example |
|---|---|
| Assign value type to `object` | `object o = 5;` |
| Assign value type to interface | `IComparable c = 5;` |
| Pass value type to `object` parameter | `Console.WriteLine(5);` |
| Add value type to non-generic collection | `ArrayList.Add(5)` |
| Use value type as `Hashtable` key | `table[5] = "x";` |

> **Non-boxing trap**: `5.ToString()` does **not** box — `ToString` is defined on `int` and called directly. But `((object)5).ToString()` **does** box.

### Cost & How to Avoid

| Cost | Mitigation |
|---|---|
| Heap allocation per boxing | Use **generics** (`List<int>` instead of `ArrayList`) |
| GC pressure from temporaries | Use `IComparable<T>` instead of `IComparable` |
| Copy + type-check time | Use `Span<T>` / `Memory<T>` |
| Extra memory per boxed object | Avoid `object` parameters; use overloads |

```csharp
// ❌ boxing in loop
var list = new ArrayList();
for (int i = 0; i < 1000; i++) list.Add(i);

// ✅ no boxing
var list2 = new List<int>();
for (int i = 0; i < 1000; i++) list2.Add(i);
```

### Special Cases
- **`Nullable<T>`**: boxing a `int?` with a value → boxed `int`; boxing a `int?` with no value → `null`.
- **`enum`**: boxed as its underlying type (usually `int`).
- **`ref struct`** (`Span<T>`): **cannot** be boxed at all.

---

## Part 2: class vs struct — and What Is a record?

### class vs struct (Full Comparison)

| Aspect | `class` | `struct` |
|---|---|---|
| **Kind** | Reference type | Value type |
| **Storage** | Object on heap; reference on stack | Inline where the variable lives (stack or inside containing object) |
| **Copy** | Copies the reference | Copies the whole value |
| **`null`** | Allowed | Not allowed (except `Nullable<T>`) |
| **Default value** | `null` | All fields zeroed |
| **Inheritance** | Full (one base class + interfaces); can be `abstract`/`sealed` | No inheritance from another struct; can implement interfaces; implicitly derives from `ValueType` |
| **Parameterless constructor** | Always allowed | Not before C# 10; allowed in C# 10+ (must initialize all fields) |
| **Field initializers** | Allowed | Not before C# 10; allowed in C# 10+ |
| **`static`** | Can be `static` | Cannot be `static` |
| **Performance** | Heap allocation + GC | No heap allocation; ideal for small values (≤ 16–24 bytes) |
| **Semantics** | Reference semantics (identity matters) | Value semantics (equality by value) |
| **Special forms** | `static`, `abstract`, `sealed`, `record` | `readonly struct`, `ref struct`, `record struct` |
| **Choose when** | Large/complex types, inheritance, shared state, `null` needed | Small immutable values (Point, Color, Money) |

```csharp
struct SPoint { public int X; }
class CPoint   { public int X; }

SPoint s1 = new SPoint { X = 1 };
SPoint s2 = s1; s2.X = 99;
Console.WriteLine(s1.X); // 1  → independent copy

CPoint c1 = new CPoint { X = 1 };
CPoint c2 = c1; c2.X = 99;
Console.WriteLine(c1.X); // 99 → same object
```

> **Practical rule**: Start with `class`. Switch to `struct` only when you have a clear performance or semantic reason (small, immutable, value-like data).

### What Is a `record`?

A **`record`** (C# 9+) is a type designed for **data-centric** scenarios. It generates, automatically:
- **Value-based equality** (`Equals`, `==`, `!=`) — two records with the same values are equal.
- **`GetHashCode`** consistent with equality.
- **`ToString`** producing a readable representation.
- **Deconstruct** (for positional records).
- **`with` expressions** for non-destructive mutation.

There are two flavors:

| Form | Kind | Example |
|---|---|---|
| `record class` (or just `record`) | Reference type | `public record Person(string Name, int Age);` |
| `record struct` (C# 10+) | Value type | `public record struct Point(int X, int Y);` |

**Example**:

```csharp
public record Person(string Name, int Age);

var p1 = new Person("Ali", 30);
var p2 = new Person("Ali", 30);
Console.WriteLine(p1 == p2);        // True — value equality
Console.WriteLine(p1);              // Person { Name = Ali, Age = 30 }

var p3 = p1 with { Age = 31 };      // non-destructive copy
Console.WriteLine(p3);              // Person { Name = Ali, Age = 31 }
```

**record vs class vs struct**:

| Aspect | `class` | `struct` | `record` (class) | `record struct` |
|---|---|---|---|---|
| **Kind** | Reference | Value | Reference | Value |
| **Equality** | Reference (unless overridden) | Value | **Value** (auto) | **Value** (auto) |
| **`ToString`** | Type name | Type name | **Readable, auto** | **Readable, auto** |
| **`with` expression** | ❌ | ❌ | ✅ | ✅ |
| **Inheritance** | ✅ | ❌ | ✅ (records can inherit records) | ❌ |
| **Mutability** | Mutable by default | Mutable by default | **Init-only by default** | Mutable by default (use `readonly record struct` for immutability) |
| **Best for** | Behavior-rich objects | Small values | **DTOs, messages, immutable data** | Small immutable data with value equality |

> **Note**: A `record` can still have methods, properties, and inheritance — it's a class (or struct) with **compiler-generated data semantics** bolted on. Use `record` when **equality by value** and **immutability** are what you want; use `class` when **identity** and **behavior** dominate.

---

## Quick Summary

> **Boxing** = value type → heap object (copy). **Unboxing** = heap object → value type (exact type required). Avoid via generics.
> **`class`** = reference, heap, inheritance, identity. **`struct`** = value, inline, no inheritance, copy semantics — for small data.
> **`record`** = class/struct with **auto value equality, `ToString`, and `with`** — ideal for immutable data-centric types.

## • What are ref, out and in parameters?*
# ref, out, and in Parameters in C#

## 1. The Core Idea

By default, C# passes arguments **by value** (a copy). The `ref`, `out`, and `in` modifiers change the **calling convention** so the method receives a **reference** to the caller's variable instead of a copy.

| Modifier | Direction | Must be initialized by caller? | Must be assigned by method? | Allows modification? | Purpose |
|---|---|---|---|---|---|
| `ref` | In + Out | ✅ Yes | ❌ No (optional) | ✅ Yes | Pass by reference for read/write |
| `out` | Out only | ❌ No | ✅ Yes (before return) | ✅ Yes | Return multiple values |
| `in` | In only | ✅ Yes | ❌ No | ❌ No (read-only) | Pass large structs by reference without copying |

---

## 2. `ref` — Pass by Reference (Read + Write)

The caller **must initialize** the variable. The method can read and modify it, and changes are visible to the caller.

```csharp
void Increment(ref int x) => x++;

int n = 5;
Increment(ref n);
Console.WriteLine(n);   // 6
```

**Key points**:
- `ref` must be written at **both** the call site and the declaration.
- The variable must be **definitely assigned** before the call.
- Works with both value types and reference types.

```csharp
void Replace(ref string s) => s = "new";

string text = "old";
Replace(ref text);
Console.WriteLine(text);   // "new"
```

> **Note**: For reference types, `ref` lets the method **reassign the reference itself**, not just mutate the object.

---

## 3. `out` — Output Parameter (Write Only)

The caller **does not need to initialize** the variable. The method **must assign** it before returning. Used to return **multiple values**.

```csharp
bool TryParse(string input, out int result)
{
    return int.TryParse(input, out result);
}

if (TryParse("123", out int value))
    Console.WriteLine(value);   // 123
```

**Key points**:
- The variable need **not** be initialized before the call.
- The method **must** assign it on every path before returning (compiler-enforced).
- `out` must be written at both the call site and the declaration.
- Since **C# 7**, you can declare the variable inline: `out int value`.

**Common pattern — Try methods**:

```csharp
public bool TryDivide(int a, int b, out int result)
{
    if (b == 0) { result = 0; return false; }
    result = a / b;
    return true;
}
```

---

## 4. `in` — Read-Only Reference (Input Only)

The caller **must initialize** the variable. The method receives a **read-only reference** — it **cannot reassign or modify** the parameter. Introduced in **C# 7.2**.

```csharp
double ComputeDistance(in Point a, in Point b)
{
    // a.X = 10;  // ❌ compile error — read-only
    double dx = a.X - b.X;
    double dy = a.Y - b.Y;
    return Math.Sqrt(dx * dx + dy * dy);
}

var p1 = new Point(0, 0);
var p2 = new Point(3, 4);
ComputeDistance(in p1, in p2);   // 5
```

**Key points**:
- Avoids **copying large structs** — passed by reference but read-only.
- The caller **may omit** `in` at the call site (the compiler infers it), but writing it is clearer.
- The method cannot modify the parameter or reassign it.
- Primarily a **performance optimization** for large structs.

> **Nuance**: A `readonly struct` passed with `in` avoids **defensive copies** entirely — the best combination for performance.

---

## 5. Side-by-Side Example

```csharp
void RefExample(ref int x)   { x = 10; }      // caller must init; may modify
void OutExample(out int x)   { x = 10; }      // caller need not init; must assign
void InExample(in int x)     { /* read only */ }

int a = 1;
RefExample(ref a);            // a = 10

int b;
OutExample(out b);            // b = 10

int c = 5;
InExample(in c);              // c unchanged
```

---

## 6. Comparison Table (Detailed)

| Aspect | `ref` | `out` | `in` |
|---|---|---|---|
| **Call-site keyword** | Required (`ref`) | Required (`out`) | Optional (recommended) |
| **Caller initialization** | Required | Not required | Required |
| **Method assignment** | Optional | Required | Not allowed |
| **Method can read** | ✅ Yes | ✅ Yes (after assignment) | ✅ Yes |
| **Method can modify** | ✅ Yes | ✅ Yes | ❌ No |
| **Overload distinction** | `ref` vs `out` vs `in` are distinct signatures | — | — |
| **Typical use** | Swap, mutate caller's variable | Return multiple values, Try-pattern | Large read-only structs |
| **Introduced** | C# 1.0 | C# 1.0 | C# 7.2 |

---

## 7. Important Rules & Gotchas

### a) `ref` and `out` are not interchangeable at the call site
```csharp
void M(ref int x) { }
int n = 0;
// M(out n);   // ❌ compile error — must match exactly
M(ref n);      // ✅
```

### b) Overloading by `ref`/`out`/`in`
You **can** overload methods that differ only by these modifiers — but **not** `ref` vs `out` alone (they're considered the same signature for overloading in some contexts; actually C# allows `ref`/`out` overloads to differ, but you cannot overload solely on `ref` vs `out` — the compiler treats them as the same signature for overload resolution purposes in most cases). In practice, avoid overloading on these modifiers — it's confusing.

### c) Properties and `ref`
You **cannot** pass a property with `ref`/`out` (properties are methods, not variables):
```csharp
public int Value { get; set; }
// M(ref Value);   // ❌ compile error
```
You can use a **local variable** and assign back.

### d) `in` and defensive copies
If you pass a **non-readonly struct** with `in`, the compiler may create a **defensive copy** when calling members — negating the performance benefit. Use `readonly struct` for best results.

### e) `ref readonly` return (C# 7.2)
Methods can return a **read-only reference**:
```csharp
ref readonly int GetFirst(int[] arr) => ref arr[0];
```

### f) `ref` locals and `ref` returns
```csharp
ref int GetRef(int[] arr) => ref arr[0];
ref int r = ref arr[0];
r = 99;   // modifies arr[0]
```

---

## 8. When to Use Which

| Scenario | Use |
|---|---|
| Method must modify caller's variable | `ref` |
| Return multiple values (Try-pattern) | `out` |
| Pass large struct without copying (read-only) | `in` |
| Swap two variables | `ref` |
| `int.TryParse`-style API | `out` |
| Performance-critical read-only struct parameter | `in` + `readonly struct` |

---

## 9. Quick Summary

> **`ref`** = read/write reference; caller initializes; method may modify.
> **`out`** = write-only reference; caller need not initialize; method **must** assign — for multiple return values.
> **`in`** = read-only reference; caller initializes; method cannot modify — for large structs without copying.

All three avoid copying, but differ in **direction** and **initialization guarantees** — the compiler enforces these contracts strictly.
