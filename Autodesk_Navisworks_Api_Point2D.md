# Point2D Class
**Namespace:** Autodesk.Navisworks.Api



## Constructors

### Point2D()()()
Create a zero vector

**Syntax:**
```csharp
public Point2D()
```

---

### Point2D
Create a point from a data object of type Point2D

**Syntax:**
```csharp
public Point2D(
	VariantData data
)
```

---

### Point2D
Create a point from X and Y components

**Syntax:**
```csharp
public Point2D(
	double x,
	double y
)
```

---

## Properties

### Distance
Distance of point from origin

**Syntax:**
```csharp
public double Distance { get; }
```

---

### DistanceSquared
Distance of point from origin squared

**Syntax:**
```csharp
public double DistanceSquared { get; }
```

---

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsOrigin
Is this point at the origin (all components zero) ?

**Syntax:**
```csharp
public bool IsOrigin { get; }
```

---

### IsReadOnly
**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

### Item
**Syntax:**
```csharp
public double this[
	int index
] { get; }
```

---

### Origin
Return point at the origin (all components zero)

**Syntax:**
```csharp
public static Point2D Origin { get; }
```

---

### X
Returns the X component of the point

**Syntax:**
```csharp
public double X { get; }
```

---

### Y
Returns the Y component of the point

**Syntax:**
```csharp
public double Y { get; }
```

---

## Methods

### Add
Translates a point by a vector to produce a new point

**Syntax:**
```csharp
public Point2D Add(
	Vector2D vector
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

### DistanceTo
Distance from this point to another point

**Syntax:**
```csharp
public double DistanceTo(
	Point2D other
)
```

---

### DistanceToSquared
Distance squared from this point to another point

**Syntax:**
```csharp
public double DistanceToSquared(
	Point2D other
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

### Subtract
Creates a new vector from point to this

**Syntax:**
```csharp
public Vector2D Subtract(
	Point2D point
)
```

---

### Subtract
Translates a point by a vector to produce a new point

**Syntax:**
```csharp
public Point2D Subtract(
	Vector2D vector
)
```

---

### ToData
Converts point to a data object of type Point3D

**Syntax:**
```csharp
public VariantData ToData()
```

---

### TolerantEquals
Compare points using a tolerance

**Syntax:**
```csharp
public bool TolerantEquals(
	Point2D point
)
```

---

### TolerantEquals
Compare points using a tolerance

**Syntax:**
```csharp
public static bool TolerantEquals(
	Point2D point0,
	Point2D point1
)
```

---

### TolerantEquals
Compare points using a tolerance

**Syntax:**
```csharp
public bool TolerantEquals(
	Point2D point,
	double tolerance
)
```

---

### TolerantEquals
Compare points using a tolerance

**Syntax:**
```csharp
public static bool TolerantEquals(
	Point2D point0,
	Point2D point1,
	double tolerance
)
```

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---
