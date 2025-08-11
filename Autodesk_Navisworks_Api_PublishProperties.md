# PublishProperties Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
This class identifies the Navisworks properties involved in publishing a file. The current PublishProperties applicable to theModelcan be accessed byModel.PublishProperties. Model Model.PublishProperties To publish a Navisworks file with a set of PublishProperties use either of the following: Document.PublishFile Document.TryPublishFile

## Examples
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

## Constructors

### PublishProperties()()()
Default constructor

**Syntax:**
```csharp
public PublishProperties()
```

---

### PublishProperties
Copy constructor

**Syntax:**
```csharp
public PublishProperties(
	PublishProperties value
)
```

---

## Properties

### AllowResave
Can the file be resaved after it has been published ?

**Syntax:**
```csharp
public bool AllowResave { get; set; }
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

### Author
Who created data ?

**Syntax:**
```csharp
public string Author { get; set; }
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

### Comments
Any comments

**Syntax:**
```csharp
public string Comments { get; set; }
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

### Copyright
Any copyright statement

**Syntax:**
```csharp
public string Copyright { get; set; }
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

### DisplayAtPassword
Should the publish properties be displayed when asking the user for a password ?

**Syntax:**
```csharp
public bool DisplayAtPassword { get; set; }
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

### DisplayOnOpen
Should the publish properties be displayed when the published file is opened ?

**Syntax:**
```csharp
public bool DisplayOnOpen { get; set; }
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

### EmbedDatabaseProperties
Should any properties from linked databases be embedded in the published file ?

**Syntax:**
```csharp
public bool EmbedDatabaseProperties { get; set; }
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

### EmbedTextures
Should any externally referenced files be embedded in the published file ?

**Syntax:**
```csharp
public bool EmbedTextures { get; set; }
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

### ExpiryDate
Date that content expires. Only valid if HasExpiryDate is true.

**Syntax:**
```csharp
public DateTime ExpiryDate { get; set; }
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

### HasBeenResaved
Has the published file been resaved (and possibly modified) since it was published ?

**Syntax:**
```csharp
public bool HasBeenResaved { get; }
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

### HasExpiryDate
Is there a valid expiry date ?

**Syntax:**
```csharp
public bool HasExpiryDate { get; }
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

### HasPassword
Is the content password protected ?

**Syntax:**
```csharp
public bool HasPassword { get; }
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

### Keywords
Any keywords for searching

**Syntax:**
```csharp
public string Keywords { get; set; }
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

### PreventObjectPropertyExport
Should normal object properties be removed from the published file ?

**Syntax:**
```csharp
public bool PreventObjectPropertyExport { get; set; }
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

### PublishDate
Date of publication

**Syntax:**
```csharp
public DateTime PublishDate { get; set; }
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

### PublishedFor
Who's the data intended for ?

**Syntax:**
```csharp
public string PublishedFor { get; set; }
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

### Publisher
Who published data ?

**Syntax:**
```csharp
public string Publisher { get; set; }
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

### Subject
Subject

**Syntax:**
```csharp
public string Subject { get; set; }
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

### Title
Title of published content

**Syntax:**
```csharp
public string Title { get; set; }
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
Determines whether the specified object and the current object refer to the same
underlying native object. Returns false if either object has been disposed.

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

### RemoveExpiryDate
Remove any expiry date that has been set

**Syntax:**
```csharp
public void RemoveExpiryDate()
```

---

### RemovePassword
Remove any password that has been set

**Syntax:**
```csharp
public void RemovePassword()
```

---

### SetPassword
Set a password to protect the content with when published

**Syntax:**
```csharp
public void SetPassword(
	string password
)
```

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---
