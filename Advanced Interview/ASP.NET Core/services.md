# How to Register a Service in ASP.NET Core

## 1. The Big Picture

Service registration tells the DI container **how to create a service** and **how long it should live**. You register services in `Program.cs` on the `builder.Services` collection (`IServiceCollection`).

```csharp
var builder = WebApplication.CreateBuilder(args);

// Register services here
builder.Services.AddScoped<IOrderService, OrderService>();

var app = builder.Build();
app.Run();
```

> Registration = **"when someone asks for `IOrderService`, create an `OrderService` with this lifetime."**

---

## 2. The Basic Registration Methods

Every lifetime has a generic and a non-generic form:

| Method | Lifetime | Example |
|---|---|---|
| **`AddTransient<TService, TImpl>()`** | New instance per resolve | `services.AddTransient<IEmailSender, SmtpEmailSender>();` |
| **`AddScoped<TService, TImpl>()`** | One per scope (HTTP request) | `services.AddScoped<IOrderRepository, OrderRepository>();` |
| **`AddSingleton<TService, TImpl>()`** | One for the app | `services.AddSingleton<IClock, SystemClock>();` |

### Non-generic form (runtime types)

```csharp
services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
```

> Useful for **open generics** — one registration covers all `T`.

---

## 3. Registration Patterns

### a) Interface → implementation (most common)

```csharp
builder.Services.AddScoped<IOrderService, OrderService>();
```

The container resolves `IOrderService` by creating an `OrderService`.

### b) Concrete type only (no interface)

```csharp
builder.Services.AddSingleton<SystemClock>();
```

Resolve as `SystemClock` directly. Useful for internal helpers.

### c) Register an existing instance

```csharp
var config = new AppSettings { Timeout = 30 };
builder.Services.AddSingleton(config);
```

The **same instance** is returned every time. Useful for pre-built objects.

### d) Factory delegate

```csharp
builder.Services.AddSingleton<ICache>(sp =>
{
    var options = sp.GetRequiredService<IOptions<CacheOptions>>().Value;
    return new MemoryCache(new MemoryCacheOptions { SizeLimit = options.SizeLimit });
});
```

The `sp` parameter is the `IServiceProvider` — you can resolve dependencies manually. Useful for complex construction.

### e) Factory with implementation type

```csharp
builder.Services.AddScoped<IOrderService>(sp =>
    new OrderService(
        sp.GetRequiredService<IOrderRepository>(),
        sp.GetRequiredService<ILogger<OrderService>>()));
```

> Prefer **constructor injection** over manual factories — the container does this automatically. Use factories only when construction is conditional or needs runtime data.

### f) `TryAdd` — register only if not already present

```csharp
builder.Services.TryAddScoped<IOrderService, OrderService>();
```

Prevents **duplicate registrations** — useful in libraries (the app can override your default).

| Method | Behavior |
|---|---|
| `Add*` | Always adds (duplicates possible; last wins on resolve) |
| `TryAdd*` | Adds only if no registration exists for that service type |
| `Replace` | Removes existing and adds new |
| `RemoveAll<T>()` | Removes all registrations for `T` |

### g) Multiple implementations (`IEnumerable<T>`)

```csharp
builder.Services.AddTransient<INotifier, EmailNotifier>();
builder.Services.AddTransient<INotifier, SmsNotifier>();
builder.Services.AddTransient<INotifier, PushNotifier>();

// Inject all of them
public class NotificationService(IEnumerable<INotifier> notifiers)
{
    public void NotifyAll(string msg)
    {
        foreach (var n in notifiers) n.Notify(msg);
    }
}
```

> All registrations for the same service type are returned as an `IEnumerable<T>`.

### h) Keyed services (.NET 8+)

```csharp
builder.Services.AddKeyedScoped<IPayment, StripePayment>("stripe");
builder.Services.AddKeyedScoped<IPayment, PayPalPayment>("paypal");

// Resolve by key
public class Checkout([FromKeyedServices("stripe")] IPayment payment) { ... }

// Or manually
var stripe = sp.GetRequiredKeyedService<IPayment>("stripe");
```

### i) Open generic registration

```csharp
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));

// Now IRepository<Order>, IRepository<Customer>, etc. all resolve
public class OrderService(IRepository<Order> orders) { ... }
```

### j) `AddOptions` — strongly-typed configuration

```csharp
builder.Services.Configure<CacheOptions>(builder.Configuration.GetSection("Cache"));

// Inject
public class CacheService(IOptions<CacheOptions> options)
{
    private readonly CacheOptions _opts = options.Value;
}
```

---

## 4. Where to Register — `Program.cs`

### Minimal hosting model (default in .NET 6+)

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. Framework services
builder.Services.AddControllers();
builder.Services.AddDbContext<AppDbContext>(o => o.UseSqlServer(connStr));
builder.Services.AddAuthentication().AddJwtBearer();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// 2. Application services
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddSingleton<IClock, SystemClock>();

var app = builder.Build();

// 3. Middleware pipeline
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

### Organizing with extension methods (recommended for larger apps)

```csharp
// OrderModule.cs
public static class OrderModule
{
    public static IServiceCollection AddOrderModule(this IServiceCollection services)
    {
        services.AddScoped<IOrderRepository, OrderRepository>();
        services.AddScoped<IOrderService, OrderService>();
        services.AddScoped<IOrderValidator, OrderValidator>();
        return services;
    }
}

// Program.cs
builder.Services.AddOrderModule();
builder.Services.AddInventoryModule();
builder.Services.AddPaymentModule();
```

> **Why**: keeps `Program.cs` clean, groups related registrations, and makes modules reusable across projects.

---

## 5. How Resolution Works (What Happens at Runtime)

When a controller/consumer requests `IOrderService`:

```
1. Container looks up the registration for IOrderService.
2. Finds: AddScoped<IOrderService, OrderService>.
3. Checks lifetime: Scoped → is there an instance in the current scope?
   - Yes → return it.
   - No → create OrderService.
4. To create OrderService, resolve its constructor parameters:
   - IOrderRepository → resolve recursively (same process).
   - ILogger<OrderService> → resolve from framework registrations.
5. Construct OrderService with those dependencies.
6. Cache it in the scope (if scoped) or root (if singleton).
7. Return it.
```

> This is **constructor injection** — the container builds the entire object graph automatically.

---

## 6. Registration vs Resolution — Don't Confuse Them

| Phase | Where | What |
|---|---|---|
| **Registration** | `Program.cs` (`builder.Services`) | "How to create" + lifetime |
| **Resolution** | Constructors, `GetRequiredService` | "Give me an instance" |

```csharp
// Registration (startup)
builder.Services.AddScoped<IOrderService, OrderService>();

// Resolution (runtime) — automatic via constructor
public class OrderController(IOrderService orders) : ControllerBase { }

// Resolution (manual — rare)
var svc = HttpContext.RequestServices.GetRequiredService<IOrderService>();
```

---

## 7. Common Mistakes

| Mistake | Problem | Fix |
|---|---|---|
| **Registering scoped as singleton** | Captive dependency, thread-safety bugs | Match lifetime to usage |
| **Forgetting to register a dependency** | `InvalidOperationException: Unable to resolve service...` | Register all constructor dependencies |
| **Registering concrete type but injecting interface** | Resolution fails | Register `AddScoped<IFoo, Foo>()` |
| **Duplicate `Add*` calls** | Last registration wins (confusing) | Use `TryAdd*` or `Replace` |
| **Resolving scoped from root provider** | Captive dependency | Create a scope with `IServiceScopeFactory` |
| **Using `new` instead of DI** | Bypasses lifetime management | Inject via constructor |
| **Registering in the wrong order** | Order generally doesn't matter for DI (resolution is lazy) — but **decorators** and **overrides** depend on order | Register defaults first, overrides last |

---

## 8. Quick Reference Table

| Goal | Registration |
|---|---|
| Interface → impl, new each time | `AddTransient<IFoo, Foo>()` |
| Interface → impl, per request | `AddScoped<IFoo, Foo>()` |
| Interface → impl, app-wide | `AddSingleton<IFoo, Foo>()` |
| Concrete type only | `AddSingleton<Foo>()` |
| Existing instance | `AddSingleton(instance)` |
| Factory | `AddScoped<IFoo>(sp => new Foo(...))` |
| Open generic | `AddScoped(typeof(IRepository<>), typeof(Repository<>))` |
| Only if absent | `TryAddScoped<IFoo, Foo>()` |
| Multiple implementations | Multiple `AddTransient<IFoo, X>()` calls |
| Keyed | `AddKeyedScoped<IFoo, Foo>("key")` |
| Options | `Configure<TOptions>(config.GetSection(...))` |

---

## 9. Quick Summary

> **Register services** in `Program.cs` on `builder.Services` using `AddTransient` / `AddScoped` / `AddSingleton`.
> **Common patterns**: interface→impl (most common), concrete type, instance, factory, open generic, `TryAdd`, multiple implementations, keyed services.
> **Organize** with **extension methods** (`AddOrderModule()`) to keep `Program.cs` clean.
> **Resolution** is automatic via **constructor injection** — the container builds the object graph.
> **Golden rules**: register every dependency, match lifetime to usage, never inject scoped into singleton, and prefer `TryAdd` in libraries.
