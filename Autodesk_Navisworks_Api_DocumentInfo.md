# DocumentInfo Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
Information about aDocumentthat can be accessed without loading the entire Document. Document Also provides acces to the Sheets in aDocument. Document For more information on Sheets see'Sheets'in the'Developer guide'. 'Sheets' 'Developer guide'


## Constructors

### DocumentInfo
Create an empty DocumentInfoDocumentInfo

**Syntax:**
```csharp
public DocumentInfo()
```

---

## Properties

### Children
Children of the group

**Syntax:**
```csharp
public SavedItemCollection Children { get; }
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

---

### Comments
Comments about the item

**Syntax:**
```csharp
public CommentCollection Comments { get; }
```

---

### CurrentSheet
Get the currently active sheet

**Syntax:**
```csharp
public SheetInfo CurrentSheet { get; }
```

---

### CurrentSheetId
Get the id of the currently active sheet

**Syntax:**
```csharp
public string CurrentSheetId { get; }
```

---

### DisplayName
Name for item as displayed in the GUI

**Syntax:**
```csharp
public string DisplayName { get; set; }
```

---

### FileVersionGuid
Get Guid generated when current version of corresponding file was saved. Changes whenever document is saved.

**Syntax:**
```csharp
public Guid FileVersionGuid { get; }
```

---

### Guid
Globally Unique Id for item

**Syntax:**
```csharp
public Guid Guid { get; set; }
```

---

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsGroup
True if this item is a GroupItem

**Syntax:**
```csharp
public bool IsGroup { get; }
```

---

### IsReadOnly
**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

### Parent
Parent of this item. Null if item has no parent

**Syntax:**
```csharp
public GroupItem Parent { get; }
```

---

### PropertyCategories
Get the property category collection

**Syntax:**
```csharp
public InfoPropertyCategoryCollection PropertyCategories { get; }
```

---

### SourceGuid
Get original Guid when FileInfo was first created. Once set remains the same while Guid changes when saving to a file of a different type.

**Syntax:**
```csharp
public Guid SourceGuid { get; }
```

---

## Methods

### CreateCopy
Create a new copy of this item

**Syntax:**
```csharp
public SavedItem CreateCopy()
```

---

### CreateCopyWithoutChildren
Create a new copy of this item without its child-items

**Syntax:**
```csharp
public GroupItem CreateCopyWithoutChildren()
```

---

### CreateNewInstance
Create a new item of the same type as this item

**Syntax:**
```csharp
public SavedItem CreateNewInstance()
```

---

### CreateUniqueCopy
Create an unique copy of item

**Syntax:**
```csharp
public SavedItem CreateUniqueCopy()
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

### FindSheet
Find Sheet by sheet Id

**Syntax:**
```csharp
public SheetInfo FindSheet(
	string id
)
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

### IndexOfSheetId
Get Index by sheet Id

**Syntax:**
```csharp
public int IndexOfSheetId(
	string id
)
```

---

### MakeDisplayNameUnique
Makes a name unique within the immediate children on the group

**Syntax:**
```csharp
public void MakeDisplayNameUnique(
	GroupItem group
)
```

---

### MakeDisplayNameUnique
Makes a name unique within the immediate children on the group

**Syntax:**
```csharp
public void MakeDisplayNameUnique(
	GroupItem group,
	string salt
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
