# string vs StringBuilder — Differences & Why Strings Are Immutable

## 1. The Core Difference

- **`string`** is **immutable** — every "modification" creates a **new** string object. Great for reading/sharing, terrible for repeated concatenation.
- **`StringBuilder`** is **mutable** — it holds an internal resizable buffer and modifies it **in place**, avoiding repeated allocations.

---

## 2. Comparison Table

| Aspect | `string` | `StringBuilder` |
|---|---|---|
| **Mutability** | ❌ Immutable (every change creates a new object) | ✅ Mutable (changes in place) |
| **Namespace** | `System` | `System.Text` |
| **Type** | Reference type (but behaves value-like) | Reference type |
| **Memory** | New object per modification → GC pressure | Internal char buffer, resized as needed |
| **Concatenation in loops** | ❌ Very slow (O(n²) allocations) | ✅ Fast (amortized O(n)) |
| **Thread safety** | ✅ Inherently thread-safe (immutable) | ❌ Not thread-safe |
| **Equality** | Value equality (`==` compares content) | Reference equality (no `==` override) |
| **Use for** | Fixed/read-only text, few operations | Many modifications, loops, building large text |
| **Conversion** | — | `.ToString()` to get a `string` |
| **Interning** | ✅ Supported (`string.Intern`) | ❌ Not applicable |

---

## 3. Performance Example

```csharp
// ❌ Slow: creates ~10,000 intermediate strings
string result = "";
for (int i = 0; i < 10_000; i++)
    result += i.ToString();

// ✅ Fast: one buffer, modified in place
var sb = new StringBuilder();
for (int i = 0; i < 10_000; i++)
    sb.Append(i);
string result2 = sb.ToString();
```

> Rule of thumb: **more than a few concatenations in a loop → use `StringBuilder`**. For 2–3 pieces, `string` (or interpolation) is fine and clearer.

---

## 4. Key `StringBuilder` Members

```csharp
var sb = new StringBuilder();
sb.Append("Hello");
sb.Append(' ');
sb.Append("World");
sb.Insert(0, ">> ");
sb.Replace("World", "C#");
sb.Remove(0, 3);
Console.WriteLine(sb.ToString());   // Hello C#

// Pre-size the buffer if you know the approximate length
var sb2 = new StringBuilder(capacity: 1024);
```

---

## 5. Why Are Strings Immutable?

Immutability is a **deliberate design decision**, not a technical limitation. The main reasons:

### a) Safety & Thread Safety
An immutable string can be **shared freely** across methods and threads without locks — no code can accidentally (or maliciously) change the content another piece of code relies on. This eliminates a whole class of concurrency bugs.

### b) The String Intern Pool
Because strings never change, the CLR can **intern** identical literals so many variables point to the **same memory**. This saves memory and makes reference comparison fast. If strings were mutable, changing one would corrupt every variable sharing that instance.

### c) Predictable Value Semantics
Although `string` is a reference type, immutability makes it behave like a value type in everyday use. Passing a string to a method can't alter the caller's value — any "change" produces a new string. This matches programmer intuition and avoids defensive copying.

### d) Safe Use as Dictionary Keys / Hash Codes
A string's hash code can be **cached** and remains valid forever. If strings were mutable, mutating a key after inserting it into a `Dictionary` would corrupt the hash table.

### e) Security
Strings often carry sensitive data (paths, connection strings, tokens). Immutability prevents a shared reference from being altered unexpectedly by another component.

---

## 6. What Happens on "Modification"?

Methods like `Replace`, `ToUpper`, `Substring`, `Trim` **do not change** the original — they **return a new string**:

```csharp
string s = "hello";
string u = s.ToUpper();   // new object "HELLO"
Console.WriteLine(s);     // still "hello"
Console.WriteLine(ReferenceEquals(s, u)); // False
```

> **Note**: Compilers/JIT may optimize some cases, and `string.Concat` for a few operands is efficient. The problem is **repeated** modification in loops.

---

## 7. When to Use Which

| Scenario | Use |
|---|---|
| Fixed text, config values, messages | `string` |
| A few concatenations / interpolation | `string` |
| Building text in a loop (dozens+ iterations) | `StringBuilder` |
| Constructing large documents (SQL, HTML, JSON) | `StringBuilder` |
| Text shared across threads | `string` (immutable, safe) |
| Frequent `Insert`/`Remove`/`Replace` | `StringBuilder` |

---

## 8. Quick Summary

> **`string`** = immutable, safe, shareable, great for reading — but each change allocates a new object.
> **`StringBuilder`** = mutable buffer, great for building/modifying text repeatedly.
> **Immutability** buys thread safety, interning, cached hash codes, and predictable value semantics — at the cost of allocations on modification.
