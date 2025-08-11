# DoubleField Class
**Namespace:** Autodesk.Navisworks.Api.Schema

## Remarks
SchemaData


## Constructors

### DoubleField()()()
Default constructor. No identifier specified.

**Syntax:**
```csharp
public DoubleField()
```

---

### DoubleField
Constructs the field with a given identifier.

**Syntax:**
```csharp
public DoubleField(
	string id
)
```

---

## Properties

### Concepts
Field-specific semantics associated with this field.

**Syntax:**
```csharp
public ConceptCollection Concepts { get; }
```

---

### DefaultValue
Default value that createdSchemaDataobjects will contain at creation time.

**Syntax:**
```csharp
public double DefaultValue { get; set; }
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

### UnitGroup
Represents the unit group (eg. length, volume, angle, etc) of the field value.

**Syntax:**
```csharp
public UnitGroup UnitGroup { get; set; }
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

### GetValue
Gets a value from a givenSchemaDatavia the associatedReadAccessor.

**Syntax:**
```csharp
public double GetValue(
	ReadAccessor accessor
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### SetValue
Sets a value into a givenSchemaDatavia the associatedEditAccessor.

**Syntax:**
```csharp
public void SetValue(
	EditAccessor accessor,
	double value
)
```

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
