#### Interfaces 
##### We can use interfaces to define behavior that's required from a class
- [ ] We can use interfaces to define behavior that's required from a class
- [ ] i.e., its methods. They're defined the same way that regular C# classes are,
- [ ]  but `"public interface I`..." is used instead of `"public class` ... " at the beginning of the class.
> **Interfaces define behavior through method names and their return values.**
- However, they don't always include the actual implementations of the methods. A visibility attribute on interfaces is not marked explicitly as they're always public. Let's examine a **IReadable** interface that describes readability.
```csharp
namespace Exercise001
{
  public interface IReadable
  {
    string Read();
  }
}
```
> Notice how we started the name of the interface with a capital I? That's a naming convention for C#, and all the interfaces should start with one.
- The **IReadable** interface declares a `Read()` method, which returns a `string-type` object.
-  **IReadable** defines certain behavior: for example, a text message or an email may be readable.
-  The classes that implement the interface decide how the methods defined in the interface are implemented.
> A class implements the interface by adding the keyword implements after the class name followed by the name of the interface being implemented. Let's create a class called TextMessage that implements the IReadable interface.
