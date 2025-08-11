# GridIntersection Class
**Namespace:** Autodesk.Navisworks.Api



## Properties

### DisplayName
The display name comprising the two grid line labels and the level label.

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

### Level
The Grid Level this Intersection is on.

**Syntax:**
```csharp
public GridLevel Level { get; }
```

---

### Line1
The 1st Grid Line forming this Intersection.

**Syntax:**
```csharp
public GridLine Line1 { get; }
```

---

### Line1Direction
The 3D direction of 1st grid line at the point of the intersection.

**Syntax:**
```csharp
public UnitVector3D Line1Direction { get; }
```

---

### Line2
The 2nd Grid Line forming this Intersection.

**Syntax:**
```csharp
public GridLine Line2 { get; }
```

---

### Line2Direction
The 3D direction of 2nd grid line at the point of the intersection.

**Syntax:**
```csharp
public UnitVector3D Line2Direction { get; }
```

---

### Position
The 3D position of the intersection.

**Syntax:**
```csharp
public Point3D Position { get; }
```

---

## Methods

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
