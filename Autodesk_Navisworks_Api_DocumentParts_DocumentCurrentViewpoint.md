# DocumentCurrentViewpoint Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts



## Properties

### Value
The value of the currentViewpointwithin the document

**Syntax:**
```csharp
public Viewpoint Value { get; }
```

---

## Methods

### CopyFrom
Copies theViewpointfrom viewpoint int the one in the Document

**Syntax:**
```csharp
public void CopyFrom(
	Viewpoint viewpoint
)
```

---

### CreateCopy
Creates a copy of theViewpointassociated with this object

**Syntax:**
```csharp
public Viewpoint CreateCopy()
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetType
Gets theTypeof the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
Returns aStringthat represents the currentObject.

---

### ToViewpoint
Explicit form of conversion operator returningValue

**Syntax:**
```csharp
public Viewpoint ToViewpoint()
```

---

## Events

### Changed
Occurs when theViewpointcontained in this object has changed.

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changed
```

---

### Changing
Occurs when theViewpointcontained in this object is about to change.

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changing
```

---

## Operators

### ImplicitWideningImplicitImplicitImplicit
Conversion operator returningValue

**Syntax:**
```csharp
public static implicit operator Viewpoint (
	DocumentCurrentViewpoint that
)
```

---
