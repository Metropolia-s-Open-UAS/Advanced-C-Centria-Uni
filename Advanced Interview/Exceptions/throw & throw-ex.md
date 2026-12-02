# Difference Between `throw` and `throw ex`

## 1. The Short Answer

- **`throw;`** — re-throws the **current** exception and **preserves the original stack trace**. This is the correct way to re-throw.
- **`throw ex;`** — throws the exception object as if it originated **at the current line**, **resetting the stack trace** and losing the original failure location. **Avoid it.**

> The difference is entirely about the **stack trace** — the diagnostic breadcrumb that tells you where the exception actually started.

---

## 2. What Is a Stack Trace?

The `StackTrace` property records the sequence of method calls from the throw point up to the catch point. It's the single most valuable piece of information when debugging a production failure.

```
at DataService.Load() in DataService.cs:line 42      ← where it actually happened
at OrderService.Process() in OrderService.cs:line 18
at Program.Main() in Program.cs:line 9
```

If a re-throw destroys this, you lose the **origin** — and debugging becomes guesswork.

---

## 3. Side-by-Side Example

```csharp
public void Load()
{
    try
    {
        // deep in the call stack
        throw new InvalidOperationException("DB failed");
    }
    catch (Exception ex)
    {
        // ── Option A: throw; ──
        throw;        // stack trace preserved

        // ── Option B: throw ex; ──
        // throw ex;  // stack trace reset to THIS line
    }
}
```

### Resulting stack traces

**With `throw;`** ✅
```
at DataService.Load() in DataService.cs:line 42   ← original throw point
at OrderService.Process() in OrderService.cs:line 18
at Program.Main() in Program.cs:line 9
```

**With `throw ex;`** ❌
```
at DataService.Load() in DataService.cs:line 47   ← the catch line, not the origin
at OrderService.Process() in OrderService.cs:line 18
at Program.Main() in Program.cs:line 9
```

Notice how `throw ex;` makes it look like the exception originated **inside the catch block** — the real source (`line 42`) is gone. In deep call stacks, this can make the root cause untraceable.

---

## 4. Comparison Table

| Aspect | `throw;` | `throw ex;` |
|---|---|---|
| **Re-throws** | Current exception | The caught exception object |
| **Stack trace** | ✅ Preserved (original origin intact) | ❌ Reset (origin lost, points to the `throw` line) |
| **Recommended?** | ✅ Yes — always | ❌ No — anti-pattern |
| **Use case** | Log + propagate, cleanup then rethrow | Almost never |
| **Performance** | Cheap | Also cheap — but costly in lost diagnostics |
| **Compiler** | Must be inside a `catch` block | Allowed anywhere |

---

## 5. Why `throw ex;` Is Considered Harmful

- **Loses the origin** — you see the catch site, not where the failure began.
- **Breaks production diagnostics** — logs and APM tools (Application Insights, Sentry, etc.) report the wrong location.
- **Misleads debugging** — developers chase the wrong method.
- **No benefit** — there is virtually no scenario where resetting the trace is desirable.

> **Legacy note**: In .NET Framework 4.5+ and .NET Core, the runtime sometimes preserves part of the trace even with `throw ex;`, but you should **never rely on this** — behavior differs by runtime and JIT, and the original frame is still lost.

---

## 6. What If You Need to Add Context?

If you want to add information **without losing the original trace**, wrap the exception in a new one and pass the original as the **inner exception**:

```csharp
catch (IOException ex)
{
    throw new DataAccessException("Failed to load orders", ex);
    //                                         ↑ inner exception preserved
}
```

The resulting trace shows both the **wrapper** and the **original** (as `---> inner`):

```
DataAccessException: Failed to load orders
  ---> IOException: The file is locked
       at FileStream..ctor(...)          ← original trace intact
       at DataService.Load() ...
```

> Wrapping **preserves** the origin (as the inner exception) while adding context — the correct alternative to `throw ex;`.

---

## 7. When `throw;` Is Not Allowed

- `throw;` must appear **inside a `catch` block**. Outside a catch, the compiler errors: *"A throw statement with no expression is not allowed outside of a catch clause."*
- If you need to throw outside a catch, create a new exception: `throw new InvalidOperationException(...)`.

---

## 8. Quick Reference

```csharp
// ✅ Correct: preserve the trace
catch (Exception ex)
{
    _logger.LogError(ex, "Operation failed");
    throw;
}

// ❌ Wrong: destroys the trace
catch (Exception ex)
{
    _logger.LogError(ex, "Operation failed");
    throw ex;
}

// ✅ Correct: add context, keep the original as inner
catch (Exception ex)
{
    throw new MyAppException("Failed to process order", ex);
}

// ✅ Correct: throw a brand-new exception (no original to preserve)
if (value < 0)
    throw new ArgumentOutOfRangeException(nameof(value));
```

---

## 9. Summary

> **`throw;`** re-throws the **same** exception and **keeps the original stack trace** — the only correct way to re-throw.
> **`throw ex;`** re-throws the exception object but **resets the stack trace** to the current line — an anti-pattern that destroys diagnostics.
> If you need to add context, **wrap** the exception (`throw new X(..., ex)`) instead of re-throwing it.
