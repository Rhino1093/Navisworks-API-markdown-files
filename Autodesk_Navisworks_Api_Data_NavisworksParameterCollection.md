# NavisworksParameterCollection Class
**Namespace:** Autodesk.Navisworks.Api.Data

## Remarks
Represents a collection of parameters associated with aNavisworksCommand, and
 the number of the parameters in the collection must be equal to the number of parameter placeholders within the command text NavisworksCommand


## Properties

### Count
Returns a count of parameters in the collection

**Syntax:**
```csharp
public override int Count { get; }
```

---

### IsFixedSize
Returns false

**Syntax:**
```csharp
public override bool IsFixedSize { get; }
```

---

### IsReadOnly
Returns false

**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

### IsSynchronized
Returns true

**Syntax:**
```csharp
public override bool IsSynchronized { get; }
```

---

### Item[([(Int32])])
Overloaded to specialize the return value of the default indexer

**Syntax:**
```csharp
public virtual NavisworksParameter this[
	int index
] { get; set; }
```

---

### Item[([(String])])
Overloaded to specialize the return value of the default indexer

**Syntax:**
```csharp
public NavisworksParameter this[
	string parameterName
] { get; set; }
```

---

### SyncRoot
Returns null

**Syntax:**
```csharp
public override Object SyncRoot { get; }
```

---

## Methods

### Add
Adds a parameter to the collection

**Syntax:**
```csharp
public override int Add(
	Object value
)
```

---

### Add
Adds a parameter to the collection

**Syntax:**
```csharp
public virtual int Add(
	NavisworksParameter parameter
)
```

---

### AddRange
Adds an array of parameters to the collection

**Syntax:**
```csharp
public override void AddRange(
	Array values
)
```

---

### AddWithValue
Adds a named/unnamed parameter and its value to the parameter collection.

**Syntax:**
```csharp
public NavisworksParameter AddWithValue(
	string parameterName,
	Object value
)
```

---

### Clear
Clears the array and resets the collection

**Syntax:**
```csharp
public override void Clear()
```

---

### Contains
Determines if the parameter exists in the collection

**Syntax:**
```csharp
public override bool Contains(
	Object value
)
```

---

### Contains
Determines if the named parameter exists in the collection

**Syntax:**
```csharp
public override bool Contains(
	string value
)
```

---

### CopyTo
Not implemented

**Syntax:**
```csharp
public override void CopyTo(
	Array values,
	int index
)
```

---

### CreateObjRef
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.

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

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetEnumerator
Exposes theGetEnumerator()()()()method, which supports a simple iteration over a collection by a .NET Framework data provider.

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetLifetimeService
Retrieves the current lifetime service object that controls the lifetime policy for this instance.

---

### GetParameter
Retrieves a parameter by its index in the collection

**Syntax:**
```csharp
protected override DbParameter GetParameter(
	int index
)
```

---

### GetParameter
Retrieve a parameter by name from the collection

**Syntax:**
```csharp
protected override DbParameter GetParameter(
	string parameterName
)
```

---

### GetType
Gets theTypeof the current instance.

---

### IndexOf
Returns the index of a parameter

**Syntax:**
```csharp
public override int IndexOf(
	Object value
)
```

---

### IndexOf
Returns the index of a parameter given its name

**Syntax:**
```csharp
public override int IndexOf(
	string parameterName
)
```

---

### InitializeLifetimeService
Obtains a lifetime service object to control the lifetime policy for this instance.

---

### Insert
Inserts a parameter into the array at the specified location

**Syntax:**
```csharp
public override void Insert(
	int index,
	Object value
)
```

---

### MemberwiseClone()()()
Creates a shallow copy of the currentObject.

---

### MemberwiseClone
Creates a shallow copy of the currentMarshalByRefObjectobject.

---

### Remove
Removes specified parameter from the collection

**Syntax:**
```csharp
public override void Remove(
	Object value
)
```

---

### RemoveAt
Removes a parameter from the collection given its index

**Syntax:**
```csharp
public override void RemoveAt(
	int index
)
```

---

### RemoveAt
Removes a parameter from the collection given its name

**Syntax:**
```csharp
public override void RemoveAt(
	string parameterName
)
```

---

### SetParameter
Re-assign a parameter at the specified index

**Syntax:**
```csharp
protected override void SetParameter(
	int index,
	DbParameter value
)
```

---

### SetParameter
Re-assign the named parameter to a new parameter object

**Syntax:**
```csharp
protected override void SetParameter(
	string parameterName,
	DbParameter value
)
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Explicit Interface Implementation

### IList..::..Item
---

### IDataParameterCollection..::..Item
---
