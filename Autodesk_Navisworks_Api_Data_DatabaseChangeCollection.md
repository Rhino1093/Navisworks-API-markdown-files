# DatabaseChangeCollection Class
**Namespace:** Autodesk.Navisworks.Api.Data

## Remarks
This class represents a collection ofDatabaseChange DatabaseChange


## Methods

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
public virtual IEnumerator<DatabaseChange> GetEnumerator()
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
Filters the changes based on tablesName

**Syntax:**
```csharp
public virtual IEnumerable<DatabaseChange> Where(
	string tableNames
)
```

---

### Where
Filters the changes based on changeType

**Syntax:**
```csharp
public virtual IEnumerable<DatabaseChange> Where(
	DatabaseChangeTypes changeType
)
```

---

### Where
Filters the changes based on tableNames and changeType

**Syntax:**
```csharp
public virtual IEnumerable<DatabaseChange> Where(
	string tableNames,
	DatabaseChangeTypes changeType
)
```

---
