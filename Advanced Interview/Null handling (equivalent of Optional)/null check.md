# When Should Null Checks Be Used?

## 1. The Core Principle

> **Null checks belong at the boundaries** — where data enters your code from an **untrusted or unpredictable source**. Inside your own code, design types so that `null` **cannot occur** (nullable reference types, required members, non-null defaults), and let the compiler enforce it.

This is often called the **"parse, don't validate"** or **"validate at the boundary"** principle: check once at entry, then work with **non-nullable** types internally.

---

## 2. Where Null Checks ARE Necessary (Boundaries)

### a) Public API parameters (defensive programming)

Any `public`/`protected` method that accepts a reference type from **external callers** should validate.

```csharp
public void Register(string email, string password)
{
    ArgumentNullException.ThrowIfNull(email);      // .NET 6+
    ArgumentNullException.ThrowIfNull(password);
    // ... rest of the method can assume non-null
}
```

> **Why**: Callers may be external assemblies, reflection, or legacy code compiled with NRT disabled — the compiler can't guarantee anything.

### b) Deserialized data (JSON, XML, form input)

Deserializers can produce `null` for missing fields regardless of your annotations.

```csharp
var user = JsonSerializer.Deserialize<User>(json);
if (user is null)
    throw new InvalidDataException("Invalid user payload");

if (string.IsNullOrWhiteSpace(user.Name))
    throw new InvalidDataException("Name is required");
```

### c) Database results / ORM queries

`FirstOrDefault`, `SingleOrDefault`, `Find`, and raw SQL can return `null`.

```csharp
var order = _db.Orders.FirstOrDefault(o => o.Id == id);
if (order is null)
    return NotFound();

// Now order is non-null
```

### d) External service / HTTP responses

APIs may return `null`, empty bodies, or unexpected shapes.

```csharp
var response = await _client.GetFromJsonAsync<WeatherDto>(url);
if (response?.Temperature is null)
    return Fallback();
```

### e) Configuration / environment variables

```csharp
var connStr = Environment.GetEnvironmentVariable("DB_CONNECTION");
if (string.IsNullOrEmpty(connStr))
    throw new InvalidOperationException("DB_CONNECTION is not set");
```

### f) Dictionary / collection lookups that may miss

```csharp
if (dict.TryGetValue(key, out var value))
    Use(value);
else
    HandleMissing();
```

### g) `as` casts (return `null` on failure)

```csharp
var button = sender as Button;
if (button is null) return;
```

### h) Event handlers (sender may be null)

```csharp
void OnClick(object? sender, EventArgs e)
{
    if (sender is not Button btn) return;
    // use btn safely
}
```

### i) Optional dependencies / nullable fields

```csharp
if (_logger is not null)
    _logger.Log("...");

// Or with ?. 
_logger?.Log("...");
```

---

## 3. Where Null Checks Are NOT Needed (Internal Code)

### a) Non-nullable parameters (NRT enabled)

If the compiler knows a value is non-null, **don't re-check it**:

```csharp
// ❌ Redundant — compiler already guarantees non-null
public void Process(string name)
{
    if (name is null) throw new ArgumentNullException(nameof(name));  // noisy
    Console.WriteLine(name.Length);
}

// ✅ Trust the compiler
public void Process(string name)
{
    Console.WriteLine(name.Length);   // no check needed
}
```

### b) After a successful null check (flow analysis)

```csharp
if (name is null) return;
Console.WriteLine(name.Length);   // ✅ compiler knows it's non-null — no re-check
```

### c) Newly constructed objects

```csharp
var list = new List<int>();       // never null
list.Add(1);                      // no check needed
```

### d) `required` members / initialized properties

```csharp
public class Person
{
    public required string Name { get; set; }
}

var p = new Person { Name = "Ali" };
Console.WriteLine(p.Name.Length);  // ✅ compiler guarantees Name is set
```

### e) Value types (unless nullable)

```csharp
int x = 5;
// x is never null — no check needed

int? y = GetValue();
if (y.HasValue)
    Use(y.Value);   // check only for nullable value types
```

---

## 4. The Decision Flowchart

```
Is the value a reference type (or T?)?
│
├─ No (non-nullable value type) → NO check needed
│
└─ Yes → Where did it come from?
    │
    ├─ External boundary (API, JSON, DB, HTTP, config, env)
    │   → ✅ CHECK (defensive) — validate once at entry
    │
    ├─ Untrusted cast (`as`) or event sender
    │   → ✅ CHECK
    │
    ├─ Your own code, NRT-enabled, non-nullable type
    │   → ❌ NO check — trust the compiler
    │
    └─ Your own code, but nullable (`string?`)
        → ✅ CHECK before dereferencing (or use `?.`/`??`)
```

---

## 5. How to Check — Choosing the Right Tool

| Situation | Best approach |
|---|---|
| Public API parameter | `ArgumentNullException.ThrowIfNull(x)` |
| Optional value, need fallback | `x ?? fallback` |
| Optional value, may skip operation | `x?.Method()` |
| Nullable value type | `x.HasValue` / `x is not null` |
| Dictionary lookup | `TryGetValue` |
| Type check + cast | `x is Button b` |
| Complex condition | `x is { Length: > 0 }` (pattern) |
| Legacy code, no NRT | explicit `if (x is null) throw ...` |

### Prefer `is null` over `== null`

```csharp
if (value is null) return;   // ✅ robust — ignores overloaded ==
if (value == null) return;   // ⚠️ can be affected by operator overloads
```

---

## 6. Null Checks vs Nullable Reference Types

NRT and null checks are **complementary**, not alternatives:

| Mechanism | Role |
|---|---|
| **NRT annotations** (`string?` vs `string`) | **Document** intent and let the compiler **warn** at compile time |
| **Null checks** | **Enforce** at runtime, especially at **boundaries** the compiler can't see |

```csharp
// NRT says: this parameter is non-nullable
public void Process(string name)
{
    // But external callers might still pass null (legacy code, reflection)
    ArgumentNullException.ThrowIfNull(name);   // runtime guard at the boundary
    // ...
}
```

> **Best practice**: enable NRT **and** validate at public boundaries. NRT catches bugs in *your* code; null checks protect against *external* callers.

---

## 7. Anti-Patterns to Avoid

| Anti-pattern | Why it's bad | Better |
|---|---|---|
| **Checking everywhere** ("defensive null paranoia") | Noise, hides real contracts, slows code | Check at boundaries; trust NRT internally |
| **`if (x != null) { ... }` wrapping entire methods** | Obscures logic | Guard clause at top: `if (x is null) return;` |
| **Returning `null` instead of throwing** | Forces every caller to check | Return `bool TryX(out T)` or throw |
| **Using `!` to silence warnings** | Hides bugs | Handle the null case properly |
| **`catch (NullReferenceException)`** | Treats a bug as expected flow | Prevent it with checks/NRT |
| **Checking `== null` on types with overloaded `==`** | Can behave unexpectedly | Use `is null` |

---

## 8. Practical Guidelines Summary

| Guideline | Detail |
|---|---|
| **✅ Check at boundaries** | Public APIs, deserialization, DB, HTTP, config, env vars |
| **✅ Check untrusted casts** | `as`, event `sender`, reflection results |
| **✅ Check nullable types before use** | `string?`, `T?` — use `?.`, `??`, or explicit checks |
| **❌ Don't check non-nullable internal values** | Trust NRT and `required` |
| **❌ Don't re-check after a guard clause** | Flow analysis already knows |
| **❌ Don't catch `NullReferenceException`** | Fix the cause instead |
| **✅ Prefer `is null`** | Robust against operator overloads |
| **✅ Use `ArgumentNullException.ThrowIfNull`** | Concise, correct parameter name |
| **✅ Design out null** | Non-null defaults, `required`, `TryX` patterns, empty collections instead of null |

---

## 9. Quick Summary

> **Null checks belong at the boundaries** — where data enters from external, untrusted, or unpredictable sources (public APIs, JSON, DB, HTTP, config, casts, events).
> **Inside your code**, use **nullable reference types** + **`required`** + **non-null defaults** to make `null` impossible — and let the compiler enforce it.
> **Don't** check everywhere (noise), re-check after guard clauses (redundant), or catch `NullReferenceException` (symptom, not cause).
> **Design principle**: *"Validate once at the edge, then work with non-nullable types in the core."*
