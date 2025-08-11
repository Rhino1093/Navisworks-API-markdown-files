# Comment Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
Comments comprise a body of text, an author, a creation date, an ID, and a status. They can be added to any item that derives fromSavedItem. SavedItem

## Examples
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Windows.Forms;

using System.Text;

using Autodesk.Navisworks.Api.Controls;

      static public Point3D GetCentrePointOfSelection()
      {
         Point3D centreOfBox = null;

         //check that selection is valid
         if (!Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.IsEmpty)
         {
            //Get bounding box of the selection
            BoundingBox3D bb3d =
               Autodesk.Navisworks.Api.Application.ActiveDocument.CurrentSelection.SelectedItems.BoundingBox();

            //get the centre point
            centreOfBox = bb3d.Center;
         }

         //return the vector
         return centreOfBox;
      }
```

## Constructors

### Comment
Create a comment from a copy of another comment

**Syntax:**
```csharp
public Comment(
	Comment from
)
```

---

### Comment
Create a comment without a meaningfull id using current user as author. Use Document.CreateCommentWithUniqueId to create a comment with an unique id within a particular Document.

**Syntax:**
```csharp
public Comment(
	string body,
	CommentStatus status
)
```

---

### Comment
Create a comment without a meaningfull id. Use Document.CreateCommentWithUniqueId to create a comment with an unique id within a particular Document.

**Syntax:**
```csharp
public Comment(
	string body,
	CommentStatus status,
	string author
)
```

---

## Properties

### Author
Author (creator) of comment

**Syntax:**
```csharp
public string Author { get; }
```

---

### Body
Body of comment

**Syntax:**
```csharp
public string Body { get; }
```

---

### CreationDate
Date and time at which comment was created

**Syntax:**
```csharp
public DateTime CreationDate { get; }
```

---

### Id
Comment identifier. Unique within a Document. 0 if no meaningful id.

**Syntax:**
```csharp
public long Id { get; }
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

### Status
Status of comment

**Syntax:**
```csharp
public CommentStatus Status { get; }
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
