Entity Framework Core (EF Core) is the modern, cross-platform Object-Relational Mapper (O/RM) for .NET, and it is the closest equivalent to Hibernate in the Java ecosystem. Both tools serve the same fundamental purpose: to bridge the gap between your object-oriented code and a relational database, eliminating the need to write most of the boilerplate data-access code yourself .

### 🏛️ Core Equivalents

Here is how the key concepts in Hibernate map to EF Core:

*   **Session / SessionFactory**: In EF Core, the central object is the **`DbContext`**. It represents a session with the database, allowing you to query and save data. While Hibernate often uses a `SessionFactory` to create `Session` instances, EF Core typically manages `DbContext` instances through Dependency Injection, scoped to a unit of work (like an HTTP request) .
*   **HQL / Criteria**: Instead of Hibernate Query Language, EF Core uses **LINQ** (Language Integrated Query). You write strongly-typed queries in C# against your entity classes, and EF Core translates them into SQL for you .
*   **XML Mapping / Annotations**: EF Core uses a **code-first** approach by default, where your entity classes and a `DbContext` define the model. You can configure the mapping using data annotations or the Fluent API, and then use **EF Migrations** to create or update the database schema from your model .

### ⚖️ EF Core vs. NHibernate (The .NET "Hibernate")

It is worth noting that there is a direct .NET port of Hibernate called **NHibernate**. While EF Core is Microsoft's modern flagship ORM, NHibernate still exists and has a dedicated following, particularly in enterprise scenarios .

*   **EF Core** is generally praised for its tight integration with the .NET ecosystem, ease of use for standard CRUD workloads, and its powerful migration tooling .
*   **NHibernate** is often chosen for very complex, long-running business applications where fine-grained control over SQL, advanced caching, or specific DDD (Domain-Driven Design) patterns are required .

In summary, if you are moving from Java/Hibernate to .NET, **Entity Framework Core** is the standard, well-integrated, and most common choice for an O/RM.
