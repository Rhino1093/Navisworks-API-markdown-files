# IApplicationGui Interface Class
**Namespace:** Autodesk.Navisworks.Api.ApplicationParts

## Remarks
This interface defines the GUI of the application which is hosting the API. When using the Controls API this interface should be implemented and an instance passed through to the API usingApplicationControl.SetApplicationGui. ApplicationControl.SetApplicationGui A key part of this interface defines theMain Windowused as the parent window for dialogs and message boxes. Main Window


## Properties

### MainWindow
Get the main window of the application. Use as parent window for dialogs and message boxes.

**Syntax:**
```csharp
IWin32Window MainWindow { get; }
```

**Examples:**
```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using System.Text;

//Add two new namespaces
using Autodesk.Navisworks.Api;
using Autodesk.Navisworks.Api.Plugins;


namespace BasicPlugIn
{
   [PluginAttribute("BasicPlugIn.ABasicPlugin",                   //Plugin name
                    "ADSK",                                       //4 character Developer ID or GUID
                    ToolTip = "BasicPlugIn.ABasicPlugin tool tip",//The tooltip for the item in the ribbon
                    DisplayName = "Hello World Plugin")]          //Display name for the Plugin in the Ribbon

   public class ABasicPlugin : AddInPlugin                        //Derives from AddInPlugin
   {
      public override int Execute(params string[] parameters)
      {
         MessageBox.Show(Autodesk.Navisworks.Api.Application.Gui.MainWindow, "Hello World");
         return 0;
      }
   }
}
```

---

### ServerType
Sign In server type.

**Syntax:**
```csharp
ServerType ServerType { get; }
```

---

### SignInUserId
The internal user ID of the user currently logged in. The user ID will be null if no user is logged in.

**Syntax:**
```csharp
string SignInUserId { get; }
```

---

### SignInUserName
The current authenticated user's Autodesk ID.

**Syntax:**
```csharp
string SignInUserName { get; }
```

---

## Methods

### GetDockPanePluginVisibility
Called when a DockPanePlugin gets it's Visible property

**Syntax:**
```csharp
bool GetDockPanePluginVisibility(
	string pluginId
)
```

---

### IsSignedIn
Reports if there is an authenticated user.

**Syntax:**
```csharp
bool IsSignedIn()
```

---

### SetDockPanePluginActive
Called when a DockPanePlugin activates the plugin pane.

**Syntax:**
```csharp
void SetDockPanePluginActive(
	string pluginId
)
```

---

### SetDockPanePluginVisibility
Called when a DockPanePlugin sets it's Visible property

**Syntax:**
```csharp
void SetDockPanePluginVisibility(
	string pluginId,
	bool visible
)
```

---

### SetRaiseIdle
AllowsIdleto be raised.

**Syntax:**
```csharp
void SetRaiseIdle(
	Action<EventArgs> raiseIdle
)
```

---

### SignIn
Authenticate with Autodesk ID. Popup generic sign-in UI in Navisworks to allow users to enter the credentials.

**Syntax:**
```csharp
bool SignIn()
```

---

### SignOut
Sign-out the current authenticated user.

**Syntax:**
```csharp
bool SignOut()
```

---

## Events

### Closed
Occurs when the Gui (including the main window) is about to close.

**Syntax:**
```csharp
event EventHandler Closed
```

---

### Closing
Occurs when the Gui is about to close and can be handled to cancel closure.

**Syntax:**
```csharp
event CancelEventHandler Closing
```

---

### ServerTypeChanged
Occurs when the server type changes.

**Syntax:**
```csharp
event EventHandler ServerTypeChanged
```

---

### SignedIn
Occurs when user signs in.

**Syntax:**
```csharp
event EventHandler SignedIn
```

---

### SignedOut
Occurs when user has signed out.

**Syntax:**
```csharp
event EventHandler SignedOut
```

---

### SigningOut
Occurs when user is signing out.

**Syntax:**
```csharp
event EventHandler SigningOut
```

---
