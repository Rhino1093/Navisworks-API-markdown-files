# DocumentHyperlinks Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts



## Methods

### DeleteHyperlinks
Deletes all hyperlinks from a ModelItem.

**Syntax:**
```csharp
public void DeleteHyperlinks(
	ModelItem modelItem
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

### GetHyperlinks
Gets hyperlinks for a ModelItem.

**Syntax:**
```csharp
public HyperlinkCollection GetHyperlinks(
	ModelItem modelItem
)
```

---

### GetType
Gets theTypeof the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ResetAllHyperlinks
Resets hyperlinks on all ModelItems.

**Syntax:**
```csharp
public void ResetAllHyperlinks()
```

---

### ResetHyperlinks
Resets hyperlinks on a ModelItem back to their original state.

**Syntax:**
```csharp
public void ResetHyperlinks(
	ModelItem modelItem
)
```

---

### SetHyperlinks
Sets hyperlinks for a ModelItem from a list of hyperlinks.

**Syntax:**
```csharp
public void SetHyperlinks(
	ModelItem modelItem,
	HyperlinkCollection links
)
```

---

### ToString
Returns aStringthat represents the currentObject.

---

## Events

### Changed
Occurs when the document hyperlinks have changed.

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changed
```

---

### Changing
Occurs when the document hyperlinks are about to change.

**Syntax:**
```csharp
public event EventHandler<EventArgs> Changing
```

---
