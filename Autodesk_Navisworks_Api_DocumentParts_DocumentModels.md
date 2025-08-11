# DocumentModels Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts

## Remarks
Document.Models


## Properties

### Count
Gets the number of elements contained in the collection.

**Syntax:**
```csharp
public virtual int Count { get; }
```

---

### First
Gets the firstModelin the collection, returns null if the collection is empty

**Syntax:**
```csharp
public Model First { get; }
```

---

### IsReadOnly
Gets a value indicating whether the collection is read-only.

**Syntax:**
```csharp
public virtual bool IsReadOnly { get; }
```

---

### Item
**Syntax:**
```csharp
public virtual Model this[
	int index
] { get; set; }
```

---

### RootItemDescendants
All descendants of RootItems (excluding the RootItems themselves).

**Syntax:**
```csharp
public ModelItemEnumerableCollection RootItemDescendants { get; }
```

---

### RootItemDescendantsAndSelf
All descendants of RootItems (including the RootItems themselves).

**Syntax:**
```csharp
public ModelItemEnumerableCollection RootItemDescendantsAndSelf { get; }
```

---

### RootItems
The RootItem from each model

**Syntax:**
```csharp
public ModelItemEnumerableCollection RootItems { get; }
```

---

## Methods

### Contains
Determines whether the collection contains a specific value.

**Syntax:**
```csharp
public virtual bool Contains(
	Model item
)
```

---

### CopyTo(ICollection<(Of<<'(Model>)>>))
Copies the contents of the collection into to

**Syntax:**
```csharp
public void CopyTo(
	ICollection<Model> to
)
```

---

### CopyTo(array<Model>[]()[][], Int32)
Copies the elements of theICollection<(Of<(<'T>)>)>to anArray, starting at a particularArrayindex.

**Syntax:**
```csharp
public virtual void CopyTo(
	Model[] array,
	int arrayIndex
)
```

---

### CreateCollection
Returns an empty collection associated with this Document

**Syntax:**
```csharp
public ModelItemCollection CreateCollection()
```

---

### CreateCollectionFromRootItems
Returns a snapshot collection containing the RootItem from eachModel

**Syntax:**
```csharp
public ModelItemCollection CreateCollectionFromRootItems()
```

---

### CreateIndexPath
Returns a collection of indices that defines a path from the root item through its
descendants to the specified item.

**Syntax:**
```csharp
public Collection<int> CreateIndexPath(
	ModelItem item
)
```

---

### CreatePathId
Return the path identifier that defines a path from the root item through its
descendants to the specified item, and the model index this item belongs to.

**Syntax:**
```csharp
public ModelItemPathId CreatePathId(
	ModelItem item
)
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### FindIdForModelItem
Returns numeric ID for a given model item.

**Syntax:**
```csharp
public ulong FindIdForModelItem(
	ModelItem item
)
```

---

### FindModelItemsById
Returns collection of model items that have a given numeric ID.

**Syntax:**
```csharp
public ModelItemCollection FindModelItemsById(
	int modelIndex,
	ulong id
)
```

---

### GetAllHiddenAtModelState
Gets the hidden status as defined by the constituent models.

**Syntax:**
```csharp
public ModelItemCollection GetAllHiddenAtModelState()
```

---

### GetEnumerator
Returns an enumerator that can iterate through the collection.

**Syntax:**
```csharp
public virtual IEnumerator<Model> GetEnumerator()
```

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetType
Gets theTypeof the current instance.

---

### IndexOf
Determines the index of a specific item in the DocumentModels.

**Syntax:**
```csharp
public virtual int IndexOf(
	Model item
)
```

---

### IsFrozen
Returns true if all items have their IsFrozen property set.

**Syntax:**
```csharp
public bool IsFrozen(
	IEnumerable<ModelItem> items
)
```

---

### IsHidden
Returns true if all items have their Hidden property set.

**Syntax:**
```csharp
public bool IsHidden(
	IEnumerable<ModelItem> items
)
```

---

### IsRequired
Returns true if all items have their IsRequired property set.

**Syntax:**
```csharp
public bool IsRequired(
	IEnumerable<ModelItem> items
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### OverridePermanentColor
Overrides the permanent color of allModelGeometrydescendants
of items.

**Syntax:**
```csharp
public void OverridePermanentColor(
	IEnumerable<ModelItem> items,
	Color color
)
```

---

### OverridePermanentTransform
Apply an incremental transform to a selection.

**Syntax:**
```csharp
public void OverridePermanentTransform(
	IEnumerable<ModelItem> items,
	Transform3D transform,
	bool updateModelTransform
)
```

---

### OverridePermanentTransparency
Overrides the permanent transparency of allModelGeometrydescendants
of items.

**Syntax:**
```csharp
public void OverridePermanentTransparency(
	IEnumerable<ModelItem> items,
	double transparency
)
```

---

### OverrideTemporaryColor
Overrides the temporary color of allModelGeometrydescendants
of items.

**Syntax:**
```csharp
public void OverrideTemporaryColor(
	IEnumerable<ModelItem> items,
	Color color
)
```

---

### OverrideTemporaryTransparency
Overrides the temporary transparency of allModelGeometrydescendants
of items.

**Syntax:**
```csharp
public void OverrideTemporaryTransparency(
	IEnumerable<ModelItem> items,
	double transparency
)
```

---

### ResetAllFrozen
Clears the IsFrozen property on all items in the models.

**Syntax:**
```csharp
public void ResetAllFrozen()
```

---

### ResetAllHidden
Clears the IsHidden property on all items in the models.

**Syntax:**
```csharp
public void ResetAllHidden()
```

---

### ResetAllHiddenToModelState
Resets the hidden status to that defined in the constituent models.

**Syntax:**
```csharp
public void ResetAllHiddenToModelState()
```

---

### ResetAllPermanentMaterials
Resets permanent material properties (color and transparency) of 
allModelGeometryin the models.

**Syntax:**
```csharp
public void ResetAllPermanentMaterials()
```

---

### ResetAllPermanentTransforms
Reset incremental transforms for all model items contained in the entire model.

**Syntax:**
```csharp
public void ResetAllPermanentTransforms()
```

---

### ResetAllRequired
Clears the IsRequired property on all items in the models.

**Syntax:**
```csharp
public void ResetAllRequired()
```

---

### ResetAllTemporaryMaterials
Resets temporary material properties (color and transparency) of 
allModelGeometryin the models.

**Syntax:**
```csharp
public void ResetAllTemporaryMaterials()
```

---

### ResetPermanentMaterials
Resets permanent material properties (color and transparency) of 
allModelGeometrydescendants of items.

**Syntax:**
```csharp
public void ResetPermanentMaterials(
	IEnumerable<ModelItem> items
)
```

---

### ResetPermanentTransform
Reset incremental transforms for all model items contained in the selection.

**Syntax:**
```csharp
public void ResetPermanentTransform(
	IEnumerable<ModelItem> items
)
```

---

### ResetTemporaryMaterials
Resets temporary material properties (color and transparency) of 
allModelGeometrydescendants of items.

**Syntax:**
```csharp
public void ResetTemporaryMaterials(
	IEnumerable<ModelItem> items
)
```

---

### ResolveIndexPath
Returns the saved item referenced by a collection of indices that define a path from the
root item through its descendants to the specified item.

**Syntax:**
```csharp
public ModelItem ResolveIndexPath(
	IEnumerable<int> path
)
```

---

### ResolvePathId
Returns the saved item referenced by a model index and a path identifier that
define a path from the root item through its descendants to the specified item.

**Syntax:**
```csharp
public ModelItem ResolvePathId(
	ModelItemPathId pathId
)
```

---

### SetFrozen
Sets the IsFrozen property on all instances of specified items.

**Syntax:**
```csharp
public void SetFrozen(
	IEnumerable<ModelItem> items,
	bool value
)
```

---

### SetHidden
Sets the IsHidden property on all instances of specified items.

**Syntax:**
```csharp
public void SetHidden(
	IEnumerable<ModelItem> items,
	bool value
)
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

      static public void HideUnselected()
      {
         //Create hidden collection
         ModelItemCollection hidden = new ModelItemCollection();

         //create a store for the visible items
         ModelItemCollection visible = new ModelItemCollection();

         //Add all the items that are visible to the visible collection
         foreach (ModelItem item in Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectedItems)
         {
            if (item.AncestorsAndSelf != null)
               visible.AddRange(item.AncestorsAndSelf);
            if (item.Descendants != null)
               visible.AddRange(item.Descendants);
         }

         //mark as invisible all the siblings of the visible items as well as the visible items
         foreach (ModelItem toShow in visible)
         {
            if (toShow.Parent != null)
            {
               hidden.AddRange(toShow.Parent.Children);
            }
         }

         //remove the visible items from the collection
         foreach (ModelItem toShow in visible)
         {
            hidden.Remove(toShow);
         }

         //hide the remaining items
         Autodesk.Navisworks.Api.Application.ActiveDocument.Models.
            SetHidden(hidden, true);
      }
```

---

### SetModelUnitsAndTransform
Sets the model units and transform.

**Syntax:**
```csharp
public void SetModelUnitsAndTransform(
	Model model,
	Units units,
	Transform3D transform,
	bool transformReflected
)
```

---

### SetRequired
Sets the IsRequired property on all instances of specified items.

**Syntax:**
```csharp
public void SetRequired(
	IEnumerable<ModelItem> items,
	bool value
)
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Events

### CollectionChanged
Occurs when the collection ofModels has changed

**Syntax:**
```csharp
public event EventHandler<EventArgs> CollectionChanged
```

---

### CollectionChanging
Occurs when the collection ofModels is about to change

**Syntax:**
```csharp
public event EventHandler<EventArgs> CollectionChanging
```

---

### ModelGeometryMaterialChanged
Occurs when the material (color or transparency) of anyModelGeometryin the models has changed.

**Syntax:**
```csharp
public event EventHandler<EventArgs> ModelGeometryMaterialChanged
```

---

### ModelItemPropertiesChanged
Occurs when the editable properties (Hidden or Required) of anyModelItemin the models has changed.

**Syntax:**
```csharp
public event EventHandler<EventArgs> ModelItemPropertiesChanged
```

---

### ModelTransformChanged
Occurs when the units or transform of aModelhas changed.

**Syntax:**
```csharp
public event EventHandler<ModelTransformEventArgs> ModelTransformChanged
```

---

### ModelTransformChanging
Occurs when the units or transform of aModelare about to change.

**Syntax:**
```csharp
public event EventHandler<ModelTransformEventArgs> ModelTransformChanging
```

---

### SceneLoaded
Occurs whenever a new scene is loaded (or reloaded). This is meant only for internal
Navisworks usage.

**Syntax:**
```csharp
public event EventHandler<SceneLoadedEventArgs> SceneLoaded
```

---
