# ProgressUpdatingEventArgs Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
Application.ProgressUpdating

## Examples
```csharp
Autodesk.Navisworks.Api.Application.ProgressBeginning += new EventHandler<Autodesk.Navisworks.Api.ProgressBeginningEventArgs>(Application_ProgressBeginning);

   Autodesk.Navisworks.Api.Application.ProgressSubOperationBegan += new EventHandler<Autodesk.Navisworks.Api.ProgressSubOperationBeganEventArgs>(Application_ProgressSubOperationBegan);

   Autodesk.Navisworks.Api.Application.ProgressUpdating += new EventHandler<Autodesk.Navisworks.Api.ProgressUpdatingEventArgs>(Application_ProgressUpdating);

   Autodesk.Navisworks.Api.Application.ProgressErrorReporting += new EventHandler<Autodesk.Navisworks.Api.ProgressErrorReportingEventArgs>(Application_ProgressErrorReporting);

   Autodesk.Navisworks.Api.Application.ProgressMessageReporting += new EventHandler<Autodesk.Navisworks.Api.ProgressMessageReportingEventArgs>(Application_ProgressMessageReporting);

   Autodesk.Navisworks.Api.Application.ProgressSubOperationEnded += new EventHandler<Autodesk.Navisworks.Api.ProgressSubOperationEndedEventArgs>(Application_ProgressSubOperationEnded);

   Autodesk.Navisworks.Api.Application.ProgressEnded += new EventHandler<Autodesk.Navisworks.Api.ProgressEndedEventArgs>(Application_ProgressEnded);

   progressBar.ProgressBar.Maximum = 100;
//The following are the declarations for controls in a windows form
//private System.Windows.Forms.StatusStrip statusStrip;
//private System.Windows.Forms.ToolStripStatusLabel statusText;
//private System.Windows.Forms.ToolStripProgressBar progressBar;
//private System.Windows.Forms.ToolStripStatusLabel statusSubText;
void Application_ProgressUpdating(object sender, Autodesk.Navisworks.Api.ProgressUpdatingEventArgs e)
{
   int value = Convert.ToInt32(e.OverallFractionDone * 100.000);
   if (progressBar.ProgressBar.Value != value)
   {
      progressBar.ProgressBar.Value = value;
      e.Handled = true;
      statusStrip.Refresh();
   }
}
```

## Properties

### Canceled
Sets a value indicating whether the operation should be canceled.

**Syntax:**
```csharp
public bool Canceled { get; set; }
```

---

### Handled
Sets a value that indicates whether the event handler has completely handled
the event or whether the system should continue its own processing.

**Syntax:**
```csharp
public bool Handled { get; set; }
```

---

### OverallFractionDone
Gets the fraction of the overall progress operation that has been done. Displayed in title bar
of Navisworks progress dialog.

**Syntax:**
```csharp
public double OverallFractionDone { get; set; }
```

---

### Progress
Gets a reference to theProgressclass instance relating to this Event.

**Syntax:**
```csharp
public Progress Progress { get; set; }
```

---

### SubOperationFractionDone
Gets the fraction of the current progress sub-operation that has been done. Displayed in the progress
bar of the Navisworks progress dialog.

**Syntax:**
```csharp
public double SubOperationFractionDone { get; set; }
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
