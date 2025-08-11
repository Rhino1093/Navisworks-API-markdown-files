# ApplicationPlugins Class
**Namespace:** Autodesk.Navisworks.Api.ApplicationParts

## Remarks
This class provides access to the collection of plug-ins (loaded and not yet loaded) available in the
  current Navisworks application. An instance of this class is accessed byApplication.Plugins. Application.Plugins NotePlease note that Navisworks Freedom does not provide support for plug-ins.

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

### PluginRecords
Gets collection ofPluginRecordsthat describe the available plugins

**Syntax:**
```csharp
public ReadOnlyCollection<PluginRecord> PluginRecords { get; }
```

**Examples:**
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

---

## Methods

### AddPluginAssembly
Adds another assembly that plugins can be loaded from.
Assembly is loaded using the LoadFrom context and can be used outside the Application root.

**Syntax:**
```csharp
public void AddPluginAssembly(
	string fileName
)
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### ExecuteAddInPlugin
Executes an Addin Plugin whose full name is given by pluginId, passing in the paramaters given.

**Syntax:**
```csharp
public int ExecuteAddInPlugin(
	string pluginId,
	params string[] parameters
)
```

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### FindInterfaces
Returns a collection ofPluginRecordsthat implement a particular interface

**Syntax:**
```csharp
public ReadOnlyCollection<PluginRecord> FindInterfaces(
	string interfaceId
)
```

---

### FindPlugin
Searches for aPluginRecordby Id

**Syntax:**
```csharp
public PluginRecord FindPlugin(
	string pluginId
)
```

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

## Events

### PluginRecordsChanged
Occurs when the collection ofPluginRecordshas changed.

**Syntax:**
```csharp
public static event EventHandler<EventArgs> PluginRecordsChanged
```

---

### PluginRecordsChanging
Occurs when the collection ofPluginRecordsis about to change.

**Syntax:**
```csharp
public static event EventHandler<EventArgs> PluginRecordsChanging
```

---
