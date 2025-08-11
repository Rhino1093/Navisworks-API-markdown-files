# DatabaseChangedEventArgs Class
**Namespace:** Autodesk.Navisworks.Api.Data

## Remarks
An instance of this class is passed with the following events:DocumentDatabase.Changed. DocumentDatabase.Changed


## Properties

### Action
Gets the action that caused the event

**Syntax:**
```csharp
public DatabaseChangedAction Action { get; }
```

---

### ActionType
Gets action type of database editing.

**Syntax:**
```csharp
public DatabaseActionType ActionType { get; }
```

---

### Changes
Gets change collection that were edited, if Action is not Edited, Changes will be null.

**Syntax:**
```csharp
public DatabaseChangeCollection Changes { get; }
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

### ToString
Returns aStringthat represents the currentObject.

---
