# DocumentCurrentSelection Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts

## Remarks
Document.CurrentSelection


## Properties

### IsEmpty
Returns true when there are noModelItems in the selection

**Syntax:**
```csharp
public bool IsEmpty { get; }
```

---

### SelectedItems
Collection of instances ofModelItemin this Selection

**Syntax:**
```csharp
public ModelItemCollection SelectedItems { get; }
```

**Examples:**
```csharp
//Create a new ModelItemCollection
ModelItemCollection newCollection = new ModelItemCollection();

//iterate over the selected Items
foreach (ModelItem item in Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectedItems)
{
   //Add the children of the selected item to a new collection
   newCollection.AddRange(item.Children);
}

//Assign the ModelItemCollection to the selection
Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.CopyFrom(newCollection);
```

---

### Value
The value of the currentselectionwithin the document

**Syntax:**
```csharp
public Selection Value { get; }
```

---

## Methods

### Add
Adds aModelItemto theSelection

**Syntax:**
```csharp
public void Add(
	ModelItem item
)
```

**Examples:**
```csharp
//Create a new ModelItemCollection
ModelItemCollection newCollection = new ModelItemCollection();

//iterate over the selected Items
foreach (ModelItem item in Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectedItems)
{
   //Add the children of the selected item to a new collection
   newCollection.AddRange(item.Children);
}

//Assign the ModelItemCollection to the selection
Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.CopyFrom(newCollection);
```

---

### AddRange
Adds a range ofModelItemto theSelection

**Syntax:**
```csharp
public void AddRange(
	IEnumerable<ModelItem> range
)
```

---

### Clear
Removes all entries from

**Syntax:**
```csharp
public void Clear()
```

**Examples:**
```csharp
Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.Clear();
```

---

### CopyFrom(IEnumerable<(Of<<'(ModelItem>)>>))
Copies theModelItems from a IEnumerable>ModelItem< and
replaces the list of entries held inSelectedItems

**Syntax:**
```csharp
public void CopyFrom(
	IEnumerable<ModelItem> from
)
```

---

### CopyFrom
Copies theModelItems from aModelItemCollectionand replaces the list of entries held 
inSelectedItems

**Syntax:**
```csharp
public void CopyFrom(
	ModelItemCollection from
)
```

---

### CopyFrom
Copies theSelectionfrom selection and replaces the list of entries held 
inSelectedItems

**Syntax:**
```csharp
public void CopyFrom(
	Selection selection
)
```

---

### CopyFrom
Updates the SelectionSources inSelectionfrom selectionSources and
replaces the list of entries held inSelectedItems

**Syntax:**
```csharp
public void CopyFrom(
	SelectionSourceCollection selectionSources
)
```

---

### CreateCopy
Creates a copy of theSelectionassociated with this object

**Syntax:**
```csharp
public Selection CreateCopy()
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

### Remove
Removes aModelItemfrom theSelection

**Syntax:**
```csharp
public void Remove(
	ModelItem item
)
```

---

### SelectAll
Selects all theModelItems in the current document

**Syntax:**
```csharp
public void SelectAll()
```

**Examples:**
```csharp
Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectAll();
```

---

### ToSelection
Explicit form of conversion operator returningValue

**Syntax:**
```csharp
public Selection ToSelection()
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Events

### Changed
Occurs when theSelectioncontained in this object has changed

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changed
```

---

### Changing
Occurs when theSelectioncontained in this object is about to change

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
public static implicit operator Selection (
	DocumentCurrentSelection that
)
```

---
