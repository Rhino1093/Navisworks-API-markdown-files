# PropertyCategory Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
ThePropertyCategoryclass
  represents a group of properties, all of which have a common category. Instances
  of the class are found inModelItem.PropertyCategorieswhich is an instance of the collection classPropertyCategoryCollection. ModelItem.PropertyCategories PropertyCategoryCollection

## Examples
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public void IteratePropertyCategories()
      {
         //create a list to store the category names
         List<string> uniqueCategories = new List<string>();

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
                  string text = string.Format("{0} / {1}", category.DisplayName, category.Name);
                  //check name isnt already in the list
                  if (!uniqueCategories.Contains(text))
                  {
                     //add to the list
                     uniqueCategories.Add(text);
                  }
               }
            }

            //build a display string
            StringBuilder output = new StringBuilder();
            foreach (string s in uniqueCategories)
               output.AppendLine(s);

            //output to the screen
            MessageBox.Show(output.ToString());
         }
      }
```

## Properties

### CombinedName
Combined name of category

**Syntax:**
```csharp
public NamedConstant CombinedName { get; }
```

---

### DisplayName
Display name of category (localized)

**Syntax:**
```csharp
public string DisplayName { get; }
```

**Examples:**
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public void IteratePropertyCategories()
      {
         //create a list to store the category names
         List<string> uniqueCategories = new List<string>();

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
                  string text = string.Format("{0} / {1}", category.DisplayName, category.Name);
                  //check name isnt already in the list
                  if (!uniqueCategories.Contains(text))
                  {
                     //add to the list
                     uniqueCategories.Add(text);
                  }
               }
            }

            //build a display string
            StringBuilder output = new StringBuilder();
            foreach (string s in uniqueCategories)
               output.AppendLine(s);

            //output to the screen
            MessageBox.Show(output.ToString());
         }
      }
```

---

### HasBinaryData
Does this category represent binary data?

**Syntax:**
```csharp
public bool HasBinaryData { get; }
```

---

### HasInt64StableId
Does this category contain an Int64 stable id ?

**Syntax:**
```csharp
public bool HasInt64StableId { get; }
```

---

### HasSchemaData
Does this category represent any type ofSchemaData?

**Syntax:**
```csharp
public bool HasSchemaData { get; }
```

---

### HasStableId
Does this category contain any type of stable id ? A stable id can be used to
identify the sameModelItemacross multiple versions of aModel. 
A category with a stable id contains only a single property with the value of the id.

**Syntax:**
```csharp
public bool HasStableId { get; }
```

---

### HasStringStableId
Does this category contain a String stable id ?

**Syntax:**
```csharp
public bool HasStringStableId { get; }
```

---

### IsDisposed
Has this object been disposed ?

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsEditable
**Syntax:**
```csharp
public bool IsEditable { get; }
```

---

### Name
Name of category (suitable for programmatic use)

**Syntax:**
```csharp
public string Name { get; }
```

**Examples:**
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public void IteratePropertyCategories()
      {
         //create a list to store the category names
         List<string> uniqueCategories = new List<string>();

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
                  string text = string.Format("{0} / {1}", category.DisplayName, category.Name);
                  //check name isnt already in the list
                  if (!uniqueCategories.Contains(text))
                  {
                     //add to the list
                     uniqueCategories.Add(text);
                  }
               }
            }

            //build a display string
            StringBuilder output = new StringBuilder();
            foreach (string s in uniqueCategories)
               output.AppendLine(s);

            //output to the screen
            MessageBox.Show(output.ToString());
         }
      }
```

---

### Properties
The properties in this category

**Syntax:**
```csharp
public DataPropertyCollection Properties { get; }
```

---

### SchemaData
Obtain any associatedSchemaDataif HasSchemaData istrueTruetruetrue(Truein Visual Basic)

**Syntax:**
```csharp
public SchemaData SchemaData { get; }
```

---

## Methods

### Dispose()()()
**Syntax:**
```csharp
public void Dispose()
```

---

### Dispose
**Syntax:**
```csharp
protected virtual void Dispose(
	bool A_0
)
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetBinaryData
Obtain any associated binary data if HasBinaryData istrueTruetruetrue(Truein Visual Basic)

**Syntax:**
```csharp
public byte[] GetBinaryData()
```

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetInt64StableId
Returns value of the Int64 stable id contained in this category.

**Syntax:**
```csharp
public long GetInt64StableId()
```

---

### GetStringStableId
Returns value of the String stable id contained in this category.

**Syntax:**
```csharp
public string GetStringStableId()
```

---

### GetType
Gets theTypeof the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---
