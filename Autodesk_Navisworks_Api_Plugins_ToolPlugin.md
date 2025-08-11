# ToolPlugin Class
**Namespace:** Autodesk.Navisworks.Api.Plugins

## Remarks
InputPlugins RenderPlugins


## Constructors

### ToolPlugin
Default constructor for an ToolPlugin

**Syntax:**
```csharp
protected ToolPlugin()
```

---

## Properties

### DeveloperId
The 4 character ADN developer code or a GUID. The combination of this andNameshould make the plugin unique

**Syntax:**
```csharp
public string DeveloperId { get; }
```

---

### Id
The full identifier for the plugin. This is formed asName.DeveloperId

**Syntax:**
```csharp
public string Id { get; }
```

---

### Name
The name of the Plugin. The combination of this andDeveloperIdshould make the plugin unique

**Syntax:**
```csharp
public string Name { get; }
```

---

### PluginRecord
The PluginRecord that provides access to the attribute defined properties for this plugin.

**Syntax:**
```csharp
public PluginRecord PluginRecord { get; }
```

---

## Methods

### ContextMenu
ContextMenu handler.

**Syntax:**
```csharp
public virtual bool ContextMenu(
	View view,
	int x,
	int y
)
```

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Allows anObjectto attempt to free resources and perform other cleanup operations before theObjectis reclaimed by garbage collection.

---

### GetCursor
GetCursor handler.

**Syntax:**
```csharp
public virtual Cursor GetCursor(
	View view,
	KeyModifiers modifier
)
```

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetHelpIdAtPoint
GetHelpIdAtPoint handler.

**Syntax:**
```csharp
public virtual HelpIdResult GetHelpIdAtPoint(
	View view,
	int x,
	int y
)
```

---

### GetHelpIdForHighlight
GetHelpIdForHighlight handler.

**Syntax:**
```csharp
public virtual HelpIdResult GetHelpIdForHighlight(
	View view
)
```

---

### GetString
Looks up a localizable string that is specific to this plugin

**Syntax:**
```csharp
public string GetString(
	string name
)
```

---

### GetStringSafe
Looks up a localizable string that is specific to this plugin

**Syntax:**
```csharp
public string GetStringSafe(
	string name
)
```

---

### GetTooltip
GetTooltip handler

**Syntax:**
```csharp
public virtual TooltipResult GetTooltip(
	View view,
	int x,
	int y
)
```

---

### GetType
Gets theTypeof the current instance.

---

### IsSelfEnabled
Called once to determines if the plugin is enabled.
Only called if PluginRecord.SupportsIsSelfEnabled is true

**Syntax:**
```csharp
protected virtual bool IsSelfEnabled()
```

---

### KeyDown
MouseLeave handler.

**Syntax:**
```csharp
public virtual bool KeyDown(
	View view,
	KeyModifiers modifier,
	ushort key,
	double timeOffset
)
```

---

### KeyDrag
KeyDrag  handler.

**Syntax:**
```csharp
public virtual bool KeyDrag(
	View view,
	KeyModifiers modifier,
	double timeOffset
)
```

---

### KeyUp
KeyUp handler.

**Syntax:**
```csharp
public virtual bool KeyUp(
	View view,
	KeyModifiers modifier,
	ushort key,
	double timeOffset
)
```

---

### MakeRenderBoundingBox
Should return bounding box of any additional model space geometry that will be rendered so that near/far clipping planes can be adjusted accordingly.

**Syntax:**
```csharp
public virtual BoundingBox3D MakeRenderBoundingBox(
	View viewer
)
```

---

### MemberwiseClone
Creates a shallow copy of the currentObject.

---

### ModifierKeyDown
ModifierKeyDown handler.

**Syntax:**
```csharp
public virtual bool ModifierKeyDown(
	View view,
	KeyModifiers modifier,
	double timeOffset
)
```

---

### ModifierKeyUp
ModifierKeyUp handler.

**Syntax:**
```csharp
public virtual bool ModifierKeyUp(
	View view,
	KeyModifiers modifier,
	double timeOffset
)
```

---

### MouseDown
Mouse down handler.

**Syntax:**
```csharp
public virtual bool MouseDown(
	View view,
	KeyModifiers modifiers,
	ushort button,
	int x,
	int y,
	double timeOffset
)
```

---

### MouseDrag
Mouse drag handler.

**Syntax:**
```csharp
public virtual bool MouseDrag(
	View view,
	KeyModifiers modifiers,
	int x,
	int y,
	double timeOffset
)
```

---

### MouseLeave
Mouse leave handler.

**Syntax:**
```csharp
public virtual bool MouseLeave(
	View view,
	double timeOffset
)
```

---

### MouseMove
Mouse move handler.

**Syntax:**
```csharp
public virtual bool MouseMove(
	View view,
	KeyModifiers modifiers,
	int x,
	int y,
	double timeOffset
)
```

---

### MouseUp
Mouse up handler.

**Syntax:**
```csharp
public virtual bool MouseUp(
	View view,
	KeyModifiers modifiers,
	ushort button,
	int x,
	int y,
	double timeOffset
)
```

---

### OnLoaded
Called once immediately after the plugin has been loaded (created).
Plugins are loaded on demand so this may be some time after application startup.
Default implementation does nothing.
This is a good place to subscribe to API events.

**Syntax:**
```csharp
protected virtual void OnLoaded()
```

---

### OnUnloading
Called once just before the plugin is unloaded. If the plugin implementsIDisposable, then
Dispose will be called immediately after the plugin is unloaded.
Plugins are typically unloaded at application shutdown or when the end user has disabled a plugin.
Default implementation does nothing.
This is a good place to unsubscribe from API events.

**Syntax:**
```csharp
protected virtual void OnUnloading()
```

---

### OverlayRender
Override to allow custom drawing overlayed on main render.

**Syntax:**
```csharp
public virtual void OverlayRender(
	View view,
	Graphics graphics
)
```

---

### Render
Override to allow custom drawing in main render.

**Syntax:**
```csharp
public virtual void Render(
	View view,
	Graphics graphics
)
```

---

### ToString
Returns aStringthat represents the currentObject.

---

### TryGetString
Looks up a localizable string that is specific to this plugin

**Syntax:**
```csharp
public string TryGetString(
	string name
)
```

---

### WheelDrag
WheelDrag handler.

**Syntax:**
```csharp
public virtual bool WheelDrag(
	View view,
	KeyModifiers modifier,
	int x,
	int y,
	ushort wheel,
	double len,
	double timeOffset
)
```

---
