# DocumentClashTests Class
**Namespace:** Autodesk.Navisworks.Api.Clash

## Remarks
This is the Clash Detective document-part for accessing clash test and result data stored in the loaded Navisworks document.  It is
               accessed using theTestsDatamember onDocumentClashand contains: TestsData DocumentClash Tests SavedItemCollection Value Value ClashTestsData TestsAddCopy TestsRunTest TestsSortResults Tests Changing Changed DocumentSelectionSets See theClash Detectivepage in the developer guide for examples. Clash Detective


## Properties

### Id
The internal identifier for this type of document part.

**Syntax:**
```csharp
public string Id { get; }
```

---

### Tests
A convenience property for accessing the current tests collection.  This is equivalent toValue.Tests.

**Syntax:**
```csharp
public SavedItemCollection Tests { get; }
```

---

### Value
An object referencing root-items for all of the current data involved in defining clash tests.

**Syntax:**
```csharp
public ClashTestsData Value { get; }
```

---

## Methods

### CopyFrom
Copies theClashTestsand associated data value and replaces the list
of entries held inValue.

**Syntax:**
```csharp
public void CopyFrom(
	ClashTestsData value
)
```

---

### CreateCopy
Creates a writable copy of theclash testsstored in Value.

**Syntax:**
```csharp
public ClashTestsData CreateCopy()
```

---

### CreateReference
Returns a reference to a saved item contained inValue.

**Syntax:**
```csharp
public SavedItemReference CreateReference(
	SavedItem item
)
```

---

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

### ResolveGuid
Returns the saved item referenced by a guid.

**Syntax:**
```csharp
public SavedItem ResolveGuid(
	Guid value
)
```

---

### ResolveReference
Returns the saved item referenced by a SavedItemReference refering to this
document part.

**Syntax:**
```csharp
public SavedItem ResolveReference(
	SavedItemReference reference
)
```

---

### TestsAddCopy
Adds a copy of test to the end of
inValue.Tests.

**Syntax:**
```csharp
public void TestsAddCopy(
	ClashTest test
)
```

---

### TestsAddCopy
Adds a copy of item to the end of
the given parent item
inValue.Tests.

**Syntax:**
```csharp
public void TestsAddCopy(
	GroupItem parent,
	SavedItem item
)
```

---

### TestsClear
Clears the list ofClashTestsinValue.Tests.

**Syntax:**
```csharp
public void TestsClear()
```

---

### TestsClearResults
Removes allClashResultsfrom the givenClashTest.

**Syntax:**
```csharp
public void TestsClearResults(
	ClashTest test
)
```

---

### TestsCompactAllTests
Removes all resolvedClashResultsfrom allClashTests.

**Syntax:**
```csharp
public void TestsCompactAllTests()
```

---

### TestsCompactTest
Removes all resolvedClashResultsfrom oneClashTest.

**Syntax:**
```csharp
public void TestsCompactTest(
	ClashTest test
)
```

---

### TestsCopyFrom(IEnumerable<(Of<<'(SavedItem>)>>))
Copies theClashTestsfrom value and replaces the list of entries held 
inValue.Tests.

**Syntax:**
```csharp
public void TestsCopyFrom(
	IEnumerable<SavedItem> value
)
```

---

### TestsCopyFrom
Copies theClashTestsfrom value and replaces the list of entries held 
inValue.Tests.

**Syntax:**
```csharp
public void TestsCopyFrom(
	SavedItemCollection value
)
```

---

### TestsEditDisplayName
Sets the display name of a saved item in the document part.

**Syntax:**
```csharp
public void TestsEditDisplayName(
	SavedItem item,
	string name
)
```

---

### TestsEditResultApprovedBy
Sets theApprovedByon anIClashResultstored in the document part.
if the result is a ClashResultGroup, then the ApprovedBy field will be set individually on all its children.

**Syntax:**
```csharp
public void TestsEditResultApprovedBy(
	IClashResult result,
	string approvedBy
)
```

---

### TestsEditResultApprovedTime
Sets theApprovedTimeon anIClashResultstored in the document part.
if the result is a ClashResultGroup, then the approved time will be set individually on all its children.

**Syntax:**
```csharp
public void TestsEditResultApprovedTime(
	IClashResult result,
	DateTime approvedTime
)
```

---

### TestsEditResultAssignedTo
Sets theAssignedToon anIClashResultstored in the document part.
if the result is a ClashResultGroup, then the AssignedTo field will be set individually on all its children.

**Syntax:**
```csharp
public void TestsEditResultAssignedTo(
	IClashResult result,
	string assignedTo
)
```

---

### TestsEditResultBoundingBox
Sets theBoundingBoxon anIClashResultstored in the document part.
if the result is a ClashResultGroup, then the BoundingBox field will be set individually on all its children.

**Syntax:**
```csharp
public void TestsEditResultBoundingBox(
	IClashResult result,
	BoundingBox3D boundingBox
)
```

---

### TestsEditResultCenter
Sets theCenteron anIClashResultstored in the document part.
if the result is a ClashResultGroup, then the center will be set individually on all its children.

**Syntax:**
```csharp
public void TestsEditResultCenter(
	IClashResult result,
	Point3D center
)
```

---

### TestsEditResultComments
Sets theCommentson anIClashResultstored in the document part.
if the result is a ClashResultGroup, then the comments are separate from those on its children.

**Syntax:**
```csharp
public void TestsEditResultComments(
	IClashResult result,
	CommentCollection comments
)
```

---

### TestsEditResultCreatedTime
Sets theCreatedTimeon anIClashResultstored in the document part.
if the result is a ClashResultGroup, then the created time will be set individually on all its children.

**Syntax:**
```csharp
public void TestsEditResultCreatedTime(
	IClashResult result,
	DateTime createdTime
)
```

---

### TestsEditResultDescription
Sets theDescriptionon anIClashResultstored in the document part.
if the Result is a ClashResultGroup, then the description will be set individually on all its children.

**Syntax:**
```csharp
public void TestsEditResultDescription(
	IClashResult result,
	string description
)
```

---

### TestsEditResultDistance
Sets theDistanceon anIClashResultstored in the document part.
if the result is a ClashResultGroup, then the distance will be set individually on all its children.

**Syntax:**
```csharp
public void TestsEditResultDistance(
	IClashResult result,
	double distance
)
```

---

### TestsEditResultExternalLink
Sets theExternalLinkon anIClashResultstored in the document part.

**Syntax:**
```csharp
public void TestsEditResultExternalLink(
	IClashResult result,
	ExternalLink externalLink
)
```

---

### TestsEditResultStatus
Sets theStatuson anIClashResultstored in the document part.
if the result is a ClashResultGroup, then the status will be set individually on all its children.

**Syntax:**
```csharp
public void TestsEditResultStatus(
	IClashResult result,
	ClashResultStatus status
)
```

---

### TestsEditTestFromCopy
Sets all the values of the properties in a clash test with values copied
from another test.  This enables the properties on a test to be edited without
the performance overhead of replacing it (which would involve replacing all
containedIClashResults).

**Syntax:**
```csharp
public void TestsEditTestFromCopy(
	ClashTest test,
	ClashTest copyFrom
)
```

---

### TestsImageForResult
Generate an image for a clash result.

**Syntax:**
```csharp
public Bitmap TestsImageForResult(
	IClashResult result,
	ImageGenerationStyle style,
	int width,
	int height
)
```

---

### TestsInsertCopy
Adds a copy of test at the specified index
inValue.Tests.

**Syntax:**
```csharp
public void TestsInsertCopy(
	int index,
	ClashTest test
)
```

---

### TestsInsertCopy
Adds a copy of item at the specified index in
the given parent item
inValue.Tests.

**Syntax:**
```csharp
public void TestsInsertCopy(
	GroupItem parent,
	int index,
	SavedItem item
)
```

---

### TestsMove
Move the test from oldIndex to newIndex
inValue.Tests.

**Syntax:**
```csharp
public void TestsMove(
	int oldIndex,
	int newIndex
)
```

---

### TestsMove
Move the item at oldIndex in oldParent to position newIndex in newParent
where both old and new parents are contained somewhere
insideValue.Tests.

**Syntax:**
```csharp
public void TestsMove(
	GroupItem oldParent,
	int oldIndex,
	GroupItem newParent,
	int newIndex
)
```

---

### TestsRemove
Remove the given test
fromValue.Tests.

**Syntax:**
```csharp
public void TestsRemove(
	ClashTest test
)
```

---

### TestsRemove
Remove an item from a parent contained somewhere
insideValue.Tests.

**Syntax:**
```csharp
public void TestsRemove(
	GroupItem parent,
	SavedItem item
)
```

---

### TestsRemoveAt
Remove the test at index
inValue.Tests.

**Syntax:**
```csharp
public void TestsRemoveAt(
	int index
)
```

---

### TestsRemoveAt
Remove the item at index in parent
where parent is contained somewhere
insideValue.Tests.

**Syntax:**
```csharp
public void TestsRemoveAt(
	GroupItem parent,
	int index
)
```

---

### TestsReplaceWithCopy
Replaces the test at the specified index
inValue.Testswith a copy of test.

**Syntax:**
```csharp
public void TestsReplaceWithCopy(
	int index,
	ClashTest test
)
```

---

### TestsReplaceWithCopy
Replaces the item at the specified index
in the given parent item
inValue.Testswith a copy of item.

**Syntax:**
```csharp
public void TestsReplaceWithCopy(
	GroupItem parent,
	int index,
	SavedItem item
)
```

---

### TestsRunAllTests
Runs allClashTestsin the document.  Any tests whose situation has not changed since they were last run will be skipped.

**Syntax:**
```csharp
public void TestsRunAllTests()
```

---

### TestsRunTest
Runs oneClashTest.

**Syntax:**
```csharp
public void TestsRunTest(
	ClashTest test
)
```

---

### TestsSortResults
Sorts all results in the given test.  Sorting is stable and does not reorder where it does not need to.

**Syntax:**
```csharp
public void TestsSortResults(
	ClashTest test,
	ClashResultSortMode sortBy,
	ClashSortDirection direction,
	Point3D proximityTo
)
```

---

### TestsSortTests
Sorts all tests.  Sorting is stable and does not reorder where it does not need to.

**Syntax:**
```csharp
public void TestsSortTests(
	ClashTestSortMode sortBy,
	ClashSortDirection direction
)
```

---

### TestsViewpointForResult
Compute a viewpoint for a clash result.

**Syntax:**
```csharp
public Viewpoint TestsViewpointForResult(
	IClashResult result
)
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Events

### Changed
Occurs when theTestsDatacontained in this object have changed.

**Syntax:**
```csharp
public event EventHandler<SavedItemChangedEventArgs> Changed
```

---

### Changing
Occurs when theTestsDatacontained in this object is about to change.

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changing
```

---
