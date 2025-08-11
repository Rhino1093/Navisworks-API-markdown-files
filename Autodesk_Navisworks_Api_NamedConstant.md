# NamedConstant Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
NamedConstant's are, for most instances, an identifier for a value combining the internal constant's name and a localized display name equivalent. For example to identify the PropertyCategory called 'Item' we could use the identifier NamedConstant("LcOaNode", "Item"), where "Item" is the localized display name and "LcOaNode" is the internal name. For most instances, such as the example above, there are other methods one can use to search for the given property, such asSearchCondition.HasPropertyByNamefor the above example. NamedConstants should only be used when both the internal name and the display name are both known and specifically where the display name is unaffected by localization. SearchCondition.HasPropertyByName

## Examples
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      //This sample should be tried with the GateHouse sample drawing,
      public static void NamedConstantSearch()
      {
         //Create a new search object
         Search s = new Search();

         //Add our search condition
         s.SearchConditions.Add(
             new SearchCondition(
                 new NamedConstant("LcOaNode", "Item"),
                 new NamedConstant("LcOaNodeHidden", "Hidden"),
                 SearchConditionOptions.StartGroup,
                 SearchConditionComparison.Equal,
                 VariantData.FromBoolean(false)
                 )
             );
         //Note, this particular search would be better acheived using other methods than NamedConstant
         //and is purely to demonstrate NamedConstant usage.
         //for example a better form of the same query would be:
         //s.SearchConditions.Add(
         //    SearchCondition.HasPropertyByName(PropertyCategoryNames.Item, DataPropertyNames.ItemHidden)
         //          .EqualValue(VariantData.FromBoolean(false)));
         // 
         // 

         //Set the selection which we wish to search
         s.Selection.SelectAll();
         s.Locations = SearchLocations.DescendantsAndSelf;

         //halt searching below ModelItems which match this
         s.PruneBelowMatch = true;

         //get the resulting collection by applying this search
         ModelItemCollection searchResults = s.FindAll(Autodesk.Navisworks.Api.Application.ActiveDocument, false);

         StringBuilder output = new StringBuilder();
         output.AppendLine("Found the following:");

         //show the results
         foreach (ModelItem mi in searchResults)
         {
            output.AppendLine(mi.ToString());
         }
         MessageBox.Show(output.ToString());
      }
```

## Constructors

### NamedConstant
Construct a named integer constant with value 0

**Syntax:**
```csharp
public NamedConstant(
	string name
)
```

---

### NamedConstant
Construct a named integer constant

**Syntax:**
```csharp
public NamedConstant(
	int value,
	string baseName
)
```

---

### NamedConstant
Construct a named integer constant with value 0

**Syntax:**
```csharp
public NamedConstant(
	string name,
	string displayName
)
```

---

### NamedConstant
Construct a named integer constant

**Syntax:**
```csharp
public NamedConstant(
	int value,
	string baseName,
	string displayName
)
```

---

## Properties

### BaseName
Base name for constant. Related constants (enumerations) have the same base name.

**Syntax:**
```csharp
public string BaseName { get; }
```

---

### DisplayName
Display name of constant (localized)

**Syntax:**
```csharp
public string DisplayName { get; }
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

### Name
Name of constant

**Syntax:**
```csharp
public string Name { get; }
```

---

### Value
Value of constant

**Syntax:**
```csharp
public int Value { get; }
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

### UserEquals
Is this constant the same as another constant.

**Syntax:**
```csharp
public bool UserEquals(
	NamedConstant other
)
```

---
