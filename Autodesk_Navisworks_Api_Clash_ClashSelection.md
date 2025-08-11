# ClashSelection Class
**Namespace:** Autodesk.Navisworks.Api.Clash

## Remarks
Two clash selections are contained in eachClashTestrepresenting the
               A and B selections. ClashTest Each of these encapsulates three related pieces of configuration data:theModelItems,SelectionSetorSearchthat is selected,thePrimitivetypesto consider (lines, points and/or faces),whether to perform self-intersection checking within this selection. ModelItems SelectionSet Search Primitivetypes


## Constructors

### ClashSelection
Create an empty selection.

**Syntax:**
```csharp
public ClashSelection()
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

### PrimitiveTypes
The type of geometry to clash test, must be a combination of Triangles, Lines or Points

**Syntax:**
```csharp
public PrimitiveTypes PrimitiveTypes { get; set; }
```

---

### Selection
The selection of ModelItems to clash test

**Syntax:**
```csharp
public Selection Selection { get; }
```

---

### SelfIntersect
Whether to clash this clash selection against itself

**Syntax:**
```csharp
public bool SelfIntersect { get; set; }
```

---

## Methods

### CopyFrom
Copy value from another ClashSelection

**Syntax:**
```csharp
public void CopyFrom(
	ClashSelection other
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

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---

### ValueEquals
Performs comparison 'By Value'

**Syntax:**
```csharp
public bool ValueEquals(
	ClashSelection value
)
```

---

### ValueEquals
Compares the two references 'By Value'

**Syntax:**
```csharp
public static bool ValueEquals(
	ClashSelection value1,
	ClashSelection value2
)
```

---
