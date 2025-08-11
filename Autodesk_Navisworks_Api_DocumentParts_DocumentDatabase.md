# DocumentDatabase Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts

## Remarks
Document.Database


## Properties

### ExistLiveTransaction
If is in a transaction.

**Syntax:**
```csharp
public bool ExistLiveTransaction { get; }
```

---

### Value
The value of theNavisworksConnectionof embedded database in the document

**Syntax:**
```csharp
public NavisworksConnection Value { get; }
```

---

## Methods

### BeginTransaction
Begin a transaction.

**Syntax:**
```csharp
public NavisworksTransaction BeginTransaction(
	DatabaseChangedAction action
)
```

---

### Dispose()()()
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

### EnableTableUndoable
Enable table to undoable or redoable.

**Syntax:**
```csharp
public void EnableTableUndoable(
	string tableName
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

### ToNavisworksConnection
Explicit form of conversion operator returningValue

**Syntax:**
```csharp
public NavisworksConnection ToNavisworksConnection()
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Events

### Changed
Occurs when the DocumentDatabase has changed

**Syntax:**
```csharp
public event EventHandler<DatabaseChangedEventArgs> Changed
```

---

### Changing
Occurs when the DocumentDatabase is about to change

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changing
```

---

### Loaded
Occurs when entirely new database loaded from file.

**Syntax:**
```csharp
public event EventHandler<EventArgs> Loaded
```

---

### TransactionBeginning
Occurs when a database transaction is about to begins, before any of the edits in the transaction take place.

**Syntax:**
```csharp
public event EventHandler<EventArgs> TransactionBeginning
```

---

### TransactionBegun
Occurs when a database transaction begins, before any of the edits in the transaction take place.

**Syntax:**
```csharp
public event EventHandler<EventArgs> TransactionBegun
```

---

### TransactionCommitting
Occurs when a database transaction has completed all edits and will commit.

**Syntax:**
```csharp
public event EventHandler<EventArgs> TransactionCommitting
```

---

### TransactionRollingBack
Occurs when a database transaction has completed all edits and happen error, but will rollback.

**Syntax:**
```csharp
public event EventHandler<EventArgs> TransactionRollingBack
```

---

### Unloading
Current database about to be unloaded (about to change file or exit).

**Syntax:**
```csharp
public event EventHandler<EventArgs> Unloading
```

---

## Operators

### ImplicitWideningImplicitImplicitImplicit
Conversion operator returningValue

**Syntax:**
```csharp
public static implicit operator NavisworksConnection (
	DocumentDatabase that
)
```

---
