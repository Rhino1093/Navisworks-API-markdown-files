# DatabaseChange Class
**Namespace:** Autodesk.Navisworks.Api.Data

## Remarks
Every executed update NavisworksCommand will invoke 
 many database change


## Properties

### ChangedType
The type of changeDatabaseChangeTypes.

**Syntax:**
```csharp
public DatabaseChangeTypes ChangedType { get; }
```

---

### RowId
The row id of current database change, use the RowId to find out all columns.

**Syntax:**
```csharp
public long RowId { get; }
```

---

### TableName
The table name of current database change.

**Syntax:**
```csharp
public string TableName { get; }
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
