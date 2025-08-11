# FileProtocolHandle Class
**Namespace:** Autodesk.Navisworks.Api.Plugins



## Constructors

### FileProtocolHandle
Default constructor.

**Syntax:**
```csharp
protected FileProtocolHandle()
```

---

## Methods

### Close
Closes an open file handle.

**Syntax:**
```csharp
public abstract bool Close()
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

### Read
Reads data from a file.

**Syntax:**
```csharp
public abstract bool Read(
	byte[] data,
	ulong offset,
	ulong count
)
```

---

### ToString
Returns aStringthat represents the currentObject.

---

### Write
Writes data to a file.

**Syntax:**
```csharp
public abstract bool Write(
	byte[] data,
	ulong offset,
	ulong count
)
```

---
