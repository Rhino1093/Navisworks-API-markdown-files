# Document Class
**Namespace:** Autodesk.Navisworks.Api

## Remarks
This class corresponds to the content of an .NWC/.NWD/.NWF file with methods, properties
  and events that apply to the document as a whole.The rest of the document is divided into self contained 'DocumentParts'.
  This makes the Document structure easier to follow with a common structure that all parts follow. DocumentParts


## Properties

### ActiveSheet
Gets current active sheet

**Syntax:**
```csharp
public SheetInfo ActiveSheet { get; }
```

---

### ActiveSheetType
Gets current active sheet type

**Syntax:**
```csharp
public SheetType ActiveSheetType { get; }
```

---

### ActiveView
Gets a reference to the currently active View

**Syntax:**
```csharp
public View ActiveView { get; }
```

---

### Alignments
Gets aDocumentAlignmentsobject containing the Civil Alignment data.

**Syntax:**
```csharp
public DocumentAlignments Alignments { get; }
```

---

### CanDescribeAsAggregate
Determines if current contents can described in terms of an JSON AggregateModelDefinition object.

**Syntax:**
```csharp
public bool CanDescribeAsAggregate { get; }
```

---

### Clash
Gets the associated DocumentClash part as discoverable IDocumentClash

**Syntax:**
```csharp
public IDocumentClash Clash { get; }
```

---

### CurrentComments
Gets aDocumentCurrentCommentsobject containing the current Comments data.

**Syntax:**
```csharp
public DocumentCurrentComments CurrentComments { get; }
```

---

### CurrentFileName
Current file name.  Different from suggested file name in that
SuggestedFileName will return a friendly name for a remote file on
the basis that it expects you are trying to save locally and will
return a "Untitled" name for files that aren't saved yet.

**Syntax:**
```csharp
public string CurrentFileName { get; }
```

---

### CurrentMeasurement
Gets aDocumentCurrentMeasurementobject containing the current measurement data.

**Syntax:**
```csharp
public DocumentCurrentMeasurement CurrentMeasurement { get; }
```

---

### CurrentSearch
Gets aDocumentSearchobject containing the current search.

**Syntax:**
```csharp
public DocumentCurrentSearch CurrentSearch { get; }
```

---

### CurrentSelection
Gets aDocumentCurrentSelectionobject containing the current selection.

**Syntax:**
```csharp
public DocumentCurrentSelection CurrentSelection { get; }
```

---

### CurrentViewpoint
Gets aDocumentCurrentViewpointobject containing the current Viewpoint data.

**Syntax:**
```csharp
public DocumentCurrentViewpoint CurrentViewpoint { get; }
```

---

### Database
Gets aDocumentDatabaseobject containing embedded database.

**Syntax:**
```csharp
public DocumentDatabase Database { get; }
```

---

### DocumentInfo
Gets DocumentInfoPart

**Syntax:**
```csharp
public DocumentInfoPart DocumentInfo { get; }
```

---

### FileName
File name (or URL) for document. May be null if document is
empty or has no associated file name.

**Syntax:**
```csharp
public string FileName { get; }
```

---

### FrontRightTopViewUpVector
Returns view direction up vector to look at model from front-right-top direction.

**Syntax:**
```csharp
public Vector3D FrontRightTopViewUpVector { get; }
```

---

### FrontRightTopViewVector
Returns view direction to look at model from front-right-top direction.

**Syntax:**
```csharp
public Vector3D FrontRightTopViewVector { get; }
```

---

### FrontVector
Natural front vector for this model. Will be Zero if no front vector defined.

**Syntax:**
```csharp
public Vector3D FrontVector { get; }
```

---

### Grids
Gets aDocumentGridsobject containing the Grids data.

**Syntax:**
```csharp
public DocumentGrids Grids { get; }
```

---

### HomeView
The home view for the current document (if one is defined).

**Syntax:**
```csharp
public Viewpoint HomeView { get; }
```

---

### Hyperlinks
Gets aDocumentHyperlinksobject containing document hyperlinks.

**Syntax:**
```csharp
public DocumentHyperlinks Hyperlinks { get; }
```

---

### IsActiveTransaction
Is there a transaction in progress ?

**Syntax:**
```csharp
public bool IsActiveTransaction { get; }
```

---

### IsClear
Is document in its default (untitled, empty) state ?

**Syntax:**
```csharp
public bool IsClear { get; }
```

**Examples:**
```csharp
Autodesk.Navisworks.Api.Document doc = DocumentControl.Document;
if ( doc.IsClear() )
{
MessageBox.Show("IsClear returned true");
}
else
{
MessageBox.Show("IsClear returned false");
}
```

---

### IsDisposed
Has this document been disposed ?

**Syntax:**
```csharp
public bool IsDisposed { get; }
```

---

### IsModified
Returns true if modifications requiring a save have been performed

**Syntax:**
```csharp
public bool IsModified { get; }
```

---

### IsUndoDisabled
Gets the disabled state of the Undo mechanism.

**Syntax:**
```csharp
public bool IsUndoDisabled { get; }
```

---

### Models
Gets aDocumentModelsobject containing the current list of Models.

**Syntax:**
```csharp
public DocumentModels Models { get; }
```

---

### NextRedo
Display name of transaction that will be redone next time Redo() is called.

**Syntax:**
```csharp
public string NextRedo { get; }
```

---

### NextUndo
Display name of transaction that will be undone next time Undo() is called.

**Syntax:**
```csharp
public string NextUndo { get; }
```

---

### RightVector
Natural right vector for this model. Will be Zero if no right vector defined.

**Syntax:**
```csharp
public Vector3D RightVector { get; }
```

---

### SavedViewpoints
Gets aDocumentCurrentViewpointobject containing the current Viewpoint data.

**Syntax:**
```csharp
public DocumentSavedViewpoints SavedViewpoints { get; }
```

---

### SelectionSets
Gets theSelectionSetsstored in the document.

**Syntax:**
```csharp
public DocumentSelectionSets SelectionSets { get; }
```

---

### SuggestedFileName
Suggested file name which document could be saved to. Always a valid filename
(absolute if file already exists, relative if suggested name for new file).

**Syntax:**
```csharp
public string SuggestedFileName { get; }
```

**Examples:**
```csharp
Autodesk.Navisworks.Api.Document doc = DocumentControl.Document;
doc.SuggestedFileName = "NavisworksFile";
```

---

### Takeoff
Gets the associated DocumentTakeoff part as discoverable IDocumentTakeoff

**Syntax:**
```csharp
public IDocumentTakeoff Takeoff { get; }
```

---

### Timeliner
Gets the associated DocumentTimeliner part as discoverable IDocumentTimeliner

**Syntax:**
```csharp
public IDocumentTimeliner Timeliner { get; }
```

---

### Title
Title for document. Suitable for display in window title bar, or similar.

**Syntax:**
```csharp
public string Title { get; }
```

**Examples:**
```csharp
Autodesk.Navisworks.Api.Document doc = DocumentControl.Document;
doc.DocumentTitle = "My Document Title";
```

---

### Tool
Gets aDocumentToolobject containing the
activeTool.

**Syntax:**
```csharp
public DocumentTool Tool { get; }
```

**Examples:**
```csharp
//private System.Windows.Forms.ToolStripComboBox documentTool;

//Set the value from the document
if (documentTool.SelectedItem != null &&
   documentControl.Document.Tool != (Autodesk.Navisworks.Api.Tool)documentTool.SelectedItem)
{
   documentControl.Document.Tool.Value = (Autodesk.Navisworks.Api.Tool)documentTool.SelectedItem;
}
```

---

### Units
Units for document. Apply to all geometry, properties, transforms, viewpoints, etc. in the document.

**Syntax:**
```csharp
public Units Units { get; }
```

---

### UpVector
Natural up vector for this model. Will be Zero if no up vector defined.

**Syntax:**
```csharp
public Vector3D UpVector { get; }
```

---

### Views
Gets aReadOnlyCollectionobject
containing the current list of Views of the Document.

**Syntax:**
```csharp
public ReadOnlyCollection<View> Views { get; }
```

---

## Methods

### AppendFile
Append file with files already in document, adding to current contents.

**Syntax:**
```csharp
public void AppendFile(
	string fileName
)
```

---

### AppendFiles
Append files with files already in document, adding to current contents. More efficient than
appending each file separately.

**Syntax:**
```csharp
public void AppendFiles(
	IEnumerable<string> fileNames
)
```

---

### AppendSheet
Append contents of sheet to current active sheet.

**Syntax:**
```csharp
public void AppendSheet(
	SheetInfo sheet
)
```

---

### BeginTransaction
Returns a newTransactionobject. This is used to
batch together edits. In the future it may support rollback.

**Syntax:**
```csharp
public Transaction BeginTransaction(
	string displayName
)
```

---

### Clear
Delete entire contents of document, returning to default (untitled, empty) state.

**Syntax:**
```csharp
public void Clear()
```

---

### CloseFileHandles
Closes all file handles for currently loaded files, completing load for current sheet.
File handles may be reopened in future (e.g. when changing the active sheet).

**Syntax:**
```csharp
public void CloseFileHandles()
```

---

### ConvertSheet
Convert sheet with sheetId.

**Syntax:**
```csharp
public void ConvertSheet(
	string sheetId
)
```

---

### CreateCommentWithUniqueId
Create a Comment with an Id that is unique within this Document

**Syntax:**
```csharp
public Comment CreateCommentWithUniqueId(
	string body,
	CommentStatus status
)
```

---

### CreateCommentWithUniqueId
Create a Comment with an Id that is unique within this Document

**Syntax:**
```csharp
public Comment CreateCommentWithUniqueId(
	string body,
	CommentStatus status,
	string author
)
```

---

### DescribeAsAggregate
Describes current contents in terms of an JSON AggregateModelDefinition object.

**Syntax:**
```csharp
public string DescribeAsAggregate()
```

---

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
protected virtual void Dispose(
	bool A_0
)
```

---

### EndDisableUndo
Decrements an internal counter that determines if the undo mechanism is disabled.
As the count goes from 1 to 0 Undo is re-enabled. Should be used with a matched
call to StartDisableUndo.

**Syntax:**
```csharp
public void EndDisableUndo()
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### ExportAsDwf
Exports the document as a 'DWF' file.

**Syntax:**
```csharp
public void ExportAsDwf(
	string fileName
)
```

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GenerateImage
Generates an Image for this Document.

**Syntax:**
```csharp
public Bitmap GenerateImage(
	ImageGenerationStyle style,
	int width,
	int height,
	bool enableSectioning
)
```

---

### GenerateImage
Generates an Image for this Document.

**Syntax:**
```csharp
public Bitmap GenerateImage(
	ImageGenerationStyle style,
	int width,
	int height,
	double maxTimeHint,
	bool enableSectioning
)
```

---

### GetBoundingBox
Returns the bounding box for the entire document.

**Syntax:**
```csharp
public BoundingBox3D GetBoundingBox(
	bool ignoreHidden
)
```

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetPointInfo
Returns information relevant to the specified point.

**Syntax:**
```csharp
public IEnumerable<PointInfo> GetPointInfo(
	Point3D worldPoint
)
```

---

### GetType
Gets theTypeof the current instance.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### MergeFile
Merge file into document, merging with current contents, ignoring duplicates.

**Syntax:**
```csharp
public void MergeFile(
	string fileName
)
```

---

### MergeFiles
Merge files with files already in document, merging with current contents. More efficient than
merging each file separately.

**Syntax:**
```csharp
public void MergeFiles(
	IEnumerable<string> fileNames
)
```

---

### MergeSheet
Merge contents of sheet to current active sheet, ignoring duplicates.

**Syntax:**
```csharp
public void MergeSheet(
	SheetInfo sheet
)
```

---

### OpenAggregate
Loads aggregate into document, replacing current contents.

**Syntax:**
```csharp
public void OpenAggregate(
	string aggregateJson,
	string progressMedia
)
```

---

### OpenFile
Load file into document, replacing current contents.

**Syntax:**
```csharp
public void OpenFile(
	string fileName
)
```

---

### PublishFile
Publish contents of document to a file.

**Syntax:**
```csharp
public void PublishFile(
	string fileName,
	PublishProperties properties
)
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

### Redo
Redoes the last completed transaction and makes it available for Undo again.

**Syntax:**
```csharp
public void Redo()
```

---

### RemoveFile
Remove the file with the provided index from the document.

**Syntax:**
```csharp
public void RemoveFile(
	int index
)
```

---

### ResolveReference
Finds an item specified by the reference within this document.

**Syntax:**
```csharp
public SavedItem ResolveReference(
	SavedItemReference reference
)
```

---

### Rollback
Rolls back (undoes) the last completed transaction. It will not be available for Redo.

**Syntax:**
```csharp
public void Rollback()
```

---

### SaveFile
Save contents of document to a file.

**Syntax:**
```csharp
public void SaveFile(
	string fileName
)
```

---

### SaveFile
Save contents of document to a file using a specific file version.

**Syntax:**
```csharp
public void SaveFile(
	string fileName,
	DocumentFileVersion fileVersion
)
```

---

### SetActiveSheet
Switch to the sheet with Id sheetId.

**Syntax:**
```csharp
public void SetActiveSheet(
	string sheetId
)
```

---

### SetGraduatedBackground
Sets a graduated background.

**Syntax:**
```csharp
public void SetGraduatedBackground(
	Color topColor,
	Color bottomColor
)
```

---

### SetHorizonBackground
Sets a horizon background.

**Syntax:**
```csharp
public void SetHorizonBackground(
	Color skyTopColor,
	Color skyBottomColor,
	Color groundTopColor,
	Color groundBottomColor
)
```

---

### SetPlainBackground
Sets a plain background.

**Syntax:**
```csharp
public void SetPlainBackground(
	Color color
)
```

---

### ShowMatchingItemInSheet
Search for items with same guid in item, if have, make the sheet with sheetId active,
and select the matching model items.

**Syntax:**
```csharp
public void ShowMatchingItemInSheet(
	string sheetId,
	ModelItem item
)
```

---

### StartDisableUndo
Increments an internal counter that determines if the undo mechanism is disabled.
As the count goes from 0 to 1 Undo is disabled. Should be used with a matched call
to EndDisableUndo.

**Syntax:**
```csharp
public void StartDisableUndo()
```

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---

### TryAppendFile
Try to append file with files already in document, adding to current contents.

**Syntax:**
```csharp
public bool TryAppendFile(
	string fileName
)
```

---

### TryAppendFiles
Try to append files with files already in document, adding to current contents. More efficient than
appending each file separately.

**Syntax:**
```csharp
public bool TryAppendFiles(
	IEnumerable<string> fileNames
)
```

---

### TryAppendSheet
Try to append contents of sheet to current active sheet.

**Syntax:**
```csharp
public bool TryAppendSheet(
	SheetInfo sheet
)
```

---

### TryCloseFileHandles
Try to close all file handles for currently loaded files, completing load for current sheet.
File handles may be reopened in future (e.g. when changing the active sheet).

**Syntax:**
```csharp
public bool TryCloseFileHandles()
```

---

### TryConvertSheet
Try to Convert sheet with sheetId.

**Syntax:**
```csharp
public bool TryConvertSheet(
	string sheetId
)
```

---

### TryDescribeAsAggregate
Describes current contents in terms of an JSON AggregateModelDefinition object.

**Syntax:**
```csharp
public bool TryDescribeAsAggregate(
	out string aggregateJson
)
```

---

### TryMergeFile
Try to merge file into document, merging with current contents, ignoring duplicates.

**Syntax:**
```csharp
public bool TryMergeFile(
	string fileName
)
```

---

### TryMergeFiles
Try to merge files with files already in document, merging with current contents. More efficient than
merging each file separately.

**Syntax:**
```csharp
public bool TryMergeFiles(
	IEnumerable<string> fileNames
)
```

---

### TryMergeSheet
Try to merge contents of sheet to current active sheet, ignoring duplicates.

**Syntax:**
```csharp
public bool TryMergeSheet(
	SheetInfo sheet
)
```

---

### TryOpenAggregate
Try to load aggregate into document, replacing current contents..

**Syntax:**
```csharp
public bool TryOpenAggregate(
	string aggregateJson,
	string progressMedia
)
```

---

### TryOpenFile
Try to load file into document, replacing current contents.

**Syntax:**
```csharp
public bool TryOpenFile(
	string fileName
)
```

---

### TryPublishFile
Try to publish contents of document to a file.

**Syntax:**
```csharp
public bool TryPublishFile(
	string fileName,
	PublishProperties properties
)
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

### TryRedo
Tries to redo the last completed transaction and make it available for Undo again.

**Syntax:**
```csharp
public bool TryRedo()
```

---

### TryRemoveFile
Try to remove the file with the provided index from the document.

**Syntax:**
```csharp
public bool TryRemoveFile(
	int index
)
```

---

### TryRollback
Tries to roll back (undo) the last completed transaction and make it available for Redo.

**Syntax:**
```csharp
public bool TryRollback()
```

---

### TrySaveFile
Try to save contents of document to a file.

**Syntax:**
```csharp
public bool TrySaveFile(
	string fileName
)
```

---

### TrySaveFile
Try to save contents of document to a file using a specific file version.

**Syntax:**
```csharp
public bool TrySaveFile(
	string fileName,
	DocumentFileVersion fileVersion
)
```

---

### TrySetActiveSheet
Try to switch to the sheet with Id sheetId.

**Syntax:**
```csharp
public bool TrySetActiveSheet(
	string sheetId
)
```

---

### TryUndo
Tries to undo the last completed transaction and make it available for Redo.

**Syntax:**
```csharp
public bool TryUndo()
```

---

### Undo
Undoes the last completed transaction and makes it available for Redo.

**Syntax:**
```csharp
public void Undo()
```

---

### UpdateFiles
Updates loaded files to match files on disk (i.e. if file has been changed
since it was first loaded).

**Syntax:**
```csharp
public bool UpdateFiles()
```

---

## Events

### ActiveSheetChanged
Occurs when theActiveSheethas changed.

**Syntax:**
```csharp
public event EventHandler<EventArgs> ActiveSheetChanged
```

---

### ActiveSheetChanging
Occurs when theActiveSheetis about to change.

**Syntax:**
```csharp
public event EventHandler<EventArgs> ActiveSheetChanging
```

---

### ActiveViewChanged
Occurs when theActiveViewhas changed

**Syntax:**
```csharp
public event EventHandler<EventArgs> ActiveViewChanged
```

---

### ActiveViewChanging
Occurs when theActiveViewis about to change

**Syntax:**
```csharp
public event EventHandler<EventArgs> ActiveViewChanging
```

---

### FileNameChanged
Occurs when the file name of the Document is changed.

**Syntax:**
```csharp
public event EventHandler<EventArgs> FileNameChanged
```

---

### FileSaved
Occurs when the document has been saved into a file

**Syntax:**
```csharp
public event EventHandler<FileSaveEventArgs> FileSaved
```

---

### FileSaving
Occurs when the document is about to be saved into a file

**Syntax:**
```csharp
public event EventHandler<FileSaveEventArgs> FileSaving
```

---

### FilesUpdated
Occurs when the document has updated files.

**Syntax:**
```csharp
public event EventHandler<FileUpdateEventArgs> FilesUpdated
```

---

### FilesUpdating
Occurs when the document is about to update files.

**Syntax:**
```csharp
public event EventHandler<FileUpdateEventArgs> FilesUpdating
```

---

### TransactionBeginning
Occurs when a Transaction (multiple batched edits) begins, before any of the edits
in the transaction take place.

**Syntax:**
```csharp
public event EventHandler<EventArgs> TransactionBeginning
```

---

### TransactionEnded
Occurs when a Transaction (multiple batched edits) has ended and all
the edits have been completed or rolled back.

**Syntax:**
```csharp
public event EventHandler<EventArgs> TransactionEnded
```

---

### UnitsChanged
Occurs when the units of the Document are changed.

**Syntax:**
```csharp
public event EventHandler<EventArgs> UnitsChanged
```

---

### ViewAdded
Occurs when aViewhas been added to theViewscollection. Typically soon after the View has been created.

**Syntax:**
```csharp
public event EventHandler<ViewEventArgs> ViewAdded
```

---

### ViewRemoved
Occurs when aViewhas been removed from theViewscollection. Typically shortly before the View is destroyed.

**Syntax:**
```csharp
public event EventHandler<ViewEventArgs> ViewRemoved
```

---

## Extension Method

### GetClash
Extension method to provide a handy GetClash() method on Document.

**Syntax:**
```csharp
public static DocumentClash GetClash(
	this Document doc
)
```

---

### GetTakeoff
Extension method to provide a handy GetTakeoff() method on Document

**Syntax:**
```csharp
public static DocumentTakeoff GetTakeoff(
	this Document doc
)
```

---

### GetTimeliner
Extension method to provide a handy GetTimeliner() method on Document

**Syntax:**
```csharp
public static DocumentTimeliner GetTimeliner(
	this Document doc
)
```

---
