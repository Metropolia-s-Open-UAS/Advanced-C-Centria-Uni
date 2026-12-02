# Controllers and appsettings.json in ASP.NET Core

## 1. What Is a Controller?

A **controller** is a class that handles **incoming HTTP requests** and returns **responses**. In the MVC pattern, the controller is the **C** — it sits between the **Model** (data/business logic) and the **View** (presentation) or, in Web APIs, returns data directly (usually JSON).

> **In one line**: A controller is the **entry point** for HTTP requests — it receives the request, invokes the right business logic, and returns a response.

---

### a) How It Works

```csharp
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IOrderService _orders;

    public OrdersController(IOrderService orders) => _orders = orders;

    [HttpGet]
    public async Task<ActionResult<IEnumerable<OrderDto>>> GetAll()
    {
        var orders = await _orders.GetAllAsync();
        return Ok(orders);   // 200 + JSON body
    }

    [HttpGet("{id:int}")]
    public async Task<ActionResult<OrderDto>> GetById(int id)
    {
        var order = await _orders.GetByIdAsync(id);
        return order is null ? NotFound() : Ok(order);   // 404 or 200
    }

    [HttpPost]
    public async Task<ActionResult<OrderDto>> Create(CreateOrderDto dto)
    {
        var created = await _orders.CreateAsync(dto);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created); // 201
    }
}
```

**Flow**:
```
HTTP request → Routing matches "api/orders" → OrdersController
            → DI injects IOrderService
            → Action method runs
            → Returns ActionResult → serialized to JSON
```

---

### b) Key Parts of a Controller

| Part | Purpose |
|---|---|
| **`[ApiController]`** | Enables API conventions: automatic model validation (400), binding source inference, problem-details responses |
| **`[Route("api/[controller]")]`** | Defines the URL template; `[controller]` = class name minus "Controller" |
| **Inheritance from `ControllerBase`** | Gives helpers: `Ok()`, `NotFound()`, `BadRequest()`, `CreatedAtAction()`, `NoContent()` |
| **Inheritance from `Controller`** | Adds **View** support (`View()`, `ViewBag`) — for MVC apps with Razor views |
| **Action methods** | Public methods with `[HttpGet]`/`[HttpPost]`/etc. attributes |
| **Constructor injection** | Dependencies (services, loggers) injected by the DI container |

---

### c) `ControllerBase` vs `Controller`

| Base class | Use for | Adds |
|---|---|---|
| **`ControllerBase`** | **Web APIs** (no views) | HTTP helpers, `[ApiController]` support |
| **`Controller`** | **MVC apps with views** | Everything in `ControllerBase` + `View()`, `ViewBag`, `TempData`, `PartialView()` |

> **Rule**: Web API → `ControllerBase`. MVC with Razor views → `Controller`.

---

### d) Action Results

| Helper | Status | Use |
|---|---|---|
| `Ok(data)` | 200 | Success with body |
| `CreatedAtAction(...)` | 201 | Resource created (with `Location` header) |
| `NoContent()` | 204 | Success, no body |
| `BadRequest(error)` | 400 | Invalid input |
| `Unauthorized()` | 401 | Not authenticated |
| `Forbid()` | 403 | Authenticated but not allowed |
| `NotFound()` | 404 | Resource missing |
| `Conflict(error)` | 409 | State conflict |
| `StatusCode(500)` | 500 | Custom status |

---

### e) Routing Attributes

```csharp
[Route("api/[controller]")]              // class-level: api/orders
public class OrdersController : ControllerBase
{
    [HttpGet]                            // GET api/orders
    [HttpGet("{id:int}")]                // GET api/orders/5 (int constraint)
    [HttpGet("{id:int}/items")]          // GET api/orders/5/items
    [HttpPost]                           // POST api/orders
    [HttpPut("{id:int}")]                // PUT api/orders/5
    [HttpPatch("{id:int}")]              // PATCH api/orders/5
    [HttpDelete("{id:int}")]             // DELETE api/orders/5
}
```

**Constraints**: `{id:int}`, `{slug:alpha}`, `{date:datetime}`, `{id:guid}`, `{id:min(1)}`, etc.

---

### f) Model Binding & Validation

```csharp
public class CreateOrderDto
{
    [Required]
    public string CustomerName { get; set; } = "";

    [Range(1, 1000)]
    public int Quantity { get; set; }

    [EmailAddress]
    public string? Email { get; set; }
}

[HttpPost]
public IActionResult Create(CreateOrderDto dto)
{
    // [ApiController] automatically returns 400 if ModelState is invalid
    if (!ModelState.IsValid) return BadRequest(ModelState);
    // ...
}
```

> With `[ApiController]`, invalid models automatically produce a **400 ProblemDetails** response — no manual check needed.

---

### g) Controllers vs Minimal APIs

| Aspect | Controllers | Minimal APIs |
|---|---|---|
| **Style** | Class-based, attribute routing | Lambda-based, `app.MapGet(...)` |
| **Structure** | More ceremony (class, attributes) | Concise, inline |
| **Best for** | Large apps, many endpoints, filters, conventions | Small services, microservices, simple endpoints |
| **DI** | Constructor injection | Parameter injection |
| **Filters** | ✅ Rich filter pipeline | Limited |
| **Example** | `[HttpGet] public IActionResult Get()` | `app.MapGet("/", () => "hi")` |

```csharp
// Minimal API equivalent
app.MapGet("/api/orders", async (IOrderService orders) =>
    Results.Ok(await orders.GetAllAsync()));
```

---

## 2. What Is `appsettings.json`?

`appsettings.json` is the **default configuration file** in ASP.NET Core. It holds **application settings** — connection strings, feature flags, logging levels, API keys, and custom options — in **JSON format**, loaded at startup into the **configuration system**.

> **In one line**: `appsettings.json` is where you store **environment-specific configuration** that shouldn't be hard-coded.

---

### a) Basic Structure

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=ShopDb;Trusted_Connection=True;"
  },
  "AppSettings": {
    "ApiKey": "abc123",
    "MaxItemsPerPage": 50,
    "EnableFeatureX": true
  }
}
```

---

### b) Environment-Specific Files

ASP.NET Core loads **multiple** configuration sources, with **later ones overriding earlier**:

```
appsettings.json                    ← base (all environments)
appsettings.Development.json        ← overrides in Development
appsettings.Staging.json            ← overrides in Staging
appsettings.Production.json         ← overrides in Production
Environment variables               ← override files
Command-line arguments              ← override everything
```

**Load order** (simplified):
```
1. appsettings.json
2. appsettings.{Environment}.json
3. User secrets (Development only)
4. Environment variables
5. Command-line args
```

> The **environment** is set by `ASPNETCORE_ENVIRONMENT` (`Development`, `Staging`, `Production`). Later sources **win**.

---

### c) Reading Configuration

### 1. Direct access (`IConfiguration`)

```csharp
public class MyService
{
    private readonly IConfiguration _config;
    public MyService(IConfiguration config) => _config = config;

    public void DoWork()
    {
        var connStr = _config.GetConnectionString("DefaultConnection");
        var apiKey = _config["AppSettings:ApiKey"];          // colon = nesting
        var maxItems = _config.GetValue<int>("AppSettings:MaxItemsPerPage");
    }
}
```

### 2. Strongly-typed options (recommended)

```csharp
public class AppSettings
{
    public string ApiKey { get; set; } = "";
    public int MaxItemsPerPage { get; set; }
    public bool EnableFeatureX { get; set; }
}

// Register in Program.cs
builder.Services.Configure<AppSettings>(
    builder.Configuration.GetSection("AppSettings"));

// Inject
public class MyService(IOptions<AppSettings> options)
{
    private readonly AppSettings _settings = options.Value;
    public void DoWork() => Console.WriteLine(_settings.ApiKey);
}
```

### 3. `IOptions<T>` vs `IOptionsSnapshot<T>` vs `IOptionsMonitor<T>`

| Interface | Lifetime | Reloads on change? | Use for |
|---|---|---|---|
| **`IOptions<T>`** | Singleton | ❌ No | Settings fixed at startup |
| **`IOptionsSnapshot<T>`** | Scoped | ✅ Yes (per request) | Per-request settings in scoped services |
| **`IOptionsMonitor<T>`** | Singleton | ✅ Yes (live) | Singletons needing live updates |

> Prefer **`IOptions<T>`** unless you need reload support.

---

### d) Connection Strings — Special Section

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=...;Database=...;"
  }
}
```

```csharp
var connStr = builder.Configuration.GetConnectionString("DefaultConnection");
```

> `GetConnectionString("X")` is shorthand for `Configuration["ConnectionStrings:X"]`.

---

### e) Secrets — Never Commit Them

| Environment | Where to store secrets |
|---|---|
| **Development** | **User Secrets** (`dotnet user-secrets`) — outside the repo |
| **Production** | **Environment variables**, **Azure Key Vault**, **AWS Secrets Manager**, etc. |
| **Never** | `appsettings.json` committed to source control |

```bash
# Development — store secrets outside the repo
dotnet user-secrets init
dotnet user-secrets set "AppSettings:ApiKey" "dev-secret"
```

```csharp
// Program.cs — user secrets are loaded automatically in Development
if (builder.Environment.IsDevelopment())
    builder.Configuration.AddUserSecrets<Program>();
```

> **Golden rule**: `appsettings.json` holds **non-secret defaults**; secrets go in **User Secrets** (dev) or a **secret manager** (prod).

---

### f) Environment Variables — Override Syntax

Environment variables override JSON. The **colon** (`:`) in JSON becomes **double underscore** (`__`) in env vars:

```bash
# Override AppSettings:ApiKey
export AppSettings__ApiKey="prod-secret"

# Override ConnectionStrings:DefaultConnection
export ConnectionStrings__DefaultConnection="Server=prod;..."
```

> This is how containers/cloud platforms inject config without changing files.

---

### g) `appsettings.json` vs Other Config Sources

| Source | Use for |
|---|---|
| **`appsettings.json`** | Default, non-secret settings (logging, limits, feature flags) |
| **`appsettings.{Env}.json`** | Environment-specific overrides |
| **User Secrets** | Development secrets (not committed) |
| **Environment variables** | Production overrides, container config |
| **Key Vault / Secrets Manager** | Production secrets |
| **Command-line args** | Ad-hoc overrides, testing |

---

## 3. Quick Comparison Table

| Aspect | Controller | `appsettings.json` |
|---|---|---|
| **What** | Class handling HTTP requests | JSON configuration file |
| **Role** | Request entry point, invokes business logic, returns responses | Stores app settings (connection strings, flags, options) |
| **Where** | `Controllers/` folder | Project root |
| **Lifetime** | Instantiated per request (scoped) | Loaded once at startup into `IConfiguration` |
| **DI** | Constructor injection | Injected as `IConfiguration` / `IOptions<T>` |
| **Environment-aware** | — | ✅ `appsettings.{Env}.json` overrides |
| **Secrets?** | — | ❌ Never — use User Secrets / Key Vault |

---

## 4. Summary

> **Controller** = a class that **handles HTTP requests** — receives input (route/body/query), calls services, returns `ActionResult` (JSON). Derive from `ControllerBase` for APIs, `Controller` for MVC with views. Use `[ApiController]` + attribute routing.
>
> **`appsettings.json`** = the **default configuration file** — connection strings, logging, feature flags, custom options. Loaded at startup, overridden by `appsettings.{Env}.json`, env vars, and command-line args. Read via `IConfiguration` or strongly-typed `IOptions<T>`. **Never store secrets** — use User Secrets (dev) or a secret manager (prod).
