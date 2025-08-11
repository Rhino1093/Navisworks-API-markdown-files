# AddInPlugin Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
This class can be used as a base class for adding an executable plugin to Navisworks and optionally the GUI. An attributeAddInPluginAttributesets various properties for the plug-in. AddInPluginAttribute The attributePluginAttributemust be applied as this provides the unique information relating to any plug-in. PluginAttribute SeePlug-insandWriting Plug-ins for Navisworksfor more information on creating plug-ins. Plug-ins Writing Plug-ins for Navisworks NotePlease note that Navisworks Freedom does not provide support for plug-ins.

## Examples
```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using System.Text;

//Add two new namespaces
using Autodesk.Navisworks.Api;
using Autodesk.Navisworks.Api.Plugins;


namespace BasicPlugIn
{
   [PluginAttribute("BasicPlugIn.ABasicPlugin",                   //Plugin name
                    "ADSK",                                       //4 character Developer ID or GUID
                    ToolTip = "BasicPlugIn.ABasicPlugin tool tip",//The tooltip for the item in the ribbon
                    DisplayName = "Hello World Plugin")]          //Display name for the Plugin in the Ribbon

   public class ABasicPlugin : AddInPlugin                        //Derives from AddInPlugin
   {
      public override int Execute(params string[] parameters)
      {
         MessageBox.Show(Autodesk.Navisworks.Api.Application.Gui.MainWindow, "Hello World");
         return 0;
      }
   }
}
```

## Constructors

### AddInPlugin
Default constructor for an AddInPlugin

**Syntax:**
```csharp
protected AddInPlugin()
```

**Examples:**
```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using System.Text;

//Add two new namespaces
using Autodesk.Navisworks.Api;
using Autodesk.Navisworks.Api.Plugins;


namespace BasicPlugIn
{
   [PluginAttribute("BasicPlugIn.ABasicPlugin",                   //Plugin name
                    "ADSK",                                       //4 character Developer ID or GUID
                    ToolTip = "BasicPlugIn.ABasicPlugin tool tip",//The tooltip for the item in the ribbon
                    DisplayName = "Hello World Plugin")]          //Display name for the Plugin in the Ribbon

   public class ABasicPlugin : AddInPlugin                        //Derives from AddInPlugin
   {
      public override int Execute(params string[] parameters)
      {
         MessageBox.Show(Autodesk.Navisworks.Api.Application.Gui.MainWindow, "Hello World");
         return 0;
      }
   }
}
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

### CanExecute
This is called to determine the state of plugin. 
Primarily ifExecutecan be called.

**Syntax:**
```csharp
public virtual CommandState CanExecute()
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Execute
This method is called when the plugin is executed

**Syntax:**
```csharp
public abstract int Execute(
	params string[] parameters
)
```

**Examples:**
```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using System.Text;

//Add two new namespaces
using Autodesk.Navisworks.Api;
using Autodesk.Navisworks.Api.Plugins;


namespace BasicPlugIn
{
   [PluginAttribute("BasicPlugIn.ABasicPlugin",                   //Plugin name
                    "ADSK",                                       //4 character Developer ID or GUID
                    ToolTip = "BasicPlugIn.ABasicPlugin tool tip",//The tooltip for the item in the ribbon
                    DisplayName = "Hello World Plugin")]          //Display name for the Plugin in the Ribbon

   public class ABasicPlugin : AddInPlugin                        //Derives from AddInPlugin
   {
      public override int Execute(params string[] parameters)
      {
         MessageBox.Show(Autodesk.Navisworks.Api.Application.Gui.MainWindow, "Hello World");
         return 0;
      }
   }
}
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

### TryShowHelp
Called to tell the plugin to display help

**Syntax:**
```csharp
public virtual bool TryShowHelp()
```

---
