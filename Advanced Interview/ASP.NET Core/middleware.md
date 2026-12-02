# Middleware and the Request Pipeline in ASP.NET Core

## 1. What Is Middleware?

**Middleware** is a software component assembled into the application pipeline to **handle HTTP requests and responses**. Each middleware:

- Receives an `HttpContext`.
- Can **process** the request (inspect, modify, short-circuit, enrich).
- Can **call the next middleware** in the pipeline (`next()`).
- Can **process the response** on the way back out.

> **Analogy**: Middleware is like an **assembly line** — each station inspects/transforms the request, then passes it to the next station. On the way back, each station can inspect/transform the response.

```csharp
app.Use(async (context, next) =>
{
    // Before the next middleware
    Console.WriteLine($"→ {context.Request.Method} {context.Request.Path}");

    await next();   // call the next middleware

    // After the next middleware (on the way out)
    Console.WriteLine($"← {context.Response.StatusCode}");
});
```

---

## 2. What Is the Request Pipeline?

The **request pipeline** is the **ordered sequence of middleware** that every HTTP request flows through. It is built in `Program.cs` and determines how requests are processed.

```
Request → [Middleware 1] → [Middleware 2] → [Middleware 3] → Endpoint
                                                              ↓
Response ← [Middleware 1] ← [Middleware 2] ← [Middleware 3] ← (short-circuit or return)
```

**Key characteristics**:

| Characteristic | Detail |
|---|---|
| **Ordered** | Middleware runs in the **order registered** — order matters critically |
| **Composable** | Each component does one job; you compose them |
| **Short-circuitable** | A middleware can **not call `next()`** → stops the pipeline (e.g., auth failure → 401) |
| **Bidirectional** | Code **before** `next()` runs on the request; code **after** runs on the response |
| **Terminal** | If no middleware handles the request, the pipeline ends (404) |

---

## 3. How Middleware Works — The `next` Delegate

Every middleware receives a `RequestDelegate next` — a function representing the **rest of the pipeline**.

```csharp
public class TimingMiddleware
{
    private readonly RequestDelegate _next;

    public TimingMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        var sw = Stopwatch.StartNew();

        await _next(context);   // ← call the rest of the pipeline

        sw.Stop();
        Console.WriteLine($"{context.Request.Path} took {sw.ElapsedMilliseconds} ms");
    }
}
```

**Flow**:

```
1. TimingMiddleware.InvokeAsync starts → sw.Start()
2. await _next(context) → the REST of the pipeline runs
3. ... (all downstream middleware, endpoint executes) ...
4. Control returns → sw.Stop(), log the time
```

> **If `_next` is never called**, the pipeline **short-circuits** — no downstream middleware runs.

---

## 4. The Pipeline Order (Typical ASP.NET Core App)

Order is **critical**. A typical `Program.cs`:

```csharp
var app = builder.Build();

// 1. Exception handling (outermost — catches everything below)
if (app.Environment.IsDevelopment())
    app.UseDeveloperExceptionPage();
else
    app.UseExceptionHandler("/error");

// 2. HTTPS redirection
app.UseHttpsRedirection();

// 3. Static files (short-circuits for .css/.js/.png — no further processing)
app.UseStaticFiles();

// 4. Routing (determines which endpoint matches)
app.UseRouting();

// 5. CORS (must be between Routing and Auth)
app.UseCors("MyPolicy");

// 6. Authentication (who are you?)
app.UseAuthentication();

// 7. Authorization (are you allowed?)
app.UseAuthorization();

// 8. Custom middleware (logging, timing, etc.)
app.UseRequestTiming();

// 9. Endpoints (terminal — controllers, minimal APIs, etc.)
app.MapControllers();
app.MapGet("/health", () => "OK");

app.Run();
```

### Why order matters — examples

| Wrong order | Consequence |
|---|---|
| `UseAuthorization()` **before** `UseAuthentication()` | User is never authenticated → always 401 |
| `UseStaticFiles()` **after** `UseRouting()` | Static files go through routing unnecessarily |
| `UseCors()` **after** `UseAuthorization()` | CORS headers missing on 401 responses |
| Exception handler **inside** (not outermost) | Exceptions from earlier middleware aren't caught |
| `UseRouting()` **after** `MapControllers()` | Routing doesn't apply to endpoints |

> **Rule**: **exception handling → HTTPS → static files → routing → CORS → auth → authz → custom → endpoints.**

---

## 5. Types of Middleware

### a) Inline middleware (`app.Use`)

```csharp
app.Use(async (context, next) =>
{
    // request logic
    await next();
    // response logic
});
```

Quick for simple logic — but hard to test and reuse.

### b) Convention-based middleware (class)

```csharp
public class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;

    public RequestTimingMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        var sw = Stopwatch.StartNew();
        await _next(context);
        sw.Stop();
        context.Response.Headers["X-Elapsed-Ms"] = sw.ElapsedMilliseconds.ToString();
    }
}

// Register
app.UseMiddleware<RequestTimingMiddleware>();
```

**Convention**: the class must have a constructor taking `RequestDelegate` and an `InvokeAsync(HttpContext)` (or `Invoke`) method. Dependencies can be injected into `InvokeAsync` or the constructor.

### c) IMiddleware (factory-based)

```csharp
public class ApiKeyMiddleware : IMiddleware
{
    public async Task InvokeAsync(HttpContext context, RequestDelegate next)
    {
        if (!context.Request.Headers.TryGetValue("X-Api-Key", out var key) || key != "secret")
        {
            context.Response.StatusCode = 401;
            return;   // short-circuit
        }
        await next(context);
    }
}

// Register
builder.Services.AddTransient<ApiKeyMiddleware>();
app.UseMiddleware<ApiKeyMiddleware>();
```

**Difference**: `IMiddleware` is **instantiated per request** from DI (supports constructor injection cleanly), and must be registered in the container. Convention-based middleware is instantiated **once** (singleton-like).

### d) Terminal middleware (`app.Run`)

```csharp
app.Run(async context =>
{
    await context.Response.WriteAsync("Hello — end of pipeline");
});
```

**Never calls `next`** — it's the end of the pipeline. No middleware after it runs.

### e) Short-circuiting (`app.Use` without `next`)

```csharp
app.Use(async (context, next) =>
{
    if (!context.Request.Headers.ContainsKey("X-Api-Key"))
    {
        context.Response.StatusCode = 401;
        await context.Response.WriteAsync("Unauthorized");
        return;   // ← do NOT call next → pipeline stops here
    }
    await next(context);
});
```

---

## 6. Built-in Middleware (Common)

| Middleware | Purpose |
|---|---|
| `UseExceptionHandler` / `UseDeveloperExceptionPage` | Catch and format exceptions |
| `UseHsts` / `UseHttpsRedirection` | Enforce HTTPS |
| `UseStaticFiles` | Serve static files (short-circuits) |
| `UseRouting` | Match request to an endpoint |
| `UseCors` | Apply CORS policy |
| `UseAuthentication` | Identify the user |
| `UseAuthorization` | Enforce access policies |
| `UseSession` | Session state |
| `UseResponseCompression` | Compress responses |
| `UseResponseCaching` | Cache responses |
| `UseRateLimiter` (.NET 7+) | Rate limiting |
| `UseOutputCaching` (.NET 7+) | Output caching |
| `UseEndpoints` / `MapControllers` | Terminal — execute the endpoint |

---

## 7. Middleware vs Filters vs Endpoints

| Layer | Runs | Use for |
|---|---|---|
| **Middleware** | Before/after **everything** (pipeline level) | Cross-cutting concerns: logging, auth, CORS, exception handling |
| **Filters** (MVC) | Around **action execution** | Model validation, action-level concerns, result formatting |
| **Endpoint** (controller/minimal API) | Business logic | The actual request handler |

> **Middleware** is the **outermost, most general** layer — it doesn't know about MVC. **Filters** are MVC-specific and run **inside** the endpoint execution.

---

## 8. Writing Good Middleware — Best Practices

| Practice | Why |
|---|---|
| **Keep it focused** | One responsibility per middleware |
| **Call `next()` unless short-circuiting** | Otherwise downstream never runs |
| **Short-circuit deliberately** | Auth failures, rate limits, maintenance mode |
| **Don't swallow exceptions silently** | Let the exception handler catch them |
| **Order matters — document it** | A comment explaining order helps maintainers |
| **Use `IMiddleware` for DI-heavy logic** | Clean constructor injection |
| **Avoid heavy work per request** | Middleware runs on **every** request |
| **Use `app.UseWhen` for conditional branches** | Cleaner than `if` inside `Use` |
| **Test middleware in isolation** | Construct with a fake `RequestDelegate` |
| **Don't modify the response after it started** | Headers must be set before body writes |

### Conditional middleware — `UseWhen` / `Map`

```csharp
// Apply only for a path prefix
app.UseWhen(
    ctx => ctx.Request.Path.StartsWithSegments("/api"),
    branch => branch.UseMiddleware<ApiKeyMiddleware>());

// Branch: only requests matching the predicate enter this sub-pipeline
app.Map("/admin", adminApp =>
{
    adminApp.UseAuthentication();
    adminApp.Run(async ctx => await ctx.Response.WriteAsync("Admin area"));
});
```

---

## 9. A Complete Example — Custom Timing + API Key Middleware

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddTransient<ApiKeyMiddleware>();
builder.Services.AddControllers();

var app = builder.Build();

// Pipeline
app.UseExceptionHandler("/error");       // 1. catch everything below
app.UseHttpsRedirection();                // 2. HTTPS
app.UseStaticFiles();                     // 3. static files (short-circuit)

app.Use(async (ctx, next) =>              // 4. inline timing
{
    var sw = Stopwatch.StartNew();
    await next();
    ctx.Response.Headers["X-Elapsed-Ms"] = sw.ElapsedMilliseconds.ToString();
});

app.UseRouting();                         // 5. routing
app.UseCors();                            // 6. CORS
app.UseAuthentication();                  // 7. who are you?
app.UseAuthorization();                   // 8. are you allowed?
app.UseMiddleware<ApiKeyMiddleware>();    // 9. custom check
app.MapControllers();                     // 10. terminal

app.Run();
```

```csharp
// ApiKeyMiddleware.cs
public class ApiKeyMiddleware : IMiddleware
{
    private readonly IConfiguration _config;
    public ApiKeyMiddleware(IConfiguration config) => _config = config;

    public async Task InvokeAsync(HttpContext context, RequestDelegate next)
    {
        if (!context.Request.Headers.TryGetValue("X-Api-Key", out var key)
            || key != _config["ApiKey"])
        {
            context.Response.StatusCode = StatusCodes.Status401Unauthorized;
            await context.Response.WriteAsync("Invalid API key");
            return;   // short-circuit
        }
        await next(context);
    }
}
```

---

## 10. Quick Summary

> **Middleware** = a component in the request pipeline that can **inspect/modify requests and responses**, call the **next** middleware, or **short-circuit**.
> **Request pipeline** = the **ordered chain** of middleware every HTTP request flows through. **Order matters critically** — exception handling → HTTPS → static files → routing → CORS → auth → authz → custom → endpoints.
> **Forms**: inline (`app.Use`), convention-based class (`InvokeAsync`), `IMiddleware` (DI-friendly), terminal (`app.Run`).
> **Short-circuit** by not calling `next()` — used for auth failures, rate limits, etc.
> **Golden rules**: one responsibility per middleware, call `next()` unless intentional, keep it fast (runs on every request), and document the order.
