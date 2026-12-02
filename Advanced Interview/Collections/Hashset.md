`HashSet<T>` is a collection that stores **unique elements** and provides **near-O(1)** performance for `Add`, `Remove`, and `Contains` (lookup). It is the generic equivalent of the non-generic `HashSet` and is built on the same **hash table** principle as `Dictionary<TKey, TValue>`.

### 🧠 How It Works Internally

- **Hash-based storage**: Just like `Dictionary`, it computes `GetHashCode()` for each element to map it to a bucket, and uses `Equals()` to check for duplicates.
- **Uniqueness guarantee**: When you call `Add`, if the element already exists (hash and equality match), it returns `false` and does **not** add a duplicate. This makes it perfect for deduplication.
- **No key-value pairs**: Unlike `Dictionary`, it stores only the values themselves (no separate key). Internally, it uses a `Slot[]` array where each slot holds the element and a hash code.
- **Order**: It does **not** guarantee any order — elements are stored based on their hash, so enumeration order is unspecified.

### ⚡ Key Characteristics

| Feature | Detail |
| :--- | :--- |
| **Uniqueness** | No duplicate elements allowed |
| **Lookup speed** | O(1) average for `Contains` |
| **Add/Remove** | O(1) average |
| **Ordering** | Unordered (no index access) |
| **Null elements** | Allows **one** `null` element (for reference types) |
| **Set operations** | `UnionWith`, `IntersectWith`, `ExceptWith`, `SymmetricExceptWith` |

### 💡 When to Use It

Use `HashSet<T>` when you need to:
- **Remove duplicates** from a collection (`new HashSet<T>(list)`).
- **Fast membership testing** (`Contains` is much faster than `List<T>.Contains`).
- **Perform set operations** like union, intersection, or difference.
- **Track visited items** in graph algorithms, etc.

### 📝 Quick Example

```csharp
var set = new HashSet<string> { "apple", "banana" };

set.Add("apple");        // returns false — already exists
set.Add("cherry");       // returns true — added

Console.WriteLine(set.Contains("banana")); // True (O(1))

var other = new HashSet<string> { "banana", "date" };
set.IntersectWith(other); // set now contains only "banana"
```

> **Note**: For custom types, you must override `GetHashCode()` and `Equals()`, or pass an `IEqualityComparer<T>` to the constructor — otherwise uniqueness is based on reference identity.
