`List<T>` is a generic collection class in C#. It implements the `IList<T>` interface and internally uses an **array** whose size can **dynamically grow** to store elements.

### ⚙️ How It Works Internally

The core mechanism of `List<T>` is very similar to a vector in C++, essentially wrapping and managing a dynamically resizable array.

*   **Core Fields**: Internally, it primarily maintains an array `T[] _items` for storing data, an integer `_size` recording the number of currently stored elements, and an integer `_version` for tracking collection modifications (used to detect concurrent modification during iteration).
*   **Dynamic Resizing (Capacity)**: `List<T>` distinguishes between `Count` (number of actual elements) and `Capacity` (size of the internal array). When adding an element, if the array is full (`_size == _items.Length`), it triggers the expansion logic.
*   **Expansion Strategy**: The default initial capacity is 4. When expansion is needed, the capacity typically **doubles**. It creates a new array, copies the old elements over, and then adds the new element. This strategy amortizes the cost of a single addition to O(1).
*   **Performance Consideration**: If you can estimate the final size of the collection, it is recommended to specify the capacity using the `List<T>(Int32)` constructor, which can avoid the performance overhead of multiple expansions and element copying.

### 💡 Key Features and Considerations

*   **Generic Advantages**: Compared to the non-generic `ArrayList`, `List<T>` provides type safety and avoids the performance loss associated with boxing and unboxing value types (such as `int`).
*   **Operation Efficiency**: Accessing elements by index is very fast (O(1)). However, inserting or removing elements at the beginning or middle of the list is expensive (O(n)), because subsequent elements need to be shifted.
*   **Sorting and Searching**: `List<T>` itself does not guarantee that elements are sorted. Before using `BinarySearch`, you must call the `Sort` method to sort.

`LinkedList<T>` is a **doubly linked list** implementation in C#. Unlike `List<T>`, which stores elements in a contiguous array, it stores each element in a separate node object that holds references to both the previous and next nodes.

### 🧠 How It Works Internally

*   **Node Structure**: The list is composed of `LinkedListNode<T>` objects. Each node contains the actual data (`Value`), a reference to the next node (`Next`), and a reference to the previous node (`Previous`).
*   **No Indexing**: There is no concept of an index or random access. To find an element, you must traverse the list from either the `First` or `Last` node.
*   **O(1) Insertion/Removal**: Because nodes are not stored contiguously, inserting or removing a node (when you already have a reference to it) only requires updating a few references, making it a constant-time operation.

### ⚖️ Key Differences from `List<T>`

| Aspect | `LinkedList<T>` | `List<T>` |
| :--- | :--- | :--- |
| **Memory Layout** | Non-contiguous nodes with overhead for pointers | Contiguous array (better cache locality) |
| **Insert/Remove (Middle)** | **O(1)** (if node reference exists) | **O(n)** (must shift elements) |
| **Access by Index** | Not supported (O(n) traversal) | **O(1)** (fast random access) |

### 💡 When to Use It

Use `LinkedList<T>` when your primary operations involve **frequent insertions or deletions in the middle of a large collection**, and you don't need fast access by index. It's commonly used for implementing things like playlists, undo/redo history, or adjacency lists in graphs.
