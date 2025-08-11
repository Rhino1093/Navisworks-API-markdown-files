# NavisworksApplication Class
**Namespace:** Autodesk.Navisworks.Api.Automation

## Remarks
This class provides the same interface asApplicationAutomationbut via Automation. ApplicationAutomation Calls made via this class eventually call methods onApplicationAutomation. ApplicationAutomation

## Examples
```csharp
Autodesk.Navisworks.Api.Automation.NavisworksApplication automationApplication = null;
try
{
   //Get Current Working directory
   string workingDir = System.IO.Directory.GetCurrentDirectory().TrimEnd('\\');

   //create NavisworksApplication automation object
   automationApplication =
      new Autodesk.Navisworks.Api.Automation.NavisworksApplication();

   //disable progress whilst we do this procedure
   automationApplication.DisableProgress();

   //Open two AutoCAD files
   automationApplication.OpenFile(workingDir + "\\hello.dwg", workingDir + "\\world.dwg");

   //Save the combination into a Navisworks file
   automationApplication.SaveFile(workingDir + "\\hello_world.nwd");

   //Re-enable progress
   automationApplication.EnableProgress();
}
catch (Autodesk.Navisworks.Api.Automation.AutomationException e)
{
   //An error occurred, display it to the user
   System.Windows.Forms.MessageBox.Show("Error: " + e.Message);
}
catch (Autodesk.Navisworks.Api.Automation.AutomationDocumentFileException e)
{
   //An error occurred, display it to the user
   System.Windows.Forms.MessageBox.Show("Error: " + e.Message);
}
finally
{
   if (automationApplication != null)
   {
      automationApplication.Dispose();
      automationApplication = null;
   }
}
```

## Constructors

### NavisworksApplication
Attempts to start up an instance of Navisworks. This will not make it visible.

**Syntax:**
```csharp
public NavisworksApplication()
```

---

## Properties

### Visible
Controls whether the Navisworks application GUI is visible

**Syntax:**
```csharp
public bool Visible { get; set; }
```

---

## Methods

### AddPluginAssembly
Adds another assembly that plugins can be loaded from.
Assembly is loaded using the LoadFrom context and can be outside the Application root.

**Syntax:**
```csharp
public void AddPluginAssembly(
	string fileName
)
```

---

### AppendFile
Appends a Navisworks supported files to the currently loaded file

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
 Calling this method changes behaviour such that Progress is not displayed in such cirmumstances.

**Syntax:**
```csharp
public void DisableProgress()
```

**Examples:**
```csharp
Autodesk.Navisworks.Api.Automation.NavisworksApplication automationApplication = null;
try
{
   //Get Current Working directory
   string workingDir = System.IO.Directory.GetCurrentDirectory().TrimEnd('\\');

   //create NavisworksApplication automation object
   automationApplication =
      new Autodesk.Navisworks.Api.Automation.NavisworksApplication();

   //disable progress whilst we do this procedure
   automationApplication.DisableProgress();

   //Open two AutoCAD files
   automationApplication.OpenFile(workingDir + "\\hello.dwg", workingDir + "\\world.dwg");

   //Save the combination into a Navisworks file
   automationApplication.SaveFile(workingDir + "\\hello_world.nwd");

   //Re-enable progress
   automationApplication.EnableProgress();
}
catch (Autodesk.Navisworks.Api.Automation.AutomationException e)
{
   //An error occurred, display it to the user
   System.Windows.Forms.MessageBox.Show("Error: " + e.Message);
}
catch (Autodesk.Navisworks.Api.Automation.AutomationDocumentFileException e)
{
   //An error occurred, display it to the user
   System.Windows.Forms.MessageBox.Show("Error: " + e.Message);
}
finally
{
   if (automationApplication != null)
   {
      automationApplication.Dispose();
      automationApplication = null;
   }
}
```

---

### Dispose()()()
**Syntax:**
```csharp
public void Dispose()
```

---

### Dispose
**Syntax:**
```csharp
[HandleProcessCorruptedStateExceptionsAttribute]
protected virtual void Dispose(
	bool A_0
)
```

---

### EnableProgress
Normal behavior is that Progress is displayed when performing long operations, even during Automated actions.
This may have been overriden by usingDisableProgress,
If so then calling this method will reinstate normal behavior.

**Syntax:**
```csharp
public void EnableProgress()
```

**Examples:**
```csharp
Autodesk.Navisworks.Api.Automation.NavisworksApplication automationApplication = null;
try
{
   //Get Current Working directory
   string workingDir = System.IO.Directory.GetCurrentDirectory().TrimEnd('\\');

   //create NavisworksApplication automation object
   automationApplication =
      new Autodesk.Navisworks.Api.Automation.NavisworksApplication();

   //disable progress whilst we do this procedure
   automationApplication.DisableProgress();

   //Open two AutoCAD files
   automationApplication.OpenFile(workingDir + "\\hello.dwg", workingDir + "\\world.dwg");

   //Save the combination into a Navisworks file
   automationApplication.SaveFile(workingDir + "\\hello_world.nwd");

   //Re-enable progress
   automationApplication.EnableProgress();
}
catch (Autodesk.Navisworks.Api.Automation.AutomationException e)
{
   //An error occurred, display it to the user
   System.Windows.Forms.MessageBox.Show("Error: " + e.Message);
}
catch (Autodesk.Navisworks.Api.Automation.AutomationDocumentFileException e)
{
   //An error occurred, display it to the user
   System.Windows.Forms.MessageBox.Show("Error: " + e.Message);
}
finally
{
   if (automationApplication != null)
   {
      automationApplication.Dispose();
      automationApplication = null;
   }
}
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

application.ExecutePlugin("BasicPlugIn.ABasicPlugin.ADSK");
```

---

### Finalize
**Syntax:**
```csharp
protected override void Finalize()
```

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetRunningInstance
Gets hold of currently running instance of the Application.

**Syntax:**
```csharp
public static NavisworksApplication GetRunningInstance()
```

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

**Examples:**
```csharp
Autodesk.Navisworks.Api.Automation.NavisworksApplication automationApplication = null;
try
{
   //Get Current Working directory
   string workingDir = System.IO.Directory.GetCurrentDirectory().TrimEnd('\\');

   //create NavisworksApplication automation object
   automationApplication =
      new Autodesk.Navisworks.Api.Automation.NavisworksApplication();

   //disable progress whilst we do this procedure
   automationApplication.DisableProgress();

   //Open two AutoCAD files
   automationApplication.OpenFile(workingDir + "\\hello.dwg", workingDir + "\\world.dwg");

   //Save the combination into a Navisworks file
   automationApplication.SaveFile(workingDir + "\\hello_world.nwd");

   //Re-enable progress
   automationApplication.EnableProgress();
}
catch (Autodesk.Navisworks.Api.Automation.AutomationException e)
{
   //An error occurred, display it to the user
   System.Windows.Forms.MessageBox.Show("Error: " + e.Message);
}
catch (Autodesk.Navisworks.Api.Automation.AutomationDocumentFileException e)
{
   //An error occurred, display it to the user
   System.Windows.Forms.MessageBox.Show("Error: " + e.Message);
}
finally
{
   if (automationApplication != null)
   {
      automationApplication.Dispose();
      automationApplication = null;
   }
}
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

**Examples:**
```csharp
Autodesk.Navisworks.Api.Automation.NavisworksApplication automationApplication = null;
try
{
   //Get Current Working directory
   string workingDir = System.IO.Directory.GetCurrentDirectory().TrimEnd('\\');

   //create NavisworksApplication automation object
   automationApplication =
      new Autodesk.Navisworks.Api.Automation.NavisworksApplication();

   //disable progress whilst we do this procedure
   automationApplication.DisableProgress();

   //Open two AutoCAD files
   automationApplication.OpenFile(workingDir + "\\hello.dwg", workingDir + "\\world.dwg");

   //Save the combination into a Navisworks file
   automationApplication.SaveFile(workingDir + "\\hello_world.nwd");

   //Re-enable progress
   automationApplication.EnableProgress();
}
catch (Autodesk.Navisworks.Api.Automation.AutomationException e)
{
   //An error occurred, display it to the user
   System.Windows.Forms.MessageBox.Show("Error: " + e.Message);
}
catch (Autodesk.Navisworks.Api.Automation.AutomationDocumentFileException e)
{
   //An error occurred, display it to the user
   System.Windows.Forms.MessageBox.Show("Error: " + e.Message);
}
finally
{
   if (automationApplication != null)
   {
      automationApplication.Dispose();
      automationApplication = null;
   }
}
```

---

### StayOpen
Normal behaviour is that the instance of Navisworks closes when the NavisworksApplication is Disposed or Finalized.

**Syntax:**
```csharp
public void StayOpen()
```

---

### ToString
Returns aStringthat represents the currentObject.

---

### TryGetRunningInstance
Gets hold of currently running instance of the Application.

**Syntax:**
```csharp
public static NavisworksApplication TryGetRunningInstance()
```

---
