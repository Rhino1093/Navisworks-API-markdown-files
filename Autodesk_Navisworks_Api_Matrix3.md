# Matrix3 Class
**Namespace:** Autodesk.Navisworks.Api



## Constructors

### Matrix3()()()
Default constructor. Makes an identity matrix.

**Syntax:**
```csharp
public Matrix3()
```

---

### Matrix3
Make from a rotation.

**Syntax:**
```csharp
public Matrix3(
	Rotation3D rotation
)
```

---

### Matrix3
Make from elements specified in row major order.

**Syntax:**
```csharp
public Matrix3(
	double e00,
	double e01,
	double e02,
	double e10,
	double e11,
	double e12,
	double e20,
	double e21,
	double e22
)
```

---

## Properties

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

## Methods

### Determinant
Get determinant of matrix.

**Syntax:**
```csharp
public double Determinant()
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

### Equals
Equal within a tolerance, each element of matrix is equal to corresponding element within given tolerance.

**Syntax:**
```csharp
public bool Equals(
	Matrix3 matrix
)
```

---

### Equals
Equal within a tolerance, each element of matrix is equal to corresponding element within given tolerance.

**Syntax:**
```csharp
public bool Equals(
	Matrix3 matrix,
	double tolerance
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

### Get
"Get a single matrix element."

**Syntax:**
```csharp
public double Get(
	int row,
	int column
)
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

### IsIdentity
Is matrix the identity matrix ?

**Syntax:**
```csharp
public bool IsIdentity()
```

---

### IsZero
Is matrix a zero matrix? A zero matrix is one where every component is 0.0.

**Syntax:**
```csharp
public bool IsZero()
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
