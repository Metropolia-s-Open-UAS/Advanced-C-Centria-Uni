To connect a database to your ASP.NET Core project, you typically use a **connection string** stored in configuration, and then register your database context (like Entity Framework Core's `DbContext`) with the dependency injection container so it can use that string.

### 📝 Step 1: Store the Connection String in `appsettings.json`

The connection string is usually placed in the `ConnectionStrings` section of your `appsettings.json` file. It is best practice to keep non-secret parts (like server and database name) here, while keeping passwords out of source control .

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=MyAppDb;Trusted_Connection=True;MultipleActiveResultSets=true"
  }
}
```
> **Note**: The example above uses LocalDB for local development, which doesn't require a password. For production, you should use a secure authentication method and never commit secrets to your configuration files .

### ⚙️ Step 2: Register the Database Context in `Program.cs`

In your `Program.cs` file, you read the connection string from configuration and register your `DbContext` with the DI container. The `GetConnectionString` method looks for a value with the key `ConnectionStrings:<name>` .

```csharp
var builder = WebApplication.CreateBuilder(args);

// Read the connection string from appsettings.json
var connectionString = builder.Configuration.GetConnectionString("DefaultConnection");

// Register your DbContext (example using SQL Server)
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(connectionString));

// ... other service registrations
```

### 🔐 A Note on Security (Production)

For production environments, you should avoid storing sensitive information like passwords in `appsettings.json`. Instead, you can:
- Store the password in an **environment variable** and combine it with the base connection string in code .
- Use a secret manager like **Azure Key Vault** or the **Secret Manager tool** for development .

### 💡 Key Points to Remember
- **Naming**: The key in `appsettings.json` (e.g., `"DefaultConnection"`) must match the name you pass to `GetConnectionString("DefaultConnection")`.
- **Provider**: The `UseSqlServer` method is specific to SQL Server. If you use a different database (e.g., PostgreSQL or MySQL), you will need the corresponding provider package and method (e.g., `UseNpgsql` or `UseMySql`) .
- **DbContext Constructor**: Your `DbContext` class should have a constructor that accepts `DbContextOptions<T>` and passes it to the base constructor for dependency injection to work correctly .
