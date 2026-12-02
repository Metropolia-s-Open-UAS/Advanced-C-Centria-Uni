# Dependency Injection and Service Lifetimes in ASP.NET Core

## 1. What Is Dependency Injection (DI)?

**Dependency Injection** is a design pattern (and a core feature of ASP.NET Core) where a class receives its **dependencies from the outside** instead of creating them itself. The framework's **DI container** is responsible for constructing and supplying those dependencies.

### Without DI (tight coupling)

```csharp
public class OrderService
{
    private readonly EmailService _email = new EmailService();  // hard-coded dependency
}
```

Problems: hard to test (can't swap `EmailService`), hard to change (must edit `OrderService`), hidden dependencies.

### With DI (loose coupling)

```csharp
public class OrderService
{
    private readonly IEmailService _email;

    public OrderService(IEmailService email)   // dependency injected via constructor
    {
        _email = email;
    }
}
```

```csharp
// Registration in Program.cs
builder.Services.AddScoped<IEmailService, SmtpEmailService>();
```

The container creates `SmtpEmailService` and passes it to `OrderService` automatically.

### Benefits

| Benefit | Explanation |
|---|---|
| **Loose coupling** | Classes depend on **interfaces**, not concrete implementations |
| **Testability** | Inject mocks/fakes in unit tests |
| **Lifetime management** | The container controls when instances are created/disposed |
| **Centralized configuration** | All registrations in one place (`Program.cs`) |
| **Open/Closed** | Swap implementations without changing consumers |

---

## 2. How the DI Container Works

ASP.NET Core has a **built-in DI container** (`Microsoft.Extensions.DependencyInjection`). It works in three steps:

1. **Register** — tell the container how to create a service.
2. **Resolve** — the container constructs the object graph when needed.
3. **Dispose** — the container disposes `IDisposable` services according to their lifetime.

```csharp
// 1. Register
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<IOrderService, OrderService>();

// 2. Resolve — automatically via constructor injection
public class OrderController : ControllerBase
{
    private readonly IOrderService _orders;
    public OrderController(IOrderService orders) => _orders = orders;
}
```

The container builds the whole graph: `OrderController` → `OrderService` → `OrderRepository` → `DbContext`, etc.

---

## 3. Service Lifetimes

The lifetime determines **how often** the container creates a new instance and **how long** it lives.

| Lifetime | Instance created | Shared within | Disposed |
|---|---|---|---|
| **Transient** | Every time it's requested | Nobody — always a new instance | When the owning scope ends |
| **Scoped** | Once per **HTTP request** (per scope) | The same request/scope | At the end of the request/scope |
| **Singleton** | Once for the **entire application** | The whole app | When the app shuts down |

---

### a) Transient — `AddTransient<T>()`

A **new instance every time** it's resolved.

```csharp
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();
```

**Behavior**:
- `OrderService` and `InvoiceService` each get **their own** `SmtpEmailSender`.
- Even within the same request, two resolutions → two instances.

**Use for**: **lightweight, stateless** services (formatters, mappers, validators, small helpers).

**Caution**: injecting a transient into a singleton effectively makes it a singleton (it's created once and held forever).

---

### b) Scoped — `AddScoped<T>()`

**One instance per scope**. In ASP.NET Core, a **scope = one HTTP request**.

```csharp
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<DbContext, AppDbContext>();
```

**Behavior**:
- All services within the **same request** share the **same** instance.
- A **new request** → a new instance.

**Use for**: **per-request state** — `DbContext`, repositories, unit-of-work, current-user services.

> **This is the default choice for most application services.** EF Core's `DbContext` is registered as scoped by `AddDbContext`.

---

### c) Singleton — `AddSingleton<T>()`

**One instance for the entire application lifetime**.

```csharp
builder.Services.AddSingleton<IClock, SystemClock>();
builder.Services.AddSingleton<ICache, MemoryCache>();
```

**Behavior**:
- Created **once** (lazily, on first request, or eagerly if you resolve it at startup).
- Every resolution — across all requests and threads — returns the **same** instance.

**Use for**: **stateless, thread-safe, expensive-to-create** services — configuration, caches, loggers, `HttpClientFactory`-managed clients.

**⚠️ Critical**: Singletons must be **thread-safe** (many requests hit them concurrently) and must **not** depend on scoped services (captive dependency bug — see below).

---

## 4. Choosing a Lifetime — Decision Guide

| Service type | Lifetime | Why |
|---|---|---|
| `DbContext`, repositories, unit-of-work | **Scoped** | Per-request state; not thread-safe |
| Current-user / request-context services | **Scoped** | Tied to the request |
| Stateless helpers, mappers, validators | **Transient** | Cheap, no shared state |
| Configuration, options, caches | **Singleton** | Shared, expensive, stateless |
| `ILogger<T>` | **Singleton** | Thread-safe, shared |
| `IHttpClientFactory` | **Singleton** | Manages pooled handlers |
| Background services (`IHostedService`) | **Singleton** | Run for app lifetime |

---

## 5. The Captive Dependency Bug (Most Common DI Mistake)

A **singleton** must **never** depend on a **scoped** or **transient** service — the shorter-lived service gets **captured** for the app's lifetime.

```csharp
// ❌ BUG: singleton captures a scoped DbContext
builder.Services.AddSingleton<OrderCache>();   // singleton
builder.Services.AddScoped<AppDbContext>();    // scoped

public class OrderCache
{
    private readonly AppDbContext _db;   // captured forever!
    public OrderCache(AppDbContext db) => _db = db;
}
```

**Why it's bad**:
- The `DbContext` lives forever → stale data, memory leak, **not thread-safe** (concurrent requests share it → crashes).
- ASP.NET Core's **development-time validation** throws:
  > *"Cannot consume scoped service 'AppDbContext' from singleton 'OrderCache'."*

**Fix**: inject `IServiceScopeFactory` and create a scope per operation:

```csharp
public class OrderCache
{
    private readonly IServiceScopeFactory _scopeFactory;
    public OrderCache(IServiceScopeFactory scopeFactory) => _scopeFactory = scopeFactory;

    public void Refresh()
    {
        using var scope = _scopeFactory.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        // use db within this scope
    }
}
```

### Lifetime compatibility matrix

| Consumer ↓ / Dependency → | Transient | Scoped | Singleton |
|---|---|---|---|
| **Transient** | ✅ | ✅ | ✅ |
| **Scoped** | ✅ | ✅ | ✅ |
| **Singleton** | ⚠️ Captive | ❌ **Bug** | ✅ |

> A longer-lived service **must not** depend on a shorter-lived one.

---

## 6. Registration Patterns

### a) Interface → implementation

```csharp
builder.Services.AddScoped<IOrderService, OrderService>();
```

### b) Concrete type only

```csharp
builder.Services.AddSingleton<IClock, SystemClock>();
```

### c) Factory delegate

```csharp
builder.Services.AddSingleton<ICache>(sp =>
    new MemoryCache(new MemoryCacheOptions { SizeLimit = 1000 }));
```

### d) Multiple implementations (IEnumerable)

```csharp
builder.Services.AddTransient<INotifier, EmailNotifier>();
builder.Services.AddTransient<INotifier, SmsNotifier>();

// Inject all
public class Notifier( IEnumerable<INotifier> notifiers) { ... }
```

### e) Keyed services (.NET 8+)

```csharp
builder.Services.AddKeyedScoped<IPayment, StripePayment>("stripe");
builder.Services.AddKeyedScoped<IPayment, PayPalPayment>("paypal");

// Resolve
public class Checkout([FromKeyedServices("stripe")] IPayment payment) { ... }
```

### f) `TryAdd` — register only if not already present

```csharp
builder.Services.TryAddScoped<IOrderService, OrderService>();
```

### g) Extension methods for clean organization

```csharp
public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddOrderModule(this IServiceCollection services)
    {
        services.AddScoped<IOrderRepository, OrderRepository>();
        services.AddScoped<IOrderService, OrderService>();
        return services;
    }
}

// Program.cs
builder.Services.AddOrderModule();
```

---

## 7. Resolving Services Manually

Constructor injection is preferred, but you can resolve manually:

```csharp
// From a request (scoped)
var service = HttpContext.RequestServices.GetRequiredService<IOrderService>();

// From a scope (correct way in background work)
using var scope = _scopeFactory.CreateScope();
var svc = scope.ServiceProvider.GetRequiredService<IOrderService>();

// From the root provider (singletons only)
var singleton = app.Services.GetRequiredService<IClock>();
```

> **Never** resolve scoped services from `app.Services` (the root) — it creates a captive dependency.

---

## 8. Best Practices

| Practice | Why |
|---|---|
| **Depend on interfaces** | Testability, swappability |
| **Use constructor injection** | Explicit dependencies, immutable fields |
| **Prefer scoped for most app services** | Fits the per-request model |
| **Keep singletons stateless + thread-safe** | Shared across all requests |
| **Never inject scoped into singleton** | Captive dependency bug |
| **Use `IServiceScopeFactory` in background work** | Create scopes for scoped deps |
| **Validate scopes in development** | Catches captive dependencies early |
| **Register in `Program.cs` (or extension methods)** | Centralized, discoverable |
| **Don't resolve from the root provider** | Except singletons |
| **Dispose scopes properly** | `using var scope = ...` |
| **Use `AddDbContext`** | Registers `DbContext` as scoped correctly |
| **Avoid service locator pattern** | Hides dependencies |

> `builder.Host.UseDefaultServiceProvider(o => { o.ValidateScopes = true; o.ValidateOnBuild = true; });` — enable validation in development.

---

## 9. Quick Summary

> **DI** = classes receive dependencies from outside (via constructor) instead of creating them — loose coupling, testability, lifetime management.
> **Lifetimes**:
> - **Transient** → new instance every resolve (lightweight, stateless helpers).
> - **Scoped** → one instance per HTTP request (DbContext, repositories, per-request state) — **the default choice**.
> - **Singleton** → one instance for the app (config, caches, loggers) — must be **thread-safe** and **stateless**.
> **Golden rule**: a longer-lived service must **never** depend on a shorter-lived one — no **scoped** injected into a **singleton** (captive dependency). Use `IServiceScopeFactory` in background work.
