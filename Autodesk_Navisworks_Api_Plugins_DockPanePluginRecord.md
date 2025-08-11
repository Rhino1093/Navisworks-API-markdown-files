# DockPanePluginRecord Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
This is a record in the Plugins collection of aDockPanePlugin. DockPanePlugin As with all plugin records this class is derived fromPluginRecord. Instances of this class will appear in theApplication.Plugins.PluginRecordscollection
  whenever aDockPanePluginis available. PluginRecord Application.Plugins.PluginRecords DockPanePlugin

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

### AutoScroll
Determines if scroll bars should appear when the pane gets bellow it's minimum size

**Syntax:**
```csharp
public bool AutoScroll { get; }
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

### FixedSize
Determines if the pane should be resizable

**Syntax:**
```csharp
public bool FixedSize { get; }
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
public DockPanePlugin LoadedPlugin { get; }
```

---

### MinimumHeight
Minimum height of pane, 0 means no preference

**Syntax:**
```csharp
public int MinimumHeight { get; }
```

---

### MinimumWidth
Minimum width of pane, 0 means no preference

**Syntax:**
```csharp
public int MinimumWidth { get; }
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

### PreferredHeight
Preferred height of pane, 0 means no preference

**Syntax:**
```csharp
public int PreferredHeight { get; }
```

---

### PreferredWidth
Preferred width of pane, 0 means no preference

**Syntax:**
```csharp
public int PreferredWidth { get; }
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
public DockPanePlugin LoadPlugin()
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
public DockPanePlugin TryLoadPlugin()
```

---
