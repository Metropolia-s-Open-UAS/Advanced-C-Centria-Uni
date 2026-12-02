# What Is a Delegate in C#?

## 1. The Short Answer

A **delegate** is a **type-safe reference to a method**. It's an object that holds a pointer to a method (or a list of methods) with a specific signature, so you can **pass methods around like variables** — store them in fields, pass them as arguments, return them from methods, and invoke them later.

> **Analogy**: A delegate is like a **function pointer**, but **type-safe** and **object-oriented**. It describes the *shape* of a method (parameters + return type), and any method matching that shape can be assigned to it.

---

## 2. Declaring and Using a Delegate

### Step 1: Declare the delegate type (defines the signature)

```csharp
public delegate int MathOperation(int a, int b);
//                    ↑ return    ↑ parameters
```

This declares a **type** `MathOperation` that can reference any method taking two `int`s and returning an `int`.

### Step 2: Assign a method to it

```csharp
static int Add(int x, int y) => x + y;
static int Multiply(int x, int y) => x * y;

MathOperation op = Add;          // assign a method
Console.WriteLine(op(3, 4));     // 7 — invoke through the delegate

op = Multiply;                   // reassign to another method
Console.WriteLine(op(3, 4));     // 12
```

### Step 3: Pass it as a parameter (the real power)

```csharp
static int Compute(int a, int b, MathOperation operation)
    => operation(a, b);

Console.WriteLine(Compute(3, 4, Add));        // 7
Console.WriteLine(Compute(3, 4, Multiply));   // 12
```

> The method `Compute` doesn't know *which* operation it will run — that's decided by the caller. This is the foundation of **callbacks**, **events**, and **LINQ**.

---

## 3. Delegates Are Objects

A delegate is a **reference type** (derives from `System.MulticastDelegate` → `System.Delegate`). It's an object with:

- **`Target`** — the object the method belongs to (`null` for static methods).
- **`Method`** — the `MethodInfo` of the referenced method.
- **Invocation list** — one or more methods (for multicast delegates).

```csharp
MathOperation op = Add;
Console.WriteLine(op.Target);   // null (static method)
Console.WriteLine(op.Method);   // Int32 Add(Int32, Int32)
```

---

## 4. Multicast Delegates (`+` and `-`)

A delegate can hold **multiple methods** — invoking it calls them **in order**. This is how **events** work.

```csharp
static void Log1(string msg) => Console.WriteLine($"Log1: {msg}");
static void Log2(string msg) => Console.WriteLine($"Log2: {msg}");

Action<string> logger = Log1;
logger += Log2;          // combine
logger("hello");
// Log1: hello
// Log2: hello

logger -= Log1;          // remove
logger("world");         // Log2: world only
```

| Operator | Effect |
|---|---|
| `+` / `+=` | Combine delegates (append to invocation list) |
| `-` / `-=` | Remove a delegate from the list |
| `=` | Replace the entire invocation list |

> **Note**: For multicast delegates with a **return value**, only the **last** method's return value is returned. Use `GetInvocationList()` to invoke each separately if needed.

---

## 5. Built-in Delegate Types (Use These Instead of Declaring Your Own)

C# provides generic delegates that cover almost every case — **prefer them** over custom delegate declarations:

| Delegate | Signature | Meaning |
|---|---|---|
| **`Action`** | `void Action()` | No params, no return |
| **`Action<T>`** | `void Action(T arg)` | 1 param, no return |
| **`Action<T1, T2>`** | `void Action(T1, T2)` | 2 params, no return (up to 16) |
| **`Func<TResult>`** | `TResult Func()` | No params, returns value |
| **`Func<T, TResult>`** | `TResult Func(T arg)` | 1 param, returns value (up to 16) |
| **`Predicate<T>`** | `bool Predicate(T obj)` | Returns `bool` (used in `List.Find` etc.) |
| **`Comparison<T>`** | `int Comparison(T x, T y)` | Compares two items (used in `Sort`) |
| **`Converter<TIn, TOut>`** | `TOut Converter(TIn input)` | Converts one type to another |
| **`EventHandler<T>`** | `void EventHandler(object sender, T e)` | Standard event handler |

```csharp
Action<string> print = Console.WriteLine;
Func<int, int, int> add = (a, b) => a + b;
Predicate<int> isEven = n => n % 2 == 0;

// Custom delegate (rarely needed now)
public delegate int MathOperation(int a, int b);
```

> **Modern guidance**: Declare a custom delegate **only** when you need a distinct, named type for clarity or API design. Otherwise use `Action`/`Func`.

---

## 6. Delegates + Lambdas

A **lambda expression** is shorthand for creating a delegate instance — no need to write a separate method:

```csharp
// Named method
MathOperation add = Add;

// Lambda — same thing, inline
MathOperation add2 = (a, b) => a + b;

// Anonymous method (older syntax)
MathOperation add3 = delegate(int a, int b) { return a + b; };
```

All three are equivalent — the compiler generates a method (or closure class) behind the scenes.

---

## 7. Delegates and Events

Delegates are the **type** behind events. An `event` is a delegate field with restricted access (only `+=`/`-=` from outside).

```csharp
public class Button
{
    public event EventHandler? Clicked;   // delegate field

    public void Click() => Clicked?.Invoke(this, EventArgs.Empty);
}

var btn = new Button();
btn.Clicked += (s, e) => Console.WriteLine("Clicked!");
btn.Click();
```

> `event` = delegate + encapsulation (prevents external code from invoking or overwriting the handler list).

---

## 8. Covariance and Contravariance (Brief)

Delegates support variance — a delegate can reference methods with **more derived return types** (covariance) or **less derived parameter types** (contravariance):

```csharp
Func<object> getObject = () => "hello";       // covariance: string → object
Func<string> getString = getObject;           // ✅ allowed

Action<string> actString = (object o) => { }; // contravariance
Action<object> actObject = actString;         // ✅ allowed
```

> This is why `Func<string>` can be used where `Func<object>` is expected — a string *is an* object.

---

## 9. When to Use Delegates

| Scenario | Example |
|---|---|
| **Callbacks** | `list.ForEach(x => ...)` |
| **Events** | Button clicks, notifications |
| **Strategy pattern** | Pass different algorithms at runtime |
| **LINQ** | `Where`, `Select` take `Func<T, bool>`, `Func<T, TResult>` |
| **Plug-in behavior** | Sorting with custom `Comparison<T>` |
| **Async** | `Task.Run(() => ...)` |
| **Factory methods** | `Func<Product> factory` |

---

## 10. Delegate vs Interface (When to Choose Which)

| Aspect | Delegate | Interface |
|---|---|---|
| **Represents** | A **single method** | A **set of members** |
| **Granularity** | Fine (one operation) | Coarse (a contract) |
| **State** | No state (just a method ref) | Can hold state |
| **Use for** | Callbacks, events, one-off behavior | Multi-member contracts, polymorphism |
| **Composition** | Easy (`+=`, lambdas) | Harder (need classes) |

> Use a **delegate** for "one behavior passed around"; use an **interface** for "a full contract with multiple members and state."

---

## 11. Quick Summary

> **Delegate** = a type-safe reference to a method (or list of methods).
> - Declared with `delegate ReturnType Name(Parameters)`.
> - Can be assigned a **named method**, **lambda**, or **anonymous method**.
> - Supports **multicast** (`+=`, `-=`) — the basis of **events**.
> - **Built-in delegates** (`Action`, `Func`, `Predicate`, `EventHandler`) cover most needs — prefer them over custom declarations.
> - Delegates are the foundation of **callbacks, events, LINQ, and async** in C#.
> - A delegate says *"call this method later"* — an interface says *"this object has these capabilities."*
