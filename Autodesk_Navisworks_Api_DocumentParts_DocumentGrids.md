# DocumentGrids Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts



## Properties

### ActiveSystem
The GridSystem that will be rendered.

**Syntax:**
```csharp
public GridSystem ActiveSystem { get; set; }
```

---

### RenderMode
The GridSystem that will be rendered.

**Syntax:**
```csharp
public GridsRenderMode RenderMode { get; set; }
```

---

### Systems
The collection of all GridSystems within the Document.

**Syntax:**
```csharp
public GridSystemCollection Systems { get; }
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

### SetSystemLockedLevel
Sets the LockedLevel for a particular System.

**Syntax:**
```csharp
public void SetSystemLockedLevel(
	GridSystem system,
	GridLevel level
)
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Events

### Changed
Occurs when theGridsDatacontained in this object has changed.

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changed
```

---

### Changing
Occurs when theGridsDatacontained in about to change.

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changing
```

---
