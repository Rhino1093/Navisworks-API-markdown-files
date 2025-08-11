# DockPanePlugin Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
This class can be used as a base class for adding a dockable pane to the Navisworks GUI. An attributeDockPanePluginAttributesets various properties for the pane, however if this is omitted then defaults are provided. DockPanePluginAttribute The attributePluginAttributemust be applied as this provides the unique information relating to any plug-in. PluginAttribute SeePlug-insandWriting Plug-ins for Navisworksfor more information on creating plug-ins. Plug-ins Writing Plug-ins for Navisworks NotePlease note that Navisworks Freedom does not provide support for plug-ins.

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

### DockPanePlugin
Default constructor for a DockPanePlugin

**Syntax:**
```csharp
protected DockPanePlugin()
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

### Visible
The visibility of the pane

**Syntax:**
```csharp
public bool Visible { get; set; }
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

## Methods

### ActivatePane
Activates the pane (i.e. makes it the window with keyboard focus), also making it
visible first, if necessary.

**Syntax:**
```csharp
public void ActivatePane()
```

---

### CreateControlPane
Called to tell the plugin to create it's pane. The pane will be resized as specified by theDockPanePluginAttribute.
Should be overriden in conjunction withDestroyControlPane.

**Syntax:**
```csharp
public virtual Control CreateControlPane()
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

### CreateHWndPane
Called to tell the plugin to create it's pane. The pane will be resized as specified by theDockPanePluginAttribute.
Should be overriden in conjunction withDestroyHWndPane.

**Syntax:**
```csharp
public virtual IWin32Window CreateHWndPane(
	IWin32Window parent
)
```

---

### DestroyControlPane
Called to tell the plugin to destroy it's pane
Should be overriden in conjunction withCreateControlPane.

**Syntax:**
```csharp
public virtual void DestroyControlPane(
	Control pane
)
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

### DestroyHWndPane
Called to tell the plugin to destroy it's pane.
Should be overriden in conjunction withCreateHWndPane.

**Syntax:**
```csharp
public virtual void DestroyHWndPane(
	IWin32Window pane
)
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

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

### OnActivePaneChanged
Called when the active pane changes

**Syntax:**
```csharp
public virtual void OnActivePaneChanged(
	bool isActive
)
```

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

### OnVisibleChanged
Called when the visibility of the pane changes

**Syntax:**
```csharp
public virtual void OnVisibleChanged()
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

### TryShowHelpAtScreenPoint
Called to tell the plugin to display help at a screen point

**Syntax:**
```csharp
public virtual bool TryShowHelpAtScreenPoint(
	int x,
	int y
)
```

---

### TryShowHelpForHighlight
Called to tell the plugin to display help for highlight

**Syntax:**
```csharp
public virtual bool TryShowHelpForHighlight()
```

---
