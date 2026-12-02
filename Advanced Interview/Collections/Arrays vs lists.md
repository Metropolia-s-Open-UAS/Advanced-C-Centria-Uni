# Difference Between an Array and `List<T>`

## 1. The Short Answer

- **Array** (`T[]`) — **fixed-size**, contiguous block of memory, allocated once. Fast, low-overhead, but **cannot grow or shrink**.
- **`List<T>`** — a **dynamically resizable** wrapper around an internal array. Grows automatically, offers rich APIs, at the cost of a small overhead.

> An array is the **primitive**; `List<T>` is a **convenience layer** built on top of one.

---

## 2. Full Comparison Table

| Aspect | Array (`T[]`) | `List<T>` |
|---|---|---|
| **Size** | **Fixed** at creation | **Dynamic** — grows/shrinks automatically |
| **Memory layout** | Contiguous block | Contiguous internal array (`T[] _items`) |
| **Allocation** | Single allocation | Initial array + reallocations on growth (doubling) |
| **Index access** | O(1) — direct | O(1) — direct (via internal array) |
| **Insert/Remove at end** | ❌ Not possible (fixed size) | ✅ O(1) amortized (`Add`) |
| **Insert/Remove in middle** | ❌ Not possible | O(n) — shifts elements |
| **Search (unsorted)** | O(n) — manual loop | O(n) — `Contains`, `IndexOf` |
| **Sorting** | `Array.Sort(arr)` | `list.Sort()` |
| **Capacity concept** | `Length` = capacity = count | `Count` (used) vs `Capacity` (allocated) |
| **Interfaces** | Implements `IList<T>`, `ICollection<T>`, `IEnumerable<T>` | Implements `IList<T>`, `ICollection<T>`, `IEnumerable<T>`, plus many helpers |
| **Multidimensional** | ✅ `int[,]`, `int[][]` (jagged) | ❌ One-dimensional only |
| **Covariance** | ✅ `string[]` → `object[]` | ❌ Not covariant |
| **Performance overhead** | Minimal | Slight (bounds checks, version field, method calls) |
| **Thread safety** | ❌ Not thread-safe | ❌ Not thread-safe |
| **Null elements** | Allowed (reference types) | Allowed |
| **Initialization** | `new int[5]`, `new[] {1,2,3}` | `new List<int>()`, `new List<int> {1,2,3}` |
| **Passing to methods** | Reference (the array object) | Reference (the list object) |

---

## 3. Code Examples

### Array — fixed size
```csharp
int[] numbers = new int[5];        // exactly 5 slots, forever
numbers[0] = 10;
// numbers[5] = 99;                // 💥 IndexOutOfRangeException

int[] initialized = { 1, 2, 3, 4, 5 };
Console.WriteLine(initialized.Length);   // 5
```

### `List<T>` — dynamic size
```csharp
var numbers = new List<int>();     // starts empty (capacity 0/4)
numbers.Add(10);                   // grows automatically
numbers.Add(20);
numbers.Add(30);
numbers.Remove(20);
Console.WriteLine(numbers.Count);  // 2
Console.WriteLine(numbers.Capacity); // internal array size (≥ 2)

var initialized = new List<int> { 1, 2, 3, 4, 5 };
```

---

## 4. How `List<T>` Relates to Arrays Internally

`List<T>` is essentially:

```csharp
public class List<T>
{
    private T[] _items;    // the internal array
    private int _size;     // number of used slots
    private int _version;  // for detecting modification during enumeration

    public void Add(T item)
    {
        if (_size == _items.Length)
            Grow();         // allocate new array (usually 2×), copy elements
        _items[_size++] = item;
    }
}
```

**Growth strategy**: when full, capacity typically **doubles** (4 → 8 → 16 → …). Each `Add` is **O(1) amortized**, but individual growth operations are O(n) copies.

> **Tip**: if you know the final size, pass it to the constructor: `new List<int>(capacity: 1000)` — avoids repeated reallocations.

---

## 5. Performance Considerations

| Operation | Array | `List<T>` |
|---|---|---|
| Create with known size | ✅ Fast | ✅ Fast (if capacity specified) |
| Create without known size | ❌ Must guess | ✅ Grows automatically |
| Index read/write | ✅ Fastest | ✅ Nearly as fast (one extra indirection) |
| Append | ❌ Impossible | ✅ O(1) amortized |
| Insert/remove middle | ❌ Impossible | O(n) |
| Iterate (`foreach`) | ✅ Fastest (no version check) | ✅ Fast (slight version check) |
| Memory overhead | ✅ Minimal (just data) | ⚠️ Slight (count, version, capacity slack) |

> Arrays have **better cache locality** and **no method-call overhead**; `List<T>` adds convenience at a negligible cost for most workloads.

---

## 6. When to Use Which

| Scenario | Use |
|---|---|
| Size is known and fixed | **Array** |
| Performance-critical inner loop, no resizing | **Array** |
| Multidimensional data (`int[,]`, jagged arrays) | **Array** |
| Need to add/remove elements dynamically | **`List<T>`** |
| Need rich APIs (`Sort`, `Find`, `RemoveAll`, `ForEach`) | **`List<T>`** |
| Exposing a read-only sequence from an API | `IReadOnlyList<T>` (backed by either) |
| Interop with native code / fixed buffers | **Array** |
| Building a collection whose size is unknown upfront | **`List<T>`** |

> **Rule of thumb**: default to **`List<T>`** for general-purpose collections; drop to **arrays** when size is fixed and performance/memory matters (or when you need multidimensional data).

---

## 7. Conversions Between Them

```csharp
// Array → List
int[] arr = { 1, 2, 3 };
var list = new List<int>(arr);     // copy
var list2 = arr.ToList();          // LINQ copy

// List → Array
List<int> l = new() { 1, 2, 3 };
int[] a = l.ToArray();             // copy
```

> Both are **copies** — modifying the array afterward does not affect the list, and vice versa.

---

## 8. Quick Summary

> **Array** = fixed-size, contiguous, minimal overhead, fastest — but cannot resize.
> **`List<T>`** = dynamic, array-backed, rich API, O(1) amortized append — slight overhead, no multidimensional support.
> Use **arrays** for fixed-size/performance-critical/multidimensional data; use **`List<T>`** for general dynamic collections.

# Inserting into List vs LinkedList, Dictionary & Hashing, and Null Keys

## Part 1: Why Is Inserting into the Middle of `List<T>` Slower Than in `LinkedList<T>`?

### The Short Answer

- **`List<T>`** stores elements in a **contiguous array**. Inserting in the middle requires **shifting every subsequent element one slot to the right** — an **O(n)** operation.
- **`LinkedList<T>`** stores elements in **separate nodes** linked by pointers. Inserting in the middle only requires **updating a few references** — an **O(1)** operation (if you already hold the node reference).

### Why the Shift Happens in `List<T>`

```csharp
var list = new List<int> { 10, 20, 30, 40, 50 };
list.Insert(2, 99);   // insert before index 2
```

Internally, the array looks like:

```
Before: [10][20][30][40][50][ ][ ]
                  ↑ insert here
After:  [10][20][99][30][40][50][ ]
                  ↑ 30, 40, 50 all shifted right
```

`List<T>.Insert` does:
1. Ensure capacity (grow + copy if full).
2. **`Array.Copy`** to shift elements `[index..Count)` one position right.
3. Write the new element at `index`.
4. Increment `_size` and `_version`.

The shift is **O(n − index)** — worst case (insert at front) copies the entire array. This is fast in practice (memmove is highly optimized) but still linear.

### Why `LinkedList<T>` Is O(1)

```csharp
var list = new LinkedList<int>();
var node = list.AddLast(20);       // keep a reference to the node
list.AddAfter(node, 99);           // O(1) — just relink pointers
```

Internally:

```
Before:  [10] ⇄ [20] ⇄ [30]
                  ↑ insert after this
After:   [10] ⇄ [20] ⇄ [99] ⇄ [30]
                  └──────┘  └──────┘
            only 3 pointers updated
```

No elements move. Only `node.Next`, `newNode.Previous`, `newNode.Next`, and `oldNext.Previous` are reassigned.

### The Catch: Finding the Position

`LinkedList<T>` is only O(1) **if you already have the node reference**. If you insert **by index** (`list.Insert(index, value)` doesn't exist — you must traverse), finding the position is **O(n)**. So:

| Operation | `List<T>` | `LinkedList<T>` |
|---|---|---|
| Insert at known position (node ref) | O(n) shift | **O(1)** relink |
| Insert by index | O(n) shift | O(n) traversal + O(1) relink |
| Index access | **O(1)** | O(n) traversal |
| Memory locality | ✅ Contiguous (cache-friendly) | ❌ Scattered nodes (cache misses) |
| Per-element overhead | None | 2 pointers + node object |

> **Real-world nuance**: Despite the O(1) insert, `LinkedList<T>` is often **slower in practice** for small/medium lists because of **poor cache locality** and node allocation overhead. `List<T>`'s `memmove` shift is extremely fast. Use `LinkedList<T>` only when you have **many mid-list insertions/removals with stable node references**.

---

## Part 2: What Is `Dictionary<TKey, TValue>` and How Does Hashing Work?

### What It Is

`Dictionary<TKey, TValue>` is a **hash table** — a collection of **key-value pairs** with **near-O(1)** lookup, insertion, and deletion by key. Keys must be **unique**.

```csharp
var ages = new Dictionary<string, int>
{
    ["Ali"] = 30,
    ["Sara"] = 25
};

Console.WriteLine(ages["Ali"]);   // 30
ages["Omar"] = 40;                // add
ages.Remove("Sara");              // remove

if (ages.TryGetValue("Ali", out int age))
    Console.WriteLine(age);       // safe lookup
```

### How Hashing Works — Step by Step

**1. Compute the hash code**
When you insert or look up a key, the dictionary calls `key.GetHashCode()` to get an integer hash.

```csharp
int hash = key.GetHashCode();   // e.g., "Ali" → 1234567
```

**2. Map the hash to a bucket**
The hash is reduced modulo the number of buckets to find a **bucket index**:

```csharp
int bucket = hash % buckets.Length;   // e.g., 1234567 % 17 = 5
```

**3. Store / find the entry**
Each bucket holds (a reference to) a list of entries that hash to that bucket. On **insert**, the entry is added to the bucket. On **lookup**, the dictionary scans only that bucket's entries, comparing keys with `EqualityComparer<TKey>.Equals` to handle **collisions**.

```
Buckets:
[0] → null
[1] → ("Sara", 25)
[2] → null
...
[5] → ("Ali", 30) → ("Omar", 40)   ← collision: same bucket, different keys
...
```

**4. Collision resolution**
When two keys map to the same bucket, they're stored in a **chain** (linked entries). The dictionary compares each key in the chain using `Equals` until it finds a match. .NET's implementation uses a sophisticated bucket/entry array scheme (not classic linked lists) for cache efficiency.

**5. Resizing (rehashing)**
When the load factor (entries / buckets) exceeds a threshold (~0.72), the dictionary **doubles** its bucket array and **rehashes** every entry into the new buckets. This is O(n) but amortized O(1) per insertion.

### Requirements for Keys

| Requirement | Detail |
|---|---|
| **`GetHashCode()`** | Must return consistent values for equal keys |
| **`Equals()`** | Must be consistent with `GetHashCode()` |
| **Immutability** | Keys should **not change** after insertion (else the hash changes and the entry becomes unreachable) |
| **Custom types** | Override both `GetHashCode` and `Equals`, or supply an `IEqualityComparer<TKey>` |

```csharp
// Custom key — must override both
public record PersonId(string Value);   // records auto-generate GetHashCode/Equals

var map = new Dictionary<PersonId, string>();
map[new PersonId("P1")] = "Ali";        // ✅ works — value equality
```

### Complexity Summary

| Operation | Average | Worst case |
|---|---|---|
| Lookup (`TryGetValue`, indexer) | **O(1)** | O(n) (all keys collide) |
| Insert (`Add`, indexer set) | **O(1)** amortized | O(n) |
| Remove | **O(1)** | O(n) |
| Enumerate | O(n) | O(n) |

> **Note**: `Dictionary<TKey, TValue>` does **not preserve insertion order** (in practice it often does, but it's not guaranteed — use `SortedDictionary` or `OrderedDictionary` if order matters).

---

## Part 3: Can a `Dictionary` Have a Null Key?

**No** — `Dictionary<TKey, TValue>` **does not allow a `null` key**. Attempting to add or look up a `null` key throws **`ArgumentNullException`**.

```csharp
var dict = new Dictionary<string, int>();
dict[null] = 1;              // 💥 ArgumentNullException
dict.Add(null, 1);           // 💥 ArgumentNullException
dict.TryGetValue(null, out _); // 💥 ArgumentNullException
```

### Why?

The dictionary calls `key.GetHashCode()` — which would throw `NullReferenceException` on `null`. To keep behavior consistent and explicit, the BCL rejects `null` keys upfront with `ArgumentNullException`.

### What About Null **Values**?

**Yes** — null **values** are allowed (for reference-type values):

```csharp
var dict = new Dictionary<string, string>();
dict["Ali"] = null;          // ✅ allowed
```

### Workarounds for Null Keys

| Approach | Example |
|---|---|
| Use a **sentinel** key | `const string NullKey = "<null>";` |
| Use `Nullable<TKey>` for value-type keys | `Dictionary<int?, string>` — `null` is a valid `int?` key |
| Use a **custom comparer** that maps null to a sentinel | `new Dictionary<string, int>(new NullSafeComparer())` |
| Use `ConcurrentDictionary`? | ❌ Also rejects null keys |

> **Note**: `Hashtable` (the non-generic legacy type) **does** allow a null key — but it's obsolete; prefer `Dictionary<TKey, TValue>`.

---

## Quick Summary

> **`List<T>` insert in middle** = O(n) **shift** of elements (contiguous array). **`LinkedList<T>`** = O(1) **relink** (if node ref known) — but poor cache locality often makes it slower in practice.
> **`Dictionary<TKey, TValue>`** = hash table: `GetHashCode` → bucket → collision chain → `Equals` check. **O(1)** average for lookup/insert/remove; resizes (rehashes) when load factor is exceeded.
> **Null keys** = **not allowed** in `Dictionary` (`ArgumentNullException`); null **values** are allowed. Use `Nullable<TKey>`, a sentinel, or a custom comparer as workarounds.
