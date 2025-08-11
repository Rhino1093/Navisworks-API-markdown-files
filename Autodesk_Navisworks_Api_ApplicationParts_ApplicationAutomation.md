# ApplicationAutomation Class
**Namespace:** Autodesk.Navisworks.Api.ApplicationParts

## Remarks
This class provides the same interface asNavisworksApplicationbut within the current Navisworks process. Therefore this class can only be used by plug-ins and
  should never be used directly by an external Automating application. NavisworksApplication Calls made viaNavisworksApplication,
  or command line, when automating eventually call methods on here. NavisworksApplication

## Examples
```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using System.Text;

//Add two new namespaces
using Autodesk.Navisworks.Api;
using Autodesk.Navisworks.Api.Plugins;


namespace ChainPlugin1
{
   [PluginAttribute("ChainPlugin1.ChainPlugin1",             //Plugin name
                 "ADSK",                                       //4 character Developer ID or GUID
                 ToolTip = "Chain Plugins - The first plugin", //The tooltip for the item in the ribbon
                 DisplayName = "Chained - 1")]          //Display name for the Plugin in the Ribbon

   public class ChainPlugins1 : AddInPlugin                        //Derives from AddInPlugin
   {
      public override int Execute(params string[] parameters)
      {
         MessageBox.Show(Autodesk.Navisworks.Api.Application.Gui.MainWindow, "Chain Plugin 1");

         Autodesk.Navisworks.Api.Application.Automation.ExecuteAddInPlugin("ChainPlugin2.ChainPlugin2.ADSK");

         return 0;
      }
   }
}
```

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

### AppendFile
Appends the Navisworks supported file to the currently loaded document

**Syntax:**
```csharp
public void AppendFile(
	string fileName
)
```

---

### CreateCache
Creates a corresponding nwc file for specified file.

**Syntax:**
```csharp
public void CreateCache(
	string fileNameToCache
)
```

---

### DisableProgress
Normal behavior is that Progress is displayed when performing long operations, even during Automated actions.

**Syntax:**
```csharp
public void DisableProgress()
```

---

### EnableProgress
Normal behavior is that Progress is displayed when performing long operations, even during Automated actions.

**Syntax:**
```csharp
public void EnableProgress()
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

### GenerateThumbnail
Generates a Thumbnail Image for this Document, and save it as a PNG image

**Syntax:**
```csharp
public void GenerateThumbnail(
	int width,
	int height,
	string fileName
)
```

---

### GenerateThumbnailByRayTrace
Generates a thumbnail render by ray trace for this Document, and save it as a PNG image

**Syntax:**
```csharp
public void GenerateThumbnailByRayTrace(
	int width,
	int height,
	string fileName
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

### OpenFile
Loads one or more Navisworks supported files

**Syntax:**
```csharp
public void OpenFile(
	string fileName,
	params string[] moreFiles
)
```

---

### Print()()()
Sends the current View to the Printer

**Syntax:**
```csharp
public void Print()
```

---

### Print
Sends the current View to the Printer

**Syntax:**
```csharp
public void Print(
	string printer
)
```

---

### Print
Sends the current View to the Printer

**Syntax:**
```csharp
public void Print(
	string printer,
	string driver
)
```

---

### Print
Sends the current View to the Printer

**Syntax:**
```csharp
public void Print(
	string printer,
	string driver,
	string port
)
```

---

### SaveFile
Save the documents loaded usingOpenFileto a single Navisworks Document

**Syntax:**
```csharp
public void SaveFile(
	string fileName
)
```

---

### ToString
Returns aStringthat represents the currentObject.

---
