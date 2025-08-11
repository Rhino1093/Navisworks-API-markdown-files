# GridsData Class
**Namespace:** Autodesk.Navisworks.Api



## Constructors

### GridsData
Copy constructor

**Syntax:**
```csharp
public GridsData(
	GridsData from
)
```

---

## Properties

### ActiveSystem
The Active Grid System

**Syntax:**
```csharp
public GridSystem ActiveSystem { get; set; }
```

---

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsReadOnly
**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

### RenderMode
The render mode for grids and levels.

**Syntax:**
```csharp
public GridsRenderMode RenderMode { get; set; }
```

---

### Systems
The collection of all GridSystems within the Document.

**Syntax:**
```csharp
public ReadOnlyCollection<GridSystem> Systems { get; }
```

---

## Methods

### CreateCopy
Create a new copy of this item

**Syntax:**
```csharp
public GridsData CreateCopy()
```

---

### Dispose()()()
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

**Syntax:**
```csharp
public void Dispose()
```

---

### Dispose
**Syntax:**
```csharp
[HandleProcessCorruptedStateExceptionsAttribute]
protected virtual void Dispose(
	bool A_0
)
```

---

### Equals
Determines whether the specified object and the current object refer to the same
underlying native object. Returns false if either object has been disposed.

**Syntax:**
```csharp
public override bool Equals(
	Object obj
)
```

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

**Syntax:**
```csharp
protected override void Finalize()
```

---

### GetHashCode
**Syntax:**
```csharp
public override int GetHashCode()
```

---

### GetType
Gets theTypeof the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---
