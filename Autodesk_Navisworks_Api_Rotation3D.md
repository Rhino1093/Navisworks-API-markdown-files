# Rotation3D Class
**Namespace:** Autodesk.Navisworks.Api



## Constructors

### Rotation3D()()()
Default constructor, makes an Identity rotation

**Syntax:**
```csharp
public Rotation3D()
```

---

### Rotation3D
Creates rotation that rotates vector1 to same direction as vector2

**Syntax:**
```csharp
public Rotation3D(
	UnitVector3D vector1,
	UnitVector3D vector2
)
```

---

### Rotation3D
Creates rotation about given axis by angle in radians

**Syntax:**
```csharp
public Rotation3D(
	UnitVector3D axis,
	double angle
)
```

---

### Rotation3D
Creates rotation about axis by angle between v1 and v2 projected onto plane normal to axis.

**Syntax:**
```csharp
public Rotation3D(
	UnitVector3D axis,
	UnitVector3D vector1,
	UnitVector3D vector2
)
```

---

### Rotation3D
Creates rotation from 4 components

**Syntax:**
```csharp
public Rotation3D(
	double a,
	double b,
	double c,
	double d
)
```

---

## Properties

### A
The 'A' component of the quaternion

**Syntax:**
```csharp
public double A { get; }
```

---

### B
The 'B' component of the quaternion

**Syntax:**
```csharp
public double B { get; }
```

---

### C
The 'C' component of the quaternion

**Syntax:**
```csharp
public double C { get; }
```

---

### D
The 'D' component of the quaternion

**Syntax:**
```csharp
public double D { get; }
```

---

### Identity
Creates an Identity rotation

**Syntax:**
```csharp
public static Rotation3D Identity { get; }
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

### Item
**Syntax:**
```csharp
public double this[
	int index
] { get; }
```

---

## Methods

### CreateFromEulerAngles
Creates a Euler angle rotation.
Parameters are in radians.
Rotation is created by combination of rotations about X, Y and Z axes.

**Syntax:**
```csharp
public static Rotation3D CreateFromEulerAngles(
	double x,
	double y,
	double z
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

### Invert
Returns an inverted version of this rotation (all components inverted)

**Syntax:**
```csharp
public Rotation3D Invert()
```

---

### IsIdentity
Determines if the Rotation is an identity

**Syntax:**
```csharp
public bool IsIdentity()
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### Normalize
Returns a normalized version of this rotation (magnitude of 1)

**Syntax:**
```csharp
public Rotation3D Normalize()
```

---

### ToAxisAndAngle
Calculates an axis and angle representation of this rotation.

**Syntax:**
```csharp
public AxisAndAngleResult ToAxisAndAngle()
```

---

### ToEulerAngles
Calculates the Euler angles for this rotation.

**Syntax:**
```csharp
public EulerAngleResult ToEulerAngles()
```

---

### TolerantEquals
Equal within a tolerance, treating quaternion as 4D position. Equality of representation, not of rotation.

**Syntax:**
```csharp
public bool TolerantEquals(
	Rotation3D rotation
)
```

---

### TolerantEquals
Equal within a tolerance, treating quaternion as 4D position. Equality of representation, not of rotation.

**Syntax:**
```csharp
public bool TolerantEquals(
	Rotation3D rotation,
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
