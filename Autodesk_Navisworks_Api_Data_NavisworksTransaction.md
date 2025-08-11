# NavisworksTransaction Class
**Namespace:** Autodesk.Navisworks.Api.Data

## Remarks
Can creates a NavisworksTransaction object by callingDocumentDatabase.BeginTransaction DocumentDatabase.BeginTransaction


## Properties

### Connection
Returns the underlying connection to which this transaction applies.

**Syntax:**
```csharp
public NavisworksConnection Connection { get; }
```

---

### DbConnection
Forwards to the local Connection property

**Syntax:**
```csharp
protected override DbConnection DbConnection { get; }
```

---

### IsolationLevel
Gets the isolation level of the transaction.  NavisworksTransaction only supports Serializable transactions.

**Syntax:**
```csharp
public override IsolationLevel IsolationLevel { get; }
```

---

## Methods

### Commit
Commits the current transaction.

**Syntax:**
```csharp
public override void Commit()
```

---

### CreateObjRef
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.

---

### Dispose()()()
Releases the unmanaged resources used by theDbTransaction.

---

### Dispose
**Syntax:**
```csharp
[HandleProcessCorruptedStateExceptionsAttribute]
protected override void Dispose(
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

### GetLifetimeService
Retrieves the current lifetime service object that controls the lifetime policy for this instance.

---

### GetType
Gets theTypeof the current instance.

---

### InitializeLifetimeService
Obtains a lifetime service object to control the lifetime policy for this instance.

---

### MemberwiseClone()()()
Creates a shallow copy of the currentObject.

---

### MemberwiseClone
Creates a shallow copy of the currentMarshalByRefObjectobject.

---

### Rollback
Rolls back the active transaction.

**Syntax:**
```csharp
public override void Rollback()
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Explicit Interface Implementation

### IDbTransaction..::..Connection
---
