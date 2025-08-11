# ApplicationControl Class
**Namespace:** Autodesk.Navisworks.Api.Controls

## Remarks
Allows initialization/shutdown of the API when using Navisworks controls. 
  Note that this is not the same as automation as you haven't got a full Navisworks application running.


## Properties

### ApplicationType
Specifies the type of application that will be built using Navisworks controls. The
default is MultipleDocument.
Must be called beforeInitialize.

**Syntax:**
```csharp
public static ApplicationType ApplicationType { get; set; }
```

**Examples:**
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

---

### CloseFileAfterLoad
By default Navisworks files are held open whilst being viewed.

**Syntax:**
```csharp
public static bool CloseFileAfterLoad { get; set; }
```

---

### IsHardwareAccelerationActive
Indicates whether Hardware Acceleration is actually being used.

**Syntax:**
```csharp
public static bool IsHardwareAccelerationActive { get; }
```

---

### IsHardwareAccelerationAvailable
Indicates whether Hardware Acceleration is available.

**Syntax:**
```csharp
public static bool IsHardwareAccelerationAvailable { get; }
```

---

### IsInitialized
Is the API initialized and ready for use ?

**Syntax:**
```csharp
public static bool IsInitialized { get; }
```

---

### PreferHardwareAcceleration
Specifies whether Hardware Acceleration should be used if available.

**Syntax:**
```csharp
public static bool PreferHardwareAcceleration { get; set; }
```

---

### RequestedRuntimeLanguage
Specifies the language that Navisworks should prefer (if installed).
Must be called beforeInitialize.

**Syntax:**
```csharp
public static string RequestedRuntimeLanguage { get; set; }
```

---

### SelectionBehavior
Specifies the Selection Behavior to be used during Picking.

**Syntax:**
```csharp
public static SelectionBehavior SelectionBehavior { get; set; }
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

### Initialize
Initialise the API. Safe to call multiple times, each call must have matching call
toTerminate.

**Syntax:**
```csharp
public static void Initialize()
```

**Examples:**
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

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### SetApplicationGui
Sets/clears the implementation of IApplicationGui returned byApplication.Gui.

**Syntax:**
```csharp
public static void SetApplicationGui(
	IApplicationGui gui
)
```

---

### Terminate
Terminate use of the API. Each call must have a matching call
toInitialize.

**Syntax:**
```csharp
public static void Terminate()
```

**Examples:**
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

---

### ToString
Returns aStringthat represents the currentObject.

---
