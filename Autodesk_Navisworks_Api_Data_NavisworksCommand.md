# NavisworksCommand Class
**Namespace:** Autodesk.Navisworks.Api.Data

## Remarks
You can reset the CommandText property and reuse the NavisworksCommand object. However, you must close the NavisWorksDataReader before you can execute a new or previous command.


## Constructors

### NavisworksCommand()()()
Default constructor

**Syntax:**
```csharp
public NavisworksCommand()
```

---

### NavisworksCommand
Initializes the command with the given command text

**Syntax:**
```csharp
public NavisworksCommand(
	string commandText
)
```

---

### NavisworksCommand
Initializes the command and associates it with the specified connection.

**Syntax:**
```csharp
public NavisworksCommand(
	NavisworksConnection connection
)
```

---

### NavisworksCommand
Initializes the command with the given SQL command text and attach the command to the specified
connection.

**Syntax:**
```csharp
public NavisworksCommand(
	string commandText,
	NavisworksConnection connection
)
```

---

## Properties

### CanRaiseEvents
Gets a value indicating whether the component can raise an event.

---

### CommandText
The SQL command text associated with the command

**Syntax:**
```csharp
public override string CommandText { get; set; }
```

---

### CommandTimeout
Not implement

**Syntax:**
```csharp
public override int CommandTimeout { get; set; }
```

---

### CommandType
The type of the command. NavisworksCommand only supports CommandType.Text

**Syntax:**
```csharp
public override CommandType CommandType { get; set; }
```

---

### Connection
The connection associated with this command

**Syntax:**
```csharp
public virtual NavisworksConnection Connection { get; set; }
```

---

### Container
Gets theIContainerthat contains theComponent.

---

### DbConnection
Forwards to the local Connection property

**Syntax:**
```csharp
protected override DbConnection DbConnection { get; set; }
```

---

### DbParameterCollection
Forwards to the local Parameters property

**Syntax:**
```csharp
protected override DbParameterCollection DbParameterCollection { get; }
```

---

### DbTransaction
Not implement

**Syntax:**
```csharp
protected override DbTransaction DbTransaction { get; set; }
```

---

### DesignMode
Gets a value that indicates whether theComponentis currently in design mode.

---

### DesignTimeVisible
Not implement

**Syntax:**
```csharp
public override bool DesignTimeVisible { get; set; }
```

---

### Events
Gets the list of event handlers that are attached to thisComponent.

---

### Parameters
Not implement, will implement
Returns the NavisworksParameterCollection for this command

**Syntax:**
```csharp
public virtual NavisworksParameterCollection Parameters { get; }
```

---

### Site
Gets or sets theISiteof theComponent.

---

### Transaction
Gets or sets theDbTransactionwithin which thisDbCommand()()()()object executes.

---

### UpdatedRowSource
Not implement

**Syntax:**
```csharp
public override UpdateRowSource UpdatedRowSource { get; set; }
```

---

## Methods

### Cancel
Not implemented

**Syntax:**
```csharp
public override void Cancel()
```

---

### CreateDbParameter
Forwards to the local CreateParameter() function

**Syntax:**
```csharp
protected override DbParameter CreateDbParameter()
```

---

### CreateObjRef
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.

---

### CreateParameter
Create a new parameter.

**Syntax:**
```csharp
public virtual NavisworksParameter CreateParameter()
```

---

### Dispose()()()
Releases all resources used by theComponent.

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

### ExecuteDbDataReader
Creates a new NavisWorksDataReader to execute/iterate the array of prepared statements

**Syntax:**
```csharp
protected override DbDataReader ExecuteDbDataReader(
	CommandBehavior behavior
)
```

---

### ExecuteDbDataReaderAsync
---

### ExecuteNonQuery
Execute the command and return the number of rows inserted/updated affected by it.

**Syntax:**
```csharp
public override int ExecuteNonQuery()
```

---

### ExecuteNonQueryAsync()()()
---

### ExecuteNonQueryAsync
---

### ExecuteReader()()()
Overrides the default behavior of DbDataReader to return a specialized NavisWorksDataReader class

**Syntax:**
```csharp
public virtual NavisWorksDataReader ExecuteReader()
```

---

### ExecuteReader
Overrides the default behavior to return a NavisWorksDataReader specialization class

**Syntax:**
```csharp
public virtual NavisWorksDataReader ExecuteReader(
	CommandBehavior behavior
)
```

---

### ExecuteReaderAsync()()()
---

### ExecuteReaderAsync
---

### ExecuteReaderAsync
---

### ExecuteScalar
Execute the command and return the first column of the first row of the resultset
(if present), or null if no resultset was returned.

**Syntax:**
```csharp
public override Object ExecuteScalar()
```

---

### ExecuteScalarAsync()()()
---

### ExecuteScalarAsync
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

### Prepare
Does nothing.  Commands are prepared as they are executed the first time, and kept in prepared state afterwards.

**Syntax:**
```csharp
public override void Prepare()
```

---

### ToString
Returns aStringcontaining the name of theComponent, if any. This method should not be overridden.

---

## Events

### Disposed
Adds an event handler to listen to theDisposedevent on the component.

---

## Explicit Interface Implementation

### IDbCommand..::..Connection
---

### IDbCommand..::..CreateParameter
---

### IDbCommand..::..ExecuteReader()()()
---

### IDbCommand..::..ExecuteReader
---

### IDbCommand..::..Parameters
---

### IDbCommand..::..Transaction
---
