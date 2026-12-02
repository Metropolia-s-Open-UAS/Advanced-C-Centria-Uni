The collection interface hierarchy in C# follows a layered "inheritance chain" pattern: **`IEnumerable<T>` → `ICollection<T>` → `IList<T>`**. Each layer adds a new capability on top of the previous one: from "can only traverse" to "can modify" to "can access by index."

### 🏛️ Core Hierarchy and Capability Comparison

| Interface | Core Capability | Key Members | Meaning in One Sentence |
| :--- | :--- | :--- | :--- |
| **`IEnumerable<T>`** | **Traversal only** | `GetEnumerator()` | Most basic contract; supports `foreach`, but cannot modify or count  |
| **`ICollection<T>`** | Traversal + **Modification** | Inherits `IEnumerable<T>`, adds `Add`, `Remove`, `Clear`, `Contains`, `Count`, `CopyTo` | Collection that can be added to, deleted from, and counted, but **does not support index access**  |
| **`IList<T>`** | Traversal + Modification + **Index access** | Inherits `ICollection<T>`, adds indexer `this[int]`, `IndexOf`, `Insert`, `RemoveAt` | Ordered collection supporting random access and position-based operations  |

### 💡 Key Points and Selection Advice

*   **Semantic differences**: `IEnumerable<T>` is read-only and lazy; `ICollection<T>` adds mutability; `IList<T>` adds ordering and positional operations . Note that while the non-generic `ICollection` is immutable, its generic counterpart `ICollection<T>` **is mutable**—a historical design difference .
*   **Design principles**: When defining method parameters or return values, **choose the most minimal interface that satisfies the requirements**. If you only need to traverse, use `IEnumerable<T>`; if you need to add or delete, use `ICollection<T>`; only when index access is necessary should you use `IList<T>` .
*   **Practical application**: In ORMs like Entity Framework, collection navigation properties typically use `ICollection<T>` because it supports both querying and adding/removing . `List<T>` is the most commonly used implementation class, implementing all of the above interfaces.
# `IComparable` and `IComparer` in C#

## 1. Why Are They Needed?

Sorting requires a way to decide **which of two objects comes first**. .NET cannot know how to order your custom types (e.g., `Person`, `Product`, `Order`) unless you tell it. Both interfaces provide that ordering logic — but at **different levels**:

| Interface | Where the logic lives | Purpose |
|---|---|---|
| **`IComparable<T>`** | **Inside the type itself** | "I know how to compare myself to another `T`" — the **natural/default** ordering |
| **`IComparer<T>`** | **In a separate object** | "I know how to compare two `T` objects" — an **external/custom** ordering |

> **Analogy**: `IComparable` is like a person knowing their own rank; `IComparer` is like a judge who ranks other people.

---

## 2. `IComparable<T>` — Natural Ordering (Implemented by the Type)

### Definition

```csharp
public interface IComparable<in T>
{
    int CompareTo(T? other);
}
```

**Return value contract**:
- **< 0** → this instance comes **before** `other`
- **0** → they are **equal** in sort order
- **> 0** → this instance comes **after** `other`

### Example

```csharp
public class Product : IComparable<Product>
{
    public string Name { get; set; }
    public decimal Price { get; set; }

    public int CompareTo(Product? other)
    {
        if (other is null) return 1;          // null sorts first (by convention)
        return Price.CompareTo(other.Price);  // natural order: by Price
    }
}
```

### Usage — `List<T>.Sort()` and `Array.Sort()` use it automatically

```csharp
var products = new List<Product>
{
    new() { Name = "Pen",   Price = 2.5m },
    new() { Name = "Book",  Price = 15m  },
    new() { Name = "Eraser",Price = 1m   }
};

products.Sort();   // uses CompareTo → sorts by Price ascending

foreach (var p in products)
    Console.WriteLine($"{p.Name}: {p.Price}");
// Eraser: 1
// Pen: 2.5
// Book: 15
```

### Also powers:
- `SortedList<TKey, TValue>` / `SortedSet<T>` / `SortedDictionary<TKey, TValue>`
- `List<T>.BinarySearch()`
- LINQ `OrderBy()` (if no key selector is given — actually LINQ uses `Comparer<T>.Default`, which falls back to `IComparable<T>`)

### The non-generic `IComparable`
Older `IComparable` takes `object` and requires casting — **prefer the generic `IComparable<T>`** (avoids boxing, type-safe).

---

## 3. `IComparer<T>` — External/Custom Ordering (Separate Object)

### Definition

```csharp
public interface IComparer<in T>
{
    int Compare(T? x, T? y);
}
```

Same return contract: negative → `x` before `y`; zero → equal; positive → `x` after `y`.

### Example — sort by a different criterion

```csharp
public class ProductNameComparer : IComparer<Product>
{
    public int Compare(Product? x, Product? y)
    {
        if (ReferenceEquals(x, y)) return 0;
        if (x is null) return -1;
        if (y is null) return 1;
        return string.Compare(x.Name, y.Name, StringComparison.OrdinalIgnoreCase);
    }
}
```

### Usage

```csharp
products.Sort(new ProductNameComparer());   // sort by Name, not Price

// Or with LINQ
var byName = products.OrderBy(p => p, new ProductNameComparer());

// Or with Array.Sort
Array.Sort(productsArray, new ProductNameComparer());
```

### Why use `IComparer<T>` instead of changing `CompareTo`?

- You may need **multiple orderings** (by price, by name, by date) — you can't put them all in `CompareTo`.
- You may not **own** the type (e.g., `string`, `DateTime`, a third-party class) — you can't add `IComparable` to it.
- You want to keep ordering logic **separate** from the domain type (separation of concerns).

---

## 4. Side-by-Side Comparison

| Aspect | `IComparable<T>` | `IComparer<T>` |
|---|---|---|
| **Implemented by** | The **type being compared** | A **separate comparer class** |
| **Method** | `CompareTo(T other)` | `Compare(T x, T y)` |
| **Number of orderings** | One (the "natural" order) | Unlimited (one per comparer class) |
| **Used by** | `List.Sort()`, `Array.Sort()`, `SortedSet`, `BinarySearch` (default) | `Sort(IComparer)`, `OrderBy(comparer)`, `SortedSet(comparer)` |
| **Can be added to types you don't own?** | ❌ No | ✅ Yes |
| **Typical use** | Default/natural ordering | Alternative orderings, third-party types |
| **Generic vs non-generic** | `IComparable<T>` (preferred), `IComparable` | `IComparer<T>` (preferred), `IComparer` |

---

## 5. How They Work Together

`Comparer<T>.Default` is the bridge: when you call `Sort()` with no comparer, .NET uses `Comparer<T>.Default`, which:
1. Uses `IComparable<T>` if the type implements it.
2. Falls back to non-generic `IComparable`.
3. Throws `InvalidOperationException` if neither is implemented.

```csharp
// These two are equivalent when Product implements IComparable<Product>:
products.Sort();
products.Sort(Comparer<Product>.Default);
```

---

## 6. Modern Alternatives — `Comparison<T>` and Lambdas

For simple cases, you don't need a class at all:

```csharp
// Comparison<T> delegate
products.Sort((a, b) => a.Price.CompareTo(b.Price));

// LINQ with a key selector (no interface needed)
var sorted = products.OrderBy(p => p.Price).ToList();
var sortedDesc = products.OrderByDescending(p => p.Name).ToList();
```

> Use `IComparer<T>` when the comparison logic is **reusable, named, or complex**; use a lambda for one-off sorts.

---

## 7. `IComparable` vs `IEquatable` (Don't Confuse Them)

| Interface | Purpose | Method |
|---|---|---|
| `IComparable<T>` | **Ordering** (less/greater) | `CompareTo` |
| `IEquatable<T>` | **Equality** (same/not same) | `Equals` |

Sorting needs ordering; hash sets/dictionaries need equality. A type can implement both.

---

## 8. Quick Summary

> **`IComparable<T>`** = the type **compares itself** to another → defines its **natural/default order**. Implemented by the type.
> **`IComparer<T>`** = an **external object** compares two instances → defines **custom/alternative orders**. Implemented by a separate class.
> Both return negative/zero/positive to express "before / equal / after."
> Use `IComparable` for the default order; use `IComparer` for extra orderings or types you don't control. For simple cases, a lambda (`Comparison<T>` or `OrderBy`) is enough.
