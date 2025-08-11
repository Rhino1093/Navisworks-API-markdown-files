# SavedItemReference Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
SavedItem

## Examples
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

## Constructors

### SavedItemReference()()()
Creates an empty reference.

**Syntax:**
```csharp
public SavedItemReference()
```

---

### SavedItemReference
Creates a copy of a saved item reference.

**Syntax:**
```csharp
public SavedItemReference(
	SavedItemReference value
)
```

---

### SavedItemReference
Creates a reference to a saved item in a document part.

**Syntax:**
```csharp
public SavedItemReference(
	string documentPartId,
	string savedItemId
)
```

---

## Properties

### DisplayString
Display string for the reference.

**Syntax:**
```csharp
public string DisplayString { get; }
```

---

### DocumentPartId
Identifies the document part containing the item.

**Syntax:**
```csharp
public string DocumentPartId { get; }
```

---

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsNull
True if this doesn't reference any saved item.

**Syntax:**
```csharp
public bool IsNull { get; }
```

---

### IsReadOnly
**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

### SavedItemId
Identifies a saved item within a particular document part.

**Syntax:**
```csharp
public string SavedItemId { get; }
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

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---
