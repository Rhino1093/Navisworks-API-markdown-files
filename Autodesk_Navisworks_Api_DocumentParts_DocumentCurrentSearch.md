# DocumentCurrentSearch Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts

## Remarks
Document.CurrentSearch


## Properties

### IsClear
Returns true when there is no selection or search conditions in the search

**Syntax:**
```csharp
public bool IsClear { get; }
```

---

### Value
The value of the currentsearchwithin the document

**Syntax:**
```csharp
public Search Value { get; }
```

---

## Methods

### Clear
Clears the current search

**Syntax:**
```csharp
public void Clear()
```

---

### CopyFrom
Copies theSearchfrom search

**Syntax:**
```csharp
public void CopyFrom(
	Search search
)
```

---

### CreateCopy
Creates a copy of theSearchassociated with this object

**Syntax:**
```csharp
public Search CreateCopy()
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

### ToSearch
Explicit form of conversion operator returningValue

**Syntax:**
```csharp
public Search ToSearch()
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Events

### Changed
Occurs when theSearchcontained in this object has changed

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changed
```

---

### Changing
Occurs when theSearchcontained in this object is about to change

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
public static implicit operator Search (
	DocumentCurrentSearch that
)
```

---
