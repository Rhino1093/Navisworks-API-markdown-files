# DockPanePluginAttribute Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
In conjunction withDockPanePluginbeing used as a base class for adding a dockable pane to the Navisworks GUI, this attribute sets
  various properties for the pane. If this is omitted then defaults are provided. DockPanePlugin The attributePluginAttributemust be applied to theDockPanePluginderived class as this provides the unique information relating to any plug-in. PluginAttribute DockPanePlugin SeePlug-insandWriting Plug-ins for Navisworksfor more information on creating plug-ins. Plug-ins Writing Plug-ins for Navisworks NotePlease note that Navisworks Freedom does not provide support for plug-ins.

## Examples
```csharp
using System.Windows.Forms;
using Autodesk.Navisworks.Api.Plugins;

namespace BasicDockPanePlugin
{
   [Plugin("BasicDockPanePlugin.BasicDockPanePlugin", "ADSK",
      DisplayName = "BasicDockPanePlugin",
      ToolTip = "Basic Docking Pane Plugin")]
   [DockPanePlugin(100, 300)]
   [Strings("BasicDockPanePlugin.ADSK.name")] //name of the Localisation file
   public class BasicDockPanePlugin : DockPanePlugin
   {

      public override Control CreateControlPane()
      {
         //create the control that will be used to display in the pane
         HelloWorldControl control = new HelloWorldControl();

         control.Dock = DockStyle.Fill;

         //localisation
         control.Text = this.TryGetString("HelloWorldText");

         //create the control
         control.CreateControl();

         return control;
      }

      public override void DestroyControlPane(Control pane)
      {
         pane.Dispose();
      }
   }
}
```

## Constructors

### DockPanePluginAttribute
Constructor DockPanePluginAttribute, takes a pair of values that specify the prefered size for the pane. Default values are:MinimumWidth=0,MinimumHeight=0,AutoScroll=true,FixedSize=true.

**Syntax:**
```csharp
public DockPanePluginAttribute(
	int preferredWidth,
	int preferredHeight
)
```

---

## Properties

### AutoScroll
Determines if scroll bars should appear when the pane gets bellow it's minimum size

**Syntax:**
```csharp
public bool AutoScroll { get; set; }
```

**Examples:**
```csharp
using System;
using System.Runtime.InteropServices;
using System.Windows.Forms;
using AppInfo.Control;
using Autodesk.Navisworks.Api.Plugins;

namespace AppInfoDockPane
{
   [Plugin("AppInfo.AppInfoDockPane",                   //Plugin name
                    "ADSK",                              //4 character Developer ID or GUID
                    ToolTip = "Application Information", //The tooltip for the item in the ribbon
                    DisplayName = "AppInfo")]            //Display name for the Plugin in the Ribbon

   [DockPanePlugin(755, 575,     //the preferred sizes
      FixedSize = false,           //(Optional) Can the DockPane can grow and shrink
      AutoScroll = true,           //(Optional) Controls the showing and hiding of the scrollbars
      MinimumWidth = 585,          //(Optional) The minimum Width of the Dock Pane
      MinimumHeight = 280          //(Optional) The minimum Height of the Dock Pane
      )]
   public class AppInfoDockPane : DockPanePlugin
   {
      public override Control CreateControlPane()
      {
         AppInfoControl control = new AppInfoControl();
         control.Dock = DockStyle.Fill;

         control.CreateControl();

         return control;
      }

      public override void DestroyControlPane(Control pane)
      {
         AppInfoControl control = pane as AppInfoControl;
         if (control != null)
         {
            control.CleanUp();
            control.Dispose();
         }
      }
   }
}
```

---

### FixedSize
Determines if the pane should be resizable

**Syntax:**
```csharp
public bool FixedSize { get; set; }
```

**Examples:**
```csharp
using System;
using System.Runtime.InteropServices;
using System.Windows.Forms;
using AppInfo.Control;
using Autodesk.Navisworks.Api.Plugins;

namespace AppInfoDockPane
{
   [Plugin("AppInfo.AppInfoDockPane",                   //Plugin name
                    "ADSK",                              //4 character Developer ID or GUID
                    ToolTip = "Application Information", //The tooltip for the item in the ribbon
                    DisplayName = "AppInfo")]            //Display name for the Plugin in the Ribbon

   [DockPanePlugin(755, 575,     //the preferred sizes
      FixedSize = false,           //(Optional) Can the DockPane can grow and shrink
      AutoScroll = true,           //(Optional) Controls the showing and hiding of the scrollbars
      MinimumWidth = 585,          //(Optional) The minimum Width of the Dock Pane
      MinimumHeight = 280          //(Optional) The minimum Height of the Dock Pane
      )]
   public class AppInfoDockPane : DockPanePlugin
   {
      public override Control CreateControlPane()
      {
         AppInfoControl control = new AppInfoControl();
         control.Dock = DockStyle.Fill;

         control.CreateControl();

         return control;
      }

      public override void DestroyControlPane(Control pane)
      {
         AppInfoControl control = pane as AppInfoControl;
         if (control != null)
         {
            control.CleanUp();
            control.Dispose();
         }
      }
   }
}
```

---

### MinimumHeight
Minimum height of pane, 0 means no preference

**Syntax:**
```csharp
public int MinimumHeight { get; set; }
```

**Examples:**
```csharp
using System;
using System.Runtime.InteropServices;
using System.Windows.Forms;
using AppInfo.Control;
using Autodesk.Navisworks.Api.Plugins;

namespace AppInfoDockPane
{
   [Plugin("AppInfo.AppInfoDockPane",                   //Plugin name
                    "ADSK",                              //4 character Developer ID or GUID
                    ToolTip = "Application Information", //The tooltip for the item in the ribbon
                    DisplayName = "AppInfo")]            //Display name for the Plugin in the Ribbon

   [DockPanePlugin(755, 575,     //the preferred sizes
      FixedSize = false,           //(Optional) Can the DockPane can grow and shrink
      AutoScroll = true,           //(Optional) Controls the showing and hiding of the scrollbars
      MinimumWidth = 585,          //(Optional) The minimum Width of the Dock Pane
      MinimumHeight = 280          //(Optional) The minimum Height of the Dock Pane
      )]
   public class AppInfoDockPane : DockPanePlugin
   {
      public override Control CreateControlPane()
      {
         AppInfoControl control = new AppInfoControl();
         control.Dock = DockStyle.Fill;

         control.CreateControl();

         return control;
      }

      public override void DestroyControlPane(Control pane)
      {
         AppInfoControl control = pane as AppInfoControl;
         if (control != null)
         {
            control.CleanUp();
            control.Dispose();
         }
      }
   }
}
```

---

### MinimumWidth
Minimum width of pane, 0 means no preference

**Syntax:**
```csharp
public int MinimumWidth { get; set; }
```

**Examples:**
```csharp
using System;
using System.Runtime.InteropServices;
using System.Windows.Forms;
using AppInfo.Control;
using Autodesk.Navisworks.Api.Plugins;

namespace AppInfoDockPane
{
   [Plugin("AppInfo.AppInfoDockPane",                   //Plugin name
                    "ADSK",                              //4 character Developer ID or GUID
                    ToolTip = "Application Information", //The tooltip for the item in the ribbon
                    DisplayName = "AppInfo")]            //Display name for the Plugin in the Ribbon

   [DockPanePlugin(755, 575,     //the preferred sizes
      FixedSize = false,           //(Optional) Can the DockPane can grow and shrink
      AutoScroll = true,           //(Optional) Controls the showing and hiding of the scrollbars
      MinimumWidth = 585,          //(Optional) The minimum Width of the Dock Pane
      MinimumHeight = 280          //(Optional) The minimum Height of the Dock Pane
      )]
   public class AppInfoDockPane : DockPanePlugin
   {
      public override Control CreateControlPane()
      {
         AppInfoControl control = new AppInfoControl();
         control.Dock = DockStyle.Fill;

         control.CreateControl();

         return control;
      }

      public override void DestroyControlPane(Control pane)
      {
         AppInfoControl control = pane as AppInfoControl;
         if (control != null)
         {
            control.CleanUp();
            control.Dispose();
         }
      }
   }
}
```

---

### PreferredHeight
Preferred height of pane, 0 means no preference

**Syntax:**
```csharp
public int PreferredHeight { get; }
```

**Examples:**
```csharp
using System.Windows.Forms;
using Autodesk.Navisworks.Api.Plugins;

namespace BasicDockPanePlugin
{
   [Plugin("BasicDockPanePlugin.BasicDockPanePlugin", "ADSK",
      DisplayName = "BasicDockPanePlugin",
      ToolTip = "Basic Docking Pane Plugin")]
   [DockPanePlugin(100, 300)]
   [Strings("BasicDockPanePlugin.ADSK.name")] //name of the Localisation file
   public class BasicDockPanePlugin : DockPanePlugin
   {

      public override Control CreateControlPane()
      {
         //create the control that will be used to display in the pane
         HelloWorldControl control = new HelloWorldControl();

         control.Dock = DockStyle.Fill;

         //localisation
         control.Text = this.TryGetString("HelloWorldText");

         //create the control
         control.CreateControl();

         return control;
      }

      public override void DestroyControlPane(Control pane)
      {
         pane.Dispose();
      }
   }
}
```

---

### PreferredWidth
Preferred width of pane, 0 means no preference

**Syntax:**
```csharp
public int PreferredWidth { get; }
```

**Examples:**
```csharp
using System.Windows.Forms;
using Autodesk.Navisworks.Api.Plugins;

namespace BasicDockPanePlugin
{
   [Plugin("BasicDockPanePlugin.BasicDockPanePlugin", "ADSK",
      DisplayName = "BasicDockPanePlugin",
      ToolTip = "Basic Docking Pane Plugin")]
   [DockPanePlugin(100, 300)]
   [Strings("BasicDockPanePlugin.ADSK.name")] //name of the Localisation file
   public class BasicDockPanePlugin : DockPanePlugin
   {

      public override Control CreateControlPane()
      {
         //create the control that will be used to display in the pane
         HelloWorldControl control = new HelloWorldControl();

         control.Dock = DockStyle.Fill;

         //localisation
         control.Text = this.TryGetString("HelloWorldText");

         //create the control
         control.CreateControl();

         return control;
      }

      public override void DestroyControlPane(Control pane)
      {
         pane.Dispose();
      }
   }
}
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
