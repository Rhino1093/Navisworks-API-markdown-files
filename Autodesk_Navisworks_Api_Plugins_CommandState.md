# CommandState Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
Plugins return this class to set the status of a command in the GUI. Its main use is to enable or disable commands.


## Constructors

### CommandState()()()
Constructor

**Syntax:**
```csharp
public CommandState()
```

---

### CommandState
Constructor

**Syntax:**
```csharp
public CommandState(
	bool enabled
)
```

---

## Properties

### IsChecked
Specifies if the command should be checked

**Syntax:**
```csharp
public bool IsChecked { get; set; }
```

---

### IsEnabled
Specifies if the command should be enabled

**Syntax:**
```csharp
public bool IsEnabled { get; set; }
```

---

### IsVisible
Specifies if the command should be visible

**Syntax:**
```csharp
public bool IsVisible { get; set; }
```

---

### OverrideDisplayName
Specifies if the display name for the command should be overridden

**Syntax:**
```csharp
public string OverrideDisplayName { get; set; }
```

---

## Methods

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
