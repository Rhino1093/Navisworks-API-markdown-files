# DocumentInfoPart Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts

## Remarks
For more information on Sheets see'Sheets'in the'Developer guide'. 'Sheets' 'Developer guide'


## Properties

### Value
The value of the currentDocumentInfowithin the document

**Syntax:**
```csharp
public DocumentInfo Value { get; }
```

---

## Methods

### AddCopy
Adds a copy of item to the end of Value.

**Syntax:**
```csharp
public void AddCopy(
	SavedItem item
)
```

---

### AddCopy
Adds a copy of item to the end of the specified parent group contained by DocumentInfo.

**Syntax:**
```csharp
public void AddCopy(
	GroupItem parent,
	SavedItem item
)
```

---

### AddUniqueCopy
Adds an unique copy of item to the end of Value

**Syntax:**
```csharp
public void AddUniqueCopy(
	SavedItem item,
	string sourceFileName
)
```

---

### CreateCopy
Creates a copy ofValue

**Syntax:**
```csharp
public DocumentInfo CreateCopy()
```

---

### EditDisplayName
Edit item and update it's DisplayName

**Syntax:**
```csharp
public void EditDisplayName(
	SavedItem item,
	string newDisplayName
)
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

### InsertCopy
Inserts a copy of item into Value.

**Syntax:**
```csharp
public void InsertCopy(
	int index,
	SavedItem item
)
```

---

### InsertCopy
Inserts a copy of item into the specified parent group contained by DocumentInfo.

**Syntax:**
```csharp
public void InsertCopy(
	GroupItem parent,
	int index,
	SavedItem item
)
```

---

### InsertUniqueCopy
Inserts a copy of item into the specified parent group contained by DocumentInfo. If have same sheet, will reset id and rename

**Syntax:**
```csharp
public void InsertUniqueCopy(
	GroupItem parent,
	int index,
	SavedItem item,
	string sourceFileName
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### Move
Move sheet from oldIndex to new position in collection.

**Syntax:**
```csharp
public void Move(
	int oldIndex,
	int newIndex
)
```

---

### Move
Moves item at oldIndex in OldParent to newIndex in newParent

**Syntax:**
```csharp
public void Move(
	GroupItem oldParent,
	int oldIndex,
	GroupItem newParent,
	int newIndex
)
```

---

### Remove
Removes specified item from DocumentInfo.

**Syntax:**
```csharp
public bool Remove(
	SavedItem item
)
```

---

### Remove
Removes specified item from the specified parent group contained by DocumentInfo.

**Syntax:**
```csharp
public bool Remove(
	GroupItem parent,
	SavedItem item
)
```

---

### RemoveAt
Removes item at the specified index from DocumentInfo.

**Syntax:**
```csharp
public void RemoveAt(
	int index
)
```

---

### RemoveAt
Removes item from the specified parent group contained by DocumentInfo.

**Syntax:**
```csharp
public void RemoveAt(
	GroupItem parent,
	int index
)
```

---

### ReplaceWithCopy
Replaces item at given index within DocumentInfo with a copy of item

**Syntax:**
```csharp
public void ReplaceWithCopy(
	int index,
	SavedItem item
)
```

---

### ReplaceWithCopy
Replaces item from the specified parent group with a copy of item

**Syntax:**
```csharp
public void ReplaceWithCopy(
	GroupItem parent,
	int index,
	SavedItem item
)
```

---

### ToDocumentInfo
Explicit form of conversion operator returningValue

**Syntax:**
```csharp
public DocumentInfo ToDocumentInfo()
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Events

### Changed
Occurs when theDocumentInfocontained in this object has changed

**Syntax:**
```csharp
public event EventHandler<SavedItemChangedEventArgs> Changed
```

---

### Changing
Occurs when theDocumentInfocontained in this object is about to change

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
public static implicit operator DocumentInfo (
	DocumentInfoPart that
)
```

---
