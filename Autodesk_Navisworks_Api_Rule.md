# Rule Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
Rules are used to apply a certain action or item to a set of items. Such rules are used in TimeLiner and Clash Detective. This class enables you to enable or disable a given rule.


## Properties

### DisplayName
Name of the rule as diplayed in the GUI.

**Syntax:**
```csharp
public string DisplayName { get; set; }
```

---

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsEnabled
Determines if this rule is enabled.

**Syntax:**
```csharp
public bool IsEnabled { get; set; }
```

---

### IsImplemented
Determines if the plugin that implements this rule has been found.

**Syntax:**
```csharp
public bool IsImplemented { get; }
```

---

### IsReadOnly
**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

## Methods

### CreateCopy
Creates a copy of the rule.

**Syntax:**
```csharp
public Rule CreateCopy()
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

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---

### ValueEquals
Performs comparison 'By Value'

**Syntax:**
```csharp
public bool ValueEquals(
	Rule value
)
```

---

### ValueEquals
Compares the two references 'By Value'

**Syntax:**
```csharp
public static bool ValueEquals(
	Rule value1,
	Rule value2
)
```

---
