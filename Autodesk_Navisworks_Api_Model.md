# Model Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
Instances ofModelin a Document can be accessed by iterating throughDocument.Models, which is an instance ofDocumentModels. Document.Models DocumentModels For more information on this class seeStructure of the Navisworks .NET APIin the'Developer guide'. Structure of the Navisworks .NET API 'Developer guide'


## Properties

### Creator
Name of creating file loader or design application. Null if unknown.

**Syntax:**
```csharp
public string Creator { get; }
```

---

### FileName
Filename this model was loaded from

**Syntax:**
```csharp
public string FileName { get; }
```

---

### FrontVector
Preferred front vector for model. Will be zero if no front vector defined.

**Syntax:**
```csharp
public UnitVector3D FrontVector { get; }
```

---

### Guid
Globally unique identifier for this model

**Syntax:**
```csharp
public Guid Guid { get; }
```

---

### HasFrontVector
Is there a front vector defined for model ?

**Syntax:**
```csharp
public bool HasFrontVector { get; }
```

---

### HasNorthVector
Is there a north vector defined for model ?

**Syntax:**
```csharp
public bool HasNorthVector { get; }
```

---

### HasRightVector
Is there a right vector defined for model ?

**Syntax:**
```csharp
public bool HasRightVector { get; }
```

---

### HasUpVector
Is there an up vector defined for model ?

**Syntax:**
```csharp
public bool HasUpVector { get; }
```

---

### IsDisposed
Gets a value indicating whether the object has been disposed and is no longer available.

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsReadOnly
**Syntax:**
```csharp
public override bool IsReadOnly { get; }
```

---

### IsTransformReflected
Is the transform reflected.

**Syntax:**
```csharp
public bool IsTransformReflected { get; }
```

---

### NorthVector
Preferred north vector for model. Will be zero if no north vector defined.

**Syntax:**
```csharp
public UnitVector3D NorthVector { get; }
```

---

### PublishProperties
Properties specified when model was last published. Will be null if model has not been published.

**Syntax:**
```csharp
public PublishProperties PublishProperties { get; }
```

**Examples:**
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public void PublishFile()
      {
         //Create the PublishProperties object
         PublishProperties properties = new PublishProperties();

         //Set the published file's properties
         properties.AllowResave = true;
         properties.Author = "Mr A.N. Other";
         properties.Comments = "this is the comment for the file";
         properties.Copyright = "Autodesk Ltd. 2010";
         properties.DisplayAtPassword = true;
         properties.DisplayOnOpen = true;
         properties.EmbedDatabaseProperties = true;
         properties.EmbedTextures = true;
         properties.ExpiryDate = new DateTime(2099, 12, 31);
         properties.Keywords = string.Empty;
         properties.PreventObjectPropertyExport = false;
         properties.PublishDate = DateTime.Now;
         properties.PublishedFor = "Mrs. Other";
         properties.Publisher = "A. Person";
         properties.Subject = "The subject field";
         properties.Title = "Title of the content";
         properties.SetPassword("Password");


         //create the published NWD
         try
         {
            Autodesk.Navisworks.Api.Application.ActiveDocument.PublishFile(@"C:\publishedFile.nwd", properties);
         }
         catch (Autodesk.Navisworks.Api.DocumentFileException)
         {
            //Failed to publish ile, perhaps try saving in
            //an alternate location using the exception safe method
            if (!Autodesk.Navisworks.Api.Application.ActiveDocument.TryPublishFile(@"C:\publishedFile2.nwd", properties))
            {
               MessageBox.Show("Failed to publish the file");
            }
         }
         catch (System.InvalidOperationException)
         {
            MessageBox.Show("Document is clear");
         }
      }
```

---

### RightVector
Preferred right vector for model. Will be zero if no right vector defined.

**Syntax:**
```csharp
public UnitVector3D RightVector { get; }
```

---

### RootItem
Root item of the model hierarchy corresponding to this model

**Syntax:**
```csharp
public ModelItem RootItem { get; }
```

---

### SchemaDefinitions
Schema definitions in use by this model.

**Syntax:**
```csharp
public SchemaDefinitionCollection SchemaDefinitions { get; }
```

---

### SourceFileName
Original source filename this model was first converted from. Null if unknown.

**Syntax:**
```csharp
public string SourceFileName { get; }
```

---

### SourceGuid
Get original Guid that this model was created with. Guid may be modified to ensure all models within a sheet have unique Guids. If the same model is appended to a sheet twice, each model has the same SourceGuid but different Guids.

**Syntax:**
```csharp
public Guid SourceGuid { get; }
```

---

### Transform
Transform applied to the model.

**Syntax:**
```csharp
public Transform3D Transform { get; }
```

---

### Units
Units in which dimensions of this model are defined

**Syntax:**
```csharp
public Units Units { get; }
```

---

### UpVector
Preferred up vector for model. Will be zero if no up vector defined.

**Syntax:**
```csharp
public UnitVector3D UpVector { get; }
```

---

## Methods

### Dispose()()()
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

**Syntax:**
```csharp
public void Dispose()
```

---

### Dispose
**Syntax:**
```csharp
[HandleProcessCorruptedStateExceptionsAttribute]
protected virtual void Dispose(
	bool A_0
)
```

---

### Equals
**Syntax:**
```csharp
public override bool Equals(
	Object obj
)
```

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

**Syntax:**
```csharp
protected override void Finalize()
```

---

### GetHashCode
**Syntax:**
```csharp
public override int GetHashCode()
```

---

### GetType
Gets theTypeof the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---
