# Resolver Class
**Namespace:** Autodesk.Navisworks.Api.Resolver



## Constructors

### Resolver
**Syntax:**
```csharp
public Resolver()
```

---

## Methods

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetType
Gets theTypeof the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
Returns aStringthat represents the currentObject.

---

### TryBindToRuntime
Used to allow Navisworks .NET Control solutions to bind to a particular Navisworks Runtime.
            If successful it returns the runtime that was actually bound to, otherwise null. Once succeeded
            the method will aways return the original binding.
            This must be called before any attempt is to load any other Navisworks Assemblies, including  
            Autodesk.Navisworks.Controls and Autodesk.Navisworks.Api.
            You can put multiple semi-colon separatedproduct name entrieshere in preference order.

**Syntax:**
```csharp
public static string TryBindToRuntime(
	string requestedRuntimeNames,
	bool resolveAllMatchingLoaded
)
```

---
