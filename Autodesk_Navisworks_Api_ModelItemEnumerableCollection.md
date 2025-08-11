# ModelItemEnumerableCollection Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
A collection ofModelItemsthat can only
  be enumerated. ModelItemEnumerableCollection implements IEnumerable only. ModelItems


## Constructors

### ModelItemEnumerableCollection
Default constructor for ModelItemEnumerableCollection

**Syntax:**
```csharp
protected ModelItemEnumerableCollection()
```

---

## Properties

### Empty
Returns an empty ModelItemEnumerableCollection

**Syntax:**
```csharp
public static ModelItemEnumerableCollection Empty { get; }
```

---

### First
Returns the first item in the enumeration, returns null if the collection is empty

**Syntax:**
```csharp
public abstract ModelItem First { get; }
```

---

## Methods

### CopyTo
Enumerates over the collection and copies the items into to

**Syntax:**
```csharp
public void CopyTo(
	ICollection<ModelItem> to
)
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetEnumerator
Returns an enumerator that can iterate through the collection.

**Syntax:**
```csharp
public abstract IEnumerator<ModelItem> GetEnumerator()
```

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
**Syntax:**
```csharp
public override string ToString()
```

---

### Where
Filters the items based on a search condition

**Syntax:**
```csharp
public abstract IEnumerable<ModelItem> Where(
	SearchCondition condition
)
```

---

### Where
Filters the instances based on a set of search conditions

**Syntax:**
```csharp
public abstract IEnumerable<ModelItem> Where(
	SearchConditionCollection conditions
)
```

---

### WhereInstanceGuid
Filters the instances to those with given InstanceGuid

**Syntax:**
```csharp
public abstract IEnumerable<ModelItem> WhereInstanceGuid(
	Guid value
)
```

---
