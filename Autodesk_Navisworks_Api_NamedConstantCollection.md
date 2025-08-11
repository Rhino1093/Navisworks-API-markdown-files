# NamedConstantCollection Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
A collection ofNamedConstantobjects. NamedConstant


## Constructors

### NamedConstantCollection()()()
Create an empty collection

**Syntax:**
```csharp
public NamedConstantCollection()
```

---

### NamedConstantCollection
Create a collection that is a copy of from

**Syntax:**
```csharp
public NamedConstantCollection(
	NamedConstantCollection from
)
```

---

## Properties

### Count
Gets the number of elements contained in the collection.

**Syntax:**
```csharp
public int Count { get; }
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

### Item
**Syntax:**
```csharp
public NamedConstant this[
	int index
] { get; private set; }
```

---

## Methods

### Contains
Determines whether the SavedItemCollection contains a specific value.

**Syntax:**
```csharp
public bool Contains(
	NamedConstant item
)
```

---

### CopyTo(ICollection<(Of<<'(NamedConstant>)>>))
Enumerates over the collection and copies the items into to

**Syntax:**
```csharp
public void CopyTo(
	ICollection<NamedConstant> to
)
```

---

### CopyTo(array<NamedConstant>[]()[][], Int32)
Copies the elements of theICollection<(Of<(<'T>)>)>to anArray, starting at a particularArrayindex.

**Syntax:**
```csharp
public void CopyTo(
	NamedConstant[] array,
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
public IEnumerator<NamedConstant> GetEnumerator()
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

### IndexOf
Determines the index of a specific item in the Collection

**Syntax:**
```csharp
public int IndexOf(
	NamedConstant item
)
```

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

## Explicit Interface Implementation

### ICollection<(Of<<'(NamedConstant>)>>)..::..Add
Adds an item to theICollection<(Of<(<'T>)>)>.

**Syntax:**
```csharp
void ICollection<NamedConstant>.Add(
	NamedConstant item
)
```

---

### IList..::..Add
Adds an item to theIList.

**Syntax:**
```csharp
int IList.Add(
	Object value
)
```

---

### IList..::..Clear
Removes all items from theIList.

**Syntax:**
```csharp
void IList.Clear()
```

---

### ICollection<(Of<<'(NamedConstant>)>>)..::..IsReadOnly
Gets a value indicating whether the object is read-only.

**Syntax:**
```csharp
bool ICollection<NamedConstant>.IsReadOnly { get; }
```

---

### IList..::..Contains
Determines whether theIListcontains a specific value.

**Syntax:**
```csharp
bool IList.Contains(
	Object value
)
```

---

### ICollection..::..CopyTo
Copies the elements of theICollectionto anArray, starting at a particularArrayindex.

**Syntax:**
```csharp
void ICollection.CopyTo(
	Array array,
	int index
)
```

---

### ICollection<(Of<<'(NamedConstant>)>>)..::..Clear
Removes all items from theICollection<(Of<(<'T>)>)>.

**Syntax:**
```csharp
void ICollection<NamedConstant>.Clear()
```

---

### IList<(Of<<'(NamedConstant>)>>)..::..RemoveAt
Removes theIList<(Of<(<'T>)>)>item at the specified index.

**Syntax:**
```csharp
void IList<NamedConstant>.RemoveAt(
	int index
)
```

---

### IList..::..Item
Gets or sets the element at the specified index.

**Syntax:**
```csharp
Object IList.this[
	int index
] { get; set; }
```

---

### IList..::..IndexOf
Determines the index of a specific item in theIList.

**Syntax:**
```csharp
int IList.IndexOf(
	Object value
)
```

---

### IList<(Of<<'(NamedConstant>)>>)..::..Insert
Inserts an item to theIList<(Of<(<'T>)>)>at the specified index.

**Syntax:**
```csharp
void IList<NamedConstant>.Insert(
	int index,
	NamedConstant item
)
```

---

### IList..::..Insert
Inserts an item to theIListat the specified index.

**Syntax:**
```csharp
void IList.Insert(
	int index,
	Object value
)
```

---

### IEnumerable..::..GetEnumerator
Returns an enumerator that can iterate through the collection.

**Syntax:**
```csharp
IEnumerator IEnumerable.GetEnumerator()
```

---

### IList..::..IsFixedSize
Gets a value indicating whether theIListhas a fixed size.

**Syntax:**
```csharp
bool IList.IsFixedSize { get; }
```

---

### ICollection..::..IsSynchronized
Gets a value indicating whether access to theICollectionis synchronized (thread safe).

**Syntax:**
```csharp
bool ICollection.IsSynchronized { get; }
```

---

### ICollection<(Of<<'(NamedConstant>)>>)..::..Remove
**Syntax:**
```csharp
bool ICollection<NamedConstant>.Remove(
	NamedConstant item
)
```

---

### IList..::..Remove
Removes the first occurrence of a specific object from theIList.

**Syntax:**
```csharp
void IList.Remove(
	Object value
)
```

---

### IList..::..RemoveAt
Removes theIListitem at the specified index.

**Syntax:**
```csharp
void IList.RemoveAt(
	int index
)
```

---

### ICollection..::..SyncRoot
Gets an object that can be used to synchronize access to theICollection.

**Syntax:**
```csharp
Object ICollection.SyncRoot { get; }
```

---
