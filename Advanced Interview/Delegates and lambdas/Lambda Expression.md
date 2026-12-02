# What Is a Lambda Expression in C#?

## 1. The Short Answer

A **lambda expression** is a **concise, inline anonymous function** — a shorthand way to write a method **without a name**, usually to pass behavior to another method or assign it to a delegate. It's the modern replacement for anonymous methods (`delegate { ... }`).

```csharp
// Lambda: parameters => body
Func<int, int> square = x => x * x;
Console.WriteLine(square(5));   // 25
```

> **Analogy**: A lambda is a **method you write inline, on the spot**, where it's needed — no separate declaration, no name. It's "a function as a value."

---

## 2. Syntax — The `=>` Operator

The `=>` is the **lambda operator** (read as "goes to"). Everything on the left is **parameters**; everything on the right is the **body**.

```
(parameters) => expression
(parameters) => { statements; return value; }
```

### All the Forms

| Form | Example | Notes |
|---|---|---|
| **Expression lambda** (single expression) | `x => x * 2` | Implicit return — the expression's value is returned |
| **Statement lambda** (block body) | `x => { var y = x * 2; return y; }` | Explicit `return` required |
| **No parameters** | `() => Console.WriteLine("hi")` | Empty parentheses required |
| **One parameter** (no type) | `x => x + 1` | Parentheses optional |
| **One parameter** (explicit type) | `(int x) => x + 1` | Parentheses required with type |
| **Multiple parameters** | `(a, b) => a + b` | Parentheses required |
| **Multiple with types** | `(int a, int b) => a + b` | Types usually inferred — rarely needed |
| **Discard parameter** | `_ => Console.WriteLine("ignored")` | `_` = "I don't use this" |

```csharp
Func<int, int>        d1 = x => x * 2;
Func<int, int, int>   d2 = (a, b) => a + b;
Action                d3 = () => Console.WriteLine("hi");
Action<string>        d4 = s => Console.WriteLine(s);
Func<int, bool>       d5 = n => { var r = n % 2 == 0; return r; };
```

---

## 3. What a Lambda Is Used For

A lambda is **always converted** to one of two things, depending on the target type:

| Target type | What the lambda becomes |
|---|---|
| **Delegate** (`Func<>`, `Action<>`, `Predicate<>`, custom delegate) | A **compiled method** — executable code |
| **Expression tree** (`Expression<Func<>>`) | A **data structure** describing the code — translatable (e.g., to SQL) |

### a) Assigning to a delegate

```csharp
Func<int, int, int> add = (a, b) => a + b;
Console.WriteLine(add(3, 4));   // 7
```

### b) Passing to a method (the most common use)

```csharp
var evens = numbers.Where(n => n % 2 == 0);          // Func<int, bool>
var names = people.Select(p => p.Name);               // Func<Person, string>
var sorted = people.OrderBy(p => p.Age);              // Func<Person, int>
numbers.ForEach(n => Console.WriteLine(n));           // Action<int>
```

### c) Expression trees (LINQ to SQL / EF Core)

```csharp
Expression<Func<Product, bool>> expr = p => p.Price > 100;
// The compiler builds a tree: GreaterThan(Parameter(p).Price, Constant(100))
// EF Core inspects it and generates: WHERE Price > 100
```

> This is why `IQueryable<T>` (expression trees) translates to SQL, while `IEnumerable<T>` (delegates) runs in memory.

---

## 4. Closures — Lambdas Capture Variables

A lambda can **capture** variables from its enclosing scope. This is called a **closure**. The compiler generates a hidden class to hold the captured variable, so the lambda can outlive the scope where it was created.

```csharp
int factor = 3;
Func<int, int> multiply = x => x * factor;   // captures 'factor'

Console.WriteLine(multiply(5));   // 15

factor = 10;                       // captured by REFERENCE
Console.WriteLine(multiply(5));    // 50 — sees the new value!
```

**Key facts about closures**:
- Captured variables are shared **by reference**, not copied.
- The captured variable's **lifetime is extended** — it lives as long as the lambda (even after the method returns).
- Multiple lambdas capturing the same variable **share** it.

### The Classic Loop Bug

```csharp
// ❌ Bug: all lambdas capture the SAME 'i'
var actions = new List<Action>();
for (int i = 0; i < 3; i++)
    actions.Add(() => Console.WriteLine(i));

foreach (var a in actions) a();   // prints 3, 3, 3 — not 0, 1, 2!

// ✅ Fix: copy to a local inside the loop
for (int i = 0; i < 3; i++)
{
    int copy = i;                 // fresh variable per iteration
    actions.Add(() => Console.WriteLine(copy));   // 0, 1, 2
}
```

> **Note**: `foreach` variables are captured **per-iteration** since C# 5 — the bug above only affects `for` loops (and `while`).

---

## 5. Lambda vs Other Function Forms

| Form | Example | When |
|---|---|---|
| **Named method** | `int Add(int a, int b) => a + b;` | Reused, testable, has a name |
| **Lambda expression** | `(a, b) => a + b` | Inline, one-off, passed as argument |
| **Anonymous method** (legacy) | `delegate(int a, int b) { return a + b; }` | Pre-C# 3.0 — replaced by lambdas |
| **Local function** | `int Add(int a, int b) => a + b;` (inside a method) | Named, reusable within a method, supports recursion |

> **Lambda vs local function**: a local function has a **name** (better for recursion and stack traces); a lambda is **inline** (better for short callbacks). Lambdas can also become **expression trees**; local functions cannot.

---

## 6. Lambda vs Delegate — Relationship

| Aspect | Delegate | Lambda |
|---|---|---|
| **What it is** | A **type** (the contract) | A **syntax** for creating an instance of that contract |
| **Declaration** | `public delegate int Op(int a, int b);` | `(a, b) => a + b` |
| **Role** | The shape | The implementation |

```csharp
MathOperation op = (a, b) => a + b;   // lambda assigned to a custom delegate
Func<int,int,int> f = (a, b) => a + b; // same lambda, built-in delegate
```

> A lambda is **sugar** — the compiler generates a method (or closure class) and a delegate instance pointing to it.

---

## 7. Practical Examples

### a) LINQ

```csharp
var result = products
    .Where(p => p.Price > 100)
    .OrderBy(p => p.Name)
    .Select(p => new { p.Name, p.Price })
    .ToList();
```

### b) Events

```csharp
button.Clicked += (sender, e) => Console.WriteLine("Clicked!");
```

### c) Sorting

```csharp
people.Sort((a, b) => a.Age.CompareTo(b.Age));
```

### d) Async

```csharp
await Task.Run(() => DoHeavyWork());
```

### e) Callbacks / Retry

```csharp
Retry(() => DoRiskyWork(), attempts: 3);
```

### f) Factory / Strategy

```csharp
Func<IShape> factory = () => new Circle(5);
var shape = factory();
```

---

## 8. Performance Notes

- Lambdas that **capture no variables** are **cached** by the compiler as static delegates — no allocation per call.
- Lambdas that **capture variables** allocate a **closure object** on the heap — avoid in hot loops if performance matters.
- The JIT often **inlines** simple lambda calls, so the overhead is usually negligible.

```csharp
// ✅ No capture — cached, zero allocation
Func<int, int> square = x => x * x;

// ⚠️ Captures 'factor' — allocates a closure object
int factor = 3;
Func<int, int> mul = x => x * factor;
```

---

## 9. Quick Summary

> **Lambda expression** = an **inline anonymous function** using the `=>` operator.
> - **Syntax**: `(params) => expression` or `(params) => { statements }`.
> - **Converted to**: a **delegate** (executable) or an **expression tree** (data, translatable to SQL).
> - **Closures**: lambdas capture variables **by reference** — beware of loop-variable bugs and allocation in hot paths.
> - **Ubiquitous**: LINQ, events, async, sorting, callbacks — lambdas are the primary way to pass behavior in modern C#.
> - A lambda is the **syntax**; a delegate is the **type** it's assigned to.
