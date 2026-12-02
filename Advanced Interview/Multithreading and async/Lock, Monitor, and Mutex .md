# Lock, Monitor, and Mutex — Synchronization Primitives

## 1. Why Do You Need Them?

When multiple threads access **shared mutable state** concurrently, operations that look atomic in source code are **not atomic** at the machine level. Without synchronization, you get **race conditions** — lost updates, corrupted data, and unpredictable behavior.

```csharp
// ❌ Race condition: two threads can interleave between read and write
private int _counter;

public void Increment() => _counter++;   // read → add → write (3 steps!)

// Thread A reads 5, Thread B reads 5
// A writes 6, B writes 6  → one increment LOST
```

Synchronization primitives ensure **mutual exclusion** — only one thread enters a critical section at a time.

| Primitive | Scope | Type | Best for |
|---|---|---|---|
| **`lock`** | In-process | C# keyword (sugar over `Monitor`) | Simple mutual exclusion |
| **`Monitor`** | In-process | `System.Threading` class | Explicit control (`TryEnter`, `Wait`, `Pulse`) |
| **`Mutex`** | **Cross-process** | OS kernel object | Inter-process synchronization, single-instance apps |

---

## 2. `lock` — The Simple, Recommended Default

### Syntax

```csharp
private readonly object _lock = new();
private int _counter;

public void Increment()
{
    lock (_lock)
    {
        _counter++;   // only one thread at a time
    }
}
```

### What `lock` compiles to

`lock (obj) { body }` is **exactly**:

```csharp
bool lockTaken = false;
try
{
    Monitor.Enter(obj, ref lockTaken);
    // body
}
finally
{
    if (lockTaken) Monitor.Exit(obj);
}
```

> `lock` is **syntactic sugar for `Monitor`** — with a guaranteed `try/finally` release (exception-safe).

### Rules for the lock object

| Rule | Why |
|---|---|
| **Use a `private readonly object`** | Prevents external code from locking on the same object (deadlock) |
| **Never lock on `this`** | External code may lock on it → deadlock risk |
| **Never lock on `typeof(T)`** | Global, shared across the whole process |
| **Never lock on strings** | Interned — shared across the process |
| **Never lock on value types** | Boxed each time → different object → no mutual exclusion |

```csharp
// ❌ Bad
lock (this) { }
lock (typeof(MyClass)) { }
lock ("myLock") { }
lock (42) { }

// ✅ Good
private readonly object _lock = new();
lock (_lock) { }
```

### What `lock` guarantees

- **Mutual exclusion** — only one thread inside the block at a time.
- **Memory visibility** — writes inside the lock are visible to the next thread that acquires it (acts as a memory barrier).
- **Exception safety** — the lock is released even if the body throws.

### Limitations

- **In-process only** — doesn't synchronize across processes.
- **Not async-friendly** — you cannot `await` inside a `lock` (use `SemaphoreSlim` instead).
- **Reentrant** — the same thread can re-enter (no deadlock with itself).

---

## 3. `Monitor` — Explicit Control

`Monitor` is the class behind `lock`. Use it directly when you need **more control** than `lock` offers.

### Key methods

| Method | Purpose |
|---|---|
| **`Monitor.Enter(obj)`** | Acquire the lock (blocks) |
| **`Monitor.TryEnter(obj, timeout)`** | Try to acquire; return `false` if timeout |
| **`Monitor.Exit(obj)`** | Release the lock |
| **`Monitor.Wait(obj)`** | Release the lock and **wait** for a signal |
| **`Monitor.Pulse(obj)`** | Signal **one** waiting thread |
| **`Monitor.PulseAll(obj)`** | Signal **all** waiting threads |

### Example: `TryEnter` with timeout

```csharp
private readonly object _lock = new();

public bool TryDoWork()
{
    if (!Monitor.TryEnter(_lock, TimeSpan.FromMilliseconds(500)))
        return false;   // couldn't acquire — don't block forever

    try
    {
        // critical section
        return true;
    }
    finally
    {
        Monitor.Exit(_lock);
    }
}
```

### Example: `Wait` / `Pulse` (producer-consumer)

```csharp
private readonly object _lock = new();
private readonly Queue<int> _queue = new();

public void Produce(int item)
{
    lock (_lock)
    {
        _queue.Enqueue(item);
        Monitor.Pulse(_lock);   // wake one consumer
    }
}

public int Consume()
{
    lock (_lock)
    {
        while (_queue.Count == 0)
            Monitor.Wait(_lock);   // release lock + wait for Pulse
        return _queue.Dequeue();
    }
}
```

> **Note**: For producer-consumer, prefer **`BlockingCollection<T>`** or **`Channel<T>`** — they handle this correctly and are easier to use.

### `lock` vs `Monitor`

| Aspect | `lock` | `Monitor` |
|---|---|---|
| **Syntax** | Keyword | Method calls |
| **Release** | Automatic (`finally`) | Manual (`Exit` in `finally`) |
| **Timeout** | ❌ No | ✅ `TryEnter` with timeout |
| **Wait/Pulse** | ❌ No | ✅ Yes |
| **Best for** | Simple mutual exclusion | Advanced signaling, timeouts |

> **Rule**: use `lock` for simple cases; drop to `Monitor` only when you need `TryEnter`, `Wait`, or `Pulse`.

---

## 4. `Mutex` — Cross-Process Synchronization

A **`Mutex`** (mutual exclusion) is an **OS kernel object** that can synchronize threads **across processes** — not just within one process.

### Basic usage (in-process)

```csharp
private static readonly Mutex _mutex = new();

public void DoWork()
{
    _mutex.WaitOne();          // acquire
    try
    {
        // critical section
    }
    finally
    {
        _mutex.ReleaseMutex(); // release
    }
}
```

### Named mutex (cross-process)

```csharp
// Process A and Process B both use the same name
using var mutex = new Mutex(initiallyOwned: false, name: "Global\\MyAppLock");

if (mutex.WaitOne(TimeSpan.FromSeconds(5)))
{
    try
    {
        // only one process at a time here
    }
    finally
    {
        mutex.ReleaseMutex();
    }
}
else
{
    Console.WriteLine("Another instance is running.");
}
```

### Single-instance application pattern

```csharp
using var mutex = new Mutex(initiallyOwned: true, "Global\\MyApp", out bool createdNew);
if (!createdNew)
{
    Console.WriteLine("App already running!");
    return;
}
// ... run the app
```

### `Mutex` characteristics

| Aspect | Detail |
|---|---|
| **Scope** | **Cross-process** (kernel object) |
| **Performance** | **Slower** than `lock` (kernel transition) |
| **Ownership** | Thread-owned — must be released by the **same thread** that acquired it |
| **Reentrancy** | ✅ Reentrant (same thread can `WaitOne` multiple times) |
| **Abandoned mutex** | If a thread dies holding it → `AbandonedMutexException` on next acquire |
| **Async-friendly** | ❌ No — blocks the thread |
| **Use for** | Single-instance apps, inter-process coordination |

> **Warning**: `Mutex` is **much slower** than `lock` (kernel calls). Use it **only** when you genuinely need cross-process synchronization. For in-process work, `lock` is 10–100× faster.

---

## 5. Comparison Table

| Aspect | `lock` | `Monitor` | `Mutex` |
|---|---|---|---|
| **Scope** | In-process | In-process | **Cross-process** |
| **Performance** | ✅ Fast (user-mode) | ✅ Fast | ❌ Slow (kernel) |
| **Syntax** | Keyword | Methods | Methods |
| **Auto-release** | ✅ `finally` | Manual | Manual |
| **Timeout** | ❌ | ✅ `TryEnter` | ✅ `WaitOne(timeout)` |
| **Wait/Pulse** | ❌ | ✅ | ❌ |
| **Reentrant** | ✅ | ✅ | ✅ |
| **Async-friendly** | ❌ | ❌ | ❌ |
| **Thread-owned** | ❌ (any thread can exit) | ❌ | ✅ (same thread must release) |
| **Use when** | Simple in-process lock | Timeout/signaling needed | Cross-process coordination |

---

## 6. When to Use Which

| Scenario | Use |
|---|---|
| Protect shared state within one process | **`lock`** |
| Need a timeout when acquiring | **`Monitor.TryEnter`** |
| Producer-consumer signaling | **`Monitor.Wait`/`Pulse`** (or `BlockingCollection`/`Channel`) |
| Cross-process coordination | **`Mutex`** |
| Single-instance desktop app | **Named `Mutex`** |
| Async code needing mutual exclusion | **`SemaphoreSlim`** (not `lock`/`Mutex`) |
| Simple counter increment | **`Interlocked`** (lock-free) |
| Many readers, few writers | **`ReaderWriterLockSlim`** |

---

## 7. Important Gotchas

| Pitfall | Explanation | Fix |
|---|---|---|
| **Locking on `this`/`typeof`/strings** | External code can lock the same object → deadlock | Use a `private readonly object` |
| **Deadlock from lock ordering** | Thread A locks X then Y; Thread B locks Y then X | Consistent lock order |
| **`await` inside `lock`** | ❌ Compile error — `lock` can't span `await` | Use `SemaphoreSlim.WaitAsync` |
| **Mutex not released** | Thread crashes while holding → abandoned mutex | `try/finally` + handle `AbandonedMutexException` |
| **`Mutex` for in-process** | 10–100× slower than `lock` | Use `lock` unless cross-process is required |
| **Locking on a value type** | Boxed each time → different object → no exclusion | Use a reference-type lock object |
| **Holding a lock too long** | Blocks other threads, hurts throughput | Keep critical sections short |

### `lock` vs `SemaphoreSlim` for async

```csharp
// ❌ Cannot await inside lock
lock (_lock)
{
    await DoAsync();   // compile error
}

// ✅ SemaphoreSlim supports async
private readonly SemaphoreSlim _sem = new(1, 1);

await _sem.WaitAsync();
try
{
    await DoAsync();
}
finally
{
    _sem.Release();
}
```

---

## 8. Quick Summary

> **`lock`** = simplest mutual exclusion — sugar over `Monitor` with automatic `finally` release. Lock on a **`private readonly object`**, never on `this`/`typeof`/strings.
> **`Monitor`** = the underlying class — use directly for **timeouts** (`TryEnter`) and **signaling** (`Wait`/`Pulse`).
> **`Mutex`** = **cross-process** kernel object — slower, but the only option for inter-process coordination (e.g., single-instance apps).
> **All three** are **in-process blocking primitives** — they cannot span `await`. For async code, use **`SemaphoreSlim`**. For simple counters, use **`Interlocked`**. For producer-consumer, use **`BlockingCollection`/`Channel`**.
