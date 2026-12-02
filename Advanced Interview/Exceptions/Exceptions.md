# Common Exceptions & Creating Custom Exceptions

## Part 1: Common Exceptions (with Examples)

### a) `NullReferenceException`

**When**: You access a member (method, property, field, indexer) on a reference that is `null`.

**Example**:
```csharp
string name = null;
int length = name.Length;   // 💥 NullReferenceException
```

**Typical causes**: uninitialized fields, failed lookups returning `null`, missing null checks, chained property access.

**How to prevent**:
```csharp
// Null-conditional operator
int? length = name?.Length;

// Null-coalescing
string safe = name ?? "unknown";

// Guard clause
if (name is null) throw new ArgumentNullException(nameof(name));

// Nullable reference types (C# 8+) — compiler warnings
#nullable enable
string? maybeNull = GetName();
```

> `NullReferenceException` is almost always a **bug**, not an expected condition — fix the cause, don't catch it.

---

### b) `ArgumentException` (and its derived types)

**When**: A method receives an argument that is **invalid** — wrong value, out of range, null when not allowed, etc.

**Derived types** (prefer these — more specific):

| Exception | When |
|---|---|
| `ArgumentNullException` | Argument is `null` but must not be |
| `ArgumentOutOfRangeException` | Value is outside the allowed range |
| `ArgumentException` | General invalid argument |

**Example**:
```csharp
public void SetAge(int age)
{
    if (age < 0 || age > 150)
        throw new ArgumentOutOfRangeException(nameof(age), age, "Age must be 0–150");
}

public void Register(string email)
{
    if (email is null)
        throw new ArgumentNullException(nameof(email));
}
```

**Usage**:
```csharp
try
{
    SetAge(-5);
}
catch (ArgumentOutOfRangeException ex)
{
    Console.WriteLine($"{ex.ParamName}: {ex.Message}");
}
```

> `ArgumentException` signals **caller error** — a programming mistake, not a runtime condition. It should generally **not** be caught; fix the calling code.

---

### c) `InvalidOperationException`

**When**: A method call is **invalid for the object's current state** — even though the arguments are fine. The object isn't in a state that allows the operation.

**Example**:
```csharp
public class Stack<T>
{
    private readonly List<T> _items = new();

    public T Pop()
    {
        if (_items.Count == 0)
            throw new InvalidOperationException("Stack is empty.");
        var item = _items[^1];
        _items.RemoveAt(_items.Count - 1);
        return item;
    }
}
```

**Other common cases**:
- Modifying a collection while enumerating it.
- Calling `MoveNext()` after `Dispose()` on an enumerator.
- Using a disposed object.
- Opening an already-open connection.

```csharp
var list = new List<int> { 1, 2, 3 };
foreach (var x in list)
    list.Add(x);   // 💥 InvalidOperationException: Collection was modified
```

> Distinction: `ArgumentException` = "your input is wrong"; `InvalidOperationException` = "the object's state doesn't allow this."

---

## Part 2: Creating a Custom Exception

### a) Best Practices (Modern Guidance)

1. **Inherit directly from `System.Exception`** — not `ApplicationException` (obsolete guidance).
2. **Name it `SomethingException`** — end with `Exception`.
3. **Provide the three standard constructors**:
   - parameterless
   - `(string message)`
   - `(string message, Exception innerException)`
4. **Mark it `[Serializable]`** only if you need binary serialization (rare in modern .NET; `BinaryFormatter` is obsolete).
5. **Add extra properties** only when they carry genuinely useful context.
6. **Don't over-create** — use built-in exceptions when they fit.

---

### b) Minimal Custom Exception

```csharp
public class OrderNotFoundException : Exception
{
    public OrderNotFoundException() { }
    public OrderNotFoundException(string message) : base(message) { }
    public OrderNotFoundException(string message, Exception inner)
        : base(message, inner) { }
}
```

**Usage**:
```csharp
public Order GetOrder(int id)
{
    var order = _repo.Find(id);
    if (order is null)
        throw new OrderNotFoundException($"Order {id} was not found.");
    return order;
}

// Caller
try
{
    var order = GetOrder(42);
}
catch (OrderNotFoundException ex)
{
    Console.WriteLine(ex.Message);
}
```

---

### c) Custom Exception with Extra Context

```csharp
public class PaymentFailedException : Exception
{
    public string TransactionId { get; }
    public decimal Amount { get; }

    public PaymentFailedException() { }

    public PaymentFailedException(string message) : base(message) { }

    public PaymentFailedException(string message, Exception inner)
        : base(message, inner) { }

    public PaymentFailedException(string message, string transactionId, decimal amount)
        : base(message)
    {
        TransactionId = transactionId;
        Amount = amount;
    }
}
```

**Usage**:
```csharp
throw new PaymentFailedException(
    "Card was declined.",
    transactionId: "TXN-9981",
    amount: 249.99m);
```

The extra properties let callers make decisions (e.g., retry logic based on `TransactionId`) and give logs richer context.

---

### d) Wrapping and Re-throwing with Context

When catching a low-level exception and adding domain meaning, **preserve the original** as the inner exception:

```csharp
try
{
    _gateway.Charge(card, amount);
}
catch (HttpRequestException ex)
{
    throw new PaymentFailedException("Payment gateway unreachable.", ex);
    //                                                        ↑ inner preserved
}
```

This keeps the original stack trace accessible via `ex.InnerException`.

---

### e) When NOT to Create a Custom Exception

| Situation | Better choice |
|---|---|
| Argument is null/invalid | `ArgumentNullException` / `ArgumentOutOfRangeException` |
| Object state disallows the call | `InvalidOperationException` |
| Key not found in a dictionary | `KeyNotFoundException` |
| Index out of bounds | `IndexOutOfRangeException` |
| Not supported by this implementation | `NotSupportedException` |
| Caller lacks permission | `UnauthorizedAccessException` |

> Create a custom exception **only** when callers need to **catch it specifically** and it represents a **distinct domain failure** that built-in exceptions don't capture.

---

## Summary Table

| Exception | Meaning | Typical trigger | Catch? |
|---|---|---|---|
| `NullReferenceException` | Dereferenced `null` | Missing null check | ❌ Fix the bug |
| `ArgumentException` | Invalid argument | Bad input to a method | Usually ❌ fix the caller |
| `InvalidOperationException` | Invalid for current state | Empty stack `Pop()`, modified collection | Sometimes ✅ (recoverable state) |
| **Custom exception** | Domain-specific failure | Business rule violation | ✅ Yes — that's the point |

> **Rule of thumb**: Throw **built-in** exceptions for programming errors (argument/state). Throw **custom** exceptions for **domain failures** that callers are expected to handle. Always provide the three standard constructors and preserve inner exceptions when wrapping.
