# CommandHandlerPluginRecord Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
This class represents a record in the Plugins collection for aCommandHandlerPlugin. CommandHandlerPlugin SeePlug-insandWriting Plug-ins for Navisworksfor more information on creating plug-ins. Plug-ins Writing Plug-ins for Navisworks

## Examples
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public void IteratePlugins()
      {
         StringBuilder plugins = new StringBuilder();

         //iterate the plugins and display a list in a message box
         if (Autodesk.Navisworks.Api.Application.Plugins != null &&
            Autodesk.Navisworks.Api.Application.Plugins.PluginRecords != null)
         {
            foreach (Autodesk.Navisworks.Api.Plugins.PluginRecord pr in
               Autodesk.Navisworks.Api.Application.Plugins.PluginRecords)
            {
               //Append the plugin Information
               plugins.Append("Id = ");
               plugins.Append(pr.Id);
               plugins.Append(", Type = ");
               plugins.Append(pr.GetType().ToString());
               plugins.Append(", DeveloperId = ");
               plugins.Append(pr.DeveloperId);
               plugins.Append(", DisplayName = ");
               plugins.Append(pr.DisplayName);
               plugins.Append(", IsEnabled = ");
               plugins.Append(pr.IsEnabled);
               plugins.Append(", IsLoaded = ");
               plugins.Append(pr.IsLoaded);
               plugins.Append(", Name = ");
               plugins.Append(pr.Name);
               plugins.Append(", PluginOptions = ");
               plugins.Append(pr.PluginOptions.ToString());
               plugins.Append(", ToolTip = ");
               plugins.Append(pr.ToolTip);

               plugins.AppendLine();
            }
            //show the list of plugins
            MessageBox.Show(plugins.ToString());
         }
      }
```

## Properties

### CommandRecords
Commands defined by this plugin

**Syntax:**
```csharp
public ReadOnlyCollection<CommandRecord> CommandRecords { get; }
```

---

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
public CommandHandlerPlugin LoadedPlugin { get; }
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

### RibbonLayoutRecords
Xaml files that define the layout of the RibbonTabs and Commands

**Syntax:**
```csharp
public ReadOnlyCollection<RibbonLayoutRecord> RibbonLayoutRecords { get; }
```

---

### RibbonTabRecords
Ribbon Tabs defined by this plugin

**Syntax:**
```csharp
public ReadOnlyCollection<RibbonTabRecord> RibbonTabRecords { get; }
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

### ToolTipsRecords
ToolTips files that define tooltips for RibbonTabs and Commands

**Syntax:**
```csharp
public ReadOnlyCollection<ToolTipsRecord> ToolTipsRecords { get; }
```

---

## Methods

### CanExecuteCommand
Calls CanExecuteCommand on the plugin

**Syntax:**
```csharp
public CommandState CanExecuteCommand(
	string commandId
)
```

---

### CanExecuteRibbonTab
Calls CanExecuteRibbonTab on the plugin

**Syntax:**
```csharp
public bool CanExecuteRibbonTab(
	string ribbonId
)
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### ExecuteCommand
Calls ExecuteCommand on the plugin

**Syntax:**
```csharp
public int ExecuteCommand(
	string commandId,
	params string[] parameters
)
```

---

### ExtractNameFromId
Helper to extract a name from a Id.

**Syntax:**
```csharp
public string ExtractNameFromId(
	string id
)
```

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
public CommandHandlerPlugin LoadPlugin()
```

---

### MakeIdFromName
Helper to make an Id from a name

**Syntax:**
```csharp
public string MakeIdFromName(
	string name
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ShowCommandHelp
Calls TryShowCommandHelp on the plugin

**Syntax:**
```csharp
public bool ShowCommandHelp(
	string commandId
)
```

---

### ToString
Returns aStringthat represents the currentObject.

---

### TryLoadPlugin
**Syntax:**
```csharp
public CommandHandlerPlugin TryLoadPlugin()
```

---

### TryShowCommandHelp
Calls TryShowCommandHelp on the plugin

**Syntax:**
```csharp
public bool TryShowCommandHelp(
	string commandId
)
```

---
