# CommandAttribute Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
This Attribute can be applied toCommandHandlerPlugin. CommandHandlerPlugin Used to add a Command into the system. See the 'CustomRibbon' example for more  information.


## Constructors

### CommandAttribute
Constructor

**Syntax:**
```csharp
public CommandAttribute(
	string name
)
```

---

## Properties

### CallCanExecute
Determines the conditions in which CanExecuteCommand should be called.

**Syntax:**
```csharp
public CallCanExecute CallCanExecute { get; set; }
```

---

### CanToggle
Specifies if the command can toggle

**Syntax:**
```csharp
public bool CanToggle { get; set; }
```

---

### DisplayName
The text to display for this command

**Syntax:**
```csharp
public string DisplayName { get; set; }
```

---

### ExtendedToolTip
The Extended Tooltip to display for this command

**Syntax:**
```csharp
public string ExtendedToolTip { get; set; }
```

---

### Icon
The 16x16 icon to display for this command

**Syntax:**
```csharp
public string Icon { get; set; }
```

---

### LargeIcon
The 32x32 icon to display for this command

**Syntax:**
```csharp
public string LargeIcon { get; set; }
```

---

### LoadForCanExecute
Specifies if CanExecuteCommand should cause the Plugin to load

**Syntax:**
```csharp
public bool LoadForCanExecute { get; set; }
```

---

### Name
The name of the command

**Syntax:**
```csharp
public string Name { get; }
```

---

### Shortcut
Specifies the keyboard shortcut for the command.

**Syntax:**
```csharp
public string Shortcut { get; set; }
```

---

### ShortcutWindowTypes
The Ids of the windows for which the shortcut is valid. 
Multiple Ids can be specified by separating with ";".
If Ids are specified the shortcut should be valid in all contexts.

**Syntax:**
```csharp
public string ShortcutWindowTypes { get; set; }
```

---

### ToolTip
The Tooltip to display for this command

**Syntax:**
```csharp
public string ToolTip { get; set; }
```

---

### TypeId
When implemented in a derived class, gets a unique identifier for thisAttribute.

---

## Methods

### Equals
Returns a value that indicates whether this instance is equal to a specified object.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetHashCode
Returns the hash code for this instance.

---

### GetType
Gets theTypeof the current instance.

---

### IsDefaultAttribute
When overridden in a derived class, indicates whether the value of this instance is the default value for the derived class.

---

### Match
When overridden in a derived class, returns a value that indicates whether this instance equals a specified object.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
Returns aStringthat represents the currentObject.

---

## Explicit Interface Implementation

### _Attribute..::..GetIDsOfNames
---

### _Attribute..::..GetTypeInfo
---

### _Attribute..::..GetTypeInfoCount
---

### _Attribute..::..Invoke
---
