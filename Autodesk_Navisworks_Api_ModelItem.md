# ModelItem Class
**Namespace:** Autodesk.Navisworks.Api



## Properties

### Ancestors
All ancestors of this item (excluding item itself) within the model hierarchy

**Syntax:**
```csharp
public ModelItemEnumerableCollection Ancestors { get; }
```

---

### AncestorsAndSelf
All ancestors of this item (including item itself) within the model hierarchy

**Syntax:**
```csharp
public ModelItemEnumerableCollection AncestorsAndSelf { get; }
```

---

### Children
Children of this item within the model hierarchy

**Syntax:**
```csharp
public ModelItemEnumerableCollection Children { get; }
```

**Examples:**
```csharp
//Create a new ModelItemCollection
ModelItemCollection newCollection = new ModelItemCollection();

//iterate over the selected Items
foreach (ModelItem item in Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectedItems)
{
   //Add the children of the selected item to a new collection
   newCollection.AddRange(item.Children);
}

//Assign the ModelItemCollection to the selection
Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.CopyFrom(newCollection);
```

---

### ClassDisplayName
Display name for type of item, derived from types in original design application.

**Syntax:**
```csharp
public string ClassDisplayName { get; }
```

---

### ClassName
Name for type of item. Derived from types in original design application.

**Syntax:**
```csharp
public string ClassName { get; }
```

---

### Descendants
All descendants of this item (excluding item itself) within the model hierarchy

**Syntax:**
```csharp
public ModelItemEnumerableCollection Descendants { get; }
```

**Examples:**
```csharp
//Create a new ModelItemCollection
ModelItemCollection newCollection = new ModelItemCollection();

//iterate over the selected Items
foreach (ModelItem item in Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectedItems)
{
   //Add the Descendants of the selected item to a new collection
   newCollection.AddRange(item.Descendants);
}

//Assign the ModelItemCollection to the selection
Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.CopyFrom(newCollection);
```

---

### DescendantsAndSelf
All descendants of this item (including item itself) within the model hierarchy

**Syntax:**
```csharp
public ModelItemEnumerableCollection DescendantsAndSelf { get; }
```

---

### DisplayName
End user supplied name for item. May be null.

**Syntax:**
```csharp
public string DisplayName { get; }
```

---

### Geometry
Geometry for this item, null if it does not have geometry

**Syntax:**
```csharp
public ModelGeometry Geometry { get; }
```

---

### HasGeometry
Does this item have geometry ?

**Syntax:**
```csharp
public bool HasGeometry { get; }
```

---

### HasModel
Does this item refer to a model ?

**Syntax:**
```csharp
public bool HasModel { get; }
```

---

### InstanceGuid
Guid for the instance data refered to by this item

**Syntax:**
```csharp
public Guid InstanceGuid { get; }
```

---

### InstanceHashCode
HashCode for the instance data refered to by this item

**Syntax:**
```csharp
public int InstanceHashCode { get; }
```

---

### Instances
All items in the model hierarchy (including this item) that share instance data with this item

**Syntax:**
```csharp
public ModelItemEnumerableCollection Instances { get; }
```

---

### IsCollection
Does this item represent a collection ?

**Syntax:**
```csharp
public bool IsCollection { get; }
```

---

### IsComposite
Does this item represent a composite object ?

**Syntax:**
```csharp
public bool IsComposite { get; }
```

---

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsFrozen
Is this item frozen (frozen items cannot be picked graphically).

**Syntax:**
```csharp
public bool IsFrozen { get; }
```

---

### IsHidden
Is this item hidden (won't be displayed in viewing window).

**Syntax:**
```csharp
public bool IsHidden { get; }
```

---

### IsInsert
Does this item represent an insert ?

**Syntax:**
```csharp
public bool IsInsert { get; }
```

---

### IsLayer
Does this item represent a layer ?

**Syntax:**
```csharp
public bool IsLayer { get; }
```

---

### IsReadOnly
**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

### IsRequired
Is this item required (will always display in viewing window, won't drop out).

**Syntax:**
```csharp
public bool IsRequired { get; }
```

---

### Model
Model corresponding to item, null if it does not have a model

**Syntax:**
```csharp
public Model Model { get; }
```

---

### Parent
Parent item within the model hierarchy, null if this is the root of the hierarchy

**Syntax:**
```csharp
public ModelItem Parent { get; }
```

---

### PropertyCategories
Properties of this item divided into multiple categories

**Syntax:**
```csharp
public PropertyCategoryCollection PropertyCategories { get; }
```

---

### Self
This item as an enumerable collection of one item

**Syntax:**
```csharp
public ModelItemEnumerableCollection Self { get; }
```

---

### Transform
Returns the Transform attached to this item in the original source design file

**Syntax:**
```csharp
public Transform3D Transform { get; }
```

---

## Methods

### BoundingBox()()()
Calculates bounding box of item and its children

**Syntax:**
```csharp
public BoundingBox3D BoundingBox()
```

---

### BoundingBox
Calculates bounding box of item and its children

**Syntax:**
```csharp
public BoundingBox3D BoundingBox(
	bool ignoreHidden
)
```

---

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

### FindFirstGeometry
Depth first search for geometry below this item in hierarchy

**Syntax:**
```csharp
public ModelGeometry FindFirstGeometry()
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

      static public void OutputFirstGeometry()
      {
         try
         {
            if (Autodesk.Navisworks.Api.Application.ActiveDocument != null &&
               !Autodesk.Navisworks.Api.Application.ActiveDocument.IsClear)
            {
               ModelGeometry first =
                  Autodesk.Navisworks.Api.Application.ActiveDocument.
                     Models[0].RootItem.FindFirstGeometry();

               if (first != null)
               {
                  string text = string.Empty;
                  text = string.Format("ActiveColor = {0}" +
                     "\nActiveTransparency = {1}" +
                     "\nBoundingBox  = {2}" +
                     "\nFragmentCount {3}" +
                     "\nIsSolid {4}" +
                     "\nItem {5}" +
                     "\nOriginalColor {6}" +
                     "\nOriginalTransparency {7}" +
                     "\nPermanentColor {8}" +
                     "\nPermanentTransparency {9}",
                     first.ActiveColor.ToString(),
                     first.ActiveTransparency,
                     first.BoundingBox.ToString(),
                     first.FragmentCount,
                     first.IsSolid.ToString(),
                     first.Item.ToString(),
                     first.OriginalColor.ToString(),
                     first.OriginalTransparency,
                     first.PermanentColor.ToString(),
                     first.PermanentTransparency);

                  MessageBox.Show(text);
               }
            }
         }
         catch (Exception e)
         {
            MessageBox.Show(e.Message + "\n\n" + e.ToString());
         }
      }
```

---

### FindFirstObjectAncestor
Find ancestor that meets the requirements for First Object selection Behavior

**Syntax:**
```csharp
public ModelItem FindFirstObjectAncestor()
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

### GetUserFilteredPropertyCategories
Properties of this item filtered so that only the categories that the end user
would see in the GUI are shown (based on global options settings)

**Syntax:**
```csharp
public PropertyCategoryCollection GetUserFilteredPropertyCategories()
```

---

### IsSameInstance
Does this item refer to the same instance data as another item ?

**Syntax:**
```csharp
public bool IsSameInstance(
	ModelItem item
)
```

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
