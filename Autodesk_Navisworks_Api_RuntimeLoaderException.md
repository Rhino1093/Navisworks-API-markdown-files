# RuntimeLoaderException Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
This exception, when thrown, indicates that the controls API is being used but a valid Navisworks Runtime
  cannot be found on the system. For example, when no Navisworks product is installed. For more information on using the Navisworks Controls API, seeUsing the Controlsin the'Developer guide'. Using the Controls 'Developer guide'

## Examples
```csharp
try
{
   //Set to multiple document mode
   Autodesk.Navisworks.Api.Controls.ApplicationControl.ApplicationType = ApplicationType.MultipleDocument;

   //Initialise the api
   Autodesk.Navisworks.Api.Controls.ApplicationControl.Initialize();

   Application.EnableVisualStyles();
   Application.SetCompatibleTextRenderingDefault(false);
   Application.Run(new MDIViewer());

   //Finish use of the API.
   Autodesk.Navisworks.Api.Controls.ApplicationControl.Terminate();
}
catch (Autodesk.Navisworks.Api.RuntimeLoaderException)
{
   MessageBox.Show(
      "The program is trying to use a Navisworks control but the control" +
      "can't find a Navisworks runtime to use. For example if no Navisworks product is installed.");

}
```

## Constructors

### RuntimeLoaderException()()()
Creates a RuntimeLoaderException

**Syntax:**
```csharp
public RuntimeLoaderException()
```

---

### RuntimeLoaderException
Creates a RuntimeLoaderException

**Syntax:**
```csharp
public RuntimeLoaderException(
	string message
)
```

---

### RuntimeLoaderException
Creates a RuntimeLoaderException

**Syntax:**
```csharp
protected RuntimeLoaderException(
	SerializationInfo info,
	StreamingContext context
)
```

---

### RuntimeLoaderException
Creates a RuntimeLoaderException

**Syntax:**
```csharp
public RuntimeLoaderException(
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
