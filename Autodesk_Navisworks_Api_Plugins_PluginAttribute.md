# PluginAttribute Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
This attribute should be applied to all plugins.
 It provides the unique identity information for the plugin. NotePlease note that Navisworks Freedom does not provide support for plug-ins.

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

### PluginAttribute
The standard attribute constructor which must be applied to all plug-ins.
The combination ofNameandDeveloperIdshould make the plugin unique

**Syntax:**
```csharp
public PluginAttribute(
	string name,
	string developerId
)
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

### DisplayName
Text to display in the Navisworks GUI

**Syntax:**
```csharp
public string DisplayName { get; set; }
```

---

### ExtendedToolTip
The extended tooltip to display when the Plugin is highlighted in the Navisworks GUI

**Syntax:**
```csharp
public string ExtendedToolTip { get; set; }
```

---

### Name
The name of the Plugin. The combination of this andDeveloperIdshould make the plugin unique

**Syntax:**
```csharp
public string Name { get; }
```

---

### Options
Options that modify how a plugin behaves

**Syntax:**
```csharp
public PluginOptions Options { get; set; }
```

---

### SupportsIsSelfEnabled
Determines if Plugin.IsSelfEnabled will be called.

**Syntax:**
```csharp
public bool SupportsIsSelfEnabled { get; set; }
```

---

### ToolTip
The tooltip to display when the Plugin is highlighted in the Navisworks GUI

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
