# DocumentSavedViewpoints Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts

## Remarks
Document


## Properties

### CurrentSavedViewpoint
The current item as displayed in the GUI. Must exist inValueor be null.

**Syntax:**
```csharp
public SavedItem CurrentSavedViewpoint { get; set; }
```

---

### Id
The internal identifier for this type of document part.

**Syntax:**
```csharp
public string Id { get; }
```

---

### RootItem
Valueas the children of aFolderItem

**Syntax:**
```csharp
public FolderItem RootItem { get; }
```

---

### Value
The collection of SavedViewpoints stored in the Document

**Syntax:**
```csharp
public SavedItemCollection Value { get; }
```

---

## Methods

### AddComment
Edit item and add Comment to item's Comments

**Syntax:**
```csharp
public void AddComment(
	SavedItem item,
	Comment comment
)
```

---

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
Adds a copy of item to the end of the specified parent group contained by SavedViewpoints.

**Syntax:**
```csharp
public void AddCopy(
	GroupItem parent,
	SavedItem item
)
```

---

### CaptureRuntimeOverrides
Creates a view that captures current runtime overrides.

**Syntax:**
```csharp
public SavedViewpoint CaptureRuntimeOverrides()
```

---

### Clear
Removes all items in Value

**Syntax:**
```csharp
public void Clear()
```

---

### CopyFrom(IEnumerable<(Of<<'(SavedItem>)>>))
Copies theSavedViewpointsfrom value and replaces the list of entries held 
inValue.

**Syntax:**
```csharp
public void CopyFrom(
	IEnumerable<SavedItem> value
)
```

---

### CopyFrom
Copies theSavedViewpointsfrom value and 
replaces the list of entries held inValue.

**Syntax:**
```csharp
public void CopyFrom(
	SavedItemCollection value
)
```

---

### CreateCopy
Creates a copy of theSavedViewpointsassociated with this object

**Syntax:**
```csharp
public Collection<SavedItem> CreateCopy()
```

---

### CreateIndexPath
Returns a collection of indices that defines a path from the root item through its
descendents to the specified item.

**Syntax:**
```csharp
public Collection<int> CreateIndexPath(
	SavedItem item
)
```

---

### CreateReference
Returns a reference to a saved item.

**Syntax:**
```csharp
public SavedItemReference CreateReference(
	SavedItem item
)
```

---

### EditComments
Edit item and update it's Comments

**Syntax:**
```csharp
public void EditComments(
	SavedItem item,
	CommentCollection newComments
)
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
Inserts a copy of item into the specified parent group contained by SavedViewpoints.

**Syntax:**
```csharp
public void InsertCopy(
	GroupItem parent,
	int index,
	SavedItem item
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### Move
Moves item from oldIndex to newIndex within Value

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
Removes specified item from Value.

**Syntax:**
```csharp
public bool Remove(
	SavedItem item
)
```

---

### Remove
Removes specified item from the specified parent group contained by SavedViewpoints.

**Syntax:**
```csharp
public bool Remove(
	GroupItem parent,
	SavedItem item
)
```

---

### RemoveAt
Removes item at the specified index from Value.

**Syntax:**
```csharp
public void RemoveAt(
	int index
)
```

---

### RemoveAt
Removes item from the specified parent group contained by SavedViewpoints.

**Syntax:**
```csharp
public void RemoveAt(
	GroupItem parent,
	int index
)
```

---

### ReplaceFromCurrentView
Replaces the SavedViewpoint within Value with an updated copy.
Viewpoint, Redlines and visibility are updated to those in the current View.

**Syntax:**
```csharp
public void ReplaceFromCurrentView(
	SavedViewpoint savedViewpoint
)
```

---

### ReplaceWithCopy
Replaces item at given index within Value with a copy of item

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

### ResolveGuid
Returns the saved item referenced by a guid.

**Syntax:**
```csharp
public SavedItem ResolveGuid(
	Guid value
)
```

---

### ResolveIndexPath
Returns the saved item referenced by a collection of indices that define a path from the
root item through its descendents to the specified item.

**Syntax:**
```csharp
public SavedItem ResolveIndexPath(
	IEnumerable<int> path
)
```

---

### ResolveReference
Returns the saved item referenced by a SavedItemReference.

**Syntax:**
```csharp
public SavedItem ResolveReference(
	SavedItemReference reference
)
```

---

### ToSavedItemCollection
Explicit form of conversion operator returningValue

**Syntax:**
```csharp
public SavedItemCollection ToSavedItemCollection()
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Events

### Changed
Occurs when theSavedViewpointscontained in this object has changed

**Syntax:**
```csharp
public event EventHandler<SavedItemChangedEventArgs> Changed
```

---

### Changing
Occurs when theSavedViewpointcontained in this object is about to change

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changing
```

---

### CurrentSavedViewpointChanged
Occurs when CurrentSavedViewpoint has changed.

**Syntax:**
```csharp
public event EventHandler<EventArgs> CurrentSavedViewpointChanged
```

---

## Operators

### ImplicitWideningImplicitImplicitImplicit
Conversion operator returningValue

**Syntax:**
```csharp
public static implicit operator SavedItemCollection (
	DocumentSavedViewpoints that
)
```

---
