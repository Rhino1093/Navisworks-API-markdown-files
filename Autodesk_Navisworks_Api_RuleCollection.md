# RuleCollection Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
A collection of Rules.


## Constructors

### RuleCollection
Create an empty collection

**Syntax:**
```csharp
public RuleCollection()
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
public Rule this[
	int index
] { get; set; }
```

---

## Methods

### Add
Adds item to the end of the collection.

**Syntax:**
```csharp
public void Add(
	Rule item
)
```

---

### AddRange
Add the items of the specified collection to the SavedItemCollection

**Syntax:**
```csharp
public void AddRange(
	IEnumerable<Rule> from
)
```

---

### Clear
Removes all items from the collection

**Syntax:**
```csharp
public void Clear()
```

---

### Contains
Determines whether the SavedItemCollection contains a specific value.

**Syntax:**
```csharp
public bool Contains(
	Rule item
)
```

---

### CopyFrom
Sets the contents of the collection to the items in from

**Syntax:**
```csharp
public void CopyFrom(
	IEnumerable<Rule> from
)
```

---

### CopyTo(ICollection<(Of<<'(Rule>)>>))
Enumerates over the collection and copies the items into to

**Syntax:**
```csharp
public void CopyTo(
	ICollection<Rule> to
)
```

---

### CopyTo(array<Rule>[]()[][], Int32)
Copies the elements of theICollection<(Of<(<'T>)>)>to anArray, starting at a particularArrayindex.

**Syntax:**
```csharp
public void CopyTo(
	Rule[] array,
	int arrayIndex
)
```

---

### CreateCopy
Creates a deep copy of the collection.

**Syntax:**
```csharp
public RuleCollection CreateCopy()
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
public IEnumerator<Rule> GetEnumerator()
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
	Rule item
)
```

---

### Insert
Inserts item into the collection at the specified index

**Syntax:**
```csharp
public void Insert(
	int index,
	Rule item
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### MergeInContents
Maintains existing list as far as possible while
making sure that same rules exist as in source, with
rules not in source disabled.

**Syntax:**
```csharp
public void MergeInContents(
	RuleCollection source
)
```

---

### Remove
Removes the first occurrence of a specific item from the collection.

**Syntax:**
```csharp
public bool Remove(
	Rule item
)
```

---

### RemoveAt
Removes theIList<(Of<(<'T>)>)>item at the specified index.

**Syntax:**
```csharp
public void RemoveAt(
	int index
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
	RuleCollection value
)
```

---

### ValueEquals
Compares the two references 'By Value'

**Syntax:**
```csharp
public static bool ValueEquals(
	RuleCollection value1,
	RuleCollection value2
)
```

---

## Explicit Interface Implementation

### IList..::..Add
Adds an item to theIList.

**Syntax:**
```csharp
int IList.Add(
	Object value
)
```

---

### ICollection<(Of<<'(Rule>)>>)..::..IsReadOnly
Gets a value indicating whether the object is read-only.

**Syntax:**
```csharp
bool ICollection<Rule>.IsReadOnly { get; }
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

### IList..::..Remove
Removes the first occurrence of a specific object from theIList.

**Syntax:**
```csharp
void IList.Remove(
	Object value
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
