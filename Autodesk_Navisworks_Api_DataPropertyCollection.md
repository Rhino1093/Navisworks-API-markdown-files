# DataPropertyCollection Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
A collection ofDataPropertyobjects. DataProperty This class can commonly be accessed usingPropertyCategory.Propertieswhere theDataPropertyrepresent a property and value for a givenPropertyCategory. PropertyCategory.Properties DataProperty PropertyCategory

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

### DataPropertyCollection()()()
Create an empty collection

**Syntax:**
```csharp
public DataPropertyCollection()
```

---

### DataPropertyCollection
Create a collection that is a copy of from

**Syntax:**
```csharp
public DataPropertyCollection(
	DataPropertyCollection from
)
```

---

## Properties

### Count
Gets the number of elements contained in the collection.

**Syntax:**
```csharp
public int Count { get; }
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

### Item
**Syntax:**
```csharp
public DataProperty this[
	int index
] { get; set; }
```

---

## Methods

### Add
Adds item to the end of the collection.

**Syntax:**
```csharp
public void Add(
	DataProperty item
)
```

---

### AddRange
Add the items of the specified collection to the SavedItemCollection

**Syntax:**
```csharp
public void AddRange(
	IEnumerable<DataProperty> from
)
```

---

### Clear
Removes all items from the collection

**Syntax:**
```csharp
public void Clear()
```

---

### Contains
Determines whether the SavedItemCollection contains a specific value.

**Syntax:**
```csharp
public bool Contains(
	DataProperty item
)
```

---

### CopyFrom
Sets the contents of the collection to the items in from

**Syntax:**
```csharp
public void CopyFrom(
	IEnumerable<DataProperty> from
)
```

---

### CopyTo(ICollection<(Of<<'(DataProperty>)>>))
Enumerates over the collection and copies the items into to

**Syntax:**
```csharp
public void CopyTo(
	ICollection<DataProperty> to
)
```

---

### CopyTo(array<DataProperty>[]()[][], Int32)
Copies the elements of theICollection<(Of<(<'T>)>)>to anArray, starting at a particularArrayindex.

**Syntax:**
```csharp
public void CopyTo(
	DataProperty[] array,
	int arrayIndex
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

### FindPropertyByCombinedName
Find first property with specifiedCombinedName

**Syntax:**
```csharp
public DataProperty FindPropertyByCombinedName(
	NamedConstant name
)
```

---

### FindPropertyByDisplayName
Find first property with specifiedDisplayName

**Syntax:**
```csharp
public DataProperty FindPropertyByDisplayName(
	string name
)
```

---

### FindPropertyByName
Find first property with specifiedName

**Syntax:**
```csharp
public DataProperty FindPropertyByName(
	string name
)
```

---

### GetEnumerator
Returns an enumerator that can iterate through the collection.

**Syntax:**
```csharp
public IEnumerator<DataProperty> GetEnumerator()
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

### IndexOf
Determines the index of a specific item in the Collection

**Syntax:**
```csharp
public int IndexOf(
	DataProperty item
)
```

---

### Insert
Inserts item into the collection at the specified index

**Syntax:**
```csharp
public void Insert(
	int index,
	DataProperty item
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
public bool Remove(
	DataProperty item
)
```

---

### RemoveAt
Removes theIList<(Of<(<'T>)>)>item at the specified index.

**Syntax:**
```csharp
public void RemoveAt(
	int index
)
```

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---

## Explicit Interface Implementation

### IList..::..Add
Adds an item to theIList.

**Syntax:**
```csharp
int IList.Add(
	Object value
)
```

---

### ICollection<(Of<<'(DataProperty>)>>)..::..IsReadOnly
Gets a value indicating whether the object is read-only.

**Syntax:**
```csharp
bool ICollection<DataProperty>.IsReadOnly { get; }
```

---

### IList..::..Contains
Determines whether theIListcontains a specific value.

**Syntax:**
```csharp
bool IList.Contains(
	Object value
)
```

---

### ICollection..::..CopyTo
Copies the elements of theICollectionto anArray, starting at a particularArrayindex.

**Syntax:**
```csharp
void ICollection.CopyTo(
	Array array,
	int index
)
```

---

### IList..::..Item
Gets or sets the element at the specified index.

**Syntax:**
```csharp
Object IList.this[
	int index
] { get; set; }
```

---

### IList..::..IndexOf
Determines the index of a specific item in theIList.

**Syntax:**
```csharp
int IList.IndexOf(
	Object value
)
```

---

### IList..::..Insert
Inserts an item to theIListat the specified index.

**Syntax:**
```csharp
void IList.Insert(
	int index,
	Object value
)
```

---

### IEnumerable..::..GetEnumerator
Returns an enumerator that can iterate through the collection.

**Syntax:**
```csharp
IEnumerator IEnumerable.GetEnumerator()
```

---

### IList..::..IsFixedSize
Gets a value indicating whether theIListhas a fixed size.

**Syntax:**
```csharp
bool IList.IsFixedSize { get; }
```

---

### ICollection..::..IsSynchronized
Gets a value indicating whether access to theICollectionis synchronized (thread safe).

**Syntax:**
```csharp
bool ICollection.IsSynchronized { get; }
```

---

### IList..::..Remove
Removes the first occurrence of a specific object from theIList.

**Syntax:**
```csharp
void IList.Remove(
	Object value
)
```

---

### ICollection..::..SyncRoot
Gets an object that can be used to synchronize access to theICollection.

**Syntax:**
```csharp
Object ICollection.SyncRoot { get; }
```

---
