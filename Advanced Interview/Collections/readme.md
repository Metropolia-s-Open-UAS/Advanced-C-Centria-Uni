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
