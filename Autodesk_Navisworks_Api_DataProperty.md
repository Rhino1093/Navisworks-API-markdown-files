# DataProperty Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
A named property with a data value, these are most commonly found as properties in a specific category (PropertyCategory) and can be accessed by thePropertyCategory.Propertiescollection. PropertyCategory PropertyCategory.Properties More information on this topic can be found inProperties and Searchingin the'Developer guide' Properties and Searching 'Developer guide'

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

## Constructors

### DataProperty
Create a property from a combined name and display name

**Syntax:**
```csharp
public DataProperty(
	NamedConstant combinedName,
	VariantData data
)
```

---

### DataProperty
Create a property from separate name and display name

**Syntax:**
```csharp
public DataProperty(
	string name,
	string displayName,
	VariantData value
)
```

---

## Properties

### CombinedName
Combined name of property

**Syntax:**
```csharp
public NamedConstant CombinedName { get; }
```

---

### DisplayName
Diplay name (localized, suitable for display to end user)

**Syntax:**
```csharp
public string DisplayName { get; }
```

---

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsReadOnly
**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

### Name
Name of property (suitable for programmatic use)

**Syntax:**
```csharp
public string Name { get; }
```

---

### Value
Value of the property

**Syntax:**
```csharp
public VariantData Value { get; }
```

---

## Methods

### Dispose()()()
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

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

### Equals
**Syntax:**
```csharp
public override bool Equals(
	Object obj
)
```

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

**Syntax:**
```csharp
protected override void Finalize()
```

---

### GetHashCode
**Syntax:**
```csharp
public override int GetHashCode()
```

---

### GetType
Gets theTypeof the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ParseCompatibleValue
Parses formattedValue into a value compatible (same type and formatting) with the current Value.

**Syntax:**
```csharp
public VariantData ParseCompatibleValue(
	string formattedValue
)
```

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---

### TryParseCompatibleValue
Try to parse formattedValue into a value compatible (same type and formatting) with the current Value. Returns a value with type of None on failure

**Syntax:**
```csharp
public VariantData TryParseCompatibleValue(
	string formattedValue
)
```

---
