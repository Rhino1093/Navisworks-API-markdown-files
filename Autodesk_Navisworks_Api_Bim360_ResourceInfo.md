# ResourceInfo Class
**Namespace:** Autodesk.Navisworks.Api.Bim360



## Constructors

### ResourceInfo
**Syntax:**
```csharp
public ResourceInfo()
```

---

## Properties

### AccountId
Identifier of Account the resource belongs to.

**Syntax:**
```csharp
public string AccountId { get; set; }
```

---

### DisplayName
Display name of the resource.

**Syntax:**
```csharp
public string DisplayName { get; set; }
```

---

### Id
Version independent identifier for the resource.

**Syntax:**
```csharp
public Guid Id { get; set; }
```

---

### ParentId
Optional identifier of Parent of the resource.

**Syntax:**
```csharp
public Nullable<Guid> ParentId { get; set; }
```

---

### ProjectId
Identifier of Project the resource belongs to.

**Syntax:**
```csharp
public Guid ProjectId { get; set; }
```

---

### Type
Type of the resource.

**Syntax:**
```csharp
public ResourceType Type { get; set; }
```

---

### VersionId
Version dependent identifier for the resource.

**Syntax:**
```csharp
public Guid VersionId { get; set; }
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
