# Multithreading and Async in C#

## 1. The Big Picture

- **Multithreading** = running multiple **threads** of execution **in parallel** (or concurrently) to use multiple CPU cores or keep the UI responsive.
- **Async** (`async`/`await`) = a **programming model** for writing **non-blocking** code — it frees the current thread while waiting for I/O, without creating a new thread.

> **Key distinction**: Multithreading is about **parallelism** (more threads). Async is about **asynchrony** (not blocking a thread while waiting). They overlap but are **not the same thing**.

---

## 2. Threads — The Fundamentals

### a) Creating a thread

```csharp
var thread = new Thread(() => Console.WriteLine("Running on a new thread"));
thread.Start();
thread.Join();   // wait for it to finish
```

### b) Thread pool

Manually creating threads is expensive. The **thread pool** reuses threads:

```csharp
ThreadPool.QueueUserWorkItem(_ => Console.WriteLine("Pool thread"));
```

### c) `Task` — the modern abstraction

`Task` / `Task<T>` represents an **asynchronous operation** — it may run on a pool thread, a dedicated thread, or no thread at all (I/O).

```csharp
Task.Run(() => DoCpuWork());          // offload CPU work to pool
Task<int> t = Task.Run(() => Compute());
int result = await t;
```

### d) Shared state & synchronization

Multiple threads accessing shared data need **synchronization**:

```csharp
private readonly object _lock = new();
private int _counter;

public void Increment()
{
    lock (_lock)
        _counter++;
}
```

**Synchronization primitives**:

| Primitive | Use |
|---|---|
| `lock` (`Monitor`) | Mutual exclusion (simple) |
| `Interlocked` | Atomic operations (`Increment`, `CompareExchange`) |
| `SemaphoreSlim` | Limit concurrent access (async-friendly) |
| `Mutex` | Cross-process locking |
| `ReaderWriterLockSlim` | Many readers, one writer |
| `ConcurrentDictionary`, `ConcurrentQueue`, `BlockingCollection` | Thread-safe collections |
| `ManualResetEventSlim`, `AutoResetEvent` | Signaling |

### e) Thread safety hazards

| Hazard | Description |
|---|---|
| **Race condition** | Two threads read-modify-write shared state → lost updates |
| **Deadlock** | Two threads each hold a lock the other needs |
| **Starvation** | A thread never gets CPU/lock access |
| **Torn reads** | Non-atomic read of a 64-bit value on 32-bit platforms |
| **Memory visibility** | One thread's write not seen by another (needs `volatile`/`Interlocked`/`lock`) |

---

## 3. Async / Await — The Modern Model

### a) Basic syntax

```csharp
public async Task<int> FetchDataAsync()
{
    var data = await _httpClient.GetStringAsync(url);   // non-blocking wait
    return data.Length;
}
```

**Rules**:
- `async` marks a method as asynchronous; it can contain `await`.
- `await` suspends the method **without blocking the thread** — the thread is freed to do other work.
- Return `Task`, `Task<T>`, or `ValueTask` (not `void`, except for event handlers).
- Async methods should be named `XxxAsync` by convention.

### b) What `await` actually does

```
1. Method runs synchronously until the first await.
2. If the awaited operation isn't complete:
   → the method returns a Task to the caller (the thread is released).
3. When the operation completes, a continuation resumes the method
   (on a captured context or the thread pool).
```

> **No new thread is created** for I/O-bound async work. The thread is simply **returned to the pool** while waiting.

### c) Async is not multithreading

```csharp
// I/O-bound: async frees the thread, no extra thread needed
await httpClient.GetStringAsync(url);

// CPU-bound: Task.Run offloads to a pool thread
await Task.Run(() => ComputeHeavy());
```

| Workload | Use |
|---|---|
| **I/O-bound** (HTTP, DB, file, network) | `async`/`await` — no extra thread |
| **CPU-bound** (heavy computation) | `Task.Run` — offload to pool thread |
| **Both** | `await Task.Run(...)` inside async method |

---

## 4. `Task` vs `Thread`

| Aspect | `Thread` | `Task` |
|---|---|---|
| **Abstraction level** | Low-level OS thread | High-level unit of work |
| **Creation cost** | Expensive (~1 MB stack) | Cheap (pooled) |
| **Composition** | ❌ Hard | ✅ `WhenAll`, `WhenAny`, continuations |
| **Async support** | ❌ No | ✅ `await` |
| **Cancellation** | Manual | ✅ `CancellationToken` |
| **Exceptions** | Unhandled → crash | Captured in the `Task` |
| **Recommended?** | Only for dedicated long-running threads | ✅ Default choice |

---

## 5. Common Async Patterns

### a) `Task.WhenAll` — run in parallel, wait for all

```csharp
var tasks = urls.Select(u => httpClient.GetStringAsync(u));
string[] results = await Task.WhenAll(tasks);
```

### b) `Task.WhenAny` — wait for the first to complete

```csharp
var completed = await Task.WhenAny(task1, task2);
```

### c) Cancellation

```csharp
public async Task DownloadAsync(string url, CancellationToken ct)
{
    var data = await httpClient.GetStringAsync(url, ct);
}

var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));
await DownloadAsync(url, cts.Token);
```

### d) Timeout

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
await DoWorkAsync(cts.Token);
```

### e) Sequential vs parallel

```csharp
// Sequential — each awaits the previous
var a = await FetchAsync(1);
var b = await FetchAsync(2);

// Parallel — start both, then await
var ta = FetchAsync(1);
var tb = FetchAsync(2);
await Task.WhenAll(ta, tb);
```

### f) `ValueTask` — for hot paths that often complete synchronously

```csharp
public ValueTask<int> GetCachedAsync()
{
    if (_cache.TryGetValue(key, out var v))
        return new ValueTask<int>(v);   // no allocation
    return new ValueTask<int>(LoadAsync());
}
```

---

## 6. Common Pitfalls

| Pitfall | Explanation | Fix |
|---|---|---|
| **`async void`** | Can't be awaited; exceptions crash the process | Use `async Task` (except event handlers) |
| **`.Result` / `.Wait()`** | Blocks the thread → deadlocks in UI/ASP.NET contexts | Use `await` |
| **Fire-and-forget** | Unobserved exceptions, no completion tracking | Keep the `Task`, await it, or handle exceptions |
| **`Task.Run` for I/O** | Wastes a thread on I/O-bound work | Use native async APIs |
| **Missing `ConfigureAwait(false)`** | In libraries, can deadlock or add overhead | Use in library code (not in UI/ASP.NET Core app code) |
| **Not passing `CancellationToken`** | Can't cancel long operations | Thread `ct` through the call chain |
| **Blocking in async** | `Thread.Sleep`, `Task.Wait` inside async | Use `await Task.Delay` |
| **Race conditions** | Shared mutable state across threads | `lock`, `Interlocked`, immutable data |
| **Deadlocks** | Lock ordering violations, sync-over-async | Consistent lock order; avoid `.Result` |

### The classic deadlock

```csharp
// ❌ UI/ASP.NET (pre-Core) deadlock
var result = GetDataAsync().Result;   // blocks the context thread
// GetDataAsync's continuation needs that same context → deadlock

// ✅ Always await
var result = await GetDataAsync();
```

---

## 7. `ConfigureAwait(false)` — When and Why

By default, `await` resumes on the **captured synchronization context** (UI thread, ASP.NET request context). In **library code**, you usually don't need that context:

```csharp
// Library code — avoid context capture
var data = await httpClient.GetStringAsync(url).ConfigureAwait(false);
```

| Context | `ConfigureAwait(false)`? |
|---|---|
| **UI app (WPF/WinForms)** | ❌ No — you need the UI context to update controls |
| **ASP.NET Core** | Optional (no sync context) |
| **Library / NuGet package** | ✅ Yes — avoid deadlocks and overhead |
| **Console app** | Optional |

---

## 8. Choosing the Right Tool

| Scenario | Approach |
|---|---|
| **I/O-bound** (HTTP, DB, file) | `async`/`await` with native async APIs |
| **CPU-bound** (computation) | `await Task.Run(...)` |
| **Long-running dedicated work** | `Task.Factory.StartNew(..., TaskCreationOptions.LongRunning)` or a dedicated `Thread` |
| **Background periodic work** | `IHostedService` / `BackgroundService` (ASP.NET Core) |
| **Producer/consumer** | `Channel<T>` or `BlockingCollection<T>` |
| **Parallel data processing** | `Parallel.For` / `Parallel.ForEach` / PLINQ |
| **Many concurrent I/O operations** | `Task.WhenAll` with a `SemaphoreSlim` throttle |

---

## 9. Thread Safety Checklist

- ✅ Prefer **immutable** data — no synchronization needed.
- ✅ Use **`lock`** for simple mutual exclusion; keep critical sections **short**.
- ✅ Use **`Interlocked`** for atomic counters/flags.
- ✅ Use **`Concurrent*` collections** for shared collections.
- ✅ Use **`SemaphoreSlim`** for async-friendly throttling.
- ✅ Pass **`CancellationToken`** through async chains.
- ❌ Avoid **shared mutable state** across threads where possible.
- ❌ Avoid **`.Result`/`.Wait()`** in async code.
- ❌ Avoid **`async void`** except event handlers.
- ❌ Avoid **lock ordering inconsistencies** (deadlock prevention).

---

## 10. Quick Summary

> **Multithreading** = multiple threads executing concurrently — for **parallelism** and CPU utilization. Requires synchronization (`lock`, `Interlocked`, concurrent collections).
> **Async/await** = non-blocking programming model — **frees the thread** while waiting for I/O. No new thread is created for I/O-bound work.
> **`Task`** is the modern abstraction — composable, cancellable, exception-safe. Prefer it over raw `Thread`.
> **I/O-bound** → `async`/`await`. **CPU-bound** → `Task.Run`. **Both** → `await Task.Run(...)` inside async.
> **Golden rules**: `async Task` not `async void`; `await` not `.Result`; pass `CancellationToken`; use `ConfigureAwait(false)` in libraries; keep shared state immutable or synchronized.
