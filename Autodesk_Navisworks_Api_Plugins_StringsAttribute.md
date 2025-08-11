# StringsAttribute Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
This attribute can be applied toPluginderived classes");
to identify the .name file used for localization. Plugin For more information on this attribute see'Localisation'in the");'Developer guide'. 'Localisation' 'Developer guide'


## Constructors

### StringsAttribute
Attribute causes a string localization file to be loaded for a particular plug-in.

**Syntax:**
```csharp
public StringsAttribute(
	string fileName
)
```

---

## Properties

### FileName
The filename containing the strings.

**Syntax:**
```csharp
public string FileName { get; }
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
