# SavedItemCollection Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
This class represents a collection ofSavedItemsand
  appears in the various classes relation toSelectionSets. SavedItems SelectionSets This class also appears in variousDocumentSelectionSetsmethods as well asGroupItemGroupItem.ChildrenDocumentSelectionSets.ValueDocumentSelectionSets.CopyFromDocumentSelectionSets.ToSavedItemCollectionDocumentSelectionSets.op_Implicit(Autodesk.Navisworks.Api.DocumentParts.DocumentSelectionSets)~Autodesk.Navisworks.Api.SavedItemCollection DocumentSelectionSets GroupItem GroupItem.Children DocumentSelectionSets.Value DocumentSelectionSets.CopyFrom DocumentSelectionSets.ToSavedItemCollection DocumentSelectionSets.op_Implicit(Autodesk.Navisworks.Api.DocumentParts.DocumentSelectionSets)~Autodesk.Navisworks.Api.SavedItemCollection

## Examples
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public string WriteSelectionSetContent(SavedItem item, string label, string lineText)
      {
         //set the output
         string output = lineText + "+ " + label + "\n";

         //See if this SavedItem is a GroupItem
         if (item.IsGroup)
         {
            //Indent the lines below this item
            lineText += "   ";

            //iterate the children and output
            foreach (SavedItem childItem in ((GroupItem)item).Children)
            {
               output += WriteSelectionSetContent(childItem, childItem.DisplayName, lineText);
            }
         }

         //return the node information
         return output;
      }

      /// <summary>
      /// Outputs to a message box the structure of the selection sets
      /// </summary>
      static public void ListSelectionSets()
      {
         //build output string for display
         string output =
            WriteSelectionSetContent(
            Autodesk.Navisworks.Api.Application.ActiveDocument.SelectionSets.RootItem,
            Autodesk.Navisworks.Api.Application.ActiveDocument.Title,
            "");

         //output in a message box
         MessageBox.Show(output);
      }
```

## Properties

### Count
Gets the number of elements contained in the collection.

**Syntax:**
```csharp
public virtual int Count { get; }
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
public virtual SavedItem this[
	int index
] { get; set; }
```

---

## Methods

### Add
Adds item to the end of the collection.

**Syntax:**
```csharp
public virtual void Add(
	SavedItem item
)
```

---

### AddRange
Add the items of the specified collection to the SavedItemCollection

**Syntax:**
```csharp
public void AddRange(
	IEnumerable<SavedItem> from
)
```

---

### CanAdd
Determines whether item can be added to the collection.

**Syntax:**
```csharp
public bool CanAdd(
	SavedItem item
)
```

---

### Clear
Removes all items from the collection

**Syntax:**
```csharp
public virtual void Clear()
```

---

### Contains
Determines whether the SavedItemCollection contains a specific value.

**Syntax:**
```csharp
public virtual bool Contains(
	SavedItem item
)
```

---

### CopyFrom
Sets the contents of the collection to the items in from

**Syntax:**
```csharp
public void CopyFrom(
	IEnumerable<SavedItem> from
)
```

---

### CopyTo(ICollection<(Of<<'(SavedItem>)>>))
Enumerates over the collection and copies the items into to

**Syntax:**
```csharp
public void CopyTo(
	ICollection<SavedItem> to
)
```

---

### CopyTo(array<SavedItem>[]()[][], Int32)
Copies the elements of theICollection<(Of<(<'T>)>)>to anArray, starting at a particularArrayindex.

**Syntax:**
```csharp
public virtual void CopyTo(
	SavedItem[] array,
	int arrayIndex
)
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetEnumerator
Returns an enumerator that can iterate through the collection.

**Syntax:**
```csharp
public virtual IEnumerator<SavedItem> GetEnumerator()
```

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetType
Gets theTypeof the current instance.

---

### IndexOf
Determines the index of a specific item in the SavedItemCollection

**Syntax:**
```csharp
public virtual int IndexOf(
	SavedItem item
)
```

---

### IndexOfDisplayName
Determines the index of the first item in the collection with the specified DisplayName

**Syntax:**
```csharp
public int IndexOfDisplayName(
	string displayName
)
```

---

### IndexOfGuid
Determines the index of the first item in the collection with the specified guid

**Syntax:**
```csharp
public int IndexOfGuid(
	Guid value
)
```

---

### Insert
Inserts item into the collection at the specified index

**Syntax:**
```csharp
public virtual void Insert(
	int index,
	SavedItem item
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### Remove
Removes the first occurrence of a specific item from the collection.

**Syntax:**
```csharp
public virtual bool Remove(
	SavedItem item
)
```

---

### RemoveAt
Removes theIList<(Of<(<'T>)>)>item at the specified index.

**Syntax:**
```csharp
public virtual void RemoveAt(
	int index
)
```

---

### Sort
Performs a case-insensitive lexicographical sort of the items in the collection.
Folders sort to top (like Windows Explorer).

**Syntax:**
```csharp
public void Sort()
```

---

### SortDescendantsAndSelf
Performs a case-insensitive lexicographical sort of the items in the collection.
Folders sort to top (like Windows Explorer).

**Syntax:**
```csharp
public void SortDescendantsAndSelf()
```

---

### ToString
Returns aStringthat represents the currentObject.

---
