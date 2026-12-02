#### C# Core
1. • What are **access modifiers** in C#? (`public`, `private`, `protected`, `internal`, `protected internal`, `private protected`)
   - # Access Modifiers in C#

## 1. Quick Definition

Access modifiers control **who can access** a type (class, struct, interface, enum) or a member (field, method, property, etc.). C# has **six** modifiers; some depend on the **assembly** — the compiled `.dll` or `.exe` produced by a project.

> **Key term**: `Assembly` = the unit a project compiles into (usually one project = one assembly). `internal` means "within the same assembly."

---

## 2. Full Comparison Table

| Modifier | Access Scope | Accessible from outside the assembly? | Accessible from derived classes? |
|---|---|---|---|
| `public` | Anywhere | ✅ Yes | ✅ Yes |
| `private` | Inside the containing type only | ❌ No | ❌ No |
| `protected` | Containing type + derived classes | ✅ Yes (derived only) | ✅ Yes |
| `internal` | Same assembly only | ❌ No | ✅ Yes (if in same assembly) |
| `protected internal` | Union: `protected` **OR** `internal` | ✅ Yes (derived) | ✅ Yes |
| `private protected` | Intersection: `protected` **AND** `internal` | ❌ No | ✅ Yes (only if derived in same assembly) |

---

## 3. Each Modifier Explained with Examples

### a) `public` — Available to everyone

```csharp
public class Calculator
{
    public int Add(int a, int b) => a + b;  // accessible from anywhere
}
```

### b) `private` — Inside the containing type only (default for members)

```csharp
public class BankAccount
{
    private decimal _balance;  // not accessible from outside

    public void Deposit(decimal amount) => _balance += amount;
}
```

> **Note**: `private` is the **default** for members of a `class` or `struct`.

### c) `protected` — Containing type + derived classes

```csharp
public class Animal
{
    protected string _name;  // accessible in Animal and any subclass
}

public class Dog : Animal
{
    public void PrintName() => Console.WriteLine(_name);  // ✅ allowed
}

// Outside code:
// var a = new Animal();
// a._name = "x";  // ❌ compile error
```

> **Note**: `protected` is **not** the default anywhere — you must write it explicitly.

### d) `internal` — Same assembly only (default for top-level types)

```csharp
internal class Helper  // only visible inside this project/assembly
{
    internal void DoWork() { }
}
```

> **Note**: `internal` is the **default** for top-level types (classes, structs, interfaces, enums) when no modifier is specified.

### e) `protected internal` — Union (OR)

Accessible if **either** condition is true: you are in the same assembly **OR** you are in a derived class (even in another assembly).

```csharp
public class BaseClass
{
    protected internal void Log() => Console.WriteLine("log");
}

// Same assembly, non-derived class:
// var b = new BaseClass();
// b.Log();  // ✅ allowed (internal)

// Different assembly, derived class:
public class Derived : BaseClass
{
    public void Test() => Log();  // ✅ allowed (protected)
}
```

> **Note**: This is the **union** of `protected` and `internal` — the widest of the two combined.

### f) `private protected` — Intersection (AND)

Accessible only if **both** conditions are true: you are in a derived class **AND** in the same assembly.

```csharp
public class BaseClass
{
    private protected void Secret() => Console.WriteLine("secret");
}

// Same assembly, derived class:
public class Derived : BaseClass
{
    public void Test() => Secret();  // ✅ allowed (both conditions met)
}

// Same assembly, non-derived class:
// var b = new BaseClass();
// b.Secret();  // ❌ compile error

// Different assembly, derived class:
// public class OtherDerived : BaseClass
// {
//     public void Test() => Secret();  // ❌ compile error (different assembly)
// }
```

> **Note**: This is the **intersection** of `protected` and `internal` — the narrowest of the two combined. Introduced in **C# 7.2**.

---

## 4. Default Access Modifiers (Important for Exams)

| Context | Default |
|---|---|
| Top-level class / struct / interface / enum | `internal` |
| Nested class / struct / interface / enum | `private` |
| Class members (fields, methods, properties) | `private` |
| Struct members | `private` |
| Interface members | `public` (implicitly, cannot be changed) |
| Enum members | `public` (implicitly) |

---

## 5. Accessibility Matrix (Who can access what)

| Caller location | `public` | `private` | `protected` | `internal` | `protected internal` | `private protected` |
|---|---|---|---|---|---|---|
| Same class | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Derived class (same assembly) | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| Derived class (different assembly) | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ |
| Non-derived class (same assembly) | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ |
| Non-derived class (different assembly) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## 6. Practical Guidelines

| Situation | Recommended modifier |
|---|---|
| Public API / library surface | `public` |
| Internal implementation details | `private` |
| Shared across classes in the same project | `internal` |
| Designed for inheritance (base class) | `protected` |
| Base class member for same-assembly subclasses | `private protected` |
| Base class member for any subclass or same-assembly code | `protected internal` |
| Fields backing properties | `private` |

---

## 7. Quick Summary

> **`public`** = everyone. **`private`** = me only. **`protected`** = me + my children. **`internal`** = my family (assembly). **`protected internal`** = children OR family. **`private protected`** = children IN my family.
2. • Which access modifiers can be applied to a class?
For a **class**, the access modifiers you can apply depend on whether it is a **top-level class** or a **nested class**.

### Top-Level Classes (Declared directly in a namespace)
A top-level class can only use one of two access modifiers:
*   **`public`**: The class is accessible from any other code in the same assembly or any other assembly that references it.
*   **`internal`**: The class is accessible only by code within the same assembly (project). **This is the default** if you do not specify any modifier .

### Nested Classes (Declared inside another class or struct)
A class that is nested inside another type is treated as a member, so it can use all the standard member access modifiers:
*   `public`
*   `private` (default for nested types)
*   `protected`
*   `internal`
*   `protected internal`
*   `private protected` 

> **Note**: A common restriction is that a derived class cannot have greater accessibility than its base class. For example, you cannot declare a `public` class that inherits from an `internal` class .

---
The last two are the tricky ones:
- **`protected internal`** = **OR** (wider)
- **`private protected`** = **AND** (narrower, C# 7.2+)
