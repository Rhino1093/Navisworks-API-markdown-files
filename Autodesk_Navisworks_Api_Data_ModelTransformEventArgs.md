# ModelTransformEventArgs Class
**Namespace:** Autodesk.Navisworks.Api.Data

## Remarks
An instance of this class is passed with the following events:DocumentModels.ModelTransformChanging.DocumentModels.ModelTransformChanged. DocumentModels.ModelTransformChanging DocumentModels.ModelTransformChanged


## Properties

### AllowChange
Sets the allow change value. Unit and transform updates are not applied to the model when allow change is set to false.

**Syntax:**
```csharp
public bool AllowChange { set; }
```

---

### GetSourceIsUI
Gets the whether the event source is the UI.

**Syntax:**
```csharp
public bool GetSourceIsUI { get; }
```

---

### LinearUnits
Gets the model linear units to be applied.

**Syntax:**
```csharp
public Units LinearUnits { get; }
```

---

### Model
Gets the model.

**Syntax:**
```csharp
public Model Model { get; }
```

---

### Transform
Gets the transform to be applied.

**Syntax:**
```csharp
public Transform3D Transform { get; }
```

---

### TransformReverses
Gets the whether the transform will be reversed when applied.

**Syntax:**
```csharp
public bool TransformReverses { get; }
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
