# ClashResult Class
**Namespace:** Autodesk.Navisworks.Api.Clash

## Remarks
Represents a single geometrical interference detected by a clash test. Found in the clash test'sChildrenproperty.  Can be further nested insideClashResultGroupsif desired. Children ClashResultGroups


## Constructors

### ClashResult
Create a clash result.

**Syntax:**
```csharp
public ClashResult()
```

---

## Properties

### ApprovedBy
Name of the person who approved this clash.

**Syntax:**
```csharp
public virtual string ApprovedBy { get; set; }
```

---

### ApprovedByVaries
Is the ApprovedBy property the same on all child results (always false as no children here).

**Syntax:**
```csharp
public virtual bool ApprovedByVaries { get; }
```

---

### ApprovedTime
The time the clash-result was approved.  If the result is not approved then the value may be obsolete.

**Syntax:**
```csharp
public virtual Nullable<DateTime> ApprovedTime { get; set; }
```

---

### ApprovedTimeVaries
Is the ApprovedTime property the same on all child results (always false as no children here).

**Syntax:**
```csharp
public virtual bool ApprovedTimeVaries { get; }
```

---

### AssignedTo
Name of the person to whom this clash is assigned.  This is String.Empty if the clash has not been assigned.

**Syntax:**
```csharp
public virtual string AssignedTo { get; set; }
```

---

### AssignedToVaries
Is the AssignedTo property the same on all child results (always false as no children here).

**Syntax:**
```csharp
public virtual bool AssignedToVaries { get; }
```

---

### BoundingBox
The bounding box of the area clashing.

**Syntax:**
```csharp
public virtual BoundingBox3D BoundingBox { get; set; }
```

---

### Center
The center of the clash.

**Syntax:**
```csharp
public virtual Point3D Center { get; set; }
```

---

### Comments
The comments on the result.

**Syntax:**
```csharp
public virtual CommentCollection Comments { get; }
```

---

### CompositeItem1
The path of the composite item containing the first item in this clash result.

**Syntax:**
```csharp
public ModelItem CompositeItem1 { get; }
```

---

### CompositeItem2
The path of the composite item containing the second item in this clash result.

**Syntax:**
```csharp
public ModelItem CompositeItem2 { get; }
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
The time the clash-result was created.

**Syntax:**
```csharp
public virtual Nullable<DateTime> CreatedTime { get; set; }
```

---

### CreatedTimeVaries
Is the CreatedTime property the same on all child results (always false as no children here).

**Syntax:**
```csharp
public virtual bool CreatedTimeVaries { get; }
```

---

### Description
Description of the clash result, e.g. "Hard" unless explicitly set otherwise.

**Syntax:**
```csharp
public virtual string Description { get; set; }
```

---

### DescriptionVaries
Is the Description property the same on all child results (always false as no children here).

**Syntax:**
```csharp
public virtual bool DescriptionVaries { get; }
```

---

### DisplayName
The name of the clash result.

**Syntax:**
```csharp
public virtual string DisplayName { get; set; }
```

---

### Distance
Representative distance (overlap or clearance) of a clash result.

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
Does the result have redlines?

**Syntax:**
```csharp
public virtual bool HasRedlines { get; }
```

---

### HasSavedViewpoint
Does the result have a saved viewpoint?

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

### Item1
The path of the first leaf geometry item in this clash result.

**Syntax:**
```csharp
public ModelItem Item1 { get; }
```

---

### Item2
The path of the second leaf geometry item in this clash result.

**Syntax:**
```csharp
public ModelItem Item2 { get; }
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
The most severe result involved in a clash.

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
The latest time within the simulation at which the clash-result was observed.  Null if the result is a group and
has members with more than one start time.  This is undefined if there was no simulation associated with the result.

**Syntax:**
```csharp
public virtual Nullable<DateTime> SimulationEndTime { get; }
```

---

### SimulationEventNameVaries
Is the SimulationEventName property the same on all child results (always false as no children here).

**Syntax:**
```csharp
public virtual bool SimulationEventNameVaries { get; }
```

---

### SimulationName
Name of any simulation involved in the clash.

**Syntax:**
```csharp
public virtual string SimulationName { get; }
```

---

### SimulationStartTime
The earliest time within the simulation at which the clash-result was observed.  This is undefined if there was no simulation associated with the result.

**Syntax:**
```csharp
public virtual Nullable<DateTime> SimulationStartTime { get; }
```

---

### SimulationType
The type of simulation associated with the clash-result.

**Syntax:**
```csharp
public virtual Nullable<SimulationType> SimulationType { get; }
```

---

### SimulationTypeVaries
Is the SimulationType property the same on all child results (always false as no children here).

**Syntax:**
```csharp
public virtual bool SimulationTypeVaries { get; }
```

---

### Status
The status of the clash result.

**Syntax:**
```csharp
public virtual ClashResultStatus Status { get; set; }
```

---

### ViewBounds
The bounding box including the area clashing and some surrounding context.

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
Create a new copy of this item (equivalent to CreateCopy for this class)

**Syntax:**
```csharp
public ClashResult CreateCopyWithoutChildren()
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
