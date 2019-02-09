### Application Startup
- An **assembly** with an **entry point** is called an **application**
- entry point is always named **Main**
- In a single program, **no class or struct can contain more than one Main method but other overloaded versions are permitted**
- **When more than one class has Main method**, an external mechanism like cmdlime must be used to select the entrypoint
- the execution environment can access the application's entry point **regardless of its declared accessibility and regardless of the declared accessibility of its enclosing type declarations**

### Application Domain

- When application runs, a new **application domain** is created.
- **Several different instantiation of an application may exist on the same machine at the same time and each one has its own application domain**
- enables application isolation by **acting as a container for application state**
- acts as container and boundary of the types defined in an applicaiton and the library it uses.
- Types loaded into one app domeain are distinct from the same type loaded into another domain
- type instances are not directly shared between domains
- **every app domain has its own copy of static members**
- **static constructor runs one per app domain**

### App Termination
- happens after executing the last statement of entry point.
- before termination, **destructors for all of its objects that have not yet beed garbage collected are called unless they are supressed**

### Declaration
- C# types are organisation in namespaces
- a namespace can contain type declaration or nested namespace
- a namespace or type declaration defines a **declaration space**
- **namespace, class, struct, interface, type parameter are all defines its own declaration space**
- a declaration which is not part of any scope belongs to **Global declaration space**
- **you cann't define more than one element with the same name(including namespace)**
- Each delegate, enum, method, indexer, operator, constructor, anonymous function - all create its own declaration space called **local variable declaration space**
- **It is an error for a local variable declaration space and a nested local variable declaration space to contain elements with the same name**
- each **block or switch block**, for, foreach and using creates a local variable declaration space.
- **declaration order of fields determine the order of field initializer execution**
- two namespace declarations with the same fully qualified name contribute to the same declaration space
```
namespace Megacorp.Data
{
    class Customer
    {
        ...
    }
}

namespace Megacorp.Data
{
    class Order
    {
        ...
    }
}
```

### Members
- Types and namespaces can have members
- a type inherits its members of base type **including private members except instance constructor, destructor and static constructors**
- However a inherited member(private for example) **may not be accessible because** it is private in its base or a new declaration hides its base member

- a struct inherits its direct base **ValueType** and indirect base **object**
- members of an **enum** are the consts declared in the enum + all the members inherited from its **direct base System.Enum and its indirect base ValueType and object**

- interface inherit from its hierarchy of interfaces. **it doesn't inherit from object. but when accessing members of an interface implementation via an interface, members of objects are available**
- an array inherits System.Array
- a delegate inherits System.Delegate

### Member Access
- The accessibility of a member is established by the declared accessibility (Declared accessibility) of the member combined with the accessibility of the immediately containing type
- namespace can only have public. no access modifiers are allowed on namespace
- types in namespace can have public and internal(default)
- class memebers can have any kind. default is private
- structs can have public, internal or private(default)
- interfaces can have public
- enums can have public

### Accessiblity domain

- continue here









