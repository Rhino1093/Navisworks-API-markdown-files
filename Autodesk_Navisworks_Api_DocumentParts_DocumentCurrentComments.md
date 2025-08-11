# DocumentCurrentComments Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts



## Properties

### Owner
Internal string representing the owner of the comments.

**Syntax:**
```csharp
public string Owner { get; }
```

---

### Value
The value of the currentCommentsCollectionwithin the Document.

**Syntax:**
```csharp
public CommentCollection Value { get; }
```

---

## Methods

### ChangeSource
Changes the CurrentComments.
Typically called when the focus changes from one Comment Source to an other.

**Syntax:**
```csharp
public void ChangeSource(
	string sourceOwner,
	CommentCollection sourceComments
)
```

---

### ChangeSource
Changes the CurrentComments.
Typically called when the focus changes from one Comment Source to an other.

**Syntax:**
```csharp
public void ChangeSource(
	string sourceOwner,
	CommentCollection sourceComments,
	int activeCommentIndex
)
```

---

### ClearSource
Sets situation that there is no owner, comments are cleared and editing prevented.

**Syntax:**
```csharp
public void ClearSource()
```

---

### CopyFrom
Copies theCommentCollectionfrom comments.

**Syntax:**
```csharp
public void CopyFrom(
	CommentCollection comments
)
```

---

### CreateCopy
Creates a copy of theCommentCollectionassociated with this object.

**Syntax:**
```csharp
public CommentCollection CreateCopy()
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

### ToCommentCollection
Explicit form of conversion operator returningValue.

**Syntax:**
```csharp
public CommentCollection ToCommentCollection()
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Events

### Changed
Occurs when theValueof this object has changed.

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changed
```

---

### Changing
Occurs when when theValueof this object is about to change.

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changing
```

---

## Operators

### ImplicitWideningImplicitImplicitImplicit
Conversion operator returningValue.

**Syntax:**
```csharp
public static implicit operator CommentCollection (
	DocumentCurrentComments that
)
```

---
