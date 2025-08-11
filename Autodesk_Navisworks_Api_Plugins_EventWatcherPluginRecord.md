# EventWatcherPluginRecord Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
This class represents a record in the Plugins collection for aEventWatcherPlugin. EventWatcherPlugin SeePlug-insandWriting Plug-ins for Navisworksfor more information on creating plug-ins. Plug-ins Writing Plug-ins for Navisworks


## Properties

### DeveloperId
Gets the 4 character ADN developer code or a GUID. The combination of this andNameshould make the plugin unique

**Syntax:**
```csharp
public string DeveloperId { get; }
```

---

### DisplayName
Text to display in the Navisworks GUI.

**Syntax:**
```csharp
public string DisplayName { get; }
```

---

### ExtendedToolTip
Extended Tooltip to display when the Plugin is highlighted in the Navisworks GUI

**Syntax:**
```csharp
public string ExtendedToolTip { get; }
```

---

### HasAttemptedCreate
Determines if an attempt has been made to create the Plugin.

**Syntax:**
```csharp
public bool HasAttemptedCreate { get; }
```

---

### HasFailedCreate
Determines if an attempt has been made to create the plugin, and it has failed.

**Syntax:**
```csharp
public bool HasFailedCreate { get; }
```

---

### HasFailedIsSelfEnabled
WhereSupportsIsSelfEnabledis true then the plugin 
will be created early andIsSelfEnabledwill be called to determine the result. 
Will return false if the plugin could not be created to make the call.

**Syntax:**
```csharp
public bool HasFailedIsSelfEnabled { get; }
```

---

### Id
The full identifier for the plugin. This is formed asName.DeveloperId

**Syntax:**
```csharp
public string Id { get; }
```

---

### InterfaceRecords
Returns a collection ofInterfaceRecordsthat declare which interfaces we support

**Syntax:**
```csharp
public ReadOnlyCollection<InterfaceRecord> InterfaceRecords { get; }
```

---

### IsEnabled
Gets whether the Plugin is currently enabled for use or not.

**Syntax:**
```csharp
public bool IsEnabled { get; }
```

---

### IsLoaded
Gets whether the Plugin is currently loaded

**Syntax:**
```csharp
public bool IsLoaded { get; }
```

---

### LoadedPlugin
**Syntax:**
```csharp
public EventWatcherPlugin LoadedPlugin { get; }
```

---

### Name
Gets the name of the Plugin. The combination of this andDeveloperIdshould make the plugin unique

**Syntax:**
```csharp
public string Name { get; }
```

---

### PluginOptions
Gets flags for how plugins run

**Syntax:**
```csharp
public PluginOptions PluginOptions { get; }
```

---

### SupportsIsSelfEnabled
Determines ifIsSelfEnabledwill be called.

**Syntax:**
```csharp
public bool SupportsIsSelfEnabled { get; }
```

---

### ToolTip
Tooltip to display when the Plugin is highlighted in the Navisworks GUI

**Syntax:**
```csharp
public string ToolTip { get; }
```

---

## Methods

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### FindInterfaceRecord
Finds anInterfaceRecord

**Syntax:**
```csharp
public InterfaceRecord FindInterfaceRecord(
	string interfaceId
)
```

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetType
Gets theTypeof the current instance.

---

### LoadPlugin
**Syntax:**
```csharp
public EventWatcherPlugin LoadPlugin()
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
Returns aStringthat represents the currentObject.

---

### TryLoadPlugin
**Syntax:**
```csharp
public EventWatcherPlugin TryLoadPlugin()
```

---
