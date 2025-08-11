# DocumentAlignments Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts



## Properties

### ActiveAlignmentIndex
The index of the alignment, from the provided list, that is the current alignment used for
rendering and everything else.

**Syntax:**
```csharp
public int ActiveAlignmentIndex { get; set; }
```

---

### Enabled
Is rendering of the current alignment enabled

**Syntax:**
```csharp
public bool Enabled { get; set; }
```

---

## Methods

### Any
Are there any alignments in the scene

**Syntax:**
```csharp
public bool Any()
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetAlignments
Get a list of all of the alignments in the scene

**Syntax:**
```csharp
public IEnumerable<CivilAlignment> GetAlignments()
```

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
