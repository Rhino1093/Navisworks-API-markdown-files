# DataPropertyNames Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
This class provides a set of commonly used pre-defined DataProperty names to make accessing them a bit easier.

## Examples
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public void IteratePropertyCategoryDataPropertys()
      {
         //create a list to store the category names
         StringBuilder output = new StringBuilder();

         //check there is a valid ActiveDocument
         if (Autodesk.Navisworks.Api.Application.ActiveDocument != null &&
            !Autodesk.Navisworks.Api.Application.ActiveDocument.IsClear)
         {
            //iterate the ModelItems in the current selection
            foreach (ModelItem item in Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectedItems)
            {
               //iterate the item's PropertyCategory entries
               foreach (PropertyCategory category in item.PropertyCategories)
               {
                  //iterate over the DataPropertys
                  foreach (DataProperty dataProperty in category.Properties)
                  {
                     //add content for display
                     output.Append(string.Format(
                        "PropertyCategory: ({0} / {1})   DataProperty: CombinedName='{2}', Value='{3}'",
                        category.DisplayName, category.Name, dataProperty.CombinedName,
                        (dataProperty.Value == null ? "" : dataProperty.Value.ToString())));
                  }
               }
            }

            //output to the screen
            MessageBox.Show(output.ToString());
         }
      }
```

## Properties

### AutoCadEntityHandleValue
Name of AutoCad Entity Handle (AutoCadEntityHandle) 
"Value" property

**Syntax:**
```csharp
public static string AutoCadEntityHandleValue { get; }
```

---

### ItemCreator
Name of Item "Creator" property (same asCreator)

**Syntax:**
```csharp
public static string ItemCreator { get; }
```

---

### ItemFileName
Name of Item "File Name" property (same asFileName)

**Syntax:**
```csharp
public static string ItemFileName { get; }
```

---

### ItemGuid
Name of Item "GUID" property (same asInstanceGuid)

**Syntax:**
```csharp
public static string ItemGuid { get; }
```

---

### ItemHidden
Name of Item "Hidden" property

**Syntax:**
```csharp
public static string ItemHidden { get; }
```

---

### ItemIcon
Name of Item "Icon" property

**Syntax:**
```csharp
public static string ItemIcon { get; }
```

---

### ItemInternalType
Name of Item "Internal Type" property (same asClassName)

**Syntax:**
```csharp
public static string ItemInternalType { get; }
```

---

### ItemLayer
Name of Item "Layer" property

**Syntax:**
```csharp
public static string ItemLayer { get; }
```

---

### ItemMaterial
Name of Item "Material" property

**Syntax:**
```csharp
public static string ItemMaterial { get; }
```

---

### ItemName
Name of Item "Name" property (same asDisplayName)

**Syntax:**
```csharp
public static string ItemName { get; }
```

---

### ItemRequired
Name of Item "Required" property

**Syntax:**
```csharp
public static string ItemRequired { get; }
```

---

### ItemSourceFile
Name of Item "Source File" property

**Syntax:**
```csharp
public static string ItemSourceFile { get; }
```

---

### ItemSourceFileName
Name of Item "Source File Name" property (same asSourceFileName)

**Syntax:**
```csharp
public static string ItemSourceFileName { get; }
```

---

### ItemType
Name of Item "Type" property (same asClassDisplayName)

**Syntax:**
```csharp
public static string ItemType { get; }
```

---

### ItemUnit
Name of Item "Unit" property (same asUnits)

**Syntax:**
```csharp
public static string ItemUnit { get; }
```

---

### MicrostationElementIdValue
Name of Microstation Element Id (MicrostationElementId)
"Value" property

**Syntax:**
```csharp
public static string MicrostationElementIdValue { get; }
```

---

### RevitElementIdValue
Name of Revit Element Id (RevitElementId)
"Value" property

**Syntax:**
```csharp
public static string RevitElementIdValue { get; }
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
