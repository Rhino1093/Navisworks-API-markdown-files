# SavedViewpoint Class
**Namespace:** Autodesk.Navisworks.Api



## Constructors

### SavedViewpoint()()()
Default constructor

**Syntax:**
```csharp
public SavedViewpoint()
```

---

### SavedViewpoint
Initialize SavedViewpoint with a Viewpoint

**Syntax:**
```csharp
public SavedViewpoint(
	Viewpoint viewpoint
)
```

---

## Properties

### Comments
Comments about the item

**Syntax:**
```csharp
public CommentCollection Comments { get; }
```

---

### ContainsAppearanceOverrides
Determines if this SavedViewpoint contains material overrides.

**Syntax:**
```csharp
public bool ContainsAppearanceOverrides { get; }
```

---

### ContainsVisibilityOverrides
Determines if this SavedViewpoint contains visibility overrides.

**Syntax:**
```csharp
public bool ContainsVisibilityOverrides { get; }
```

---

### DisplayName
Name for item as displayed in the GUI

**Syntax:**
```csharp
public string DisplayName { get; set; }
```

---

### Guid
Globally Unique Id for item

**Syntax:**
```csharp
public Guid Guid { get; set; }
```

---

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsGroup
True if this item is a GroupItem

**Syntax:**
```csharp
public bool IsGroup { get; }
```

---

### IsReadOnly
**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

### Parent
Parent of this item. Null if item has no parent

**Syntax:**
```csharp
public GroupItem Parent { get; }
```

---

### Viewpoint
Acesses the Viewpoint ascociated with this object.

**Syntax:**
```csharp
public Viewpoint Viewpoint { get; }
```

---

## Methods

### CreateCopy
Create a new copy of this item

**Syntax:**
```csharp
public SavedItem CreateCopy()
```

---

### CreateNewInstance
Create a new item of the same type as this item

**Syntax:**
```csharp
public SavedItem CreateNewInstance()
```

---

### CreateUniqueCopy
Create an unique copy of item

**Syntax:**
```csharp
public SavedItem CreateUniqueCopy()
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

### GetAppearanceOverrides
Gets material overrides for this SavedViewpoint.

**Syntax:**
```csharp
public AppearanceOverrides GetAppearanceOverrides()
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

### GetVisibilityOverrides
Gets visibility overrides for this SavedViewpoint.

**Syntax:**
```csharp
public VisibilityOverrides GetVisibilityOverrides()
```

---

### MakeDisplayNameUnique
Makes a name unique within the immediate children on the group

**Syntax:**
```csharp
public void MakeDisplayNameUnique(
	GroupItem group
)
```

---

### MakeDisplayNameUnique
Makes a name unique within the immediate children on the group

**Syntax:**
```csharp
public void MakeDisplayNameUnique(
	GroupItem group,
	string salt
)
```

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
