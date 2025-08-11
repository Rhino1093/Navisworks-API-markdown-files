# Point3D Class
**Namespace:** Autodesk.Navisworks.Api


## Examples
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public Point3D GetCentrePointOfSelection()
      {
         Point3D centreOfBox = null;

         //check that selection is valid
         if (!Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.IsEmpty)
         {
            //Get bounding box of the selection
            BoundingBox3D bb3d =
               Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectedItems.BoundingBox();

            //get the centre point
            centreOfBox = bb3d.Center;
         }

         //return the vector
         return centreOfBox;
      }
```

## Constructors

### Point3D()()()
Create a zero vector

**Syntax:**
```csharp
public Point3D()
```

---

### Point3D
Create a point from a data object of type Point3D

**Syntax:**
```csharp
public Point3D(
	VariantData data
)
```

---

### Point3D
Create a point from X, Y and Z components

**Syntax:**
```csharp
public Point3D(
	double x,
	double y,
	double z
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
public static Point3D Origin { get; }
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

### Z
Returns the Z component of the point

**Syntax:**
```csharp
public double Z { get; }
```

---

## Methods

### Add
Translates a point by a vector to produce a new point

**Syntax:**
```csharp
public Point3D Add(
	Vector3D vector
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
	Point3D other
)
```

---

### DistanceToSquared
Distance squared from this point to another point

**Syntax:**
```csharp
public double DistanceToSquared(
	Point3D other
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
public Vector3D Subtract(
	Point3D point
)
```

---

### Subtract
Translates a point by a vector to produce a new point

**Syntax:**
```csharp
public Point3D Subtract(
	Vector3D vector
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
	Point3D point
)
```

---

### TolerantEquals
Compare points using a tolerance

**Syntax:**
```csharp
public static bool TolerantEquals(
	Point3D point0,
	Point3D point1
)
```

---

### TolerantEquals
Compare points using a tolerance

**Syntax:**
```csharp
public bool TolerantEquals(
	Point3D point,
	double tolerance
)
```

---

### TolerantEquals
Compare points using a tolerance

**Syntax:**
```csharp
public static bool TolerantEquals(
	Point3D point0,
	Point3D point1,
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

### ToVector3D
Convert point to a vector (equivalent to vector from origin to point)

**Syntax:**
```csharp
public Vector3D ToVector3D()
```

---

## Operators

### Addition
Translates a point by a vector to produce a new point

**Syntax:**
```csharp
public static Point3D operator +(
	Point3D value1,
	Vector3D value2
)
```

---

### Addition
Translates a vector by a point to produce a new point

**Syntax:**
```csharp
public static Point3D operator +(
	Vector3D value1,
	Point3D value2
)
```

---

### Subtraction
Creates a new Vector from value2 to value1

**Syntax:**
```csharp
public static Vector3D operator -(
	Point3D value1,
	Point3D value2
)
```

---

### Subtraction
Translates a point by a vector to produce a new point

**Syntax:**
```csharp
public static Point3D operator -(
	Point3D value1,
	Vector3D value2
)
```

---
