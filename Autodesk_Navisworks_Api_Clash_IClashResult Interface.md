# IClashResult Interface Class
**Namespace:** Autodesk.Navisworks.Api.Clash

## Remarks
ClashResultandClashResultGroupdefine largely overlapping sets of properties.  To assist developers in
               writing generic code, which should not need to check which of these two classes it is acting on, this interface is implemented by both classes. ClashResult ClashResultGroup


## Properties

### ApprovedBy
The name of the person who approved the clash.  If this result is a group with more than one value then
this will be String.Empty.

**Syntax:**
```csharp
string ApprovedBy { get; set; }
```

---

### ApprovedByVaries
Is the ApprovedBy property the same on all child results. False where there are no child results.

**Syntax:**
```csharp
bool ApprovedByVaries { get; }
```

---

### ApprovedTime
The time the clash-result was approved, or null if the issue is a group with more than one approved-time amongst its
members.

**Syntax:**
```csharp
Nullable<DateTime> ApprovedTime { get; set; }
```

---

### ApprovedTimeVaries
Is the ApprovedTime property the same on all child results. False where there are no child results.

**Syntax:**
```csharp
bool ApprovedTimeVaries { get; }
```

---

### AssignedTo
The name of the person/company to whom the clash is assigned.  If this result is a group with more than one value then
this will be String.Empty.

**Syntax:**
```csharp
string AssignedTo { get; set; }
```

---

### AssignedToVaries
Is the AssignedTo property the same on all child results. False where there are no child results.

**Syntax:**
```csharp
bool AssignedToVaries { get; }
```

---

### BoundingBox
The bounding box of the clash result.  For a group this is the union of the bounding boxes of all contained
results.

**Syntax:**
```csharp
BoundingBox3D BoundingBox { get; set; }
```

---

### Center
The center of the result.  For a group this is the center of the most severe result contained.

**Syntax:**
```csharp
Point3D Center { get; set; }
```

---

### Comments
The comments on the result.  For a group this is its own comments, separate from the comments on any children.

**Syntax:**
```csharp
CommentCollection Comments { get; }
```

---

### CompositeItemSelection1
A selection containing the first composite item for this clash result, if there is one, or otherwise the leaf geometry item.  In the case of a ClashResultGroup this can be multiple composite items.

**Syntax:**
```csharp
ModelItemCollection CompositeItemSelection1 { get; }
```

---

### CompositeItemSelection2
A selection containing the second composite item for this clash result, if there is one, or otherwise the leaf geometry item.  In the case of a ClashResultGroup this can be multiple composite items.

**Syntax:**
```csharp
ModelItemCollection CompositeItemSelection2 { get; }
```

---

### CreatedTime
The time the clash-result was created, or null if the issue is a group with more than one creation-time amongst its members.

**Syntax:**
```csharp
Nullable<DateTime> CreatedTime { get; set; }
```

---

### CreatedTimeVaries
Is the CreatedTime property the same on all child results. False where there are no child results.

**Syntax:**
```csharp
bool CreatedTimeVaries { get; }
```

---

### Description
The description of the clash-result, by default set to a string describing the type of test which produced the issue (e.g.
"hard").  If the result is a group whose members have more than one description, then this will be String.Empty.

**Syntax:**
```csharp
string Description { get; set; }
```

---

### DescriptionVaries
Is the Description property the same on all child results. False where there are no child results.

**Syntax:**
```csharp
bool DescriptionVaries { get; }
```

---

### DisplayName
The name of the clash-result.

**Syntax:**
```csharp
string DisplayName { get; set; }
```

---

### Distance
The representative distance (overlap or clearance) of the result.  For a group this is the distance of the most
severe result contained.

**Syntax:**
```csharp
double Distance { get; set; }
```

---

### ExternalLink
External link for this clash result.

**Syntax:**
```csharp
ExternalLink ExternalLink { get; set; }
```

---

### HasRedlines
Does the result have Redlines?

**Syntax:**
```csharp
bool HasRedlines { get; }
```

---

### HasSavedViewpoint
Does the result have a saved viewpoint?

**Syntax:**
```csharp
bool HasSavedViewpoint { get; }
```

---

### RepresentativeResult
The clash result representing a clash result.  For a result this is simply equal to the result itself.  For a group
this is the most severe result contained.

**Syntax:**
```csharp
ClashResult RepresentativeResult { get; }
```

---

### Selection1
A selection containing the first leaf geometry item for this clash result.  In the case of a ClashResultGroup this can be multiple composite items.

**Syntax:**
```csharp
ModelItemCollection Selection1 { get; }
```

---

### Selection2
A selection containing the second leaf geometry item for this clash result.  In the case of a ClashResultGroup this can be multiple composite items.

**Syntax:**
```csharp
ModelItemCollection Selection2 { get; }
```

---

### SimulationEndTime
The latest time within the simulation at which the clash-result was observed.  If the result is a group and
has members with more than one end time then this is the latest end time in the group.  Null 
if there is no simulation associated with the result.

**Syntax:**
```csharp
Nullable<DateTime> SimulationEndTime { get; }
```

---

### SimulationEventNameVaries
Is the SimulationEventName property the same on all child results. False where there are no child results.

**Syntax:**
```csharp
bool SimulationEventNameVaries { get; }
```

---

### SimulationName
The name of any simulation associated with the result.  For a group, this name is taken from the most severe result contained.

**Syntax:**
```csharp
string SimulationName { get; }
```

---

### SimulationStartTime
The earliest time within the simulation at which the clash-result was observed.  If the result is a group and
has members with more than one start time then this is the eariest start time in the group.  Null 
if there is no simulation associated with the result.

**Syntax:**
```csharp
Nullable<DateTime> SimulationStartTime { get; }
```

---

### SimulationType
The type of simulation associated with the clash-result, or null if the result is a group with more than one type of simulation amongst its
members.

**Syntax:**
```csharp
Nullable<SimulationType> SimulationType { get; }
```

---

### SimulationTypeVaries
Is the SimulationType property the same on all child results. False where there are no child results.

**Syntax:**
```csharp
bool SimulationTypeVaries { get; }
```

---

### Status
The status of the clash-result.  If the result is a group then the most severe status from amongst its members.

**Syntax:**
```csharp
ClashResultStatus Status { get; set; }
```

---

### ViewBounds
The bounding box suggested for viewing the clash result.  This includes the bounds of the result and some surrounding context.
For a group this is set to include all contained results.

**Syntax:**
```csharp
BoundingBox3D ViewBounds { get; }
```

---

## Methods

### CreateCopy
Create a copy of this item.

**Syntax:**
```csharp
IClashResult CreateCopy()
```

---

### CreateCopyWithoutChildren
Create a copy of this item, excluding any child-items.

**Syntax:**
```csharp
IClashResult CreateCopyWithoutChildren()
```

---
