# DocumentControl Class
**Namespace:** Autodesk.Navisworks.Api.Controls


## Examples
```csharp
//Dialog for selecting the Location of the file toolStripMenuItem1 open
OpenFileDialog dlg = new OpenFileDialog();

//Ask user for file location
if (dlg.ShowDialog() == DialogResult.OK)
{
   //If the user has selected a valid location, then tell DocumentControl to open the file
   //As DocumentCtrl is linked to ViewControl
   documentControl.Document.TryOpenFile(dlg.FileName);
}
```

## Constructors

### DocumentControl()()()
Default constructor for DocumentControl

**Syntax:**
```csharp
public DocumentControl()
```

---

### DocumentControl
Overloaded constructor for DocumentControl.
This should be used where possible.

**Syntax:**
```csharp
public DocumentControl(
	IContainer container
)
```

---

## Properties

### Container
Gets the container for the component.

---

### DesignMode
Gets a value indicating whether the component is currently in design mode.

---

### Document
Gets a reference to the Navisworks Document

**Syntax:**
```csharp
public Document Document { get; }
```

---

### Events
Gets the list of event handlers that are attached to this component.

---

### Site
Gets or sets the site of the component.

---

## Methods

### Dispose()()()
Releases all resources used by theMarshalByValueComponent.

---

### Dispose
**Syntax:**
```csharp
[HandleProcessCorruptedStateExceptionsAttribute]
protected override void Dispose(
	bool A_0
)
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
[To be supplied.]

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetService
Gets the implementer of theIServiceProvider.

---

### GetType
Gets theTypeof the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### SetAsMainDocument
Set this control's document as the main document for the application. This should be called
once at the beginning of the application. This DocumentControl should last for the lifetime
of the application and be the last DocumentControl to be disposed when the application terminates.

**Syntax:**
```csharp
public void SetAsMainDocument()
```

---

### ShowCullingOptionsGui
Shows the modal dialog for Culling Options.

**Syntax:**
```csharp
public void ShowCullingOptionsGui()
```

---

### ToString
Returns aStringcontaining the name of theComponent, if any. This method should not be overridden.

---

## Events

### Disposed
Adds an event handler to listen to theDisposedevent on the component.

---
