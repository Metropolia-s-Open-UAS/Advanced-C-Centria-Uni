ADO.NET is the foundational data access technology in the .NET Framework. It provides a set of classes that allow your application to connect to a database, execute commands, and process results. Think of it as the low-level engine for talking to a database directly.

While higher-level tools like Entity Framework Core are popular, ADO.NET is still important to understand because it gives you complete control and is what those higher-level tools are built upon.

### 🏗️ The Core Components: `SqlConnection` and `SqlCommand`

When working with SQL Server, the two most essential classes you'll use are `SqlConnection` and `SqlCommand`, found in the `Microsoft.Data.SqlClient` (or the older `System.Data.SqlClient`) namespace .

**1. `SqlConnection` (The Gateway)**
This object represents a unique session with a database. It's your "water pipe" to the data. To use it, you instantiate it with a **connection string** and then open it .

```csharp
// The connection string contains the address, database name, and credentials
string connectionString = "Server=myServerAddress;Database=myDataBase;User Id=myUsername;Password=myPassword;";

// The 'using' block ensures the connection is properly closed and disposed
using (SqlConnection connection = new SqlConnection(connectionString))
{
    connection.Open();
    // ... now you can run commands ...
}
```
The `using` statement is a crucial best practice. It guarantees that the connection is closed even if an error occurs, returning it to the connection pool efficiently .

**2. `SqlCommand` (The Messenger)**
Once a connection is open, `SqlCommand` is used to send SQL statements (like `SELECT`, `INSERT`, `UPDATE`, `DELETE`) or stored procedures to the database . It has several key methods for execution:

*   **`ExecuteReader()`**: Used for `SELECT` queries. It returns a `SqlDataReader`, which is a fast, forward-only stream for reading rows one by one .
*   **`ExecuteNonQuery()`**: Used for `INSERT`, `UPDATE`, or `DELETE`. It executes the command and returns the number of rows affected .
*   **`ExecuteScalar()`**: Used when the query returns a single value (e.g., `SELECT COUNT(*) FROM ...`). It returns the first column of the first row .

### 💡 A Critical Best Practice: Parameterized Queries

When building a `SqlCommand` with user input, **never** concatenate strings to build the SQL. This opens your application to **SQL injection attacks**.

Instead, always use **parameters** . This separates the SQL code from the data, making it impossible for malicious input to alter the command's structure.

```csharp
// ✅ CORRECT: Using parameters
string sql = "INSERT INTO Customers (Name, Email) VALUES (@Name, @Email)";
using (SqlCommand command = new SqlCommand(sql, connection))
{
    command.Parameters.AddWithValue("@Name", customerName);
    command.Parameters.AddWithValue("@Email", customerEmail);
    command.ExecuteNonQuery();
}
```

In short, ADO.NET gives you the direct, raw tools to interact with your database. You manage the connection, construct the command, and handle the results yourself, which offers maximum control and performance when you need it.
# SqlDataReader and the `using` Statement in ADO.NET

## Part 1: What Is `SqlDataReader`?

### a) Definition

`SqlDataReader` is a **forward-only, read-only stream** of rows returned by a `SELECT` query. It's the ADO.NET equivalent of a **`ResultSet`** in JDBC — but with an important difference: it's **connected and streaming**, not a fully materialized in-memory result set.

```csharp
using var connection = new SqlConnection(connectionString);
connection.Open();

using var command = new SqlCommand("SELECT Id, Name, Email FROM Customers", connection);
using SqlDataReader reader = command.ExecuteReader();

while (reader.Read())          // advance to the next row
{
    int id       = reader.GetInt32(0);      // by ordinal
    string name  = reader.GetString(1);
    string email = reader.GetString(2);
    Console.WriteLine($"{id}: {name} ({email})");
}
```

> **Key idea**: The reader pulls rows **one at a time** from the database as you call `Read()` — it doesn't load the whole result into memory.

---

### b) Key Characteristics

| Characteristic | Detail |
|---|---|
| **Forward-only** | You can only move **forward** (`Read()`); no going back |
| **Read-only** | Cannot modify data through the reader |
| **Connected** | Holds the connection open while reading |
| **Streaming** | Fetches rows on demand — low memory footprint |
| **Fast** | The fastest way to read rows in ADO.NET |
| **Single active reader** | Only **one** reader per connection at a time (unless MARS is enabled) |

---

### c) Key Members

| Member | Purpose |
|---|---|
| **`Read()`** | Advance to the next row; returns `false` when done |
| **`HasRows`** | `true` if the result has any rows |
| **`FieldCount`** | Number of columns |
| **`GetInt32(i)`, `GetString(i)`, `GetDateTime(i)`** | Typed accessors by ordinal |
| **`GetValue(i)`** | Returns `object` |
| **`GetOrdinal("Name")`** | Column index by name (cache it — it's O(n)) |
| **`IsDBNull(i)`** | Check for `NULL` before reading |
| **`NextResult()`** | Move to the next result set (for batched queries) |
| **`Close()` / `Dispose()`** | Release the reader and connection |

---

### d) Reading Patterns

### By ordinal (fastest)

```csharp
while (reader.Read())
{
    int id = reader.GetInt32(0);
    string name = reader.GetString(1);
}
```

### By name (readable, slightly slower)

```csharp
while (reader.Read())
{
    int id = reader.GetInt32(reader.GetOrdinal("Id"));
    string name = reader.GetString(reader.GetOrdinal("Name"));
}
```

> **Tip**: cache `GetOrdinal` results outside the loop — calling it per row is wasteful.

### Handling NULLs

```csharp
while (reader.Read())
{
    string? email = reader.IsDBNull(2) ? null : reader.GetString(2);
}
```

### Using `GetValue` / `GetValues` for dynamic schemas

```csharp
object[] values = new object[reader.FieldCount];
while (reader.Read())
{
    reader.GetValues(values);   // fills the array with the current row
}
```

---

### e) `SqlDataReader` vs `ResultSet` (JDBC) vs `DataTable`

| Aspect | `SqlDataReader` | JDBC `ResultSet` | `DataTable` / `DataSet` |
|---|---|---|---|
| **Storage** | Streams rows on demand | Typically streams (varies) | Fully materialized in memory |
| **Direction** | Forward-only | Scrollable (configurable) | Random access |
| **Connection** | Must stay open while reading | Must stay open (unless `CachedRowSet`) | Disconnected — can close connection |
| **Memory** | ✅ Low | ✅ Low | ❌ High (loads everything) |
| **Speed** | ✅ Fastest | ✅ Fast | Slower (materialization overhead) |
| **Use for** | Large result sets, sequential processing | — | Small results, binding to UI, offline work |

> **Rule**: use `SqlDataReader` for **large or streaming** results; use `DataTable`/`DataSet` when you need **disconnected, random-access** data.

---

### f) Common Pitfalls

| Pitfall | Explanation | Fix |
|---|---|---|
| **Not closing the reader** | Holds the connection open, blocks other commands | `using` block |
| **Multiple readers on one connection** | `InvalidOperationException: There is already an open DataReader` | Close the first reader, or enable **MARS** (`MultipleActiveResultSets=true`) |
| **Assuming a column is non-null** | `GetString` throws `SqlNullValueException` on NULL | Check `IsDBNull` first |
| **Calling `GetOrdinal` per row** | O(n) lookup each time | Cache the index outside the loop |
| **Reading after `Close()`** | `InvalidOperationException` | Read within the `using` block |
| **Holding the reader too long** | Ties up the connection | Process rows quickly, then close |

---

### g) Async Reading

```csharp
using var reader = await command.ExecuteReaderAsync();
while (await reader.ReadAsync())
{
    // ...
}
```

> Use the `*Async` variants in async code — they free the thread while waiting for I/O.

---

## Part 2: Why Is `using` Important When Working with Connections?

### a) What `using` Does

The `using` statement guarantees that **`Dispose()` is called** when the block exits — **even if an exception is thrown**. It compiles to:

```csharp
// using (var x = ...) { body }
var x = ...;
try
{
    // body
}
finally
{
    if (x != null) x.Dispose();
}
```

---

### b) Why It Matters for Connections

### 1. Returns the connection to the pool

`SqlConnection.Dispose()` **closes** the connection, which **returns it to the connection pool** — making it available for reuse. If you don't dispose:

- The connection stays **open** until the GC finalizes it (non-deterministic — could be minutes).
- The pool **exhausts** → new connections time out → `InvalidOperationException: Timeout expired`.
- **Connection leak** — a classic production outage cause.

```csharp
// ❌ Leak: connection never returned to the pool
var conn = new SqlConnection(connStr);
conn.Open();
// ... exception or early return → conn never closed
```

```csharp
// ✅ Disposed even on exception — returned to the pool
using var conn = new SqlConnection(connStr);
conn.Open();
```

### 2. Releases database resources

An open connection holds:
- A **server-side session** (memory, locks, temp tables).
- A **pool slot** (limited — default max 100).
- **Locks** that can block other queries.

Disposing releases all of these **immediately**.

### 3. Closes the reader and frees the connection

`SqlDataReader` holds the connection open while it's alive. Disposing the reader releases the connection for other commands:

```csharp
using var reader = command.ExecuteReader();
while (reader.Read()) { /* ... */ }
// reader disposed here → connection free for the next command
```

If you forget, the next command on the same connection throws:
> *"There is already an open DataReader associated with this Connection."*

### 4. Disposes commands and parameters

`SqlCommand` also implements `IDisposable` — disposing releases internal resources and breaks references to the connection.

### 5. Exception safety

Without `using`, an exception between `Open()` and `Close()` **skips the close**:

```csharp
// ❌ If ExecuteReader throws, Close() is never called
var conn = new SqlConnection(connStr);
conn.Open();
var reader = command.ExecuteReader();   // 💥 throws
conn.Close();                            // never reached
```

`using` guarantees cleanup **regardless of exceptions**.

---

### c) The Correct Pattern — Nested `using`

```csharp
using var connection = new SqlConnection(connectionString);
await connection.OpenAsync();

using var command = new SqlCommand("SELECT * FROM Customers", connection);
using var reader = await command.ExecuteReaderAsync();

while (await reader.ReadAsync())
{
    // process
}
// reader → command → connection disposed in reverse order, automatically
```

> Each `using` is independent — the compiler emits nested `try/finally` blocks that dispose in **reverse order** (reader first, then command, then connection).

---

### d) Connection Pooling — Why Disposal Is Cheap

You might worry that opening/closing connections is expensive. It is — **but pooling makes it cheap**:

```
1. Open()  → takes a connection from the pool (or creates one if pool is empty)
2. Use     → run commands
3. Dispose() → returns the connection to the pool (NOT actually closed at the OS level)
```

> **Disposal is cheap** — it's a pool return, not a TCP close. That's why the pattern is **"open late, close early"** — open a connection, do your work, dispose immediately. Don't hold connections open across long operations.

```csharp
// ✅ Open late, close early
using var conn = new SqlConnection(connStr);
conn.Open();
using var cmd = new SqlCommand(sql, conn);
var result = cmd.ExecuteScalar();
// disposed immediately — returned to pool
```

---

### e) What Happens If You Don't Use `using`?

| Consequence | Explanation |
|---|---|
| **Connection pool exhaustion** | Connections aren't returned → new requests time out |
| **Server resource leaks** | Sessions, locks, temp tables accumulate |
| **Blocking** | Open transactions/locks block other queries |
| **Non-deterministic cleanup** | GC finalizers run "eventually" — too late under load |
| **Production outages** | The classic "timeout expired" error under traffic |
| **Reader conflicts** | Open readers block subsequent commands on the connection |

---

### f) `using` Declaration vs `using` Statement

```csharp
// Traditional using statement (scope = block)
using (var conn = new SqlConnection(connStr))
{
    conn.Open();
    // ...
}

// using declaration (C# 8+) — scope = enclosing block
using var conn = new SqlConnection(connStr);
conn.Open();
// disposed at the end of the method/block
```

> Both are equivalent — `using var` is more concise and reduces nesting.

---

## Part 3: Quick Summary

> **`SqlDataReader`** = a **forward-only, read-only, streaming** cursor over query results — the ADO.NET analog of JDBC's `ResultSet`. It's the **fastest, lowest-memory** way to read rows, but it keeps the **connection open** while active. Always wrap it in `using`, read by ordinal (cache `GetOrdinal`), and check `IsDBNull`.
>
> **`using`** = guarantees **`Dispose()`** runs **even on exceptions**. For connections, disposal **returns the connection to the pool** (cheap — not a TCP close), releases server resources, closes readers, and prevents **pool exhaustion** and **leaks**. The pattern is **"open late, close early"** — open a connection, do the work, dispose immediately. **Never** rely on the GC to close connections.
