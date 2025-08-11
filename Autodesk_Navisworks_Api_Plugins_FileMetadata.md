# FileMetadata Class
**Namespace:** Autodesk.Navisworks.Api.Plugins



## Constructors

### FileMetadata
Default constructor.

**Syntax:**
```csharp
public FileMetadata()
```

---

## Properties

### HasModificationTime
Is the ModificationTime property valid?

**Syntax:**
```csharp
public bool HasModificationTime { get; }
```

---

### HasRevisionId
Is the RevisionId property valid?

**Syntax:**
```csharp
public bool HasRevisionId { get; }
```

---

### HasSize
Is the Size property valid?

**Syntax:**
```csharp
public bool HasSize { get; }
```

---

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsReadOnly
Gets a value indicating whether the object is read-only.

**Syntax:**
```csharp
public virtual bool IsReadOnly { get; }
```

---

### ModificationTime
The modification time of the URI.

**Syntax:**
```csharp
public DateTime ModificationTime { get; set; }
```

---

### RevisionId
The revision id of the URI.

**Syntax:**
```csharp
public string RevisionId { get; set; }
```

---

### Size
The size in bytes of the URI.

**Syntax:**
```csharp
public ulong Size { get; set; }
```

---

## Methods

### Dispose()()()
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

**Syntax:**
```csharp
public void Dispose()
```

---

### Dispose
**Syntax:**
```csharp
[HandleProcessCorruptedStateExceptionsAttribute]
protected virtual void Dispose(
	bool A_0
)
```

---

### Equals
Determines whether the specified object and the current object refer to the same
underlying native object. Returns false if either object has been disposed.

**Syntax:**
```csharp
public override bool Equals(
	Object obj
)
```

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

**Syntax:**
```csharp
protected override void Finalize()
```

---

### GetHashCode
**Syntax:**
```csharp
public override int GetHashCode()
```

---

### GetType
Gets theTypeof the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---
