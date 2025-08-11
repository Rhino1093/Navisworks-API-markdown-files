# CommandRecord Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
SeePlug-insandWriting Plug-ins for Navisworksfor more information on creating plug-ins. Plug-ins Writing Plug-ins for Navisworks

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

### CanToggle
Specifies if the command can toggle

**Syntax:**
```csharp
public bool CanToggle { get; }
```

---

### DisplayName
The text to be displayed for this command

**Syntax:**
```csharp
public string DisplayName { get; }
```

---

### ExtendedToolTip
The extended tooltip to be displayed for this command

**Syntax:**
```csharp
public string ExtendedToolTip { get; }
```

---

### Icon
The 16x16 icon to be displayed for this command

**Syntax:**
```csharp
public string Icon { get; }
```

---

### Id
The full Id of the command. This is a combination of 
andPlugin.Id

**Syntax:**
```csharp
public string Id { get; }
```

---

### LargeIcon
The 32x32 icon to be displayed for this command

**Syntax:**
```csharp
public string LargeIcon { get; }
```

---

### Shortcut
Specifies the keyboard shortcut for the command.

**Syntax:**
```csharp
public string Shortcut { get; }
```

---

### ShortcutWindowTypes
The Ids of the windows for which the shortcut is valid. 
Multiple Ids can be specified by separating with ";".
If Ids are specified the shortcut should be valid in all contexts.

**Syntax:**
```csharp
public string ShortcutWindowTypes { get; }
```

---

### ToolTip
The tooltip to be displayed for this command

**Syntax:**
```csharp
public string ToolTip { get; }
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

### GetType
Gets theTypeof the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
Returns aStringthat represents the currentObject.

---
