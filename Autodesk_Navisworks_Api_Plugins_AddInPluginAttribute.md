# AddInPluginAttribute Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
AddInPlugincan be used as a base class for adding an executable plugin to Navisworks and optionally the GUI. AddInPlugin This attribute (AddInPluginAttribute) sets various properties for the Addin. The attributePluginAttributemust be applied as this provides the unique information relating to any plug-in. PluginAttribute SeePlug-insandWriting Plug-ins for Navisworksfor more information on creating plug-ins. Plug-ins Writing Plug-ins for Navisworks NotePlease note that Navisworks Freedom does not provide support for plug-ins.

## Examples
```csharp
[PluginAttribute("MessageSenderReceiver.MessageReceiver",     //Plugin name
                 "ADSK")]                                     //4 character Developer ID or GUID
[AddInPluginAttribute(AddInLocation.None)]                    //Identifies this as an Addin Plugin, that will not display in the ribbon
public class MessageReceiver : AddInPlugin                    //Derives from AddInPlugin
{
   public override int Execute(params string[] parameters)
   {
      //initialise a buffer to store the message
      String buffer = string.Empty;

      //Iterate the parameters and build the complete message
      foreach (String param in parameters)
      {
         buffer = buffer + "\r\n" + param;
      }

      //create the dialog to display to the user
      MessageReceived messageReceived = new MessageReceived();

      //assign the message to be displayed
      messageReceived.Message = buffer;

      //Show the dialog
      messageReceived.ShowDialog(Autodesk.Navisworks.Api.Application.Gui.MainWindow);

      //return the the caller the value given by the user
      return messageReceived.ReturnValue;
   }
}
```

## Constructors

### AddInPluginAttribute
Constructor AddInPluginAttribute, takes a single parameter giving the location of the Plugin in the Navisworks menus system

**Syntax:**
```csharp
public AddInPluginAttribute(
	AddInLocation location
)
```

**Examples:**
```csharp
[PluginAttribute("MessageSenderReceiver.MessageReceiver",     //Plugin name
                 "ADSK")]                                     //4 character Developer ID or GUID
[AddInPluginAttribute(AddInLocation.None)]                    //Identifies this as an Addin Plugin, that will not display in the ribbon
public class MessageReceiver : AddInPlugin                    //Derives from AddInPlugin
{
   public override int Execute(params string[] parameters)
   {
      //initialise a buffer to store the message
      String buffer = string.Empty;

      //Iterate the parameters and build the complete message
      foreach (String param in parameters)
      {
         buffer = buffer + "\r\n" + param;
      }

      //create the dialog to display to the user
      MessageReceived messageReceived = new MessageReceived();

      //assign the message to be displayed
      messageReceived.Message = buffer;

      //Show the dialog
      messageReceived.ShowDialog(Autodesk.Navisworks.Api.Application.Gui.MainWindow);

      //return the the caller the value given by the user
      return messageReceived.ReturnValue;
   }
}
```

---

## Properties

### CallCanExecute
Determines the conditions in which CanExecuteCommand should be called.

**Syntax:**
```csharp
public CallCanExecute CallCanExecute { get; set; }
```

---

### CanToggle
Specifies if the command can toggle

**Syntax:**
```csharp
public bool CanToggle { get; set; }
```

---

### Icon
The 16x16 icon to display for this command

**Syntax:**
```csharp
public string Icon { get; set; }
```

---

### LargeIcon
The 32x32 icon to display for this command

**Syntax:**
```csharp
public string LargeIcon { get; set; }
```

---

### LoadForCanExecute
Specifies if CanExecuteCommand should cause the Plugin to load

**Syntax:**
```csharp
public bool LoadForCanExecute { get; set; }
```

---

### Location
Determines where the plugin is displayed in Navisworks menus system

**Syntax:**
```csharp
public AddInLocation Location { get; }
```

**Examples:**
```csharp
[PluginAttribute("MessageSenderReceiver.MessageReceiver",     //Plugin name
                 "ADSK")]                                     //4 character Developer ID or GUID
[AddInPluginAttribute(AddInLocation.None)]                    //Identifies this as an Addin Plugin, that will not display in the ribbon
public class MessageReceiver : AddInPlugin                    //Derives from AddInPlugin
{
   public override int Execute(params string[] parameters)
   {
      //initialise a buffer to store the message
      String buffer = string.Empty;

      //Iterate the parameters and build the complete message
      foreach (String param in parameters)
      {
         buffer = buffer + "\r\n" + param;
      }

      //create the dialog to display to the user
      MessageReceived messageReceived = new MessageReceived();

      //assign the message to be displayed
      messageReceived.Message = buffer;

      //Show the dialog
      messageReceived.ShowDialog(Autodesk.Navisworks.Api.Application.Gui.MainWindow);

      //return the the caller the value given by the user
      return messageReceived.ReturnValue;
   }
}
```

---

### Shortcut
Specifies the keyboard shortcut for the command.

**Syntax:**
```csharp
public string Shortcut { get; set; }
```

---

### ShortcutWindowTypes
The Ids of the windows for which the shortcut is valid. 
Multiple Ids can be specified by separating with ";".
If Ids are specified the shortcut should be valid in all contexts.

**Syntax:**
```csharp
public string ShortcutWindowTypes { get; set; }
```

---

### TypeId
When implemented in a derived class, gets a unique identifier for thisAttribute.

---

## Methods

### Equals
Returns a value that indicates whether this instance is equal to a specified object.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetHashCode
Returns the hash code for this instance.

---

### GetType
Gets theTypeof the current instance.

---

### IsDefaultAttribute
When overridden in a derived class, indicates whether the value of this instance is the default value for the derived class.

---

### Match
When overridden in a derived class, returns a value that indicates whether this instance equals a specified object.

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ToString
Returns aStringthat represents the currentObject.

---

## Explicit Interface Implementation

### _Attribute..::..GetIDsOfNames
---

### _Attribute..::..GetTypeInfo
---

### _Attribute..::..GetTypeInfoCount
---

### _Attribute..::..Invoke
---
