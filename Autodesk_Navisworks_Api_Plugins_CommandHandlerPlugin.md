# CommandHandlerPlugin Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
This plugin is used to add multiple command handlers and ribbons to the system. The handlers can be invoked directly
  by an API user or by use of the Ribbons. Custom Attributes are used  to add the commands and ribbons.
  See the 'CustomRibbon' example for more  information. NotePlease note that Navisworks Freedom does not provide support for plug-ins.


## Constructors

### CommandHandlerPlugin
Default constructor for a CommandHandlerPlugin

**Syntax:**
```csharp
protected CommandHandlerPlugin()
```

---

## Properties

### DeveloperId
The 4 character ADN developer code or a GUID. The combination of this andNameshould make the plugin unique

**Syntax:**
```csharp
public string DeveloperId { get; }
```

---

### Id
The full identifier for the plugin. This is formed asName.DeveloperId

**Syntax:**
```csharp
public string Id { get; }
```

---

### Name
The name of the Plugin. The combination of this andDeveloperIdshould make the plugin unique

**Syntax:**
```csharp
public string Name { get; }
```

---

### PluginRecord
The PluginRecord that provides access to the attribute defined properties for this plugin.

**Syntax:**
```csharp
public PluginRecord PluginRecord { get; }
```

---

## Methods

### CanExecuteCommand
Called to determine if a command can be executed

**Syntax:**
```csharp
public virtual CommandState CanExecuteCommand(
	string name
)
```

---

### CanExecuteRibbonTab
Called to determine if a ribbon tab can be executed

**Syntax:**
```csharp
public virtual bool CanExecuteRibbonTab(
	string name
)
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### ExecuteCommand
Called when a command is executed

**Syntax:**
```csharp
public abstract int ExecuteCommand(
	string name,
	params string[] parameters
)
```

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetString
Looks up a localizable string that is specific to this plugin

**Syntax:**
```csharp
public string GetString(
	string name
)
```

---

### GetStringSafe
Looks up a localizable string that is specific to this plugin

**Syntax:**
```csharp
public string GetStringSafe(
	string name
)
```

---

### GetType
Gets theTypeof the current instance.

---

### IsSelfEnabled
Called once to determines if the plugin is enabled.
Only called if PluginRecord.SupportsIsSelfEnabled is true

**Syntax:**
```csharp
protected virtual bool IsSelfEnabled()
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### OnLoaded
Called once immediately after the plugin has been loaded (created).
Plugins are loaded on demand so this may be some time after application startup.
Default implementation does nothing.
This is a good place to subscribe to API events.

**Syntax:**
```csharp
protected virtual void OnLoaded()
```

---

### OnUnloading
Called once just before the plugin is unloaded. If the plugin implementsIDisposable, then
Dispose will be called immediately after the plugin is unloaded.
Plugins are typically unloaded at application shutdown or when the end user has disabled a plugin.
Default implementation does nothing.
This is a good place to unsubscribe from API events.

**Syntax:**
```csharp
protected virtual void OnUnloading()
```

---

### ToString
Returns aStringthat represents the currentObject.

---

### TryGetString
Looks up a localizable string that is specific to this plugin

**Syntax:**
```csharp
public string TryGetString(
	string name
)
```

---

### TryShowCommandHelp
Called to tell the plugin to display help

**Syntax:**
```csharp
public virtual bool TryShowCommandHelp(
	string name
)
```

---
