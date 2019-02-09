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

