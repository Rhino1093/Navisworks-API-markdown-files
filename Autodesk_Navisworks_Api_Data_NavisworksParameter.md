# NavisworksParameter Class
**Namespace:** Autodesk.Navisworks.Api.Data

## Remarks
Represents a parameter to aNavisworksCommand NavisworksCommand


## Constructors

### NavisworksParameter()()()
Default constructor

**Syntax:**
```csharp
public NavisworksParameter()
```

---

### NavisworksParameter
Constructs a named parameter given the specified parameter name and initial value

**Syntax:**
```csharp
public NavisworksParameter(
	string parameterName,
	Object value
)
```

---

## Properties

### DbType
Returns the datatype of the parameter

**Syntax:**
```csharp
public override DbType DbType { get; set; }
```

---

### Direction
Supports only input parameters

**Syntax:**
```csharp
public override ParameterDirection Direction { get; set; }
```

---

### IsNullable
Whether or not the parameter can contain a null value

**Syntax:**
```csharp
public override bool IsNullable { get; set; }
```

---

### ParameterName
Returns the parameter name

**Syntax:**
```csharp
public override string ParameterName { get; set; }
```

---

### Precision
---

### Scale
---

### Size
Returns the size of the parameter

**Syntax:**
```csharp
public override int Size { get; set; }
```

---

### SourceColumn
Gets/sets the source column

**Syntax:**
```csharp
public override string SourceColumn { get; set; }
```

---

### SourceColumnNullMapping
Used by DbCommandBuilder to determine the mapping for nullable fields

**Syntax:**
```csharp
public override bool SourceColumnNullMapping { get; set; }
```

---

### SourceVersion
Gets and sets the row version

**Syntax:**
```csharp
public override DataRowVersion SourceVersion { get; set; }
```

---

### Value
Gets and sets the parameter value.  If no datatype was specified, the datatype will assume the type from the value given.

**Syntax:**
```csharp
public override Object Value { get; set; }
```

---

## Methods

### CreateObjRef
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.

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

### ResetDbType
Resets the DbType property to its original settings.

---

### ToString
Returns aStringthat represents the currentObject.

---

## Explicit Interface Implementation

### IDbDataParameter..::..Precision
---

### IDbDataParameter..::..Scale
---
