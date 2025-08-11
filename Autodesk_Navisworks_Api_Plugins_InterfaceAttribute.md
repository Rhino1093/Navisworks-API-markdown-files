# InterfaceAttribute Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
This attribute can be applied to any plugin.
 This attribute declares a plugin implements a particular interface or behaviours.
 This does not imply any specific .NET interface. This attribute can also be used to group a collection of plugins, the plugins assigned the same InterfaceAttribute can be found usingApplication.Plugins.FindInterfaces. 
Which can be particularly useful for groupingCustomPlugins. Application.Plugins.FindInterfaces CustomPlugins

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

### InterfaceAttribute
Attribute that declares a plugin implements particular interface or behaviour.
The combination ofNameandDeveloperIdis used
to form an Id that identifies which interface is being supported.

**Syntax:**
```csharp
public InterfaceAttribute(
	string name,
	string developerId
)
```

---

## Properties

### DeveloperId
The 4 character ADN developer code or a GUID. The combination of this andNameis used
to form and Id that identifies which interface is being supported.

**Syntax:**
```csharp
public string DeveloperId { get; }
```

---

### DisplayName
Optional additional information about the interface implementation

**Syntax:**
```csharp
public string DisplayName { get; set; }
```

---

### Name
The name of the Inteface. The combination of this andDeveloperIdis used
to form an Id that identifies which interface is being supported.

**Syntax:**
```csharp
public string Name { get; }
```

---

### TypeId
When implemented in a derived class, gets a unique identifier for thisAttribute.

---

### UserData
Optional additional information about the interface implementation

**Syntax:**
```csharp
public string UserData { get; set; }
```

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
