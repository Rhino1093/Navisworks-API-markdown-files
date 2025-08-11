# InfoPropertyCategoryCollection Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
InfoPropertyCategory


## Constructors

### InfoPropertyCategoryCollection
Create an empty collection

**Syntax:**
```csharp
public InfoPropertyCategoryCollection()
```

---

## Properties

### Count
Gets the number of elements contained in the collection.

**Syntax:**
```csharp
public virtual int Count { get; }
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
**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

### Item
**Syntax:**
```csharp
public virtual InfoPropertyCategory this[
	int index
] { get; }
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

### GetEnumerator
Returns an enumerator that can iterate through the collection.

**Syntax:**
```csharp
public virtual IEnumerator<InfoPropertyCategory> GetEnumerator()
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
