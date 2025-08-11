# InterfaceRecord Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
Record representing that a plugin implements a particular interface or behaviour.
  Details are defined by anInterfaceAttribute. InterfaceAttribute


## Properties

### DeveloperId
The 4 character ADN developer code or a GUID. The combination of this andNameis used
to formIdthat identifies which interface is being supported.

**Syntax:**
```csharp
public string DeveloperId { get; }
```

---

### DisplayName
Optional additional information about the interface implementation

**Syntax:**
```csharp
public string DisplayName { get; }
```

---

### Id
The full identifier of the interface being supported. This is formed asName.DeveloperId

**Syntax:**
```csharp
public string Id { get; }
```

---

### Name
The name of the Inteface. The combination of this andDeveloperIdis used
to formIdthat identifies which interface is being supported.

**Syntax:**
```csharp
public string Name { get; }
```

---

### UserData
Optional additional information about the interface implementation

**Syntax:**
```csharp
public string UserData { get; }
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
