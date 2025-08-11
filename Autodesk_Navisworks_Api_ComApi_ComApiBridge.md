# ComApiBridge Class
**Namespace:** Autodesk.Navisworks.Api.ComApi

## Remarks
Provides access to the Navisworks COM API from the Navisworks .Net API together with support for interop between the two.

## Examples
```csharp
ComApi.InwOpState10 state;
state = ComApiBridge.ComApiBridge.State;

foreach (ComApi.InwOaPath path in state.CurrentSelection.Paths())
{
   ComApi.InwOaNode node;
   node = path.Nodes().Last() as ComApi.InwOaNode;
   MessageBox.Show(Autodesk.Navisworks.Api.Application.Gui.MainWindow, "UserName=" + node.UserName);
}
```

## Properties

### State
Returns the COM API state corresponding toApplication.MainDocumentin the .Net API

**Syntax:**
```csharp
public static InwOpState10 State { get; }
```

**Examples:**
```csharp
ComApi.InwOpState10 state;
state = ComApiBridge.ComApiBridge.State;

foreach (ComApi.InwOaPath path in state.CurrentSelection.Paths())
{
   ComApi.InwOaNode node;
   node = path.Nodes().Last() as ComApi.InwOaNode;
   MessageBox.Show(Autodesk.Navisworks.Api.Application.Gui.MainWindow, "UserName=" + node.UserName);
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

### ToInwOaPath
Helper for using COM Api from .NET Api.
Translates from ModelItem to InwOaPath.

**Syntax:**
```csharp
public static InwOaPath ToInwOaPath(
	ModelItem modelItem
)
```

**Examples:**
```csharp
ComApi.InwOpState10 comState = ComApiBridge.ComApiBridge.State;

//////////////////////////////////////////////////////////////////////
//Select all
Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectAll();

//Create a collection
ModelItemCollection modelItemCollectionIn = new ModelItemCollection(Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectedItems);

//////////////////////////////////////////////////////////////////////
//Converting To InwOpSelection
ComApi.InwOpSelection comSelectionOut = 
   ComApiBridge.ComApiBridge.ToInwOpSelection(modelItemCollectionIn);

//////////////////////////////////////////////////////////////////////
//Converting To ModelItemCollection
ModelItemCollection modelItemCollectionOut = 
   ComApiBridge.ComApiBridge.ToModelItemCollection(comSelectionOut);

//////////////////////////////////////////////////////////////////////
//get the first item in the collection
ModelItem modelItemIn = modelItemCollectionIn.First;

//////////////////////////////////////////////////////////////////////
//Converting To InwOaPath
ComApi.InwOaPath comPathOut = ComApiBridge.ComApiBridge.ToInwOaPath(modelItemIn);

//////////////////////////////////////////////////////////////////////
//Converting To ModelItem
ModelItem modelItemOut = ComApiBridge.ComApiBridge.ToModelItem(comPathOut);
//////////////////////////////////////////////////////////////////////
```

---

### ToInwOpAnonView
Helper for using COM Api from .NET Api.
Translates from Viewpoint to InwOpAnonView.
Makes a copy of the underlying viewpoint.

**Syntax:**
```csharp
public static InwOpAnonView ToInwOpAnonView(
	Viewpoint viewpoint
)
```

---

### ToInwOpSelection
Helper for using COM Api from .NET Api.
Translates from ModelItemCollection to InwOpSelection.
Makes a copy of the underlying selection.

**Syntax:**
```csharp
public static InwOpSelection ToInwOpSelection(
	ModelItemCollection modelItemCollection
)
```

**Examples:**
```csharp
ComApi.InwOpState10 comState = ComApiBridge.ComApiBridge.State;

//////////////////////////////////////////////////////////////////////
//Select all
Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectAll();

//Create a collection
ModelItemCollection modelItemCollectionIn = new ModelItemCollection(Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectedItems);

//////////////////////////////////////////////////////////////////////
//Converting To InwOpSelection
ComApi.InwOpSelection comSelectionOut = 
   ComApiBridge.ComApiBridge.ToInwOpSelection(modelItemCollectionIn);

//////////////////////////////////////////////////////////////////////
//Converting To ModelItemCollection
ModelItemCollection modelItemCollectionOut = 
   ComApiBridge.ComApiBridge.ToModelItemCollection(comSelectionOut);

//////////////////////////////////////////////////////////////////////
//get the first item in the collection
ModelItem modelItemIn = modelItemCollectionIn.First;

//////////////////////////////////////////////////////////////////////
//Converting To InwOaPath
ComApi.InwOaPath comPathOut = ComApiBridge.ComApiBridge.ToInwOaPath(modelItemIn);

//////////////////////////////////////////////////////////////////////
//Converting To ModelItem
ModelItem modelItemOut = ComApiBridge.ComApiBridge.ToModelItem(comPathOut);
//////////////////////////////////////////////////////////////////////
```

---

### ToModelItem
Helper for using COM Api from .NET Api.
Translates from InwOaPath to ModelItem.

**Syntax:**
```csharp
public static ModelItem ToModelItem(
	InwOaPath path
)
```

**Examples:**
```csharp
ComApi.InwOpState10 comState = ComApiBridge.ComApiBridge.State;

//////////////////////////////////////////////////////////////////////
//Select all
Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectAll();

//Create a collection
ModelItemCollection modelItemCollectionIn = new ModelItemCollection(Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectedItems);

//////////////////////////////////////////////////////////////////////
//Converting To InwOpSelection
ComApi.InwOpSelection comSelectionOut = 
   ComApiBridge.ComApiBridge.ToInwOpSelection(modelItemCollectionIn);

//////////////////////////////////////////////////////////////////////
//Converting To ModelItemCollection
ModelItemCollection modelItemCollectionOut = 
   ComApiBridge.ComApiBridge.ToModelItemCollection(comSelectionOut);

//////////////////////////////////////////////////////////////////////
//get the first item in the collection
ModelItem modelItemIn = modelItemCollectionIn.First;

//////////////////////////////////////////////////////////////////////
//Converting To InwOaPath
ComApi.InwOaPath comPathOut = ComApiBridge.ComApiBridge.ToInwOaPath(modelItemIn);

//////////////////////////////////////////////////////////////////////
//Converting To ModelItem
ModelItem modelItemOut = ComApiBridge.ComApiBridge.ToModelItem(comPathOut);
//////////////////////////////////////////////////////////////////////
```

---

### ToModelItemCollection
Helper for using COM Api from .NET Api.
Translates from InwOpSelection to ModelItemCollection.
Makes a copy of the underlying selection.

**Syntax:**
```csharp
public static ModelItemCollection ToModelItemCollection(
	InwOpSelection selection
)
```

**Examples:**
```csharp
ComApi.InwOpState10 comState = ComApiBridge.ComApiBridge.State;

//////////////////////////////////////////////////////////////////////
//Select all
Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectAll();

//Create a collection
ModelItemCollection modelItemCollectionIn = new ModelItemCollection(Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectedItems);

//////////////////////////////////////////////////////////////////////
//Converting To InwOpSelection
ComApi.InwOpSelection comSelectionOut = 
   ComApiBridge.ComApiBridge.ToInwOpSelection(modelItemCollectionIn);

//////////////////////////////////////////////////////////////////////
//Converting To ModelItemCollection
ModelItemCollection modelItemCollectionOut = 
   ComApiBridge.ComApiBridge.ToModelItemCollection(comSelectionOut);

//////////////////////////////////////////////////////////////////////
//get the first item in the collection
ModelItem modelItemIn = modelItemCollectionIn.First;

//////////////////////////////////////////////////////////////////////
//Converting To InwOaPath
ComApi.InwOaPath comPathOut = ComApiBridge.ComApiBridge.ToInwOaPath(modelItemIn);

//////////////////////////////////////////////////////////////////////
//Converting To ModelItem
ModelItem modelItemOut = ComApiBridge.ComApiBridge.ToModelItem(comPathOut);
//////////////////////////////////////////////////////////////////////
```

---

### ToString
Returns aStringthat represents the currentObject.

---

### ToViewpoint
Helper for using COM Api from .NET Api.
Translates from InwOpAnonView to Viewpoint.
Makes a copy of the underlying viewpoint.

**Syntax:**
```csharp
public static Viewpoint ToViewpoint(
	InwOpAnonView anonView
)
```

---
