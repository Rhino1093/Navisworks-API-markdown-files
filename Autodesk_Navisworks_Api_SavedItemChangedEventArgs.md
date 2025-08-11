# SavedItemChangedEventArgs Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
An instance of this class is passed with theDocumentSelectionSets.Changedevent. DocumentSelectionSets.Changed The value of theSavedItemChangedEventArgspropertyActionwill determine which of the otherSavedItemChangedEventArgsproperties are applicable. Action The following table summarises which properties ofSavedItemChangedEventArgsshould be used for each value ofAction Action SavedItem


## Properties

### Action
Gets the action that caused the event

**Syntax:**
```csharp
public SavedItemChangedAction Action { get; }
```

---

### EditedParts
Gets the parts of the item that were edited (None if Action is not equal to Edit)

**Syntax:**
```csharp
public SavedItemParts EditedParts { get; }
```

---

### NewIndex
Gets the index within NewParent at which a Add, Replace, Edit or Move action occurred.

**Syntax:**
```csharp
public int NewIndex { get; }
```

---

### NewItem
Gets the item effected by a Add, Replace, Edit or Move action.

**Syntax:**
```csharp
public SavedItem NewItem { get; }
```

---

### NewParent
Gets the new Parent of the item effected by a Add, Replace, Edit or Move action.

**Syntax:**
```csharp
public GroupItem NewParent { get; }
```

---

### OldIndex
Gets the index within OldParent at which a Remove, Replace, Edit or Move action occurred.

**Syntax:**
```csharp
public int OldIndex { get; }
```

---

### OldItem
Gets the old item effected by a Remove, Replace, Edit or Move action. For an Edit action only
the parts of the item specified by EditedParts are valid.

**Syntax:**
```csharp
public SavedItem OldItem { get; }
```

---

### OldParent
Gets the old Parent of the item effected by a Remove, Replace, Edit or Move action.

**Syntax:**
```csharp
public GroupItem OldParent { get; }
```

---

## Methods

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
