# Progress Class
**Namespace:** Autodesk.Navisworks.Api


## Examples
```csharp
/// <summary>
/// Shows the basic concept of using the Progress class
/// </summary>
private static void SimpleProgressExample()
{
   //first get reference to an instance of the Progress class
   Progress progress = Autodesk.Navisworks.Api.Application.BeginProgress();

   double stage;

   for (stage = 0.0; stage < 1.0; stage += 0.1)
   {
      //Update progress bar
      progress.Update(stage);

      //Do something for a period of time
      System.Threading.Thread.Sleep(1000);
   }

   //Update progress bar to 100%
   progress.Update(1.0);

   //notify the API that the operation has finished
   Autodesk.Navisworks.Api.Application.EndProgress();
}
```

## Properties

### IsCanceled
Determines if the operation is cancelled.

**Syntax:**
```csharp
public bool IsCanceled { get; }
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

### WorkingFileName
The working filename. Set if multiple files are being processed in this operation to give more detailed information.

**Syntax:**
```csharp
public string WorkingFileName { get; set; }
```

---

## Methods

### BeginSubOperation
Starts a sub operation. Progress in sub op between 0 and 1 maps to fraction of remaining time in main operation. Can be nested.

**Syntax:**
```csharp
public void BeginSubOperation(
	double fractionOfRemainingTime
)
```

**Examples:**
```csharp
/// <summary>
/// This illustrates using Sub processes within a progress bar
/// </summary>
private static void AdvancedProgressExample()
{
   // Get the progress indicator
   Progress progress = Autodesk.Navisworks.Api.Application.BeginProgress();

   double stage = 0.0;

   //------------------------------------------------------------------
   //Start the first stage
   //------------------------------------------------------------------
   progress.BeginSubOperation(0.33, "Stage 1"); //This takes up 33% of the remaining time for the total operation
   System.Threading.Thread.Sleep(1000);

   stage = DoWork(progress, stage, 0.33, 0.01);

   //End sub operation, pass true to tidy up the progress bar
   progress.EndSubOperation(true);


   //------------------------------------------------------------------
   //Begin second stage, update main percentage
   //------------------------------------------------------------------
   progress.BeginSubOperation(0.5, "Stage 2"); //This takes up 50% of the remaining time, ( 34% of total time)

   stage = DoWork(progress, stage, 0.67, 0.01);

   //End sub operation, pass true to tidy up the progress bar
   progress.EndSubOperation(true);


   //------------------------------------------------------------------
   //Final stage, update main percentage
   //------------------------------------------------------------------
   progress.BeginSubOperation(1.0, "Stage 3"); //This takes up all the remaining time. (33% of the total time

   stage = DoWork(progress, stage, 1.0, 0.01);

   //End sub operation, pass true to tidy up the progress bar
   progress.EndSubOperation(true);
   //------------------------------------------------------------------

   // End progress bar lifetime
   Autodesk.Navisworks.Api.Application.EndProgress();
}

/// <summary>
/// Does some arbitrary work
/// </summary>
/// <param name="progress">the progress object passed from the API</param>
/// <param name="stage">the current overall position</param>
/// <param name="maxValue">the max value for this chunk of work</param>
/// <param name="increment">what to increment the position by</param>
/// <returns></returns>
private static double DoWork(Progress progress, double stage, double maxValue, double increment)
{
   for (; stage < maxValue; stage += increment)
   {
      //Update progress bar
      progress.Update(stage);
      System.Threading.Thread.Sleep(100);
   }
   return stage;
}
```

---

### BeginSubOperation
Starts a sub operation. Progress in sub op between 0 and 1 maps to fraction of remaining time in main operation. Can be nested.

**Syntax:**
```csharp
public void BeginSubOperation(
	double fractionOfRemainingTime,
	string message
)
```

**Examples:**
```csharp
/// <summary>
/// This illustrates using Sub processes within a progress bar
/// </summary>
private static void AdvancedProgressExample()
{
   // Get the progress indicator
   Progress progress = Autodesk.Navisworks.Api.Application.BeginProgress();

   double stage = 0.0;

   //------------------------------------------------------------------
   //Start the first stage
   //------------------------------------------------------------------
   progress.BeginSubOperation(0.33, "Stage 1"); //This takes up 33% of the remaining time for the total operation
   System.Threading.Thread.Sleep(1000);

   stage = DoWork(progress, stage, 0.33, 0.01);

   //End sub operation, pass true to tidy up the progress bar
   progress.EndSubOperation(true);


   //------------------------------------------------------------------
   //Begin second stage, update main percentage
   //------------------------------------------------------------------
   progress.BeginSubOperation(0.5, "Stage 2"); //This takes up 50% of the remaining time, ( 34% of total time)

   stage = DoWork(progress, stage, 0.67, 0.01);

   //End sub operation, pass true to tidy up the progress bar
   progress.EndSubOperation(true);


   //------------------------------------------------------------------
   //Final stage, update main percentage
   //------------------------------------------------------------------
   progress.BeginSubOperation(1.0, "Stage 3"); //This takes up all the remaining time. (33% of the total time

   stage = DoWork(progress, stage, 1.0, 0.01);

   //End sub operation, pass true to tidy up the progress bar
   progress.EndSubOperation(true);
   //------------------------------------------------------------------

   // End progress bar lifetime
   Autodesk.Navisworks.Api.Application.EndProgress();
}

/// <summary>
/// Does some arbitrary work
/// </summary>
/// <param name="progress">the progress object passed from the API</param>
/// <param name="stage">the current overall position</param>
/// <param name="maxValue">the max value for this chunk of work</param>
/// <param name="increment">what to increment the position by</param>
/// <returns></returns>
private static double DoWork(Progress progress, double stage, double maxValue, double increment)
{
   for (; stage < maxValue; stage += increment)
   {
      //Update progress bar
      progress.Update(stage);
      System.Threading.Thread.Sleep(100);
   }
   return stage;
}
```

---

### Cancel
Forces operation to cancel next timeUpdate(Double)is called

**Syntax:**
```csharp
public void Cancel()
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
[HandleProcessCorruptedStateExceptionsAttribute]
protected virtual void Dispose(
	bool A_0
)
```

---

### EndSubOperation()()()
Ends the current sub operation. It may have either fully completed or ended early.

**Syntax:**
```csharp
public void EndSubOperation()
```

**Examples:**
```csharp
/// <summary>
/// This illustrates using Sub processes within a progress bar
/// </summary>
private static void AdvancedProgressExample()
{
   // Get the progress indicator
   Progress progress = Autodesk.Navisworks.Api.Application.BeginProgress();

   double stage = 0.0;

   //------------------------------------------------------------------
   //Start the first stage
   //------------------------------------------------------------------
   progress.BeginSubOperation(0.33, "Stage 1"); //This takes up 33% of the remaining time for the total operation
   System.Threading.Thread.Sleep(1000);

   stage = DoWork(progress, stage, 0.33, 0.01);

   //End sub operation, pass true to tidy up the progress bar
   progress.EndSubOperation(true);


   //------------------------------------------------------------------
   //Begin second stage, update main percentage
   //------------------------------------------------------------------
   progress.BeginSubOperation(0.5, "Stage 2"); //This takes up 50% of the remaining time, ( 34% of total time)

   stage = DoWork(progress, stage, 0.67, 0.01);

   //End sub operation, pass true to tidy up the progress bar
   progress.EndSubOperation(true);


   //------------------------------------------------------------------
   //Final stage, update main percentage
   //------------------------------------------------------------------
   progress.BeginSubOperation(1.0, "Stage 3"); //This takes up all the remaining time. (33% of the total time

   stage = DoWork(progress, stage, 1.0, 0.01);

   //End sub operation, pass true to tidy up the progress bar
   progress.EndSubOperation(true);
   //------------------------------------------------------------------

   // End progress bar lifetime
   Autodesk.Navisworks.Api.Application.EndProgress();
}

/// <summary>
/// Does some arbitrary work
/// </summary>
/// <param name="progress">the progress object passed from the API</param>
/// <param name="stage">the current overall position</param>
/// <param name="maxValue">the max value for this chunk of work</param>
/// <param name="increment">what to increment the position by</param>
/// <returns></returns>
private static double DoWork(Progress progress, double stage, double maxValue, double increment)
{
   for (; stage < maxValue; stage += increment)
   {
      //Update progress bar
      progress.Update(stage);
      System.Threading.Thread.Sleep(100);
   }
   return stage;
}
```

---

### EndSubOperation
Ends the current sub operation. It may have either fully completed or ended early.

**Syntax:**
```csharp
public void EndSubOperation(
	bool completed
)
```

**Examples:**
```csharp
/// <summary>
/// This illustrates using Sub processes within a progress bar
/// </summary>
private static void AdvancedProgressExample()
{
   // Get the progress indicator
   Progress progress = Autodesk.Navisworks.Api.Application.BeginProgress();

   double stage = 0.0;

   //------------------------------------------------------------------
   //Start the first stage
   //------------------------------------------------------------------
   progress.BeginSubOperation(0.33, "Stage 1"); //This takes up 33% of the remaining time for the total operation
   System.Threading.Thread.Sleep(1000);

   stage = DoWork(progress, stage, 0.33, 0.01);

   //End sub operation, pass true to tidy up the progress bar
   progress.EndSubOperation(true);


   //------------------------------------------------------------------
   //Begin second stage, update main percentage
   //------------------------------------------------------------------
   progress.BeginSubOperation(0.5, "Stage 2"); //This takes up 50% of the remaining time, ( 34% of total time)

   stage = DoWork(progress, stage, 0.67, 0.01);

   //End sub operation, pass true to tidy up the progress bar
   progress.EndSubOperation(true);


   //------------------------------------------------------------------
   //Final stage, update main percentage
   //------------------------------------------------------------------
   progress.BeginSubOperation(1.0, "Stage 3"); //This takes up all the remaining time. (33% of the total time

   stage = DoWork(progress, stage, 1.0, 0.01);

   //End sub operation, pass true to tidy up the progress bar
   progress.EndSubOperation(true);
   //------------------------------------------------------------------

   // End progress bar lifetime
   Autodesk.Navisworks.Api.Application.EndProgress();
}

/// <summary>
/// Does some arbitrary work
/// </summary>
/// <param name="progress">the progress object passed from the API</param>
/// <param name="stage">the current overall position</param>
/// <param name="maxValue">the max value for this chunk of work</param>
/// <param name="increment">what to increment the position by</param>
/// <returns></returns>
private static double DoWork(Progress progress, double stage, double maxValue, double increment)
{
   for (; stage < maxValue; stage += increment)
   {
      //Update progress bar
      progress.Update(stage);
      System.Threading.Thread.Sleep(100);
   }
   return stage;
}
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

### Hide
Hide the progress if it is a dialog and it needs to get out of the way of another window that is about to open.

**Syntax:**
```csharp
public void Hide()
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ReportError
Report an error immediately to the user.

**Syntax:**
```csharp
public bool ReportError(
	int errorCode
)
```

---

### ReportError
Report an error immediately to the user.

**Syntax:**
```csharp
public bool ReportError(
	int errorCode,
	string message
)
```

---

### ReportError
Report an error immediately to the user.

**Syntax:**
```csharp
public bool ReportError(
	int errorCode,
	string message,
	bool isFileError
)
```

---

### Show
Show the progress if it is a dialog and was previously hidden.

**Syntax:**
```csharp
public void Show()
```

---

### ToString
**Syntax:**
```csharp
public override string ToString()
```

---

### Update
Updates progress on the current operation or sub-operation

**Syntax:**
```csharp
public bool Update(
	double fractionDone
)
```

**Examples:**
```csharp
/// <summary>
/// Shows the basic concept of using the Progress class
/// </summary>
private static void SimpleProgressExample()
{
   //first get reference to an instance of the Progress class
   Progress progress = Autodesk.Navisworks.Api.Application.BeginProgress();

   double stage;

   for (stage = 0.0; stage < 1.0; stage += 0.1)
   {
      //Update progress bar
      progress.Update(stage);

      //Do something for a period of time
      System.Threading.Thread.Sleep(1000);
   }

   //Update progress bar to 100%
   progress.Update(1.0);

   //notify the API that the operation has finished
   Autodesk.Navisworks.Api.Application.EndProgress();
}
```

---
