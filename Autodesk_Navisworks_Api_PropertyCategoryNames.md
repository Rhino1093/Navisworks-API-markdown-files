# PropertyCategoryNames Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
Because it can be hard to remember the internal names for
  property categories, this class provides a selection of the
  most common category names.

## Examples
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public void SearchPropertyCategoriesForTransformData()
      {
         //prepare the output
         StringBuilder output = new StringBuilder(1000);

         //Create a new search
         Search search = new Search();

         //Search Condition for Transforms
         SearchCondition searchCondition =
            SearchCondition.HasCategoryByName(PropertyCategoryNames.Transform);
         //This is Equivelent to
         //SearchCondition searchCondition =
         //   SearchCondition.HasCategoryByDisplayName("Transform");

         //add the search condition to the search
         search.SearchConditions.Add(searchCondition);

         //set the selection to search everything
         search.Selection.SelectAll();
         search.Locations = SearchLocations.DescendantsAndSelf;

         //perform the search and get the results in a ModelItemCollection
         ModelItemCollection results = search.FindAll(Autodesk.Navisworks.Api.Application.ActiveDocument, false);

         MessageBox.Show(results.Count.ToString());
      }
```

## Properties

### AutoCad
Name of AutoCAD "AutoCad" property category

**Syntax:**
```csharp
public static string AutoCad { get; }
```

---

### AutoCadEntityHandle
Name of AutoCAD "Entity Handle" property category

**Syntax:**
```csharp
public static string AutoCadEntityHandle { get; }
```

---

### Geometry
Name of "Geometry" property category

**Syntax:**
```csharp
public static string Geometry { get; }
```

**Examples:**
```csharp
using Autodesk.Navisworks.Api.Controls;

         //Create a new search
         Search s = new Search();

         //set the selection to everything
         s.Selection.SelectAll();

         //Add a search condition
         s.SearchConditions.Add(SearchCondition.HasCategoryByName(PropertyCategoryNames.Geometry));

         try
         {
            //get the resulting collection by applying this search
            ModelItemCollection searchResults = s.FindAll(Autodesk.Navisworks.Api.Application.ActiveDocument, true);

            //Select the items in the model that are contained in the collection
            Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.CopyFrom(searchResults);
         }
         catch (CanceledOperationException)
         {
            //the user cancelled the search
         }
```

---

### Hyperlinks
Name of "Hyperlinks" property category

**Syntax:**
```csharp
public static string Hyperlinks { get; }
```

---

### Item
Name of "Item" property category

**Syntax:**
```csharp
public static string Item { get; }
```

---

### Material
Name of "Material" property category

**Syntax:**
```csharp
public static string Material { get; }
```

---

### Microstation
Name of Microstation "MicroStation" property category

**Syntax:**
```csharp
public static string Microstation { get; }
```

---

### MicrostationElementId
Name of Microstation "Element Id" property category

**Syntax:**
```csharp
public static string MicrostationElementId { get; }
```

---

### RevitElementId
Name of Revit "Element Id" property category

**Syntax:**
```csharp
public static string RevitElementId { get; }
```

---

### Transform
Name of "Transform" property category

**Syntax:**
```csharp
public static string Transform { get; }
```

---

### XRef
Name of "XRef" property category

**Syntax:**
```csharp
public static string XRef { get; }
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
