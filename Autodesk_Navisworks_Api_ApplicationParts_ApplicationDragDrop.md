# ApplicationDragDrop Class
**Namespace:** Autodesk.Navisworks.Api.ApplicationParts



## Properties

### Format
Name of the format used for Navisworks drag drop operations.
Currently is just a notification theat Current Selection has been dragged.

**Syntax:**
```csharp
public string Format { get; set; }
```

---

## Methods

### DecodeData
Tries to decode the data passed in drag drop operations.
If successful determines the source Process Id.

**Syntax:**
```csharp
public bool DecodeData(
	IDataObject data,
	out int processId
)
```

---

### DecodeDataWpf
Tries to decode the data passed in drag drop operations.
If successful determines the source Process Id.

**Syntax:**
```csharp
public bool DecodeDataWpf(
	IDataObject data,
	out int processId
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

### ToString
Returns aStringthat represents the currentObject.

---
