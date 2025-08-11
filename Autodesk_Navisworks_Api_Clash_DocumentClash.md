# DocumentClash Class
**Namespace:** Autodesk.Navisworks.Api.Clash

## Remarks
This holds the document-parts associated with Clash Detective.  Currently there is only one, which is theDocumentClashTestsaccessible throughTestsData. DocumentClashTests TestsData


## Properties

### TestsData
Document part for currently defined clash tests.

**Syntax:**
```csharp
public DocumentClashTests TestsData { get; }
```

---

## Methods

### ClashInstance
Helper to return clash document-part as DocumentClash instead of the discoverable IDocumentClash part.

**Syntax:**
```csharp
public static DocumentClash ClashInstance(
	Document doc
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

### ToString
Returns aStringthat represents the currentObject.

---

### TryCalculateMinimumClearance
Calculates the minimum clearance between two object selections, using object center-
lines (if requested and if the center-line geometry is available).

**Syntax:**
```csharp
public bool TryCalculateMinimumClearance(
	ModelItemCollection selection1,
	ModelItemCollection selection2,
	bool useCenterlines,
	out MinimumClearanceResult clearanceResult
)
```

---
