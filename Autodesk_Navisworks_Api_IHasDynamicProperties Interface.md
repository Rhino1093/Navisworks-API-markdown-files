# IHasDynamicProperties Interface Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
NativeHandle


## Properties

### DynamicMemberNames
Enumerates the dynamically added members of the object by name.

**Syntax:**
```csharp
IEnumerable<string> DynamicMemberNames { get; }
```

---

## Methods

### GetMetaObject
---

### GetProperty
Fetches the property value specified by the string argument.

**Syntax:**
```csharp
Object GetProperty(
	string name
)
```

---

### SetProperty
Sets a value to the property specified by the string argument.

**Syntax:**
```csharp
Object SetProperty(
	string name,
	Object value
)
```

---
