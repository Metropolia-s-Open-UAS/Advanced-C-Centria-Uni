# Func, Action, Predicate, and Built-in Delegates

## 1. Why Built-in Delegates?

C# defines a set of **generic delegates** in the BCL (`System` namespace) that cover almost every method signature. Instead of declaring your own delegate types, you use these — they are **type-safe**, **reusable**, and recognized by the compiler and APIs.

> **Rule of thumb**: use built-in delegates unless you need a **named, self-documenting** type for an event or public API.

---

## 2. The Big Three: `Func`, `Action`, `Predicate`

### a) `Func<...>` — Returns a Value

`Func` represents a method that **returns a value**. The **last type parameter is the return type**; all preceding parameters are inputs.

```csharp
Func<TResult>              // () => TResult
Func<T, TResult>           // (T) => TResult
Func<T1, T2, TResult>      // (T1, T2) => TResult
// ... up to 16 input parameters
Func<T1,...,T16, TResult>
```

```csharp
Func<int>          getRandom = () => 42;
Func<int, int>     square    = x => x * x;
Func<int, int, int> add      = (a, b) => a + b;
Func<string, bool> isLong    = s => s.Length > 10;
```

> **Memory aid**: `Func` = "**F**unction that returns something." The **last** generic argument is the return type.

---

### b) `Action<...>` — Returns Nothing (`void`)

`Action` represents a method that **returns `void`**. All type parameters are inputs.

```csharp
Action                    // () => void
Action<T>                 // (T) => void
Action<T1, T2>            // (T1, T2) => void
// ... up to 16 parameters
```

```csharp
Action                sayHi    = () => Console.WriteLine("Hi");
Action<string>        print    = s => Console.WriteLine(s);
Action<int, int>      printSum = (a, b) => Console.WriteLine(a + b);
```

> **Memory aid**: `Action` = "**A**ction with no result" — it does something but returns nothing.

---

### c) `Predicate<T>` — Returns `bool`

`Predicate<T>` represents a method that takes **one `T`** and returns **`bool`**. It's essentially `Func<T, bool>` but with a **named, semantic** type.

```csharp
Predicate<T>   // (T) => bool
```

```csharp
Predicate<int>    isEven    = n => n % 2 == 0;
Predicate<string> isNotEmpty = s => !string.IsNullOrEmpty(s);

var evens = numbers.FindAll(isEven);   // List<T>.FindAll takes Predicate<T>
```

> **Note**: `Predicate<T>` predates `Func<T, bool>` and is still used by older APIs (`List<T>.Find`, `FindAll`, `RemoveAll`, `Exists`, `TrueForAll`). New code often uses `Func<T, bool>` instead.

---

## 3. Side-by-Side

| Delegate | Signature | Returns | Typical use |
|---|---|---|---|
| **`Action`** | `void()` | Nothing | Side effects, callbacks |
| **`Action<T>`** | `void(T)` | Nothing | `ForEach`, logging, events |
| **`Func<TResult>`** | `TResult()` | Value | Factories, lazy values |
| **`Func<T, TResult>`** | `TResult(T)` | Value | `Select`, transformations |
| **`Func<T1, T2, TResult>`** | `TResult(T1, T2)` | Value | `Aggregate`, custom logic |
| **`Predicate<T>`** | `bool(T)` | `bool` | `Find`, `RemoveAll`, filtering |

```csharp
Func<int, bool>     f1 = n => n > 0;     // same shape as...
Predicate<int>      p1 = n => n > 0;     // ...this, but different types
```

> `Func<T, bool>` and `Predicate<T>` are **not interchangeable** — they're distinct delegate types. `List<T>.FindAll` needs a `Predicate<T>`, not a `Func<T, bool>`.

---

## 4. List of Built-in Delegates (Complete)

### a) General-purpose (System namespace)

| Delegate | Signature | Notes |
|---|---|---|
| **`Action`** | `void()` | No params, no return |
| **`Action<T>`** | `void(T)` | 1–16 params, no return |
| **`Action<T1, T2>`** … `Action<...,T16>` | `void(...)` | Up to 16 params |
| **`Func<TResult>`** | `TResult()` | No params, returns value |
| **`Func<T, TResult>`** … `Func<...,T16, TResult>` | `TResult(...)` | Up to 16 inputs + return |
| **`Predicate<T>`** | `bool(T)` | Returns `bool` |
| **`Comparison<T>`** | `int(T, T)` | Compares two items (used by `Sort`) |
| **`Converter<TInput, TOutput>`** | `TOutput(TInput)` | Converts one type to another |
| **`EventHandler`** | `void(object, EventArgs)` | Standard event handler |
| **`EventHandler<T>`** | `void(object, T)` | Generic event handler |

### b) Specialized (other namespaces)

| Delegate | Signature | Namespace | Use |
|---|---|---|---|
| **`Func<T, TResult>`** variants | — | `System` | LINQ |
| **`AsyncCallback`** | `void(IAsyncResult)` | `System` | Legacy async |
| **`WaitCallback`** | `void(object)` | `System.Threading` | Thread pool |
| **`ThreadStart`** | `void()` | `System.Threading` | Thread entry |
| **`ParameterizedThreadStart`** | `void(object)` | `System.Threading` | Thread with arg |
| **`PropertyChangedEventHandler`** | `void(object, PropertyChangedEventArgs)` | `System.ComponentModel` | INotifyPropertyChanged |
| **`MatchEvaluator`** | `string(Match)` | `System.Text.RegularExpressions` | Regex replace |
| **`AssemblyLoadEventHandler`** | `void(object, AssemblyLoadEventArgs)` | `System` | Assembly loading |

### c) `System.Linq` delegates

LINQ uses `Func` and `Action` extensively — no separate delegate types:

```csharp
Where(Func<T, bool>)           // predicate
Select(Func<T, TResult>)       // projection
OrderBy(Func<T, TKey>)         // key selector
Aggregate(Func<TAcc, T, TAcc>) // fold
ForEach(Action<T>)             // side effect
```

---

## 5. Practical Examples

### `Func` — transformation

```csharp
Func<string, int> parse = s => int.Parse(s);
int n = parse("42");

// LINQ
var lengths = words.Select(w => w.Length);   // Func<string, int>
```

### `Action` — side effect

```csharp
Action<string> log = msg => Console.WriteLine($"[LOG] {msg}");
log("Started");

// LINQ
numbers.ToList().ForEach(n => Console.WriteLine(n));
```

### `Predicate` — filtering (older APIs)

```csharp
Predicate<int> isEven = n => n % 2 == 0;
var evens = numbers.FindAll(isEven);     // List<T>.FindAll
numbers.RemoveAll(isEven);                // List<T>.RemoveAll
```

### `Comparison` — custom sorting

```csharp
Comparison<Person> byAge = (a, b) => a.Age.CompareTo(b.Age);
people.Sort(byAge);
```

### `Converter` — type conversion

```csharp
Converter<int, string> toStr = n => n.ToString();
var strings = numbers.ConvertAll(toStr);   // List<T>.ConvertAll
```

### `EventHandler` — events

```csharp
public event EventHandler? Clicked;
Clicked?.Invoke(this, EventArgs.Empty);

// With data
public event EventHandler<OrderEventArgs>? OrderPlaced;
OrderPlaced?.Invoke(this, new OrderEventArgs(orderId));
```

---

## 6. Custom Delegate vs Built-in

| Aspect | Built-in (`Func`/`Action`) | Custom delegate |
|---|---|---|
| **Declaration needed** | ❌ No | ✅ Yes (`public delegate ...`) |
| **Semantic clarity** | ⚠️ Generic names | ✅ Named, self-documenting |
| **Variance support** | ✅ Yes | ✅ Yes |
| **Events** | ⚠️ Allowed but unusual | ✅ Conventional (`EventHandler`) |
| **API discoverability** | ✅ Familiar to all | ⚠️ Requires documentation |

```csharp
// Custom delegate — only when the name matters
public delegate void OrderPlacedHandler(Order order, DateTime placedAt);

// Otherwise, prefer:
Func<Order, DateTime, bool> isRecent = (o, at) => o.CreatedAt > at;
```

> **Guideline**: use `Action`/`Func`/`Predicate` for **inline callbacks** and **LINQ**. Declare a custom delegate for **public events** or when a **named contract** improves readability.

---

## 7. Quick Reference

| I want a method that… | Use |
|---|---|
| Takes no params, returns nothing | `Action` |
| Takes N params, returns nothing | `Action<T...>` |
| Takes no params, returns a value | `Func<TResult>` |
| Takes N params, returns a value | `Func<T..., TResult>` |
| Takes one param, returns `bool` | `Predicate<T>` (or `Func<T, bool>`) |
| Compares two items | `Comparison<T>` |
| Converts TInput → TOutput | `Converter<TInput, TOutput>` |
| Handles an event | `EventHandler` / `EventHandler<T>` |

---

## 8. Summary

> **`Func`** = returns a value (last type param = return type). **`Action`** = returns `void`. **`Predicate<T>`** = returns `bool` (one input).
> All are **generic delegates** in `System` — up to **16 parameters** for `Func`/`Action`.
> Other built-ins: `Comparison<T>`, `Converter<TIn,TOut>`, `EventHandler`/`EventHandler<T>`, plus threading and component-model delegates.
> **Prefer built-ins** over custom delegates — they're universally understood, compiler-supported, and work seamlessly with LINQ, events, and async.
