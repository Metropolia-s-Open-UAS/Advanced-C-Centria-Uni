#### C# Core
## **1. • What are **access modifiers** in C#? (`public`, `private`, `protected`, `internal`, `protected internal`, `private protected`)**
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
## **2. • Which access modifiers can be applied to a class?**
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
## **3. What do sealed, readonly, const and static do, and what are the differences between readonly and const?**
- These four keywords serve different purposes in C#: `sealed` is for inheritance control, `static` is for type ownership, and `const` and `readonly` are both for "unchangeable" values, but they differ fundamentally in **initialization timing** and **determination timing**.

### `sealed`: Prohibits Inheritance
Applied to a class, it indicates that the class **cannot be inherited**; applied to a method or property that overrides a `virtual` member, it indicates that derived classes **cannot continue to override** that member. For example, `sealed class B : A {}` means no class can inherit from `B`. Structs are implicitly sealed and cannot be inherited anyway.

### `static`: Belongs to the Type Itself, Not to Instances
Members modified by `static` belong to the **type itself** and are not tied to any specific object. Static members are accessed through the class name and do not require creating an instance. A `static class` cannot be instantiated and can only contain static members, commonly used for utility classes (such as `Math`).

### `readonly`: A Field That Can Only Be Assigned in the Declaration or Constructor
`readonly` fields can be assigned at the **declaration** or in the **constructor**. Once the constructor completes, the field can no longer be reassigned. Note: For reference type fields, `readonly` only prevents the reference from being replaced; it **does not prevent** modification of the object's internal data that the reference points to.

### `const`: A Compile-Time Constant
`const` is a **compile-time constant** and must be assigned at the declaration, with a value that can be fully determined at compile time (such as literals, `string`, `null`, or constant expressions). The compiler directly "substitutes" the constant value into the code that uses it. Therefore, if a `const` in another assembly changes, the referencing code must be recompiled to obtain the new value.

### Core Differences Between `readonly` and `const`

| Comparison Dimension | `const` | `readonly` |
| :--- | :--- | :--- |
| **Initialization Location** | Must be at declaration | Can be at declaration or in any constructor |
| **Determination Timing** | Compile-time (compile-time constant) | Runtime (runtime constant) |
| **Value Flexibility** | Fixed unique value | Can have different values based on the constructor used |
| **Applicable Types** | Only numeric types, `bool`, `char`, `string`, `enum`, `null` | Any type |
| **Default Nature** | Implicitly static | Instance field or static field (with `static`) |
| **Cross-Assembly Impact** | Referencing code embeds the literal value; changes require recompilation | Value is determined at runtime; changes do not require recompilation of referencing code |

A typical scenario: `public const int MaxRetry = 3;` is a fixed configuration; while `public static readonly DateTime StartTime = DateTime.Now;` requires the value to be determined at runtime, and `const` cannot be used (because `DateTime.Now` is not a compile-time constant).

## 4. **• What is OOP and what are its main principles? (give examples)**
# What is OOP and What Are Its Main Principles?

## 1. What is OOP?

**Object-Oriented Programming (OOP)** is a programming paradigm that organizes code around **objects** — self-contained units that bundle **data** (fields/properties) and **behavior** (methods) together. Instead of writing a program as a sequence of procedures operating on separate data, OOP models the problem domain as a set of interacting objects, each responsible for its own state and actions.

**Core idea**: A program is a collection of objects that communicate by sending messages (calling methods) to each other.

**Why it matters**:
- **Modularity** — code is organized into discrete, self-contained units.
- **Reusability** — classes can be reused and extended.
- **Maintainability** — changes are localized to the relevant class.
- **Scalability** — large systems can be decomposed into manageable objects.

---

## 2. The Four Main Principles (Pillars)

### a) Encapsulation — Hide the internals, expose a safe interface

**Definition**: Bundling data and the methods that operate on it into a single unit, while **restricting direct access** to the internal state. The object exposes only a controlled public interface.

**Goal**: Protect invariants, prevent misuse, and allow internal implementation to change without breaking consumers.

```csharp
public class BankAccount
{
    private decimal _balance;              // hidden state

    public decimal Balance => _balance;    // read-only exposure

    public void Deposit(decimal amount)
    {
        if (amount <= 0) throw new ArgumentException("Amount must be positive");
        _balance += amount;
    }

    public void Withdraw(decimal amount)
    {
        if (amount <= 0 || amount > _balance)
            throw new InvalidOperationException("Insufficient funds");
        _balance -= amount;
    }
}
```

Here `_balance` cannot be set directly from outside — all changes go through validated methods. In C#, encapsulation is implemented via `private`/`protected`/`internal`/`public` and properties.

---

### b) Inheritance — Reuse and extend existing types

**Definition**: A new class (derived/child) inherits the members of an existing class (base/parent), and can add or override behavior. It models an **"is-a"** relationship.

**Goal**: Code reuse and hierarchical organization.

```csharp
public class Animal
{
    public string Name { get; set; }
    public virtual void Speak() => Console.WriteLine($"{Name} makes a sound");
}

public class Dog : Animal
{
    public override void Speak() => Console.WriteLine($"{Name}: Woof!");
}

public class Cat : Animal
{
    public override void Speak() => Console.WriteLine($"{Name}: Meow!");
}
```

`Dog` and `Cat` inherit `Name` from `Animal` and override `Speak()`. C# supports inheritance from **one** base class only, but a class can implement multiple interfaces.

---

### c) Polymorphism — One interface, many behaviors

**Definition**: The ability of different types to respond to the **same call** in different ways. It lets you write code that works with a base type while the actual behavior is determined by the runtime type.

**Goal**: Flexibility and extensibility — add new types without changing calling code.

**Runtime polymorphism (overriding)**:

```csharp
Animal[] animals = { new Dog { Name = "Rex" }, new Cat { Name = "Mimi" } };

foreach (var a in animals)
    a.Speak();   // calls the correct override based on actual type
// Rex: Woof!
// Mimi: Meow!
```

**Compile-time polymorphism (overloading)**:

```csharp
public class Calculator
{
    public int Add(int a, int b) => a + b;
    public double Add(double a, double b) => a + b;
    public int Add(int a, int b, int c) => a + b + c;
}
```

> `virtual`/`override` = runtime polymorphism; overloads = compile-time polymorphism.

---

### d) Abstraction — Expose "what", hide "how"

**Definition**: Modeling only the essential features of a concept and hiding implementation complexity behind an abstract interface (`abstract class` or `interface`).

**Goal**: Decouple consumers from implementations, making it easy to swap implementations.

```csharp
public interface IPaymentProcessor
{
    void Pay(decimal amount);
}

public class CreditCardProcessor : IPaymentProcessor
{
    public void Pay(decimal amount) => Console.WriteLine($"Card payment: {amount}");
}

public class PayPalProcessor : IPaymentProcessor
{
    public void Pay(decimal amount) => Console.WriteLine($"PayPal payment: {amount}");
}

// Consumer knows nothing about the implementation
public class Checkout
{
    private readonly IPaymentProcessor _processor;
    public Checkout(IPaymentProcessor processor) => _processor = processor;
    public void Complete(decimal total) => _processor.Pay(total);
}
```

**Abstraction vs Encapsulation**:

| Aspect | Abstraction | Encapsulation |
|---|---|---|
| Level | Design | Implementation |
| Question | "What does it do?" | "How is it protected?" |
| Tool | `abstract`, `interface` | `private`, `protected`, properties |
| Goal | Hide complexity | Protect internal state |

---

## 3. Summary Table

| Pillar | Short Definition | C# Tool | Example |
|---|---|---|---|
| **Encapsulation** | Hide data, expose a safe interface | `private` + properties | `BankAccount._balance` |
| **Inheritance** | Reuse a class's behavior in another | `:` + `virtual`/`override` | `Dog : Animal` |
| **Polymorphism** | Same call, different behavior | `virtual`/`override` + overloads | `Animal.Speak()` |
| **Abstraction** | Show "what", hide "how" | `abstract class` / `interface` | `IPaymentProcessor` |

---

## 4. Closing Note

> The four pillars are **interconnected**: abstraction defines the contract, encapsulation protects the implementation, inheritance reuses it, and polymorphism makes it flexible. Together they produce code that is **modular, reusable, maintainable, and extensible** — the core promise of OOP.

**A quick mental model**: *Encapsulation* = "you can't touch my data directly." *Inheritance* = "I am a specialized version of my parent." *Polymorphism* = "treat me like my parent, but I'll behave like myself." *Abstraction* = "you only need to know what I promise to do, not how."
