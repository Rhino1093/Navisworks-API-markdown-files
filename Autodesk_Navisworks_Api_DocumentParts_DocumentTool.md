# DocumentTool Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts

## Remarks
ThisDocumentPartis found by accessing the property 'Document.Tool'. DocumentPart Document.Tool The propertyValueidentifies the currentToolthat defines how mouse/keyobard input in aViewis interpreted. Value Tool View For more information onDocumentPartand the structure of the API seeStructure of the Navisworks .NET APIin the'Developer guide'. DocumentPart Structure of the Navisworks .NET API 'Developer guide'

## Examples
```csharp
//private System.Windows.Forms.ToolStripComboBox documentTool;

//Set the value from the document
if (documentTool.SelectedItem != null &&
   documentControl.Document.Tool != (Autodesk.Navisworks.Api.Tool)documentTool.SelectedItem)
{
   documentControl.Document.Tool.Value = (Autodesk.Navisworks.Api.Tool)documentTool.SelectedItem;
}
```

## Properties

### CustomToolPluginId
For the case whereValueis CustomToolPlugin,
this will return the the passed in ToolPlugin identifier.

**Syntax:**
```csharp
public string CustomToolPluginId { get; }
```

---

### Value
The value of the activeToolwithin the document
Attempts to setValueto CustomToolPlugin will be ignored.

**Syntax:**
```csharp
public Tool Value { get; set; }
```

**Examples:**
```csharp
//private System.Windows.Forms.ToolStripComboBox documentTool;

//Set the value from the document
if (documentTool.SelectedItem != null &&
   documentControl.Document.Tool != (Autodesk.Navisworks.Api.Tool)documentTool.SelectedItem)
{
   documentControl.Document.Tool.Value = (Autodesk.Navisworks.Api.Tool)documentTool.SelectedItem;
}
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

### Set
Explicit method that setsValue

**Syntax:**
```csharp
public void Set(
	Tool tool
)
```

---

### SetCustomToolPlugin
Sets the current Tool to a custom ToolPlugin.

**Syntax:**
```csharp
public void SetCustomToolPlugin(
	ToolPlugin toolPlugin
)
```

---

### ToString
Returns aStringthat represents the currentObject.

---

### ToTool
Explicit form of conversion operator returningValue

**Syntax:**
```csharp
public Tool ToTool()
```

---

## Events

### Changed
Occurs when the currentToolhas changed

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changed
```

---

## Operators

### ImplicitWideningImplicitImplicitImplicit
Conversion operator returningValue

**Syntax:**
```csharp
public static implicit operator Tool (
	DocumentTool that
)
```

**Examples:**
```csharp
//private System.Windows.Forms.ToolStripComboBox documentTool;

//Set the value from the document
if (documentTool.SelectedItem != null &&
   documentControl.Document.Tool != (Autodesk.Navisworks.Api.Tool)documentTool.SelectedItem)
{
   documentControl.Document.Tool.Value = (Autodesk.Navisworks.Api.Tool)documentTool.SelectedItem;
}
```

---
