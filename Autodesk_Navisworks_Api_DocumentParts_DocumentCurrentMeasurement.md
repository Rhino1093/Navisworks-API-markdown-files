# DocumentCurrentMeasurement Class
**Namespace:** Autodesk.Navisworks.Api.DocumentParts



## Properties

### CanConvertToRedlines
Determines if the measurement can be converted to redlines

**Syntax:**
```csharp
public bool CanConvertToRedlines { get; }
```

---

### Difference
Returns the difference

**Syntax:**
```csharp
public Vector3D Difference { get; }
```

---

### EndPoint
Returns the end point

**Syntax:**
```csharp
public Point3D EndPoint { get; }
```

---

### FirstPoint
Returns the first point

**Syntax:**
```csharp
public Point3D FirstPoint { get; }
```

---

### HasDifference
Determines if the difference is available

**Syntax:**
```csharp
public bool HasDifference { get; }
```

---

### HasEndPoint
Determines if the end point is available

**Syntax:**
```csharp
public bool HasEndPoint { get; }
```

---

### HasFirstPoint
Determines if the first point is available

**Syntax:**
```csharp
public bool HasFirstPoint { get; }
```

---

### HasMeasurement
Determines if the MeasurementValue and MeasurementType are available

**Syntax:**
```csharp
public bool HasMeasurement { get; }
```

---

### MeasurementType
Returns the measurement type

**Syntax:**
```csharp
public MeasurementType MeasurementType { get; }
```

---

### MeasurementValue
Returns the measurement value

**Syntax:**
```csharp
public double MeasurementValue { get; }
```

---

### Tool
Returns the measurement tool in use

**Syntax:**
```csharp
public Tool Tool { get; }
```

---

### ToolMeasurementType
Returns the tool measurement type

**Syntax:**
```csharp
public MeasurementType ToolMeasurementType { get; }
```

---

## Methods

### AddRedlinesToCurrentSavedViewpoint
Converts the measurement to redlines. Then adds the redlines to the current saved viewpoint.
If there is no current saved viewpoint, then one is created.

**Syntax:**
```csharp
public void AddRedlinesToCurrentSavedViewpoint()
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
