# RibbonTabAttribute Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
This Attribute can be applied to aCommandHandlerPlugin. CommandHandlerPlugin The Ribbon is defined inside a xaml file. See the 'CustomRibbon' example for more  information.


## Constructors

### RibbonTabAttribute
Constructor

**Syntax:**
```csharp
public RibbonTabAttribute(
	string name
)
```

---

## Properties

### CallCanExecute
Determines the conditions in which CanExecuteRibbonTab should be called.

**Syntax:**
```csharp
public CallCanExecute CallCanExecute { get; set; }
```

---

### DisplayName
The text to display for this Ribbon tab

**Syntax:**
```csharp
public string DisplayName { get; set; }
```

---

### LoadForCanExecute
Specifies if CanExecuteRibbonTab should cause the Plugin to load

**Syntax:**
```csharp
public bool LoadForCanExecute { get; set; }
```

---

### Name
The name of the Ribbon tab

**Syntax:**
```csharp
public string Name { get; }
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
