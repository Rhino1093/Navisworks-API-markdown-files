# NavisWorksDataReader Class
**Namespace:** Autodesk.Navisworks.Api.Data

## Remarks
Provides a way of reading a forward-only stream of rows from a embedded database. To create a NavisWorksDataReader, you must callExecuteReadermethod of theNavisworksCommandobject, instead of directly using a constructor. ExecuteReader NavisworksCommand


## Properties

### Depth
Not implemented.  Returns 0

**Syntax:**
```csharp
public override int Depth { get; }
```

---

### FieldCount
Returns the number of columns in the current resultset.

**Syntax:**
```csharp
public override int FieldCount { get; }
```

---

### HasRows
Returns True if the resultset has rows that can be fetched

**Syntax:**
```csharp
public override bool HasRows { get; }
```

---

### IsClosed
Returns True if the data reader is closed

**Syntax:**
```csharp
public override bool IsClosed { get; }
```

---

### Item[([(Int32])])
Indexer to retrieve data from a column given its i

**Syntax:**
```csharp
public override Object this[
	int index
] { get; }
```

---

### Item[([(String])])
Indexer to retrieve data from a column given its name

**Syntax:**
```csharp
public override Object this[
	string name
] { get; }
```

---

### RecordsAffected
Retrieve the count of records affected by an update/insert/delete command.  Only valid once the data reader is closed!

**Syntax:**
```csharp
public override int RecordsAffected { get; }
```

---

### VisibleFieldCount
Gets the number of fields in theDbDataReaderthat are not hidden.

---

## Methods

### Close
Closes the datareader.

**Syntax:**
```csharp
public override void Close()
```

---

### CreateObjRef
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.

---

### Dispose()()()
Releases the resources consumed by thisDbDataReader.

---

### Dispose
Releases the managed resources used by theDbDataReaderand optionally releases the unmanaged resources.

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetBoolean
Retrieves the column as a boolean value

**Syntax:**
```csharp
public override bool GetBoolean(
	int ordinal
)
```

---

### GetByte
Retrieves the column as a single byte value

**Syntax:**
```csharp
public override byte GetByte(
	int ordinal
)
```

---

### GetBytes
Retrieves a column as an array of bytes (blob).
To determine the number of bytes in the column, pass a null value for the buffer.The total length will be returned.

**Syntax:**
```csharp
public override long GetBytes(
	int ordinal,
	long dataOffset,
	byte[] buffer,
	int bufferOffset,
	int length
)
```

---

### GetChar
Returns the column as a single character

**Syntax:**
```csharp
public override char GetChar(
	int ordinal
)
```

---

### GetChars
Retrieves a column as an array of chars (blob)
To determine the number of characters in the column, pass a null value for the buffer.  The total length will be returned.

**Syntax:**
```csharp
public override long GetChars(
	int ordinal,
	long dataOffset,
	char[] buffer,
	int bufferOffset,
	int length
)
```

---

### GetData
Returns aDbDataReaderobject for the requested column ordinal.

---

### GetDataTypeName
Retrieves the name of the back-end datatype of the column

**Syntax:**
```csharp
public override string GetDataTypeName(
	int ordinal
)
```

---

### GetDateTime
Retrieve the column as a date/time value

**Syntax:**
```csharp
public override DateTime GetDateTime(
	int ordinal
)
```

---

### GetDbDataReader
Returns aDbDataReaderobject for the requested column ordinal that can be overridden with a provider-specific implementation.

---

### GetDecimal
Retrieve the column as a decimal value

**Syntax:**
```csharp
public override decimal GetDecimal(
	int ordinal
)
```

---

### GetDouble
Returns the column as a double

**Syntax:**
```csharp
public override double GetDouble(
	int ordinal
)
```

---

### GetEnumerator
Returns anIEnumeratorthat can be used to iterate through the rows in the data reader.

---

### GetFieldType
Returns the .NET type of a given column

**Syntax:**
```csharp
public override Type GetFieldType(
	int ordinal
)
```

---

### GetFieldValue``1
---

### GetFieldValueAsync``1
---

### GetFieldValueAsync``1
---

### GetFloat
Returns a column as a float value

**Syntax:**
```csharp
public override float GetFloat(
	int ordinal
)
```

---

### GetGuid
Returns the column as a Guid

**Syntax:**
```csharp
public override Guid GetGuid(
	int ordinal
)
```

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetInt16
Returns the column as a short

**Syntax:**
```csharp
public override short GetInt16(
	int ordinal
)
```

---

### GetInt32
Retrieves the column as an int

**Syntax:**
```csharp
public override int GetInt32(
	int ordinal
)
```

---

### GetInt64
Retrieves the column as a long

**Syntax:**
```csharp
public override long GetInt64(
	int ordinal
)
```

---

### GetLifetimeService
Retrieves the current lifetime service object that controls the lifetime policy for this instance.

---

### GetName
Retrieves the name of the column

**Syntax:**
```csharp
public override string GetName(
	int ordinal
)
```

---

### GetOrdinal
Retrieves the index of a column, given its name

**Syntax:**
```csharp
public override int GetOrdinal(
	string name
)
```

---

### GetProviderSpecificFieldType
Returns the provider-specific field type of the specified column.

---

### GetProviderSpecificValue
Gets the value of the specified column as an instance ofObject.

---

### GetProviderSpecificValues
Gets all provider-specific attribute columns in the collection for the current row.

---

### GetSchemaTable
Schema information in SQLite is difficult to map into .NET conventions, so a lot of work must be done
to gather the necessary information so it can be represented in an ADO.NET manner.

**Syntax:**
```csharp
public override DataTable GetSchemaTable()
```

---

### GetStream
---

### GetString
Retrieves the column as a string

**Syntax:**
```csharp
public override string GetString(
	int ordinal
)
```

---

### GetTextReader
---

### GetType
Gets theTypeof the current instance.

---

### GetValue
Retrieves the column as an object corresponding to the underlying datatype of the column

**Syntax:**
```csharp
public override Object GetValue(
	int ordinal
)
```

---

### GetValues
Retrieves the values of multiple columns, up to the size of the supplied array

**Syntax:**
```csharp
public override int GetValues(
	Object[] values
)
```

---

### InitializeLifetimeService
Obtains a lifetime service object to control the lifetime policy for this instance.

---

### IsDBNull
Returns True if the specified column is null

**Syntax:**
```csharp
public override bool IsDBNull(
	int ordinal
)
```

---

### IsDBNullAsync
---

### IsDBNullAsync
---

### MemberwiseClone()()()
Creates a shallow copy of the currentObject.

---

### MemberwiseClone
Creates a shallow copy of the currentMarshalByRefObjectobject.

---

### NextResult
Moves to the next resultset in multiple row-returning SQL command.

**Syntax:**
```csharp
public override bool NextResult()
```

---

### NextResultAsync()()()
---

### NextResultAsync
---

### Read
Reads the next row from the resultset

**Syntax:**
```csharp
public override bool Read()
```

---

### ReadAsync()()()
---

### ReadAsync
---

### ToString
Returns aStringthat represents the currentObject.

---

## Explicit Interface Implementation

### IDataRecord..::..GetData
---
