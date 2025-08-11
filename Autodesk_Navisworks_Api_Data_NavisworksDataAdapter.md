# NavisworksDataAdapter Class
**Namespace:** Autodesk.Navisworks.Api.Data

## Remarks
Represents a set of data commands and a database connection that are used to fill the DataSet, update database have not implemented


## Constructors

### NavisworksDataAdapter()()()
Default constructor

**Syntax:**
```csharp
public NavisworksDataAdapter()
```

---

### NavisworksDataAdapter
Constructs a data adapter using the specified select command.

**Syntax:**
```csharp
public NavisworksDataAdapter(
	NavisworksCommand selectCommand
)
```

---

### NavisworksDataAdapter
Constructs a data adapter with the supplied select command text and associated with the specified connection.

**Syntax:**
```csharp
public NavisworksDataAdapter(
	string commandText,
	NavisworksConnection connection
)
```

---

## Properties

### AcceptChangesDuringFill
Gets or sets a value indicating whetherAcceptChanges()()()()is called on aDataRowafter it is added to theDataTableduring any of the Fill operations.

---

### AcceptChangesDuringUpdate
Gets or sets whetherAcceptChanges()()()()is called during aUpdate(DataSet).

---

### CanRaiseEvents
Gets a value indicating whether the component can raise an event.

---

### Container
Gets theIContainerthat contains theComponent.

---

### ContinueUpdateOnError
Gets or sets a value that specifies whether to generate an exception when an error is encountered during a row update.

---

### DeleteCommand
Gets/sets the delete command for this DataAdapter

**Syntax:**
```csharp
public virtual NavisworksCommand DeleteCommand { get; set; }
```

---

### DesignMode
Gets a value that indicates whether theComponentis currently in design mode.

---

### Events
Gets the list of event handlers that are attached to thisComponent.

---

### FillCommandBehavior
Gets or sets the behavior of the command used to fill the data adapter.

---

### FillLoadOption
Gets or sets theLoadOptionthat determines how the adapter fills theDataTablefrom theDbDataReader.

---

### InsertCommand
Gets/sets the insert command for this DataAdapter

**Syntax:**
```csharp
public virtual NavisworksCommand InsertCommand { get; set; }
```

---

### MissingMappingAction
Determines the action to take when incoming data does not have a matching table or column.

---

### MissingSchemaAction
Determines the action to take when existingDataSetschema does not match incoming data.

---

### ReturnProviderSpecificTypes
Gets or sets whether theFill()()()()method should return provider-specific values or common CLS-compliant values.

---

### SelectCommand
Gets/sets the select command for this DataAdapter

**Syntax:**
```csharp
public virtual NavisworksCommand SelectCommand { get; set; }
```

---

### Site
Gets or sets theISiteof theComponent.

---

### TableMappings
Gets a collection that provides the master mapping between a source table and aDataTable.

---

### UpdateBatchSize
Gets or sets a value that enables or disables batch processing support, and specifies the number of commands that can be executed in a batch.

---

### UpdateCommand
Gets/sets the update command for this DataAdapter

**Syntax:**
```csharp
public virtual NavisworksCommand UpdateCommand { get; set; }
```

---

## Methods

### AddToBatch
Adds aIDbCommandto the current batch.

---

### ClearBatch
Removes allIDbCommandobjects from the batch.

---

### CloneInternals
Creates a copy of this instance ofDataAdapter.

---

### CreateObjRef
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.

---

### CreateRowUpdatedEvent
Initializes a new instance of theRowUpdatedEventArgsclass.

---

### CreateRowUpdatingEvent
Initializes a new instance of theRowUpdatingEventArgsclass.

---

### CreateTableMappings
Creates a newDataTableMappingCollection.

---

### Dispose()()()
Releases all resources used by theComponent.

---

### Dispose
Releases the unmanaged resources used by theDbDataAdapterand optionally releases the managed resources.

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### ExecuteBatch
Executes the current batch.

---

### Fill
Adds or refreshes rows in theDataSetto match those in the data source using theDataSetname, and creates aDataTablenamed "Table."

---

### Fill
Adds or refreshes rows in a specified range in theDataSetto match those in the data source using theDataSet,DataTable, andIDataReadernames.

---

### Fill
Adds or refreshes rows in theDataSetto match those in the data source using theDataSetandDataTablenames.

---

### Fill
Adds or refreshes rows in theDataSetto match those in the data source using theDataSetname, and creates aDataTable.

---

### Fill(Int32, Int32,array<DataTable>[]()[][])
Adds or refreshes rows in aDataTableto match those in the data source using theDataTablename, the specified SQL SELECT statement, andCommandBehavior.

---

### Fill
Adds or refreshes rows in aDataTableto match those in the data source using the specifiedDataTableandIDataReadernames.

---

### Fill
Adds or refreshes rows in a specified range in theDataSetto match those in the data source using theDataSetandDataTablenames.

---

### Fill(array<DataTable>[]()[][], IDataReader, Int32, Int32)
Adds or refreshes rows in theDataSetto match those in the data source using theDataSetname, and creates aDataTable.

---

### Fill(array<DataTable>[]()[][], Int32, Int32, IDbCommand, CommandBehavior)
Adds or refreshes rows in a specified range in theDataSetto match those in the data source using theDataSetandDataTablenames.

---

### Fill
Adds or refreshes rows in theDataSetto match those in the data source using theDataSetname, and creates aDataTable.

---

### Fill
Adds or refreshes rows in a specified range in theDataSetto match those in the data source using theDataSetand source table names, command string, and command behavior.

---

### FillSchema
Configures the schema of the specifiedDataTablebased on the specifiedSchemaType.

---

### FillSchema
Adds aDataTablenamed "Table" to the specifiedDataSetand configures the schema to match that in the data source based on the specifiedSchemaType.

---

### FillSchema
Adds aDataTableto the specifiedDataSetand configures the schema to match that in the data source based upon the specifiedSchemaTypeandDataTable.

---

### FillSchema
Adds aDataTableto the specifiedDataSet.

---

### FillSchema
Configures the schema of the specifiedDataTablebased on the specifiedSchemaType, command string, andCommandBehaviorvalues.

---

### FillSchema
Adds aDataTableto the specifiedDataSet.

---

### FillSchema
Adds aDataTableto the specifiedDataSetand configures the schema to match that in the data source based on the specifiedSchemaType.

---

### Finalize
Releases unmanaged resources and performs other cleanup operations before theComponentis reclaimed by garbage collection.

---

### GetBatchedParameter
Returns aIDataParameterfrom one of the commands in the current batch.

---

### GetBatchedRecordsAffected
---

### GetFillParameters
Gets the parameters set by the user when executing an SQL SELECT statement.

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

### HasTableMappings
Indicates whether aDataTableMappingCollectionhas been created.

---

### InitializeBatching
Initializes batching for theDbDataAdapter.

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

### OnFillError
Invoked when an error occurs during aFill()()()().

---

### OnRowUpdated
Raised by DbDataAdapter after a row is updated

**Syntax:**
```csharp
protected override void OnRowUpdated(
	RowUpdatedEventArgs value
)
```

---

### OnRowUpdating
Raised by the underlying DbDataAdapter when a row is being updated

**Syntax:**
```csharp
protected override void OnRowUpdating(
	RowUpdatingEventArgs value
)
```

---

### ResetFillLoadOption
ResetsFillLoadOptionto its default state and causesFill()()()()to honorAcceptChangesDuringFill.

---

### ShouldSerializeAcceptChangesDuringFill
Determines whether theAcceptChangesDuringFillproperty should be persisted.

---

### ShouldSerializeFillLoadOption
Determines whether theFillLoadOptionproperty should be persisted.

---

### ShouldSerializeTableMappings
Determines whether one or moreDataTableMappingobjects exist and they should be persisted.

---

### TerminateBatching
Ends batching for theDbDataAdapter.

---

### ToString
Returns aStringcontaining the name of theComponent, if any. This method should not be overridden.

---

### Update(array<DataRow>[]()[][])
Not implement

**Syntax:**
```csharp
public virtual int Update(
	DataRow[] data_row
)
```

---

### Update
Not implement

**Syntax:**
```csharp
public override int Update(
	DataSet ds
)
```

---

### Update
Not implement

**Syntax:**
```csharp
public virtual int Update(
	DataTable dt
)
```

---

### Update(array<DataRow>[]()[][], DataTableMapping)
Calls the respective INSERT, UPDATE, or DELETE statements for each inserted, updated, or deleted row in the specified array ofDataRowobjects.

---

### Update
Not implement

**Syntax:**
```csharp
public virtual int Update(
	DataSet dt,
	string datatable_name
)
```

---

## Events

### Disposed
Adds an event handler to listen to theDisposedevent on the component.

---

### FillError
Returned when an error occurs during a fill operation.

---

### RowUpdated
Row updated event handler

**Syntax:**
```csharp
public event EventHandler<RowUpdatedEventArgs> RowUpdated
```

---

### RowUpdating
Row updating event handler

**Syntax:**
```csharp
public event EventHandler<RowUpdatingEventArgs> RowUpdating
```

---

## Explicit Interface Implementation

### ICloneable..::..Clone
---

### IDbDataAdapter..::..DeleteCommand
---

### IDbDataAdapter..::..InsertCommand
---

### IDbDataAdapter..::..SelectCommand
---

### IDataAdapter..::..TableMappings
---

### IDbDataAdapter..::..UpdateCommand
---
