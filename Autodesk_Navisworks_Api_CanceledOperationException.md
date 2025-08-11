# CanceledOperationException Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
This class is thrown to indicate an operation has been cancelled by the end user. Search

## Examples
```csharp
using Autodesk.Navisworks.Api.Controls;

         //Create a new search
         Search s = new Search();

         //set the selection to everything
         s.Selection.SelectAll();

         //Add a search condition
         s.SearchConditions.Add(SearchCondition.HasCategoryByName(PropertyCategoryNames.Geometry));

         try
         {
            //get the resulting collection by applying this search
            ModelItemCollection searchResults = s.FindAll(Autodesk.Navisworks.Api.Application.ActiveDocument, true);

            //Select the items in the model that are contained in the collection
            Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.CopyFrom(searchResults);
         }
         catch (CanceledOperationException)
         {
            //the user cancelled the search
         }
```

## Constructors

### CanceledOperationException()()()
Creates a CanceledOperationException object

**Syntax:**
```csharp
public CanceledOperationException()
```

---

### CanceledOperationException
Creates a CanceledOperationException object

**Syntax:**
```csharp
public CanceledOperationException(
	string message
)
```

---

### CanceledOperationException
Creates a CanceledOperationException object

**Syntax:**
```csharp
protected CanceledOperationException(
	SerializationInfo info,
	StreamingContext context
)
```

---

### CanceledOperationException
Creates a CanceledOperationException object

**Syntax:**
```csharp
public CanceledOperationException(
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
