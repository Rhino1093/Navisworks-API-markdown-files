# NavisworksConnection Class
**Namespace:** Autodesk.Navisworks.Api.Data

## Remarks
This class represents a connection of embedded database, can get a instance fromDocumentDatabase DocumentDatabase


## Properties

### CanRaiseEvents
Gets a value indicating whether the component can raise an event.

---

### ConnectionString
Not implement

**Syntax:**
```csharp
public override string ConnectionString { get; set; }
```

---

### ConnectionTimeout
Gets the time to wait while establishing a connection before terminating the attempt and generating an error.

---

### Container
Gets theIContainerthat contains theComponent.

---

### Database
Not implement

**Syntax:**
```csharp
public override string Database { get; }
```

---

### DataSource
Not implement

**Syntax:**
```csharp
public override string DataSource { get; }
```

---

### DbProviderFactory
---

### DesignMode
Gets a value that indicates whether theComponentis currently in design mode.

---

### Events
Gets the list of event handlers that are attached to thisComponent.

---

### ServerVersion
Not implement

**Syntax:**
```csharp
public override string ServerVersion { get; }
```

---

### Site
Gets or sets theISiteof theComponent.

---

### State
Returns the state of the connection

**Syntax:**
```csharp
public override ConnectionState State { get; }
```

---

## Methods

### BeginDbTransaction
Not implement

**Syntax:**
```csharp
public override DbTransaction BeginDbTransaction(
	IsolationLevel A_0
)
```

---

### BeginTransaction()()()
Starts a database transaction.

---

### BeginTransaction
Starts a database transaction.

---

### ChangeDatabase
Not implement

**Syntax:**
```csharp
public override void ChangeDatabase(
	string databaseName
)
```

---

### Close
Does nothing, always keep open.

**Syntax:**
```csharp
public override void Close()
```

---

### CreateCommand
Create a new NavisworksCommand and associate it with this connection.

**Syntax:**
```csharp
public NavisworksCommand CreateCommand()
```

---

### CreateDbCommand
Forwards to the local CreateCommand() function

**Syntax:**
```csharp
protected override DbCommand CreateDbCommand()
```

---

### CreateObjRef
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.

---

### Dispose()()()
Releases all resources used by theComponent.

---

### Dispose
Releases the unmanaged resources used by theComponentand optionally releases the managed resources.

---

### EnlistTransaction
Enlists in the specified transaction.

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Releases unmanaged resources and performs other cleanup operations before theComponentis reclaimed by garbage collection.

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetLifetimeService
Retrieves the current lifetime service object that controls the lifetime policy for this instance.

---

### GetSchema()()()
Returns schema information for the data source of thisDbConnection.

---

### GetSchema
Returns schema information for the data source of thisDbConnectionusing the specified string for the schema name.

---

### GetSchema(String,array<String>[]()[][])
Returns schema information for the data source of this connection
using the specified string for the schema name and the specified string array
for the restriction values.

**Syntax:**
```csharp
public override DataTable GetSchema(
	string collectionName,
	string[] restrictionValues
)
```

---

### GetService
Returns an object that represents a service provided by theComponentor by itsContainer.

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

### OnStateChange
Raises theStateChangeevent.

---

### Open
Does nothing, connection is automatically opened by DocumentDatabase.

**Syntax:**
```csharp
public override void Open()
```

---

### OpenAsync()()()
---

### OpenAsync
---

### ToString
Returns aStringcontaining the name of theComponent, if any. This method should not be overridden.

---

## Events

### Disposed
Adds an event handler to listen to theDisposedevent on the component.

---

### StateChange
Occurs when the state of the event changes.

---

## Explicit Interface Implementation

### IDbConnection..::..BeginTransaction()()()
---

### IDbConnection..::..BeginTransaction
---

### IDbConnection..::..CreateCommand
---
