# ClipPlaneSet Class
**Namespace:** Autodesk.Navisworks.Api



## Constructors

### ClipPlaneSet
**Syntax:**
```csharp
public ClipPlaneSet()
```

---

## Properties

### Box
The clipping box position.

**Syntax:**
```csharp
public BoundingBox3D Box { get; set; }
```

---

### BoxTransform
The internal transform used for the section box.

**Syntax:**
```csharp
public Transform3D BoxTransform { get; }
```

---

### CurrentPlane
The current clip plane.

**Syntax:**
```csharp
public ClipPlane CurrentPlane { get; }
```

---

### CurrentPlaneIndex
The index of the current plane.

**Syntax:**
```csharp
public int CurrentPlaneIndex { get; set; }
```

---

### Enabled
Is the clipping set enabled.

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

### Linked
Are the clip planes linked.

**Syntax:**
```csharp
public bool Linked { get; set; }
```

---

### Mode
The mode of the set.

**Syntax:**
```csharp
public ClipPlaneSetMode Mode { get; set; }
```

---

### Range
The range over which the clip planes operate.

**Syntax:**
```csharp
public BoundingBox3D Range { get; set; }
```

---

## Methods

### Clips
**Syntax:**
```csharp
public bool Clips(
	Point3D point
)
```

---

### CopyFrom
**Syntax:**
```csharp
public void CopyFrom(
	ClipPlaneSet other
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

### FitToBox
**Syntax:**
```csharp
public void FitToBox(
	BoundingBox3D boundingBox
)
```

---

### Get
**Syntax:**
```csharp
public ClipPlane Get(
	int index
)
```

---

### GetHashCode
**Syntax:**
```csharp
public override int GetHashCode()
```

---

### GetOrientedBox
**Syntax:**
```csharp
public void GetOrientedBox(
	BoundingBox3D box,
	Rotation3D rotation
)
```

---

### GetTransform
**Syntax:**
```csharp
public Transform3D GetTransform(
	int index
)
```

---

### GetType
Gets theTypeof the current instance.

---

### IsOffsetPlanes
**Syntax:**
```csharp
public bool IsOffsetPlanes(
	ClipPlaneSet other
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### SetOrientedBox
**Syntax:**
```csharp
public void SetOrientedBox(
	BoundingBox3D box,
	Rotation3D rotation
)
```

---

### SetTransform
**Syntax:**
```csharp
public void SetTransform(
	int index,
	Transform3D trans
)
```

---

### Size
**Syntax:**
```csharp
public int Size()
```

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---

### Transform
**Syntax:**
```csharp
public void Transform(
	Transform3D trans
)
```

---

### Translate
**Syntax:**
```csharp
public void Translate(
	int index,
	Vector3D offset
)
```

---

### ValueEquals
Performs comparison 'By Value'

**Syntax:**
```csharp
public bool ValueEquals(
	ClipPlaneSet value
)
```

---

### ValueEquals
Compares the two references 'By Value'

**Syntax:**
```csharp
public static bool ValueEquals(
	ClipPlaneSet value1,
	ClipPlaneSet value2
)
```

---
