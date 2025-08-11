# BoundingBox2D Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
Identifies a rectangular-shaped bounded area in 2D space.


## Constructors

### BoundingBox2D()()()
Create an empty bounding box

**Syntax:**
```csharp
public BoundingBox2D()
```

---

### BoundingBox2D
Create a bounding box from a min and max point that define the opposite corners of the box

**Syntax:**
```csharp
public BoundingBox2D(
	Point2D minPoint,
	Point2D maxPoint
)
```

---

## Properties

### Area
Area of bounding box, 0 if empty

**Syntax:**
```csharp
public double Area { get; }
```

---

### Center
Center of bounding box

**Syntax:**
```csharp
public Point2D Center { get; }
```

---

### HasArea
Does bounding box have a non-zero area ?

**Syntax:**
```csharp
public bool HasArea { get; }
```

---

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsEmpty
Is bounding box empty ?

**Syntax:**
```csharp
public bool IsEmpty { get; }
```

---

### IsReadOnly
**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

### Max
Return max point that defines corner of box with largest values for all components

**Syntax:**
```csharp
public Point2D Max { get; }
```

---

### Min
Return min point that defines corner of box with smallest values for all components

**Syntax:**
```csharp
public Point2D Min { get; }
```

---

### Size
Extents of bounding box from min point to max point

**Syntax:**
```csharp
public Vector2D Size { get; }
```

---

## Methods

### Contains
True if this completely contains box

**Syntax:**
```csharp
public bool Contains(
	BoundingBox2D box
)
```

---

### Contains
True if this contains point

**Syntax:**
```csharp
public bool Contains(
	Point2D point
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
**Syntax:**
```csharp
public override bool Equals(
	Object obj
)
```

---

### Extend
Return box that represents union of this with another box

**Syntax:**
```csharp
public BoundingBox2D Extend(
	BoundingBox2D box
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

### Intersect
Return box that represents intersection of this with another box

**Syntax:**
```csharp
public BoundingBox2D Intersect(
	BoundingBox2D box
)
```

---

### Intersects
True if this intersects box

**Syntax:**
```csharp
public bool Intersects(
	BoundingBox2D box
)
```

---

### Intersects
True if this intersects point (same as Contains() for a point)

**Syntax:**
```csharp
public bool Intersects(
	Point2D point
)
```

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

### Translate
Return this box translated by an offset

**Syntax:**
```csharp
public BoundingBox2D Translate(
	Vector2D offset
)
```

---
