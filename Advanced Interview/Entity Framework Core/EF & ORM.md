# EF Core and ORM — Explained

## Part 1: What Is an ORM?

**ORM (Object-Relational Mapper)** is a library that **bridges the gap** between **object-oriented code** (classes, objects, inheritance) and a **relational database** (tables, rows, foreign keys). It **maps** your C# classes to database tables and automatically translates your object operations into SQL.

> **In one line**: An ORM lets you work with the database using **objects and LINQ** instead of writing raw SQL and manually mapping rows to classes.

### The Problem ORMs Solve

**Without an ORM** (raw ADO.NET):

```csharp
using var conn = new SqlConnection(connStr);
conn.Open();
using var cmd = new SqlCommand("SELECT Id, Name, Email FROM Customers WHERE Id = @id", conn);
cmd.Parameters.AddWithValue("@id", id);
using var reader = cmd.ExecuteReader();
if (reader.Read())
{
    return new Customer
    {
        Id = reader.GetInt32(0),
        Name = reader.GetString(1),
        Email = reader.IsDBNull(2) ? null : reader.GetString(2)
    };
}
return null;
```

**With an ORM** (EF Core):

```csharp
var customer = await _db.Customers.FirstOrDefaultAsync(c => c.Id == id);
```

The ORM generates the SQL, executes it, and **materializes** the `Customer` object — automatically.

### What an ORM Does

| Responsibility | Detail |
|---|---|
| **Mapping** | Class ↔ table, property ↔ column, navigation property ↔ foreign key |
| **Query translation** | LINQ → SQL |
| **Change tracking** | Detects modified objects and generates `UPDATE`/`INSERT`/`DELETE` |
| **Relationship management** | Loads related entities (lazy/eager/explicit loading) |
| **Identity map** | One object instance per row per context |
| **Transaction management** | Wraps operations in transactions |
| **Schema migrations** | Generates/updates the database schema from the model |
| **Caching** | First-level cache (per context), optional second-level cache |

### Benefits vs Drawbacks

| Benefits | Drawbacks |
|---|---|
| ✅ Less boilerplate — no manual mapping | ❌ Performance overhead vs hand-tuned SQL |
| ✅ Type-safe queries (compile-time checking) | ❌ Complex queries can generate inefficient SQL |
| ✅ Database-agnostic (swap providers) | ❌ Learning curve (LINQ translation, tracking) |
| ✅ Change tracking + unit of work | ❌ "Magic" — hidden SQL can surprise you |
| ✅ Migrations | ❌ N+1 query problems if misused |
| ✅ Faster development | ❌ Abstraction leaks for advanced scenarios |

> **Rule**: ORMs are great for **80% of CRUD work**; drop to **raw SQL** (or Dapper) for the **20% of performance-critical or complex queries**.

---

## Part 2: What Is EF Core?

**Entity Framework Core (EF Core)** is Microsoft's **modern, cross-platform, open-source ORM** for .NET. It's the successor to Entity Framework 6 (which was Windows-only) and is the **equivalent of Hibernate** in the Java world.

```csharp
// Define entities
public class Customer
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public string? Email { get; set; }
    public List<Order> Orders { get; set; } = new();
}

public class Order
{
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public Customer Customer { get; set; } = null!;
    public decimal Total { get; set; }
    public DateTime CreatedAt { get; set; }
}

// Define the DbContext (the "session")
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Customer> Customers => Set<Customer>();
    public DbSet<Order> Orders => Set<Order>();
}
```

```csharp
// Register in Program.cs
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
```

```csharp
// Use it
public class CustomerService(AppDbContext db)
{
    public async Task<Customer?> GetAsync(int id) =>
        await db.Customers
            .Include(c => c.Orders)          // eager-load orders
            .FirstOrDefaultAsync(c => c.Id == id);

    public async Task<Customer> CreateAsync(Customer customer)
    {
        db.Customers.Add(customer);
        await db.SaveChangesAsync();         // INSERT generated automatically
        return customer;
    }

    public async Task UpdateNameAsync(int id, string newName)
    {
        var customer = await db.Customers.FindAsync(id);
        if (customer is null) return;
        customer.Name = newName;             // change tracked
        await db.SaveChangesAsync();         // UPDATE generated automatically
    }
}
```

---

## 3. How EF Core Works — The Core Concepts

### a) `DbContext` — The Session / Unit of Work

`DbContext` is the **central object** — it represents a **session with the database** and a **unit of work**. It:

- Holds `DbSet<T>` properties (one per entity).
- **Tracks** changes to entities.
- **Translates** LINQ to SQL.
- **Saves** changes in a transaction (`SaveChanges`).
- Manages the **connection** and **identity map**.

> **Lifetime**: registered as **Scoped** — one `DbContext` per HTTP request (a unit of work).

### b) `DbSet<T>` — The Table

`DbSet<T>` represents a **table** — it's the entry point for querying and adding entities.

```csharp
db.Customers.Add(customer);           // INSERT
db.Customers.Remove(customer);        // DELETE
var all = await db.Customers.ToListAsync();   // SELECT *
```

### c) Entities — The Classes

Plain C# classes (POCOs) mapped to tables. EF Core uses **conventions** (e.g., `Id` = primary key) and can be configured via **data annotations** or the **Fluent API**.

### d) Change Tracking

When you load an entity, EF Core **keeps a snapshot**. On `SaveChanges`, it **compares** current vs snapshot and generates the appropriate SQL.

```csharp
var c = await db.Customers.FindAsync(1);   // tracked
c.Name = "New Name";                        // change detected
await db.SaveChangesAsync();                // UPDATE Customers SET Name = ... WHERE Id = 1
```

### e) LINQ → SQL Translation

EF Core translates LINQ **expression trees** into SQL at runtime.

```csharp
var result = await db.Orders
    .Where(o => o.Total > 100 && o.Customer.Name.StartsWith("A"))
    .OrderByDescending(o => o.CreatedAt)
    .Select(o => new { o.Id, o.Total, o.Customer.Name })
    .ToListAsync();

// Translates to:
// SELECT o.Id, o.Total, c.Name
// FROM Orders o JOIN Customers c ON o.CustomerId = c.Id
// WHERE o.Total > 100 AND c.Name LIKE 'A%'
// ORDER BY o.CreatedAt DESC
```

> **Important**: Only operations EF Core **understands** can be translated. Unsupported methods throw `InvalidOperationException` at runtime — you must materialize first (`.AsEnumerable()`).

### f) Relationships

EF Core maps **navigation properties** to foreign keys:

| Relationship | Example |
|---|---|
| **One-to-many** | `Customer.Orders` ↔ `Order.Customer` |
| **One-to-one** | `User.Profile` ↔ `Profile.User` |
| **Many-to-many** | `Student.Courses` ↔ `Course.Students` (join table auto-generated) |

### g) Loading Strategies

| Strategy | How | Use |
|---|---|---|
| **Eager loading** | `.Include(c => c.Orders)` | Load related data upfront (most common) |
| **Lazy loading** | `virtual` navigation + proxies | Load on first access (can cause N+1) |
| **Explicit loading** | `db.Entry(c).Collection(x => x.Orders).Load()` | Load on demand explicitly |
| **Projection** | `.Select(c => new { c.Name, OrderCount = c.Orders.Count })` | Load only what you need (fastest) |

> **N+1 problem**: lazy loading in a loop causes one query per row. Prefer **eager loading** or **projection**.

### h) Migrations — Code-First Schema Management

EF Core can **generate and update the database schema** from your model:

```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

- `migrations add` → generates a migration class (schema diff).
- `database update` → applies pending migrations to the DB.

> Migrations are EF Core's equivalent of Hibernate's `hbm2ddl` — but **versioned and reversible**.

### i) Providers — Database-Agnostic

EF Core uses **providers** for each database:

| Provider | Package |
|---|---|
| **SQL Server** | `Microsoft.EntityFrameworkCore.SqlServer` |
| **PostgreSQL** | `Npgsql.EntityFrameworkCore.PostgreSQL` |
| **MySQL** | `Pomelo.EntityFrameworkCore.MySql` |
| **SQLite** | `Microsoft.EntityFrameworkCore.Sqlite` |
| **InMemory** | `Microsoft.EntityFrameworkCore.InMemory` (testing) |

```csharp
options.UseSqlServer(connStr);    // or UseNpgsql, UseMySql, UseSqlite...
```

> Swap the provider → the same LINQ code works against a different database (mostly).

---

## 4. EF Core vs Hibernate — Concept Mapping

| Hibernate (Java) | EF Core (.NET) |
|---|---|
| `SessionFactory` | `DbContext` (via DI) / `DbContextFactory` |
| `Session` | `DbContext` instance |
| HQL / Criteria API | **LINQ** |
| `@Entity`, `@Table`, `@Column` | Data annotations / Fluent API |
| `hbm.xml` mapping | Fluent API (`OnModelCreating`) |
| `hbm2ddl.auto` | **Migrations** |
| First-level cache | Change tracker / identity map |
| Second-level cache | ❌ Not built-in (third-party) |
| `session.save()`, `session.update()` | `db.Add()`, `SaveChanges()` |
| `session.createQuery()` | `db.Set<T>().Where(...)` |
| Lazy loading (`@ManyToOne(fetch = LAZY)`) | Lazy loading (proxies, opt-in) |
| `@Transactional` | `SaveChanges()` (implicit transaction) / explicit `BeginTransaction` |

---

## 5. EF Core vs ADO.NET vs Dapper

| Aspect | ADO.NET | Dapper | EF Core |
|---|---|---|---|
| **Level** | Lowest (raw) | Micro-ORM | Full ORM |
| **SQL** | You write it | You write it | Generated from LINQ |
| **Mapping** | Manual | Automatic (query → object) | Automatic |
| **Change tracking** | ❌ | ❌ | ✅ |
| **Migrations** | ❌ | ❌ | ✅ |
| **Relationships** | Manual | Manual | ✅ Navigation properties |
| **Performance** | Fastest | Very fast | Good (overhead for tracking) |
| **Control** | Full | Full | Less (abstraction) |
| **Best for** | Bulk ops, fine-tuning | Read-heavy, hand-tuned SQL | CRUD apps, domain models |

> **Common combo**: EF Core for writes/CRUD, **Dapper** for complex read queries — best of both worlds.

---

## 6. Common EF Core Pitfalls

| Pitfall | Explanation | Fix |
|---|---|---|
| **N+1 queries** | Lazy loading in a loop → one query per row | Eager loading (`.Include`) or projection |
| **Tracking overhead for reads** | Change tracking wastes memory/CPU on read-only queries | `.AsNoTracking()` |
| **Loading too much** | `Include` everything → huge joins | Project only needed columns (`.Select`) |
| **Client-side evaluation** | Unsupported LINQ runs in memory after fetching all rows | Keep queries translatable; check warnings |
| **Long-lived `DbContext`** | Memory growth, stale data, tracking bloat | Scoped per request |
| **Not using `async`** | Blocks threads under load | `ToListAsync`, `SaveChangesAsync`, etc. |
| **Missing indexes** | Slow queries | Add indexes via Fluent API / migrations |
| **`SaveChanges` per row** | One round-trip per entity | Batch changes, call `SaveChanges` once |
| **Concurrency conflicts** | Two users update the same row | Optimistic concurrency (`[Timestamp]`/rowversion) |

---

## 7. Quick Summary

> **ORM** = a library that maps **objects ↔ relational tables** — you work with classes and LINQ, it generates SQL, tracks changes, and manages relationships. Benefits: less boilerplate, type safety, migrations. Drawbacks: overhead, abstraction leaks, N+1 risk.
>
> **EF Core** = Microsoft's modern, cross-platform ORM — the **.NET equivalent of Hibernate**.
> - **`DbContext`** = session / unit of work (scoped per request).
> - **`DbSet<T>`** = table.
> - **LINQ** = query language (translated to SQL).
> - **Change tracking** = automatic `INSERT`/`UPDATE`/`DELETE` on `SaveChanges`.
> - **Migrations** = code-first schema management.
> - **Providers** = database-agnostic.
>
> **Golden rules**: use `AsNoTracking()` for reads, eager-load with `Include` (avoid N+1), project only needed columns, keep `DbContext` scoped, use `async` throughout, and drop to **raw SQL/Dapper** for complex or performance-critical queries.
