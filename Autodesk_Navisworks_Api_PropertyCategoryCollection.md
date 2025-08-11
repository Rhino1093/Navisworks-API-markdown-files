# PropertyCategoryCollection Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
ThePropertyCategoryclass represents a group of properties, all of which have a common category. Instances of the class are found inModelItem.PropertyCategorieswhich is an instance of the collection classPropertyCategoryCollection. PropertyCategory ModelItem.PropertyCategories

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
Determines whether the specified object and the current object refer to the same
underlying native object. Returns false if either object has been disposed.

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

### FindCategoryByCombinedName
Find first category with specifiedCombinedName

**Syntax:**
```csharp
public PropertyCategory FindCategoryByCombinedName(
	NamedConstant combinedName
)
```

---

### FindCategoryByDisplayName
Find first category with specifiedDisplayName

**Syntax:**
```csharp
public PropertyCategory FindCategoryByDisplayName(
	string displayName
)
```

---

### FindCategoryByName
Find first category with specifiedName

**Syntax:**
```csharp
public PropertyCategory FindCategoryByName(
	string name
)
```

---

### FindCategoryWithStableId
Find first category with astable id

**Syntax:**
```csharp
public PropertyCategory FindCategoryWithStableId()
```

---

### FindPropertyByCombinedName
Find first property with specifiedCombinedNameandCombinedName

**Syntax:**
```csharp
public DataProperty FindPropertyByCombinedName(
	NamedConstant categoryCombinedName,
	NamedConstant propertyCombinedName
)
```

---

### FindPropertyByDisplayName
Find first property with specifiedDisplayNameandDisplayName

**Syntax:**
```csharp
public DataProperty FindPropertyByDisplayName(
	string categoryDisplayName,
	string propertyDisplayName
)
```

---

### FindPropertyByName
Find first property with specifiedNameandName

**Syntax:**
```csharp
public DataProperty FindPropertyByName(
	string categoryName,
	string propertyName
)
```

---

### GetEnumerator
Returns an enumerator that can iterate through the collection.

**Syntax:**
```csharp
public virtual IEnumerator<PropertyCategory> GetEnumerator()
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

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---
