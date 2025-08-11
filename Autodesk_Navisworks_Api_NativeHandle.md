# NativeHandle Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
For more information on this class seeStructure of the Navisworks .NET APIin the'Developer guide'. Structure of the Navisworks .NET API 'Developer guide'


## Properties

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsReadOnly
Gets a value indicating whether the object is read-only.

**Syntax:**
```csharp
public virtual bool IsReadOnly { get; }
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

### ReferenceEquals
Determines whether the two handles refer to the same underlying native object. 
Returns false if either handle has been disposed.

**Syntax:**
```csharp
public static bool ReferenceEquals(
	NativeHandle objA,
	NativeHandle objB
)
```

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---

## Operators

### Equality
Determines whether the two objects refer to the same underlying native object. 
Returns false if either object has been disposed.

**Syntax:**
```csharp
public static bool operator ==(
	NativeHandle objA,
	NativeHandle objB
)
```

---

### Inequality
Determines whether the two objects refer to different underlying native objects. Returns true
if either object has been disposed.

**Syntax:**
```csharp
public static bool operator !=(
	NativeHandle objA,
	NativeHandle objB
)
```

---
