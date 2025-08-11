# Field Class
**Namespace:** Autodesk.Navisworks.Api.Schema



## Properties

### Concepts
Field-specific semantics associated with this field.

**Syntax:**
```csharp
public ConceptCollection Concepts { get; }
```

---

### DisplayNameId
The field's display name internal ID. Used for looking up the localized display name.

**Syntax:**
```csharp
public string DisplayNameId { get; set; }
```

---

### Id
The identifier for the field.

**Syntax:**
```csharp
public string Id { get; set; }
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
	Field value
)
```

---

### ValueEquals
Compares the two references 'By Value'

**Syntax:**
```csharp
public static bool ValueEquals(
	Field value1,
	Field value2
)
```

---
