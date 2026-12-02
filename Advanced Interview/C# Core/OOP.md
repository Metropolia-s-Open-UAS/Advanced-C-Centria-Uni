# Difference Between an Abstract Class and an Interface

## 1. Core Idea in One Line

- **Abstract class** = a **partial implementation** you inherit from ("is-a" relationship, single inheritance).
- **Interface** = a **pure contract** you implement ("can-do" capability, multiple implementation).

---

## 2. Full Comparison Table

| Aspect | Abstract Class | Interface |
|---|---|---|
| **Keyword** | `abstract class` | `interface` |
| **Instantiation** | ❌ Cannot instantiate directly | ❌ Cannot instantiate directly |
| **Implementation** | Can contain **both** abstract and concrete (implemented) members | Traditionally **only declarations**; since **C# 8** can have default implementations |
| **State (fields)** | ✅ Can have instance fields and state | ❌ No instance fields (only `static`/`const` in modern C#) |
| **Constructors** | ✅ Can have constructors (called by derived classes) | ❌ No constructors |
| **Inheritance** | Single inheritance only (one base class) | Multiple implementation (a class can implement many interfaces) |
| **Access modifiers on members** | Any (`public`, `protected`, `private`, `internal`...) | `public` by default; C# 8+ allows other modifiers for default members |
| **Relationship** | "is-a" (Dog **is an** Animal) | "can-do" (Dog **can** be IComparable) |
| **When to use** | Shared base logic + partial contract | Define a capability/contract across unrelated types |
| **Versioning** | Easier to evolve (add concrete methods without breaking derived classes) | Historically harder (adding a member breaks implementers) — C# 8 default methods mitigate this |
| **Typical example** | `abstract class Shape` with shared `Area` logic | `interface IDisposable`, `IComparable<T>` |

---

## 3. Code Examples

### Abstract class — shared state + partial implementation

```csharp
public abstract class Shape
{
    protected Shape(string name) => Name = name;

    public string Name { get; }              // state

    public abstract double Area();           // must be implemented

    public virtual void Print()              // shared concrete logic
        => Console.WriteLine($"{Name}: area = {Area():F2}");
}

public class Circle : Shape
{
    private readonly double _radius;
    public Circle(double radius) : base("Circle") => _radius = radius;
    public override double Area() => Math.PI * _radius * _radius;
}

public class Square : Shape
{
    private readonly double _side;
    public Square(double side) : base("Square") => _side = side;
    public override double Area() => _side * _side;
}
```

> `Shape` holds state (`Name`), a constructor, and shared `Print()` logic — impossible with a classic interface.

---

### Interface — pure contract, multiple implementation

```csharp
public interface IShape
{
    double Area();
}

public interface IPrintable
{
    void Print();
}

// A class can implement many interfaces
public class Circle : IShape, IPrintable
{
    private readonly double _radius;
    public Circle(double radius) => _radius = radius;

    public double Area() => Math.PI * _radius * _radius;
    public void Print() => Console.WriteLine($"Circle area = {Area():F2}");
}
```

> `Circle` **can be** an `IShape` and **can be** `IPrintable` — independent capabilities, no shared state.

---

## 4. Key Differences Explained

### a) State and Constructors
An abstract class can hold **fields and constructors**, so it can enforce initialization logic for derived types. An interface cannot hold instance state — it only describes behavior.

### b) Inheritance Model
A class can inherit **only one** abstract class, but implement **many** interfaces. This is the classic "single inheritance of implementation, multiple inheritance of contract."

### c) Default Implementations (C# 8+)
Modern C# interfaces can include **default method bodies**, blurring the line somewhat:

```csharp
public interface ILogger
{
    void Log(string message);
    void LogError(string message) => Log($"ERROR: {message}");  // default impl
}
```

However, interfaces still **cannot hold instance state** or constructors, so the distinction remains meaningful.

### d) Access Modifiers
Abstract class members can be `protected`/`private`/`internal` — useful for internal helper logic. Interface members are `public` by default (C# 8+ allows modifiers only on default-implemented members).

### e) Semantic Intent
- Abstract class → **"is-a"** with shared implementation and state.
- Interface → **"can-do"** contract that unrelated types can fulfill.

---

## 5. When to Choose Which

| Choose an **abstract class** when... | Choose an **interface** when... |
|---|---|
| You have shared state or logic for derived types | You only need to define a contract/capability |
| You want to provide a partial implementation | Types are unrelated and should not share a base class |
| You need constructors or protected members | You need multiple inheritance of contract |
| The relationship is truly "is-a" | The relationship is "can-do" (e.g., `IDisposable`, `IComparable`) |
| You expect to evolve the base with new concrete methods | You want maximum decoupling and testability |

---

## 6. Quick Summary

> **Abstract class** = *"Here is part of the implementation — inherit from me (one only) and fill in the rest."*
> **Interface** = *"Here is a contract — implement me (many allowed) however you like."*

**Rule of thumb**: Start with an **interface** for flexibility; introduce an **abstract class** when you have genuine shared state/logic to reuse.
# Overloading vs Overriding (virtual, override, new)

## 1. The Big Picture

- **Overloading (Compile-time)** = **same method name, different signatures** in the same class (or related classes). The compiler picks the right one based on arguments.
- **Overriding (Runtime)** = **redefining a base class's `virtual` member** in a derived class using `override`. The runtime picks the right one based on the object's actual type.
- **`new`** = **hiding** a base member intentionally with a same-named member — it is **not** overriding.

---

## 2. Overloading

**Definition**: Multiple methods with the **same name** but **different parameter lists** (count, types, or order). Return type alone cannot distinguish overloads.

```csharp
public class Calculator
{
    public int Add(int a, int b) => a + b;
    public double Add(double a, double b) => a + b;
    public int Add(int a, int b, int c) => a + b + c;
}
```

**Resolution**: Decided at **compile time** based on the static types of the arguments.

```csharp
var c = new Calculator();
c.Add(1, 2);        // int overload
c.Add(1.0, 2.0);    // double overload
c.Add(1, 2, 3);     // three-arg overload
```

---

## 3. Overriding (`virtual` + `override`)

**Definition**: A base class marks a member `virtual` (or `abstract`), and a derived class provides its own implementation with `override`. The **runtime type** of the object determines which version runs.

```csharp
public class Animal
{
    public virtual void Speak() => Console.WriteLine("Animal sound");
}

public class Dog : Animal
{
    public override void Speak() => Console.WriteLine("Woof!");
}

public class Cat : Animal
{
    public override void Speak() => Console.WriteLine("Meow!");
}
```

**Polymorphic dispatch**:

```csharp
Animal a = new Dog();
a.Speak();          // Woof! — runtime type is Dog

Animal[] animals = { new Dog(), new Cat() };
foreach (var x in animals) x.Speak();  // Woof!, Meow!
```

**Rules**:
- Base member must be `virtual`, `abstract`, or `override`.
- Derived member must use `override`.
- Signature must match exactly.
- Can call base version with `base.Speak()`.

---

## 4. Hiding (`new`)

**Definition**: A derived class declares a member with the **same name** as a base member using the `new` keyword (or implicitly, with a compiler warning). This **hides** the base member — it does **not** participate in polymorphism.

```csharp
public class Animal
{
    public void Speak() => Console.WriteLine("Animal sound");  // not virtual
}

public class Dog : Animal
{
    public new void Speak() => Console.WriteLine("Woof!");     // hides base
}
```

**The critical difference — hiding vs overriding**:

```csharp
Animal a = new Dog();
a.Speak();          // "Animal sound" — static type wins (hiding)
// vs.
Animal b = new Dog();  // if Animal.Speak were virtual and Dog used override
b.Speak();             // "Woof!" — runtime type wins (overriding)
```

> **`new` is resolved by the variable's static type; `override` is resolved by the object's runtime type.**

---

## 5. Comparison Table

| Aspect | Overloading | Overriding (`virtual`/`override`) | Hiding (`new`) |
|---|---|---|---|
| **Binding time** | Compile time | Runtime | Compile time |
| **Relationship** | Same name, different signatures | Same signature, base member is `virtual`/`abstract` | Same name, hides base member |
| **Requires inheritance?** | No (can be in same class) | Yes | Yes |
| **Keyword required** | None | `virtual` (base) + `override` (derived) | `new` (recommended; otherwise warning) |
| **Polymorphic?** | No | ✅ Yes | ❌ No |
| **Dispatch based on** | Static types of arguments | Runtime type of object | Static type of variable |
| **Return type** | Can differ (but not alone) | Must match | Can differ |
| **Access modifier** | Can differ | Cannot reduce visibility | Can differ |

---

## 6. Side-by-Side Example

```csharp
public class Base
{
    public virtual void VirtualMethod() => Console.WriteLine("Base.Virtual");
    public void HiddenMethod() => Console.WriteLine("Base.Hidden");
}

public class Derived : Base
{
    public override void VirtualMethod() => Console.WriteLine("Derived.Virtual");
    public new void HiddenMethod() => Console.WriteLine("Derived.Hidden");
}

// Usage:
Base b = new Derived();
b.VirtualMethod();   // Derived.Virtual  ← override (runtime type)
b.HiddenMethod();    // Base.Hidden      ← new/hiding (static type)

Derived d = new Derived();
d.VirtualMethod();   // Derived.Virtual
d.HiddenMethod();    // Derived.Hidden
```

---

## 7. When to Use Which

| Scenario | Use |
|---|---|
| Same operation, different input types/counts | **Overloading** |
| Derived class should customize base behavior polymorphically | **Overriding** (`virtual`/`override`) |
| You intentionally want to replace a base member without polymorphism | **Hiding** (`new`) — rare, use with caution |
| Base member must be implemented by every derived class | **`abstract` + `override`** |

> **Rule of thumb**: Prefer `override` for polymorphism. Use `new` only when you deliberately want to break the inheritance chain — and document why. Avoid hiding unless you have a strong reason.

---

## 8. Quick Summary

> **Overloading** = same name, different parameters → compiler chooses.
> **Overriding** = `virtual` in base, `override` in derived → runtime chooses (polymorphic).
> **Hiding (`new`)** = same name, no polymorphism → static type chooses (often a code smell).
