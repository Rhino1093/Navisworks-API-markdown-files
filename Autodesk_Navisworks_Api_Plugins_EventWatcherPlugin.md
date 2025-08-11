# EventWatcherPlugin Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
Many advanced GUI addins need to subscribe to events in the Navisworks API.
  The existing plugins are designed specifically so that they are loaded as late as possible.
  An EventWatcherPlugin is the one type of plugin that is always loaded and activated
  as soon as possible and which will remain active for the duration of the session. The EventWatcherPlugin offers no extra methods or functionality beyond those already present
  on the Plugin base type. A typical implementation will subscribe to some API events inOnLoadedand unsubscribe inOnUnloading. OnLoaded OnUnloading NotePlease note that Navisworks Freedom does not provide support for plug-ins.

## Examples
```csharp
using System.Windows.Forms;
using Autodesk.Navisworks.Api;
using Autodesk.Navisworks.Api.Plugins;

namespace EventWatcher
{
   [Plugin("EventWatcher", "ADSK",
      DisplayName = "Event Watcher")]
   public class EventWatcher : EventWatcherPlugin
   {
      public override void OnLoaded()
      {
         //The plugin will be loaded as soon as is possible in the GUI
         Autodesk.Navisworks.Api.Application.GuiCreated += Application_GuiCreated;
         Autodesk.Navisworks.Api.Application.GuiDestroying += Application_GuiDestroying;
      }

      public override void OnUnloading()
      {
         //The plugin is unloaded at the end of the Navisworks session
         Autodesk.Navisworks.Api.Application.GuiCreated -= Application_GuiCreated;
         Autodesk.Navisworks.Api.Application.GuiDestroying -= Application_GuiDestroying;
      }

      /// <summary>
      /// simple event handler for Application.GuiCreated
      /// </summary>
      /// <param name="sender"></param>
      /// <param name="e"></param>
      void Application_GuiCreated(object sender, System.EventArgs e)
      {
         MessageBox.Show("The Gui has been created");
      }

      /// <summary>
      /// simple event handler for Application.GuiDestroying
      /// </summary>
      /// <param name="sender"></param>
      /// <param name="e"></param>
      void Application_GuiDestroying(object sender, System.EventArgs e)
      {
         MessageBox.Show("The Gui is being destroyed");
      }
   }
}
```

## Constructors

### EventWatcherPlugin
Default constructor for a EventWatcherPlugin

**Syntax:**
```csharp
protected EventWatcherPlugin()
```

**Examples:**
```csharp
using System.Windows.Forms;
using Autodesk.Navisworks.Api;
using Autodesk.Navisworks.Api.Plugins;

namespace EventWatcher
{
   [Plugin("EventWatcher", "ADSK",
      DisplayName = "Event Watcher")]
   public class EventWatcher : EventWatcherPlugin
   {
      public override void OnLoaded()
      {
         //The plugin will be loaded as soon as is possible in the GUI
         Autodesk.Navisworks.Api.Application.GuiCreated += Application_GuiCreated;
         Autodesk.Navisworks.Api.Application.GuiDestroying += Application_GuiDestroying;
      }

      public override void OnUnloading()
      {
         //The plugin is unloaded at the end of the Navisworks session
         Autodesk.Navisworks.Api.Application.GuiCreated -= Application_GuiCreated;
         Autodesk.Navisworks.Api.Application.GuiDestroying -= Application_GuiDestroying;
      }

      /// <summary>
      /// simple event handler for Application.GuiCreated
      /// </summary>
      /// <param name="sender"></param>
      /// <param name="e"></param>
      void Application_GuiCreated(object sender, System.EventArgs e)
      {
         MessageBox.Show("The Gui has been created");
      }

      /// <summary>
      /// simple event handler for Application.GuiDestroying
      /// </summary>
      /// <param name="sender"></param>
      /// <param name="e"></param>
      void Application_GuiDestroying(object sender, System.EventArgs e)
      {
         MessageBox.Show("The Gui is being destroyed");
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

### OnLoaded
Called once immediately after the plugin has been loaded (created).
Default implementation does nothing.
This is a good place to subscribe to API events.

**Syntax:**
```csharp
public abstract void OnLoaded()
```

**Examples:**
```csharp
using System.Windows.Forms;
using Autodesk.Navisworks.Api;
using Autodesk.Navisworks.Api.Plugins;

namespace EventWatcher
{
   [Plugin("EventWatcher", "ADSK",
      DisplayName = "Event Watcher")]
   public class EventWatcher : EventWatcherPlugin
   {
      public override void OnLoaded()
      {
         //The plugin will be loaded as soon as is possible in the GUI
         Autodesk.Navisworks.Api.Application.GuiCreated += Application_GuiCreated;
         Autodesk.Navisworks.Api.Application.GuiDestroying += Application_GuiDestroying;
      }

      public override void OnUnloading()
      {
         //The plugin is unloaded at the end of the Navisworks session
         Autodesk.Navisworks.Api.Application.GuiCreated -= Application_GuiCreated;
         Autodesk.Navisworks.Api.Application.GuiDestroying -= Application_GuiDestroying;
      }

      /// <summary>
      /// simple event handler for Application.GuiCreated
      /// </summary>
      /// <param name="sender"></param>
      /// <param name="e"></param>
      void Application_GuiCreated(object sender, System.EventArgs e)
      {
         MessageBox.Show("The Gui has been created");
      }

      /// <summary>
      /// simple event handler for Application.GuiDestroying
      /// </summary>
      /// <param name="sender"></param>
      /// <param name="e"></param>
      void Application_GuiDestroying(object sender, System.EventArgs e)
      {
         MessageBox.Show("The Gui is being destroyed");
      }
   }
}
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
public abstract void OnUnloading()
```

**Examples:**
```csharp
using System.Windows.Forms;
using Autodesk.Navisworks.Api;
using Autodesk.Navisworks.Api.Plugins;

namespace EventWatcher
{
   [Plugin("EventWatcher", "ADSK",
      DisplayName = "Event Watcher")]
   public class EventWatcher : EventWatcherPlugin
   {
      public override void OnLoaded()
      {
         //The plugin will be loaded as soon as is possible in the GUI
         Autodesk.Navisworks.Api.Application.GuiCreated += Application_GuiCreated;
         Autodesk.Navisworks.Api.Application.GuiDestroying += Application_GuiDestroying;
      }

      public override void OnUnloading()
      {
         //The plugin is unloaded at the end of the Navisworks session
         Autodesk.Navisworks.Api.Application.GuiCreated -= Application_GuiCreated;
         Autodesk.Navisworks.Api.Application.GuiDestroying -= Application_GuiDestroying;
      }

      /// <summary>
      /// simple event handler for Application.GuiCreated
      /// </summary>
      /// <param name="sender"></param>
      /// <param name="e"></param>
      void Application_GuiCreated(object sender, System.EventArgs e)
      {
         MessageBox.Show("The Gui has been created");
      }

      /// <summary>
      /// simple event handler for Application.GuiDestroying
      /// </summary>
      /// <param name="sender"></param>
      /// <param name="e"></param>
      void Application_GuiDestroying(object sender, System.EventArgs e)
      {
         MessageBox.Show("The Gui is being destroyed");
      }
   }
}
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
