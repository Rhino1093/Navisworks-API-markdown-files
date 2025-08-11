# ClashTestsData Class
**Namespace:** Autodesk.Navisworks.Api.Clash

## Remarks
This class wraps theClashTestcollection stored
               in theDocumentClashTestsand serves the purpose
               of providing access to the whole of the its state as a singleValue,
               even if further types of data are added in later releases. ClashTest DocumentClashTests Value


## Constructors

### ClashTestsData
Create a ClashTestsData.

**Syntax:**
```csharp
public ClashTestsData()
```

---

## Properties

### IsDisposed
This object has been disposed and should not be used any more.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsReadOnly
True if the collections on this object are not writable.

**Syntax:**
```csharp
public bool IsReadOnly { get; }
```

---

### Tests
ASavedItemCollectioncontainingClashTests.

**Syntax:**
```csharp
public SavedItemCollection Tests { get; }
```

---

### TestsRoot
AClashTestFolderrepresenting the collection ofClashTestsas aGroupItem.

**Syntax:**
```csharp
public ClashTestFolder TestsRoot { get; }
```

---

## Methods

### CreateCopy
Creates a deep copy of this object and all the clash data it contains.

**Syntax:**
```csharp
public ClashTestsData CreateCopy()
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
protected virtual void Dispose(
	bool A_0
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

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
Returns aStringthat represents the currentObject.

---
