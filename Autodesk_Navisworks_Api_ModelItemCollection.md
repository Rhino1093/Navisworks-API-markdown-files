# ModelItemCollection Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
A collection ofModelItems. ModelItemCollections are often used to represent explicit selections. ModelItemCollection implements IEnumerable and ICollection. ModelItems Some uses for instances of ModelItemCollections include assigning the current selection and creating an explicitSelectionSet. SelectionSet


## Constructors

### ModelItemCollection()()()
Create an empty collection

**Syntax:**
```csharp
public ModelItemCollection()
```

---

### ModelItemCollection
Create a copy of another collection

**Syntax:**
```csharp
public ModelItemCollection(
	ModelItemCollection from
)
```

---

## Properties

### Count
Gets the number of elements contained in the collection.

**Syntax:**
```csharp
public virtual int Count { get; }
```

---

### Descendants
All descendants of the items in the collection (excluding the items themselves)

**Syntax:**
```csharp
public ModelItemEnumerableCollection Descendants { get; }
```

---

### DescendantsAndSelf
All descendants of the items in the collection (including the items themselves)

**Syntax:**
```csharp
public ModelItemEnumerableCollection DescendantsAndSelf { get; }
```

---

### First
Return the first item in the collection or null if empty

**Syntax:**
```csharp
public ModelItem First { get; }
```

---

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsEmpty
Does the collection represent nothing selected?

**Syntax:**
```csharp
public bool IsEmpty { get; }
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
public ModelItem this[
	int index
] { get; }
```

---

## Methods

### Add
Adds an item to theICollection<(Of<(<'T>)>)>.

**Syntax:**
```csharp
public virtual void Add(
	ModelItem item
)
```

---

### AddAllInstances
Add all instances of items included in the selection

**Syntax:**
```csharp
public void AddAllInstances()
```

---

### AddRange
Add the items of the specified collection to the ModelItemCollection

**Syntax:**
```csharp
public void AddRange(
	IEnumerable<ModelItem> from
)
```

---

### AreAllInstancesSelected
Are all instances of items included in the selection also in the selection?

**Syntax:**
```csharp
public bool AreAllInstancesSelected()
```

---

### BoundingBox()()()
Calculates bounding box of all items contained in the selection

**Syntax:**
```csharp
public BoundingBox3D BoundingBox()
```

---

### BoundingBox
Calculates bounding box of all items contained in the selection

**Syntax:**
```csharp
public BoundingBox3D BoundingBox(
	bool ignoreHidden
)
```

---

### Clear
Removes all items from theICollection<(Of<(<'T>)>)>.

**Syntax:**
```csharp
public virtual void Clear()
```

---

### Contains
Determines whether the Selection contains a specific value.

**Syntax:**
```csharp
public virtual bool Contains(
	ModelItem item
)
```

---

### CopyFrom(IEnumerable<(Of<<'(ModelItem>)>>))
Sets the contents of the collection to the items in from

**Syntax:**
```csharp
public void CopyFrom(
	IEnumerable<ModelItem> from
)
```

---

### CopyFrom
Sets the contents of the collection to the items in from

**Syntax:**
```csharp
public void CopyFrom(
	ModelItemCollection from
)
```

---

### CopyTo(ICollection<(Of<<'(ModelItem>)>>))
Copies the contents of the collection into to

**Syntax:**
```csharp
public void CopyTo(
	ICollection<ModelItem> to
)
```

---

### CopyTo(array<ModelItem>[]()[][], Int32)
Copies the elements of theICollection<(Of<(<'T>)>)>to anArray, starting at a particularArrayindex.

**Syntax:**
```csharp
public virtual void CopyTo(
	ModelItem[] array,
	int arrayIndex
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

### GetEnumerator
Returns an enumerator that can iterate through the collection.

**Syntax:**
```csharp
public virtual IEnumerator<ModelItem> GetEnumerator()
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
Inverts the selection.

**Syntax:**
```csharp
public void Invert(
	Document doc
)
```

---

### IsAnyContained
Is any item in sel contained in selection? Are any items in value contained in any of the items in this selection?

**Syntax:**
```csharp
public bool IsAnyContained(
	ModelItemCollection value
)
```

---

### IsContained
Is item contained in selection? Item must be contained in any of the items in this selection

**Syntax:**
```csharp
public bool IsContained(
	ModelItem item
)
```

---

### IsContained
Is sel contained in selection? Are all items in value contained in any of the items in this selection?

**Syntax:**
```csharp
public bool IsContained(
	ModelItemCollection value
)
```

---

### IsContentsIntersected
Are any paths contained by this selection also contained by value?

**Syntax:**
```csharp
public bool IsContentsIntersected(
	ModelItemCollection value
)
```

---

### IsDisjoint
Is no item contained by any other item?

**Syntax:**
```csharp
public bool IsDisjoint()
```

---

### IsSelected
Is item a member of this selection?

**Syntax:**
```csharp
public bool IsSelected(
	ModelItem item
)
```

---

### IsSelected
Is value a subset of this selection? All paths in value must also be in this selection

**Syntax:**
```csharp
public bool IsSelected(
	ModelItemCollection value
)
```

---

### MakeDisjoint
Remove any selected items that are contained by other items

**Syntax:**
```csharp
public void MakeDisjoint()
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### Minimize
Replaces this selection by one which contains the same items as this one does while including the minimum number of items.

**Syntax:**
```csharp
public void Minimize()
```

---

### Remove
Removes the first occurrence of a specific ModelItem from the Selection.

**Syntax:**
```csharp
public virtual bool Remove(
	ModelItem item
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
	ModelItemCollection value
)
```

---

### ValueEquals
Compares the two references 'By Value'

**Syntax:**
```csharp
public static bool ValueEquals(
	ModelItemCollection value1,
	ModelItemCollection value2
)
```

---

### Where
Filters the items based on a search condition

**Syntax:**
```csharp
public IEnumerable<ModelItem> Where(
	SearchCondition condition
)
```

**Examples:**
```csharp
//Create a new ModelItemCollection
ModelItemCollection newCollection = new ModelItemCollection();

//Add the Descendants of the selected item, that have Geometry, to a new collection
newCollection.CopyFrom(
   Autodesk.Navisworks.Api.Application.ActiveDocument.
   CurrentSelection.SelectedItems.Descendants.
   Where(SearchCondition.HasCategoryByName(PropertyCategoryNames.Geometry)));

//Select the ModelItems in the collection
Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.CopyFrom(newCollection);
```

---

### Where
Filters the items based on a set of search conditions

**Syntax:**
```csharp
public IEnumerable<ModelItem> Where(
	SearchConditionCollection conditions
)
```

**Examples:**
```csharp
//Create a new ModelItemCollection
ModelItemCollection newCollection = new ModelItemCollection();

//Add the Descendants of the selected item, that have Geometry, to a new collection
newCollection.CopyFrom(
   Autodesk.Navisworks.Api.Application.ActiveDocument.
   CurrentSelection.SelectedItems.Descendants.
   Where(SearchCondition.HasCategoryByName(PropertyCategoryNames.Geometry)));

//Select the ModelItems in the collection
Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.CopyFrom(newCollection);
```

---
