# BoundingBox3D Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
Identifies a cuboid-shaped bounded area in 3D space. Often used to represent the extents of an object or set of objects.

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

### BoundingBox3D()()()
Create an empty bounding box

**Syntax:**
```csharp
public BoundingBox3D()
```

---

### BoundingBox3D
Create a bounding box from a min and max point that define the opposite corners of the box

**Syntax:**
```csharp
public BoundingBox3D(
	Point3D minPoint,
	Point3D maxPoint
)
```

---

## Properties

### Center
Center of bounding box

**Syntax:**
```csharp
public Point3D Center { get; }
```

---

### Empty
Returns an empty bounding box

**Syntax:**
```csharp
public static BoundingBox3D Empty { get; }
```

---

### HasSurfaceArea
Does bounding box have a non-zero surface area ?

**Syntax:**
```csharp
public bool HasSurfaceArea { get; }
```

---

### HasVolume
Does bounding box have a non-zero volume ?

**Syntax:**
```csharp
public bool HasVolume { get; }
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
public Point3D Max { get; }
```

---

### Min
Return min point that defines corner of box with smallest values for all components

**Syntax:**
```csharp
public Point3D Min { get; }
```

---

### Size
Extents of bounding box from min point to max point

**Syntax:**
```csharp
public Vector3D Size { get; }
```

---

### SurfaceArea
Sum of the areas of the faces of the bounding box, 0 if empty

**Syntax:**
```csharp
public double SurfaceArea { get; }
```

---

### Volume
Volume of bounding box, 0 if empty

**Syntax:**
```csharp
public double Volume { get; }
```

---

## Methods

### ClosestPoint
Computes closest point in box to a given point

**Syntax:**
```csharp
public Point3D ClosestPoint(
	Point3D point
)
```

---

### Contains
True if this completely contains box

**Syntax:**
```csharp
public bool Contains(
	BoundingBox3D box
)
```

---

### Contains
True if this contains point

**Syntax:**
```csharp
public bool Contains(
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
public BoundingBox3D Extend(
	BoundingBox3D box
)
```

---

### Extend
Return box that represents union of this with another point

**Syntax:**
```csharp
public BoundingBox3D Extend(
	Point3D point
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
public BoundingBox3D Intersect(
	BoundingBox3D box
)
```

---

### Intersects
True if this intersects box

**Syntax:**
```csharp
public bool Intersects(
	BoundingBox3D box
)
```

---

### Intersects
True if this intersects point (same as Contains() for a point)

**Syntax:**
```csharp
public bool Intersects(
	Point3D point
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
public BoundingBox3D Translate(
	Vector3D offset
)
```

---
