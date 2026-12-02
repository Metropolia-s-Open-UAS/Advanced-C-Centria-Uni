# ThreadPool and Deadlocks

## Part 1: What Is the ThreadPool?

### a) Definition

The **ThreadPool** is a **managed collection of reusable worker threads** maintained by the .NET runtime. Instead of creating a new OS thread for every piece of work (expensive: ~1 MB stack, kernel call, context-switch overhead), you **queue work items** to the pool, and the pool **reuses** its threads to execute them.

```csharp
// Queue work to the pool — no thread creation by you
ThreadPool.QueueUserWorkItem(state =>
{
    Console.WriteLine($"Running on pool thread {Environment.CurrentManagedThreadId}");
});
```

> **Analogy**: A restaurant with a fixed set of waiters (threads). Orders (work items) go into a queue; waiters pick them up as they become free. You don't hire a new waiter for every order.

---

### b) How It Works

```
┌─────────────────────────────────────────────┐
│              ThreadPool                      │
│                                              │
│  Work queue: [item1][item2][item3]...        │
│                                              │
│  Worker threads (reused):                    │
│    Thread 1 → item1 → item4 → ...            │
│    Thread 2 → item2 → item5 → ...            │
│    Thread 3 → item3 → ...                    │
│                                              │
│  Threads are created on demand (up to a      │
│  limit) and kept alive for reuse.            │
└─────────────────────────────────────────────┘
```

**Key behaviors**:
- **Reuse** — threads are not destroyed after each work item; they pick up the next one.
- **Dynamic scaling** — the pool starts with a few threads and **adds more** (slowly, ~1 per 500 ms) when work is queued faster than it's processed.
- **Min/Max threads** — configurable via `ThreadPool.SetMinThreads` / `SetMaxThreads`.
- **Background threads** — pool threads are **background** threads (they don't prevent app exit).

---

### c) What Uses the ThreadPool?

| API | Uses ThreadPool? |
|---|---|
| **`Task.Run`** | ✅ Yes |
| **`Task.Factory.StartNew`** (default) | ✅ Yes |
| **`async`/`await` continuations** | ✅ Yes (when no sync context) |
| **`ThreadPool.QueueUserWorkItem`** | ✅ Yes (direct) |
| **`Parallel.For` / `Parallel.ForEach`** | ✅ Yes |
| **PLINQ** | ✅ Yes |
| **`Timer` callbacks** | ✅ Yes |
| **`new Thread(...)`** | ❌ No — dedicated thread |

> **In modern .NET, you almost never touch `ThreadPool` directly** — `Task` is the higher-level API that uses it. But understanding the pool explains `Task` behavior.

---

### d) Why the ThreadPool Matters

| Benefit | Explanation |
|---|---|
| **Performance** | Avoids thread creation/destruction cost |
| **Scalability** | Thousands of small work items share a few threads |
| **Resource control** | Prevents thread explosion (each thread = 1 MB stack) |
| **Automatic management** | The runtime tunes the pool size |

---

### e) ThreadPool Pitfalls

| Pitfall | Explanation | Fix |
|---|---|---|
| **Blocking pool threads** | `Thread.Sleep`, `.Result`, `.Wait()` hold a pool thread hostage | Use `await` — free the thread |
| **Starvation** | All pool threads blocked → queued work can't run | Avoid blocking; use `TaskCreationOptions.LongRunning` for long work |
| **Slow injection** | Pool adds threads slowly (~1 per 500 ms) → bursts of blocking work stall | `ThreadPool.SetMinThreads` to pre-warm |
| **Long-running work** | Ties up a pool thread for a long time | Use `Task.Factory.StartNew(..., TaskCreationOptions.LongRunning)` or a dedicated `Thread` |
| **Thread-affinity assumptions** | Continuations may resume on a **different** pool thread | Don't rely on thread-local state across `await` |

### The "sync-over-async" starvation bug

```csharp
// ❌ Each request blocks a pool thread waiting for I/O
public string GetData() => GetDataAsync().Result;

// Under load: all pool threads block → new requests queue → starvation
// ✅ Fix: make the whole chain async
public async Task<string> GetDataAsync() => await _client.GetStringAsync(url);
```

---

## Part 2: What Is a Deadlock?

### a) Definition

A **deadlock** is a situation where **two or more threads are permanently blocked**, each waiting for a resource (usually a lock) that another thread holds — and none can proceed. The application **hangs forever**.

> **Analogy**: Two people in a narrow corridor, each waiting for the other to step aside. Neither moves — permanent standstill.

---

### b) The Classic Deadlock — Lock Ordering

```csharp
private readonly object _lockA = new();
private readonly object _lockB = new();

// Thread 1
void Method1()
{
    lock (_lockA)
    {
        Thread.Sleep(100);   // widen the window
        lock (_lockB)        // waits for Thread 2 to release _lockB
        {
            // ...
        }
    }
}

// Thread 2
void Method2()
{
    lock (_lockB)
    {
        Thread.Sleep(100);
        lock (_lockA)        // waits for Thread 1 to release _lockA
        {
            // ...
        }
    }
}
```

**What happens**:
```
Thread 1: holds _lockA, wants _lockB
Thread 2: holds _lockB, wants _lockA
→ Each waits for the other → DEADLOCK
```

---

### c) The Four Coffman Conditions (All Must Hold)

A deadlock requires **all four** conditions simultaneously:

| Condition | Meaning |
|---|---|
| **Mutual exclusion** | A resource is held exclusively by one thread |
| **Hold and wait** | A thread holds one resource while waiting for another |
| **No preemption** | Resources cannot be forcibly taken away |
| **Circular wait** | A cycle of threads each waiting for the next's resource |

> **Break any one** → no deadlock. The easiest to break is **circular wait** (consistent lock ordering).

---

### d) Common Deadlock Scenarios in .NET

### 1. Lock ordering (shown above)

### 2. Sync-over-async on a synchronization context

```csharp
// ❌ UI thread / ASP.NET (pre-Core) deadlock
public void Button_Click()
{
    var data = GetDataAsync().Result;   // blocks the UI thread
}

async Task<string> GetDataAsync()
{
    await Task.Delay(1000);
    // Continuation needs the UI thread — but it's blocked by .Result
    return "data";
}
```

**Why**: `.Result` blocks the UI thread. The `await` continuation is scheduled back to the UI thread (captured context) — but the UI thread is blocked waiting for the continuation. **Circular wait**.

**Fix**: `await` all the way, or use `ConfigureAwait(false)` in library code.

```csharp
public async void Button_Click()   // async void OK for event handlers
{
    var data = await GetDataAsync();   // ✅ no block
}
```

### 3. `lock` + `await` (impossible, but equivalent patterns)

```csharp
// ❌ Cannot compile — but SemaphoreSlim has the same hazard
lock (_lock) { await DoAsync(); }   // compile error

// The equivalent deadlock with SemaphoreSlim:
await _sem.WaitAsync();
try
{
    await DoAsync();   // if DoAsync tries to acquire _sem again → deadlock
}
finally { _sem.Release(); }
```

### 4. Nested locks in opposite order across methods

```csharp
void A() { lock (_x) { lock (_y) { ... } } }
void B() { lock (_y) { lock (_x) { ... } } }   // ❌ opposite order
```

---

### e) How to Prevent Deadlocks

| Strategy | Explanation |
|---|---|
| **Consistent lock ordering** | Always acquire locks in the same global order (e.g., by object hash or a defined hierarchy) |
| **Use timeouts** | `Monitor.TryEnter(obj, timeout)` — give up instead of waiting forever |
| **Avoid nested locks** | Hold at most one lock at a time where possible |
| **Keep critical sections short** | Less time holding locks = smaller window |
| **Avoid sync-over-async** | Never `.Result`/`.Wait()` — `await` all the way |
| **Use `ConfigureAwait(false)` in libraries** | Prevents context-capture deadlocks |
| **Prefer higher-level primitives** | `Channel<T>`, `BlockingCollection<T>`, `Concurrent*` collections — designed to avoid these bugs |
| **Use `SemaphoreSlim` for async** | `lock` can't span `await`; `SemaphoreSlim` can |
| **Avoid `lock(this)` / `lock(typeof(T))`** | External code can create circular waits |

### Timeout-based acquisition

```csharp
if (Monitor.TryEnter(_lockA, TimeSpan.FromSeconds(1)))
{
    try
    {
        if (Monitor.TryEnter(_lockB, TimeSpan.FromSeconds(1)))
        {
            try { /* work */ }
            finally { Monitor.Exit(_lockB); }
        }
        else { /* couldn't get B — back off */ }
    }
    finally { Monitor.Exit(_lockA); }
}
else { /* couldn't get A — back off */ }
```

> Timeouts **break the "hold and wait"** condition — a thread doesn't wait forever.

---

### f) Deadlock vs Livelock vs Starvation

| Condition | Description |
|---|---|
| **Deadlock** | Threads **blocked forever**, waiting for each other — no progress |
| **Livelock** | Threads **actively running** but making no progress (constantly retrying/backing off) |
| **Starvation** | A thread **never gets** the resource (others always win) — e.g., low-priority thread |

```
Deadlock:  A waits for B, B waits for A     → frozen
Livelock:  A backs off for B, B backs off for A → busy but stuck
Starvation: A always loses the lock race     → never runs
```

---

## Part 3: Quick Summary

> **ThreadPool** = a **reusable set of worker threads** managed by the runtime. `Task.Run`, `async` continuations, `Parallel.*`, and timers all use it. Avoid **blocking** pool threads (`.Result`, `Thread.Sleep`) — it causes **starvation**. Use `await`, and `TaskCreationOptions.LongRunning` for long work.
>
> **Deadlock** = two or more threads **blocked forever**, each waiting for a resource the other holds. Requires all four Coffman conditions; break **circular wait** with **consistent lock ordering**, use **timeouts** (`TryEnter`), avoid **nested locks**, and never do **sync-over-async** (`.Result`/`.Wait()`).
>
> **Golden rules**:
> - Free the thread: `await`, don't block.
> - Lock ordering: always the same order.
> - Timeouts: don't wait forever.
> - No `lock` across `await` — use `SemaphoreSlim`.
> - Prefer `Channel<T>`/`Concurrent*` over hand-rolled locking.
