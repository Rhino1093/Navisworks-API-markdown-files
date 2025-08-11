# ClipPlane Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
When in the Default state, only certain methods can be called. See the method documentation for details.


## Constructors

### ClipPlane()()()
**Syntax:**
```csharp
public ClipPlane()
```

---

### ClipPlane
**Syntax:**
```csharp
public ClipPlane(
	ClipPlane other
)
```

---

## Properties

### Alignment
The clip plane alignment.

**Syntax:**
```csharp
public ClipPlaneAlignment Alignment { get; set; }
```

---

### Default
Is this clip plane in the default (uninitialized) state.

**Syntax:**
```csharp
public bool Default { get; }
```

---

### Distance
The distance of the plane from the world origin.

**Syntax:**
```csharp
public double Distance { get; }
```

---

### Enabled
**Syntax:**
```csharp
public bool Enabled { get; set; }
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

### Normal
The normal of the plane.

**Syntax:**
```csharp
public UnitVector3D Normal { get; set; }
```

---

### Origin
The origin of the plane.

**Syntax:**
```csharp
public Point3D Origin { get; set; }
```

---

### State
**Syntax:**
```csharp
public ClipPlaneState State { get; set; }
```

---

### Transform
The transform of this plane.

**Syntax:**
```csharp
public Transform3D Transform { get; set; }
```

---

### XAxis
Returns the X axis for the clip plane.

**Syntax:**
```csharp
public UnitVector3D XAxis { get; }
```

---

## Methods

### AlignToOrientation
**Syntax:**
```csharp
public void AlignToOrientation(
	ClipPlaneAlignment align,
	UnitVector3D up,
	UnitVector3D front
)
```

---

### AlignToPick
**Syntax:**
```csharp
public void AlignToPick(
	ClipPlaneAlignment align,
	Point3D origin,
	UnitVector3D normal
)
```

---

### AlignToPick
**Syntax:**
```csharp
public void AlignToPick(
	ClipPlaneAlignment align,
	Point3D origin,
	UnitVector3D normal,
	UnitVector3D xAxis
)
```

---

### ApplyTransform
Transforms the clip plane.

**Syntax:**
```csharp
public void ApplyTransform(
	Transform3D trans
)
```

---

### CopyFrom
**Syntax:**
```csharp
public void CopyFrom(
	ClipPlane from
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

### Initialize
**Syntax:**
```csharp
public bool Initialize(
	ClipPlaneAlignment align,
	UnitVector3D normal,
	double distance
)
```

---

### Initialize
**Syntax:**
```csharp
public bool Initialize(
	ClipPlaneAlignment align,
	Point3D origin,
	UnitVector3D up,
	UnitVector3D front
)
```

---

### Initialize
**Syntax:**
```csharp
public bool Initialize(
	ClipPlaneAlignment align,
	Point3D origin,
	UnitVector3D up,
	UnitVector3D front,
	UnitVector3D normal
)
```

---

### Initialize
**Syntax:**
```csharp
public bool Initialize(
	ClipPlaneAlignment align,
	Point3D origin,
	UnitVector3D up,
	UnitVector3D front,
	UnitVector3D normal,
	UnitVector3D xAxis
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### Move
**Syntax:**
```csharp
public void Move(
	double dist
)
```

---

### Reset
**Syntax:**
```csharp
public void Reset()
```

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---

### Translate
**Syntax:**
```csharp
public void Translate(
	Vector3D offset
)
```

---
