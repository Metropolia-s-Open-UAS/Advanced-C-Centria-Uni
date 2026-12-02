# Events vs Delegates in C#

## 1. The Short Answer

- **Delegate** = a **type** — a type-safe reference to a method. It's the **mechanism** for holding and invoking callbacks.
- **Event** = a **member** (like a field/property) built **on top of a delegate** that exposes **only `+=` and `-=`** to external code. It's the **encapsulated, publish-subscribe pattern** — the publisher can **invoke** it, but subscribers can only **attach/detach**.

> **In one line**: An event is a **restricted delegate field** — it uses a delegate as its backing store but hides `Invoke` and `=` from outside the declaring class.

---

## 2. What Is a Delegate? (Recap)

A delegate is a type that can hold a reference to a method (or a list of methods):

```csharp
public delegate void Notify(string message);

public class Publisher
{
    public Notify? OnNotify;   // public delegate field — anyone can do anything
}

var p = new Publisher();
p.OnNotify += Console.WriteLine;   // subscribe
p.OnNotify("hello");               // ✅ anyone can invoke
p.OnNotify = null;                 // ❌ anyone can wipe all subscribers!
```

**Problem**: A public delegate field lets **anyone**:
- **Invoke** it (`p.OnNotify(...)`) — even when they shouldn't.
- **Overwrite** it (`p.OnNotify = null`) — wiping all other subscribers.
- **Clear** the list.

That's unsafe. This is exactly what `event` fixes.

---

## 3. What Is an Event?

An event is a **member** that wraps a delegate with **access control**:

```csharp
public class Publisher
{
    public event Notify? OnNotify;   // event — backed by a delegate

    public void Raise(string message) => OnNotify?.Invoke(message);
}

var p = new Publisher();
p.OnNotify += Console.WriteLine;   // ✅ subscribe
p.OnNotify += msg => Console.WriteLine($"2: {msg}");  // ✅ subscribe

// p.OnNotify("hello");            // ❌ compile error — can't invoke from outside
// p.OnNotify = null;              // ❌ compile error — can't overwrite
// p.OnNotify -= Console.WriteLine; // ✅ unsubscribe
```

**The compiler enforces**:
- **Inside the declaring class**: full access — `+=`, `-=`, `=`, and `Invoke`.
- **Outside the declaring class**: **only** `+=` and `-=`. No invocation, no assignment, no reading.

> The event acts as a **facade** over the delegate — subscribers can register/unregister, but only the publisher can fire.

---

## 4. The Difference — Comparison Table

| Aspect | Delegate | Event |
|---|---|---|
| **What it is** | A **type** (reference to a method) | A **member** (encapsulated delegate) |
| **Declaration** | `public delegate void Notify(string msg);` | `public event Notify? OnNotify;` |
| **Access from outside** | Full — invoke, assign, `+=`, `-=`, read | **Only `+=` and `-=`** |
| **Invocation** | Anyone can call it | Only the **declaring class** can invoke |
| **Overwrite from outside** | ✅ Allowed (`= null`) | ❌ Compile error |
| **Encapsulation** | ❌ None | ✅ Built-in (compiler-enforced) |
| **Underlying storage** | — | A private delegate field |
| **Purpose** | General callbacks, strategies | **Publish-subscribe** notifications |
| **Typical syntax** | `Func<>`, `Action<>`, custom delegate | `event EventHandler<T>` |
| **Reading the list** | Allowed | ❌ Not allowed (only `+=`/`-=`) |

---

## 5. How an Event Is Compiled

An `event` is compiled into:

1. A **private delegate field** (the backing store).
2. **`add` and `remove` accessors** — like `get`/`set` for properties, but only for `+=` and `-=`.

```csharp
// What you write:
public event Notify? OnNotify;

// What the compiler roughly generates:
private Notify? _onNotify;
public event Notify? OnNotify
{
    add    { _onNotify += value; }
    remove { _onNotify -= value; }
}
```

> This is why you can't invoke or assign from outside — there's no `get` or `set`, only `add`/`remove`. It's a **write-only, additive-only** API from the consumer's perspective.

### Custom Event Accessors (Advanced)

You can implement `add`/`remove` manually — e.g., to use a different backing store or add logging:

```csharp
private readonly List<Notify> _handlers = new();

public event Notify? OnNotify
{
    add    { if (value != null) _handlers.Add(value); }
    remove { _handlers.Remove(value); }
}

private void Raise(string msg)
{
    foreach (var h in _handlers) h(msg);
}
```

> This is rare — useful for custom storage, thread-safe lists, or weak references.

---

## 6. The Standard .NET Event Pattern

The .NET convention uses `EventHandler` / `EventHandler<T>`:

```csharp
public class OrderEventArgs : EventArgs
{
    public int OrderId { get; }
    public OrderEventArgs(int id) => OrderId = id;
}

public class OrderService
{
    // Standard event: sender + event args
    public event EventHandler<OrderEventArgs>? OrderPlaced;

    protected virtual void OnOrderPlaced(int orderId)
        => OrderPlaced?.Invoke(this, new OrderEventArgs(orderId));

    public void PlaceOrder(int orderId)
    {
        // ... business logic ...
        OnOrderPlaced(orderId);
    }
}

// Subscriber
var service = new OrderService();
service.OrderPlaced += (sender, e) =>
    Console.WriteLine($"Order {e.OrderId} placed by {sender}");
```

**Conventions**:
- Use `EventHandler` or `EventHandler<T>` — not custom delegates.
- Name events as **verbs in past tense** (`OrderPlaced`, `Clicked`).
- Raise via a `protected virtual OnXxx` method — allows derived classes to override.
- Use `?.Invoke(...)` — safe if no subscribers.

---

## 7. Why Events Matter — The Safety Argument

### Without events (public delegate)

```csharp
public Notify? OnNotify;   // dangerous

// Malicious or buggy code:
publisher.OnNotify = null;              // wipes ALL subscribers
publisher.OnNotify("hijacked");         // fires fake notifications
var handlers = publisher.OnNotify;      // steals the invocation list
```

### With events

```csharp
public event Notify? OnNotify;   // safe

publisher.OnNotify = null;         // ❌ compile error
publisher.OnNotify("hijacked");    // ❌ compile error
publisher.OnNotify += Handler;     // ✅ only this works
```

> Events enforce the **publisher-subscriber contract**: subscribers register interest; only the publisher decides when to fire.

---

## 8. When to Use Which

| Scenario | Use |
|---|---|
| **Publish-subscribe notifications** (button clicks, order placed, property changed) | **Event** |
| **One-off callback** passed as a parameter | **Delegate** (`Func`/`Action`) |
| **Strategy pattern** — swap algorithms | **Delegate** |
| **LINQ** — `Where`, `Select` | **Delegate** |
| **Public API that exposes notifications** | **Event** |
| **Internal wiring within a class** | Either — delegate field is fine if private |

> **Rule of thumb**: if the callback represents a **notification the outside world subscribes to**, use an `event`. If it's a **value passed into a method**, use a delegate.

---

## 9. Common Pitfalls

| Pitfall | Explanation |
|---|---|
| **Forgetting `?.Invoke`** | `OnNotify(...)` throws `NullReferenceException` if no subscribers. Use `OnNotify?.Invoke(...)` |
| **Raising from outside** | Compile error — only the declaring class can invoke. This is **by design** |
| **Unsubscribing** | `-=` with a different lambda instance won't remove it — store the handler in a variable if you need to unsubscribe |
| **Memory leaks** | Events keep subscribers alive (strong reference). Long-lived publishers + short-lived subscribers = leak. Unsubscribe or use weak events |
| **`= null` instead of `-=`** | Wipes all subscribers — a bug if you meant to remove one |
| **Thread safety** | Events are not thread-safe by default — use locks or a thread-safe invocation list if needed |

```csharp
// ✅ Correct unsubscribe pattern
EventHandler<OrderEventArgs> handler = (s, e) => Console.WriteLine(e.OrderId);
service.OrderPlaced += handler;
service.OrderPlaced -= handler;   // works — same delegate instance
```

---

## 10. Quick Summary

> **Delegate** = a **type** for method references — the **mechanism** for callbacks. Anyone with access can invoke, assign, or clear it.
> **Event** = an **encapsulated delegate member** — exposes only `+=`/`-=` to outsiders. Only the **declaring class** can invoke it.
> **Why events**: enforce the **publisher-subscriber contract**, prevent subscribers from invoking or wiping the handler list, and make the intent clear.
> **Rule**: use **events** for notifications the outside world subscribes to; use **delegates** for callbacks and strategies passed into methods.
