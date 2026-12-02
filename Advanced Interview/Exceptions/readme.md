## • What is the base exception hierarchy (Exception, SystemException, ApplicationException)?
The base exception hierarchy in .NET starts with `System.Exception` as the root. Historically, it was intended that all exceptions would derive from one of two direct subclasses: `SystemException` (thrown by the runtime) or `ApplicationException` (thrown by user code). However, in modern .NET development, `ApplicationException` is considered obsolete and should not be used for custom exceptions.

### 🏛️ The Core Hierarchy

The structure is straightforward, with `System.Exception` at the top :

*   **`System.Exception`**: This is the base class for **all** exceptions. It provides the core properties like `Message`, `StackTrace`, and `InnerException` that are essential for debugging and error handling .
*   **`System.SystemException`**: This class was designed as the base for exceptions **thrown by the .NET runtime** itself. Examples include `NullReferenceException`, `IndexOutOfRangeException`, and `ArgumentException`. It is generally not recommended to throw or catch this type directly in your own code .
*   **`System.ApplicationException`**: This class was originally intended as the base for **custom, application-specific exceptions**. However, Microsoft's official guidance has changed, and it is now recommended that custom exceptions derive **directly from `System.Exception`** instead . The reason is that the original design principle (SystemException for runtime, ApplicationException for app) was not followed consistently by the .NET Framework itself, rendering the distinction meaningless .

### 📝 Practical Guidance for Custom Exceptions

When you need to create a custom exception for your application, follow this modern best practice:

*   **Inherit directly from `System.Exception`**, not `ApplicationException`. This is the current recommended approach .
*   **End your class name with the word `Exception`** (e.g., `UserNotFoundException`).
*   **Provide standard constructors**, including a parameterless one, one that takes a message, and one that takes a message and an inner exception .

```csharp
// Recommended approach for a custom exception
public class MyCustomException : Exception
{
    public MyCustomException() { }
    public MyCustomException(string message) : base(message) { }
    public MyCustomException(string message, Exception inner) : base(message, inner) { }
}
```

In summary, while the three-class hierarchy exists, the practical takeaway is simple: **derive your custom exceptions from `System.Exception`** and treat `SystemException` and `ApplicationException` as historical artifacts you are unlikely to interact with directly.

# How `try`, `catch`, `finally`, and `throw` Work in C#

## 1. The Big Picture

Exception handling in C# is built around four keywords:

| Keyword | Role |
|---|---|
| `try` | Wraps code that **might throw** — the "protected" block |
| `catch` | Handles a specific exception type — runs only if a matching exception is thrown |
| `finally` | Cleanup block — **always runs**, whether or not an exception occurred |
| `throw` | **Raises** an exception (or re-raises the current one) |

```csharp
try
{
    // risky code
}
catch (SpecificException ex)
{
    // handle it
}
finally
{
    // cleanup — always runs
}
```

---

## 2. `try` — The Protected Block

- Contains code that may throw.
- Must be followed by **at least one** `catch` **or** a `finally` (or both).
- You **cannot** have `try` alone.
- Variables declared inside `try` are **not visible** in `catch`/`finally` — declare them before the `try` if needed.

```csharp
try
{
    int x = int.Parse("abc");   // throws FormatException
}
catch (FormatException ex)
{
    Console.WriteLine($"Bad input: {ex.Message}");
}
```

---

## 3. `catch` — Handling Exceptions

### a) Catching a specific type
```csharp
try
{
    var data = File.ReadAllText("missing.txt");
}
catch (FileNotFoundException ex)
{
    Console.WriteLine($"File not found: {ex.FileName}");
}
```

### b) Multiple catch blocks (order matters!)
More **specific** types must come **before** more general ones — otherwise the compiler errors ("unreachable catch").

```csharp
try
{
    // ...
}
catch (ArgumentNullException ex)      // most specific first
{
    // ...
}
catch (ArgumentException ex)          // base of the above
{
    // ...
}
catch (Exception ex)                  // catch-all last
{
    // ...
}
```

### c) Catch without a variable
```csharp
catch (IOException)   // type only — you don't need the object
{
    // ...
}
```

### d) Catch-all
```csharp
catch (Exception ex)   // catches everything
{
    // log, rethrow, etc.
}
```

### e) Exception filters (`when`)
Run a condition **before** entering the catch block — if false, the exception keeps propagating.

```csharp
catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
{
    // only handles 404
}
```

> Filters are powerful: the stack trace is **not unwound** if the filter returns false, preserving diagnostics.

---

## 4. `finally` — Guaranteed Cleanup

- **Always runs** — whether the `try` succeeds, throws, or even if the `catch` itself throws.
- Runs **before** the exception continues propagating (if unhandled).
- Runs even if the `try` block contains `return`, `break`, or `continue`.
- Used for releasing resources: closing files, disposing connections, releasing locks.

```csharp
StreamReader reader = null;
try
{
    reader = new StreamReader("data.txt");
    return reader.ReadToEnd();
}
finally
{
    reader?.Dispose();   // always runs, even on return or exception
}
```

> **Modern alternative**: `using` / `using var` compiles to `try/finally` with `Dispose()`. Prefer it for `IDisposable` resources.

```csharp
using var reader = new StreamReader("data.txt");
return reader.ReadToEnd();   // Dispose called automatically
```

**Edge case**: `finally` does **not** run if the process is terminated (`Environment.FailFast`, `StackOverflowException`, power loss, `kill -9`).

---

## 5. `throw` — Raising Exceptions

### a) Throw a new exception
```csharp
if (amount < 0)
    throw new ArgumentOutOfRangeException(nameof(amount), "Must be non-negative");
```

### b) Re-throw the current exception — `throw;`
Preserves the **original stack trace**. This is the correct way to re-throw.

```csharp
catch (Exception ex)
{
    Log(ex);
    throw;          // ✅ preserves stack trace
}
```

### c) ❌ `throw ex;` — resets the stack trace
```csharp
catch (Exception ex)
{
    throw ex;       // ❌ loses original stack trace — avoid!
}
```

### d) Wrap and re-throw with context
```csharp
catch (IOException ex)
{
    throw new DataAccessException("Failed to load data", ex);  // inner exception preserved
}
```

### e) `throw` expression (C# 7+)
```csharp
public string Name
{
    get => _name ?? throw new InvalidOperationException("Name not set");
}
```

---

## 6. Execution Flow — Step by Step

### Case 1: No exception
```
try { ... } → catch skipped → finally runs → execution continues
```

### Case 2: Exception caught
```
try throws → matching catch runs → finally runs → execution continues after try/catch/finally
```

### Case 3: Exception not caught
```
try throws → no matching catch → finally runs → exception propagates up the call stack
```

### Case 4: `return` inside `try`
```
try { return x; } → finally runs → value returned
```
The `finally` block executes **before** the method actually returns.

### Case 5: Exception inside `catch`
```
try throws → catch throws a new exception → finally still runs → new exception propagates
```

### Visual flow
```csharp
try
{
    Console.WriteLine("A");
    throw new Exception("boom");
    // Console.WriteLine("B");  // never reached
}
catch (Exception ex)
{
    Console.WriteLine("C");     // runs
}
finally
{
    Console.WriteLine("D");     // always runs
}
Console.WriteLine("E");         // runs after handling
// Output: A, C, D, E
```

---

## 7. `try`/`catch`/`finally` Rules & Gotchas

| Rule | Detail |
|---|---|
| **`try` needs `catch` or `finally`** | Cannot stand alone |
| **Catch order** | Specific → general; otherwise compile error |
| **`finally` always runs** | Except process termination |
| **`return` in `finally` is forbidden** | Compiler error — it would swallow exceptions |
| **`throw;` vs `throw ex;`** | Always prefer `throw;` to preserve the stack trace |
| **Don't catch `Exception` blindly** | Catch only what you can handle; log and rethrow the rest |
| **Don't use exceptions for flow control** | They're for exceptional cases, not normal branching |
| **Filters preserve the stack** | `when` clauses are evaluated before unwinding |
| **`using` ≈ `try/finally`** | Prefer `using` for `IDisposable` |

---

## 8. Common Patterns

### Try-Parse pattern (no exceptions for expected failures)
```csharp
if (int.TryParse(input, out int value))
    Use(value);
else
    HandleBadInput();
```

### Log and rethrow
```csharp
catch (Exception ex)
{
    _logger.LogError(ex, "Operation failed");
    throw;   // let the caller decide
}
```

### Wrap with context
```csharp
catch (SqlException ex)
{
    throw new RepositoryException("Failed to save order", ex);
}
```

### Cleanup with `finally`
```csharp
var lockTaken = false;
try
{
    Monitor.Enter(_gate, ref lockTaken);
    // critical section
}
finally
{
    if (lockTaken) Monitor.Exit(_gate);
}
```

### `using` for disposables
```csharp
using var connection = new SqlConnection(connStr);
connection.Open();
// Dispose called automatically, even on exception
```

---

## 9. Quick Summary

> **`try`** = "watch this code." **`catch`** = "handle this type of failure." **`finally`** = "always clean up." **`throw`** = "signal a failure."
> **Flow**: `try` → (on exception) matching `catch` → `finally` → continue or propagate.
> **Golden rules**: catch only what you can handle, order catches specific→general, use `throw;` (not `throw ex;`), and prefer `using` over manual `finally` for disposables.
