# AutomationDocumentFileException Class
**Namespace:** Autodesk.Navisworks.Api.Automation

## Remarks
This class is the Automation equivelent ofDocumentFileException. DocumentFileException This exception can be thrown by various methods including: NavisworksApplication.AppendFile NavisworksApplication.OpenFile NavisworksApplication.SaveFile


## Constructors

### AutomationDocumentFileException()()()
Creates a AutomationDocumentFileException object

**Syntax:**
```csharp
public AutomationDocumentFileException()
```

---

### AutomationDocumentFileException
Creates a AutomationDocumentFileException object

**Syntax:**
```csharp
public AutomationDocumentFileException(
	string message
)
```

---

### AutomationDocumentFileException
Creates a AutomationDocumentFileException

**Syntax:**
```csharp
protected AutomationDocumentFileException(
	SerializationInfo info,
	StreamingContext context
)
```

---

### AutomationDocumentFileException
Creates a AutomationDocumentFileException object

**Syntax:**
```csharp
public AutomationDocumentFileException(
	string message,
	Exception innerException
)
```

---

## Properties

### Data
Gets a collection of key/value pairs that provide additional, user-defined information about the exception.

---

### HelpLink
Gets or sets a link to the help file associated with this exception.

---

### HResult
Gets or sets HRESULT, a coded numerical value that is assigned to a specific exception.

---

### InnerException
Gets theExceptioninstance that caused the current exception.

---

### Message
Gets a message that describes the current exception.

---

### Source
Gets or sets the name of the application or the object that causes the error.

---

### StackTrace
Gets a string representation of the frames on the call stack at the time the current exception was thrown.

---

### TargetSite
Gets the method that throws the current exception.

---

## Methods

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetBaseException
When overridden in a derived class, returns theExceptionthat is the root cause of one or more subsequent exceptions.

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetObjectData
When overridden in a derived class, sets theSerializationInfowith information about the exception.

---

### GetType
Gets the runtime type of the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
Creates and returns a string representation of the current exception.

---
