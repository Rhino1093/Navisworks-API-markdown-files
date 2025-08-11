# PickItemResult Class
**Namespace:** Autodesk.Navisworks.Api



## Constructors

### PickItemResult
Constructor for PickItemResult.

**Syntax:**
```csharp
public PickItemResult()
```

---

## Properties

### ModelItem
The model item that was picked.

**Syntax:**
```csharp
public ModelItem ModelItem { get; set; }
```

---

### Normal
The normal of the picked item

**Syntax:**
```csharp
public UnitVector3D Normal { get; set; }
```

---

### Point
The picked point on the surface of the picked model item (in world space).

**Syntax:**
```csharp
public Point3D Point { get; set; }
```

---

### ResultBits
The type of item that was picked

**Syntax:**
```csharp
public PickResults ResultBits { get; set; }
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
