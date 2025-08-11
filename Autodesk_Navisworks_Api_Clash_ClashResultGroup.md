# ClashResultGroup Class
**Namespace:** Autodesk.Navisworks.Api.Clash

## Remarks
This class is used to optionally group related clash results inside a clash test.ClashResultsorClashResultGroupscan be
               used as the children of a clash test. ClashResults Note that result-groups cannot be placed inside one-another, however.  E.g. only one level of
               nesting is permitted. ClashResultGroups have nearly the same parameters as ClashResults, but in many cases they do not
               keep their own values for the parameters.  They reflect parameters of their children instead.  For this reason:Attempts to set parameters on result-groups set the parameters on all children.Setting parameters on empty result-groups has no effect.The parameter edit routines inDocumentClashTests(such asTestsEditResultAssignedTo)
                     are in the form of individual methods rather than a single TestsEditResultFromCopy -- which would have had to implement special cases for changing
                     different properties. DocumentClashTests TestsEditResultAssignedTo RepresentativeResult RepresentativeResult RepresentativeResult RepresentativeResult SimulationType.None ClashResultStatus.New Additionally, where a property depends on whether the child-values vary, it
               is accompanied by a companion property called ***Varies which returns
               true if the property varies, and false if the property is the same in all children
               or there are no children. Thus "AssignedTo" has "AssignedToVaries" to help report its status.


## Constructors

### ClashResultGroup
Create a clash group.

**Syntax:**
```csharp
public ClashResultGroup()
```

---

## Properties

### ApprovedBy
Name of the person who approved the clashes in this group.  This is String.Empty if results of several different values are present in the group.  Setting this sets ApprovedBy on all clashes in the group.

**Syntax:**
```csharp
public virtual string ApprovedBy { get; set; }
```

---

### ApprovedByVaries
Is the ApprovedBy property the same on all child results in the group. False where there are no child results.

**Syntax:**
```csharp
public virtual bool ApprovedByVaries { get; }
```

---

### ApprovedTime
The time the clashes in the group were approved, or null if group has more than one approved-time amongst its
members.  If the result is not approved then the value may be obsolete.

**Syntax:**
```csharp
public virtual Nullable<DateTime> ApprovedTime { get; set; }
```

---

### ApprovedTimeVaries
Is the ApprovedTime property the same on all child results in the group. False where there are no child results.

**Syntax:**
```csharp
public virtual bool ApprovedTimeVaries { get; }
```

---

### AssignedTo
Name of the person to whom clashes in this group are assigned.  This is String.Empty if results of several different values are present in the group.  Setting this sets AssignedTo on all clashes in the group.

**Syntax:**
```csharp
public virtual string AssignedTo { get; set; }
```

---

### AssignedToVaries
Is the AssignedTo property the same on all child results in the group. False where there are no child results.

**Syntax:**
```csharp
public virtual bool AssignedToVaries { get; }
```

---

### BoundingBox
The bounding box of all clashes in the group.  Setting this sets the bounding boxes on all clashes in the group.

**Syntax:**
```csharp
public virtual BoundingBox3D BoundingBox { get; set; }
```

---

### Center
The center of the most severe clash in the group.

**Syntax:**
```csharp
public virtual Point3D Center { get; set; }
```

---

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
The comments on the group.  These are separate comments from those on the contained items.

**Syntax:**
```csharp
public virtual CommentCollection Comments { get; }
```

---

### CompositeItemSelection1
A selection containing the first composite item for this clash result, if there is one, or otherwise the leaf geometry item.  In the case of a ClashResultGroup this can be multiple composite items.

**Syntax:**
```csharp
public virtual ModelItemCollection CompositeItemSelection1 { get; }
```

---

### CompositeItemSelection2
A selection containing the first composite item for this clash result, if there is one, or otherwise the leaf geometry item.  In the case of a ClashResultGroup this can be multiple composite items.

**Syntax:**
```csharp
public virtual ModelItemCollection CompositeItemSelection2 { get; }
```

---

### CreatedTime
The time the results in the clash-group were created, or null if the group has more than one creation-time amongst its members.

**Syntax:**
```csharp
public virtual Nullable<DateTime> CreatedTime { get; set; }
```

---

### CreatedTimeVaries
Is the CreatedTime property the same on all child results in the group. False where there are no child results.

**Syntax:**
```csharp
public virtual bool CreatedTimeVaries { get; }
```

---

### Description
Description of the types of clash results in the group, e.g. "Hard" unless explicitly set otherwise.  This is String.Empty if results of several different values are present in the group.  Setting this sets the description of all clashes in the group.

**Syntax:**
```csharp
public virtual string Description { get; set; }
```

---

### DescriptionVaries
Is the Description property the same on all child results in the group. False where there are no child results.

**Syntax:**
```csharp
public virtual bool DescriptionVaries { get; }
```

---

### DisplayName
The name of the clash group.

**Syntax:**
```csharp
public virtual string DisplayName { get; set; }
```

---

### Distance
Representative distance (overlap or clearance) of the most severe clash result in the group.  Setting this sets the distance on all results in the group.

**Syntax:**
```csharp
public virtual double Distance { get; set; }
```

---

### ExternalLink
External link for the clash result.

**Syntax:**
```csharp
public virtual ExternalLink ExternalLink { get; set; }
```

---

### Guid
Globally Unique Id for item

**Syntax:**
```csharp
public Guid Guid { get; set; }
```

---

### HasRedlines
Does this group have redlines?

**Syntax:**
```csharp
public virtual bool HasRedlines { get; }
```

---

### HasSavedViewpoint
Does this group have a saved viewpoint?

**Syntax:**
```csharp
public virtual bool HasSavedViewpoint { get; }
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

### RepresentativeResult
The most severe clash in the group.

**Syntax:**
```csharp
public virtual ClashResult RepresentativeResult { get; }
```

---

### Selection1
A selection containing the first leaf geometry item in this clash result.  In the case of a ClashResultGroup this can be multiple items.

**Syntax:**
```csharp
public virtual ModelItemCollection Selection1 { get; }
```

---

### Selection2
A selection containing the second leaf geometry item in this clash result.  In the case of a ClashResultGroup this can be multiple items.

**Syntax:**
```csharp
public virtual ModelItemCollection Selection2 { get; }
```

---

### SimulationEndTime
The latest time within the simulation at which a clash was observed for any member of the group.  Null
if there is no simulation associated with any member of the group.

**Syntax:**
```csharp
public virtual Nullable<DateTime> SimulationEndTime { get; }
```

---

### SimulationEventNameVaries
Is the SimulationEventName property the same on all child results in the group. False where there are no child results.

**Syntax:**
```csharp
public virtual bool SimulationEventNameVaries { get; }
```

---

### SimulationName
Name of any simulation involved in the most severe clash in the group.

**Syntax:**
```csharp
public virtual string SimulationName { get; }
```

---

### SimulationStartTime
The earliest time within the simulation at which a clash was observed for any member of the group.  Null
if there is no simulation associated with any member of the group.

**Syntax:**
```csharp
public virtual Nullable<DateTime> SimulationStartTime { get; }
```

---

### SimulationType
The type of simulation associated with the group.  Null if the group has more than one type of simulation amongst its
members.

**Syntax:**
```csharp
public virtual Nullable<SimulationType> SimulationType { get; }
```

---

### SimulationTypeVaries
Is the SimulationType property the same on all child results in the group. False where there are no child results.

**Syntax:**
```csharp
public virtual bool SimulationTypeVaries { get; }
```

---

### Status
The status of most-severe clash in the group.  Setting this sets the status of all clashes in the group.

**Syntax:**
```csharp
public virtual ClashResultStatus Status { get; set; }
```

---

### ViewBounds
The bounding box including all clashing areas in the group and some surrounding context.

**Syntax:**
```csharp
public virtual BoundingBox3D ViewBounds { get; }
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

### GetHashCode
**Syntax:**
```csharp
public override int GetHashCode()
```

---

### GetType
Gets theTypeof the current instance.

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
