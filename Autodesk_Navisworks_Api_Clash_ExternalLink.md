# ExternalLink Class
**Namespace:** Autodesk.Navisworks.Api.Clash



## Constructors

### ExternalLink
Create an external link.

**Syntax:**
```csharp
public ExternalLink()
```

---

## Properties

### Color
Colour of the link. Used when presenting the link in the Clash Detective UI.

**Syntax:**
```csharp
public Color Color { get; set; }
```

---

### Data
Data of the link. This could be a URN or a GUID, for example.

**Syntax:**
```csharp
public string Data { get; set; }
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

### Label
Label of the link.

**Syntax:**
```csharp
public string Label { get; set; }
```

---

### Type
Type of the link. This could be a MIME type, or some other identifier.

**Syntax:**
```csharp
public string Type { get; set; }
```

---

## Methods

### AddTag
Adds a tag to the link. Does nothing if the tag already exists.

**Syntax:**
```csharp
public void AddTag(
	string tag
)
```

---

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

### HasTag
Does the link contain a given tag.

**Syntax:**
```csharp
public bool HasTag(
	string tag
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### RemoveTag
Removes a tag from the link. Does nothing if the tag does not already exist.

**Syntax:**
```csharp
public void RemoveTag(
	string tag
)
```

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---
