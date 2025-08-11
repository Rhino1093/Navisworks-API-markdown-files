# CustomPlugin Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
This class can be used as a base class for a plugin to Navisworks when none of the
  other specialized plugin behaviour is required. For example, if a user wishes to write a set of plugins which can be called by a third party program,
  and wants the benefits of the plugins architecture within Navisworks, they may choose to use this class
  as a base class. Combining this class andInterfaceAttributeis an effective way of providing an easily identifiable customised plugin 
  within the wider collection of plugins. InterfaceAttribute InterfaceAttributecan be used to group a collection of plugins; the plugins assigned the same InterfaceAttribute
  can be found usingApplication.Plugins.FindInterfaces. InterfaceAttribute Application.Plugins.FindInterfaces NotePlease note that Navisworks Freedom does not provide support for plug-ins.

## Examples
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

namespace VehicleAddin
{
   [Plugin("VehiclePlugin", "ADSK")] //standard Plugin attribute
   [AddInPlugin(AddInLocation.AddIn, CallCanExecute = CallCanExecute.Always, LoadForCanExecute = false)]
   public class VehicleAddin : AddInPlugin
   {
      //When called this searches all the plugins for the attribute defined interface
      //then displays a message box with the plugin details

      public override int Execute(params string[] parameters)
      {
         //load the bike plugin
         PluginRecord bikePluginRecord = Autodesk.Navisworks.Api.Application.Plugins.FindPlugin("BikePlugin.ADSK");
         if (bikePluginRecord != null)
         {
            if (!bikePluginRecord.IsLoaded)
            {
               bikePluginRecord.LoadPlugin();
            }
         }

         StringBuilder output = new StringBuilder();
         output.AppendLine("The following 'Vehicles.ADSK' interfaces were found:");

         foreach (PluginRecord pr in Autodesk.Navisworks.Api.Application.Plugins.FindInterfaces("Vehicles.ADSK"))
         {
            output.Append("DisplayName=");
            output.Append(pr.DisplayName);
            output.Append(", IsLoaded=");
            output.Append(pr.IsLoaded);
            if (pr.IsLoaded && pr.LoadedPlugin is VehiclePlugins.VehiclePlugin)
            {
               output.Append(", Vehicle is ");
               output.Append((pr.LoadedPlugin as VehiclePlugins.VehiclePlugin).VehicleType);
            }
            output.AppendLine();
         }
         MessageBox.Show(output.ToString());

         return 0;
      }
   }
}

namespace VehiclePlugins
{
   [Plugin("VehiclePlugin", "ADSK")] //standard Plugin attribute
   [Interface("Vehicles", "ADSK")]   //All the vehicles implement the same interface so they can be easily searched for
   public abstract class VehiclePlugin : CustomPlugin
   {
      abstract public string VehicleType { get; }
   }

   [Plugin("CarPlugin", "ADSK")]    //standard Plugin attribute
   [Interface("Vehicles", "ADSK")]   //All the vehicles implement the same interface so they can be easily searched for)
   public class CarPlugin : VehiclePlugin
   {
      public override string VehicleType 
      { 
         get 
         {
            return "a car";
         }
      }
   }

   [Plugin("BikePlugin", "ADSK")]   //standard Plugin attribute
   [Interface("Vehicles", "ADSK")]  //All the vehicles implement the same interface so they can be easily searched for
   public class BikePlugin : VehiclePlugin
   {
      public override string VehicleType 
      { 
         get 
         {
            return "a bike";
         }
      }
   }

   [Plugin("TruckPlugin", "ADSK")]   //standard Plugin attribute
   [Interface("Vehicles", "ADSK")]  //All the vehicles identify with the same interface so they can be easily searched for
   public class TruckPlugin : VehiclePlugin
   {
      public override string VehicleType 
      { 
         get 
         {
            return "a truck";
         }
      }
   }
}
```

## Constructors

### CustomPlugin
Default constructor for a CustomPlugin

**Syntax:**
```csharp
protected CustomPlugin()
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
