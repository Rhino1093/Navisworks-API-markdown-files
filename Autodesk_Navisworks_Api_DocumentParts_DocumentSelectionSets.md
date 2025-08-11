# DocumentSelectionSets Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts

## Remarks
Document.SelectionSets


## Properties

### Id
The internal identifier for this type of document part.

**Syntax:**
```csharp
public string Id { get; }
```

---

### RootItem
Valueas the children of aFolderItem

**Syntax:**
```csharp
public FolderItem RootItem { get; }
```

---

### Value
The collection of SelectionSets stored in the Document

**Syntax:**
```csharp
public SavedItemCollection Value { get; }
```

---

## Methods

### AddComment
Edit item and add Comment to item's Comments

**Syntax:**
```csharp
public void AddComment(
	SavedItem item,
	Comment comment
)
```

---

### AddCopy
Adds a copy of item to the end of Value.

**Syntax:**
```csharp
public void AddCopy(
	SavedItem item
)
```

---

### AddCopy
Adds a copy of item to the end of the specified parent group contained by SelectionSets.

**Syntax:**
```csharp
public void AddCopy(
	GroupItem parent,
	SavedItem item
)
```

---

### Clear
Removes all items in Value

**Syntax:**
```csharp
public void Clear()
```

---

### CopyFrom(IEnumerable<(Of<<'(SavedItem>)>>))
Copies theSelectionSetsfrom value and replaces the list of entries held 
inValue.

**Syntax:**
```csharp
public void CopyFrom(
	IEnumerable<SavedItem> value
)
```

---

### CopyFrom
Copies theSelectionSetsfrom value and 
replaces the list of entries held inValue.

**Syntax:**
```csharp
public void CopyFrom(
	SavedItemCollection value
)
```

---

### CreateCopy
Creates a copy of theSelectionSetsassociated with this object

**Syntax:**
```csharp
public Collection<SavedItem> CreateCopy()
```

---

### CreateIndexPath
Returns a collection of indices that defines a path from the root item through its
descendents to the specified item.

**Syntax:**
```csharp
public Collection<int> CreateIndexPath(
	SavedItem item
)
```

---

### CreateReference
Returns a reference to a saved item.

**Syntax:**
```csharp
public SavedItemReference CreateReference(
	SavedItem item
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

      static public void TestSavedItemReference()
      {
         //first check we have some data to test this with
         if (Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.RootItem.Children.Count > 0)
         {
            //get the first child item
            SavedItem item = Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.RootItem.Children[0];

            //create the SavedItemReference
            SavedItemReference reference =
               Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.CreateReference(item);

            //check the resolved reference
            if (Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.ResolveReference(reference)
               == Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.RootItem.Children[0])
            {
               MessageBox.Show("resolved item matches the first child item");
            }

            //remove the SavedItem
            bool val = Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.Remove(item);

            //check resolved reference is no longer valid
            if (Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.ResolveReference(reference)
               == null)
            {
               MessageBox.Show("SavedItem no longer exists");
            }
         }
      }
```

---

### CreateSelectionSource
Returns a selection source that refers to the selection defined by a Selection Set
or folder of Selection Sets.

**Syntax:**
```csharp
public SelectionSource CreateSelectionSource(
	SavedItem item
)
```

---

### EditComments
Edit item and update it's Comments

**Syntax:**
```csharp
public void EditComments(
	SavedItem item,
	CommentCollection newComments
)
```

---

### EditDisplayName
Edit item and update it's DisplayName

**Syntax:**
```csharp
public void EditDisplayName(
	SavedItem item,
	string newDisplayName
)
```

---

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

### InsertCopy
Inserts a copy of item into Value.

**Syntax:**
```csharp
public void InsertCopy(
	int index,
	SavedItem item
)
```

---

### InsertCopy
Inserts a copy of item into the specified parent group contained by SelectionSets.

**Syntax:**
```csharp
public void InsertCopy(
	GroupItem parent,
	int index,
	SavedItem item
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### Move
Moves item from oldIndex to newIndex within Value

**Syntax:**
```csharp
public void Move(
	int oldIndex,
	int newIndex
)
```

---

### Move
Moves item at oldIndex in OldParent to newIndex in newParent

**Syntax:**
```csharp
public void Move(
	GroupItem oldParent,
	int oldIndex,
	GroupItem newParent,
	int newIndex
)
```

---

### Remove
Removes specified item from Value.

**Syntax:**
```csharp
public bool Remove(
	SavedItem item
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

      static public void TestSavedItemReference()
      {
         //first check we have some data to test this with
         if (Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.RootItem.Children.Count > 0)
         {
            //get the first child item
            SavedItem item = Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.RootItem.Children[0];

            //create the SavedItemReference
            SavedItemReference reference =
               Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.CreateReference(item);

            //check the resolved reference
            if (Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.ResolveReference(reference)
               == Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.RootItem.Children[0])
            {
               MessageBox.Show("resolved item matches the first child item");
            }

            //remove the SavedItem
            bool val = Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.Remove(item);

            //check resolved reference is no longer valid
            if (Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.ResolveReference(reference)
               == null)
            {
               MessageBox.Show("SavedItem no longer exists");
            }
         }
      }
```

---

### Remove
Removes specified item from the specified parent group contained by SelectionSets.

**Syntax:**
```csharp
public bool Remove(
	GroupItem parent,
	SavedItem item
)
```

---

### RemoveAt
Removes item at the specified index from Value.

**Syntax:**
```csharp
public void RemoveAt(
	int index
)
```

---

### RemoveAt
Removes item from the specified parent group contained by SelectionSets.

**Syntax:**
```csharp
public void RemoveAt(
	GroupItem parent,
	int index
)
```

---

### ReplaceWithCopy
Replaces item at given index within Value with a copy of item

**Syntax:**
```csharp
public void ReplaceWithCopy(
	int index,
	SavedItem item
)
```

---

### ReplaceWithCopy
Replaces item from the specified parent group with a copy of item

**Syntax:**
```csharp
public void ReplaceWithCopy(
	GroupItem parent,
	int index,
	SavedItem item
)
```

---

### ResolveGuid
Returns the saved item referenced by a guid.

**Syntax:**
```csharp
public SavedItem ResolveGuid(
	Guid value
)
```

---

### ResolveIndexPath
Returns the saved item referenced by a collection of indices that define a path from the
root item through its descendents to the specified item.

**Syntax:**
```csharp
public SavedItem ResolveIndexPath(
	IEnumerable<int> path
)
```

---

### ResolveReference
Returns the saved item referenced by a SavedItemReference.

**Syntax:**
```csharp
public SavedItem ResolveReference(
	SavedItemReference reference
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

      static public void TestSavedItemReference()
      {
         //first check we have some data to test this with
         if (Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.RootItem.Children.Count > 0)
         {
            //get the first child item
            SavedItem item = Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.RootItem.Children[0];

            //create the SavedItemReference
            SavedItemReference reference =
               Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.CreateReference(item);

            //check the resolved reference
            if (Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.ResolveReference(reference)
               == Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.RootItem.Children[0])
            {
               MessageBox.Show("resolved item matches the first child item");
            }

            //remove the SavedItem
            bool val = Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.Remove(item);

            //check resolved reference is no longer valid
            if (Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.ResolveReference(reference)
               == null)
            {
               MessageBox.Show("SavedItem no longer exists");
            }
         }
      }
```

---

### ResolveSelectionSource
Returns the saved item referenced by a SelectionSource

**Syntax:**
```csharp
public SavedItem ResolveSelectionSource(
	SelectionSource source
)
```

---

### ToSavedItemCollection
Explicit form of conversion operator returningValue

**Syntax:**
```csharp
public SavedItemCollection ToSavedItemCollection()
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Events

### Changed
Occurs when theSelectionSetscontained in this object has changed

**Syntax:**
```csharp
public event EventHandler<SavedItemChangedEventArgs> Changed
```

**Examples:**
```csharp
void SelectionSets_Changed(object sender, SavedItemChangedEventArgs e)
{
   SavedItem newItem = e.NewItem;
   GroupItem newParent = e.NewParent;
   SavedItem oldItem = e.OldItem;
   GroupItem oldParent = e.OldParent;

   //Action property determines what has happened to the SelectionSet
   switch (e.Action)
   {
      case SavedItemChangedAction.Add:
         AddNode(newParent, newItem);
         break;
      case SavedItemChangedAction.Remove:
         RemoveNode(oldItem, oldParent);
         break;
      case SavedItemChangedAction.Replace:
         ReplaceNode(oldItem, oldParent, newItem);
         break;
      case SavedItemChangedAction.Move:
         RemoveNode(oldItem, oldParent);
         AddNode(newParent, newItem);
         break;
      case SavedItemChangedAction.Reset:
      default:
         UpdateSelectionSets();
         break;
   }
}
```

---

### Changing
Occurs when theSelectioncontained in this object is about to change

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changing
```

---

## Operators

### ImplicitWideningImplicitImplicitImplicit
Conversion operator returningValue

**Syntax:**
```csharp
public static implicit operator SavedItemCollection (
	DocumentSelectionSets that
)
```

---
