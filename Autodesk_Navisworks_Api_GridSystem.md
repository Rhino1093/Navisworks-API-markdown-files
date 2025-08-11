# GridSystem Class
**Namespace:** Autodesk.Navisworks.Api



## Properties

### DisplayName
Name of GridSystem as diplayed in the GUI.

**Syntax:**
```csharp
public string DisplayName { get; }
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

### Levels
Accesses Grid Levels contained in this System.

**Syntax:**
```csharp
public GridLevelCollection Levels { get; }
```

---

### Lines
Accesses Grid Lines contained in this System.

**Syntax:**
```csharp
public GridLineCollection Lines { get; }
```

---

### LockedLevel
Determines if the GridSystem is locked to a particular level

**Syntax:**
```csharp
public GridLevel LockedLevel { get; set; }
```

---

### Origin
Accesses origin point of this System.

**Syntax:**
```csharp
public Point3D Origin { get; }
```

---

### UpDirection
Accesses up direction of this System.

**Syntax:**
```csharp
public UnitVector3D UpDirection { get; }
```

---

## Methods

### ClosestIntersection
Returns the location closest to a given 3D point.

**Syntax:**
```csharp
public GridIntersection ClosestIntersection(
	Point3D point
)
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
