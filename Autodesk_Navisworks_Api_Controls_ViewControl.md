# ViewControl Class
**Namespace:** Autodesk.Navisworks.Api.Controls

## Remarks
Standalone control that provides a graphical view of the Document in a DocumentControl. This is not the same as using a document via automation as there is not a full Navisworks application running.


## Constructors

### ViewControl
Default constructor for ViewControl

**Syntax:**
```csharp
public ViewControl()
```

---

## Properties

### AccessibilityObject
Gets theAccessibleObjectassigned to the control.

---

### AccessibleDefaultActionDescription
Gets or sets the default action description of the control for use by accessibility client applications.

---

### AccessibleDescription
Gets or sets the description of the control used by accessibility client applications.

---

### AccessibleName
Gets or sets the name of the control used by accessibility client applications.

---

### AccessibleRole
Gets or sets the accessible role of the control

---

### AllowCurrentSelectionDrag
Determines if Selection dragging is enabled

**Syntax:**
```csharp
public bool AllowCurrentSelectionDrag { get; set; }
```

---

### AllowDrop
Gets or sets a value indicating whether the control can accept data that the user drags onto it.

---

### Anchor
Gets or sets the edges of the container to which a control is bound and determines how a control is resized with its parent.

---

### AutoScrollOffset
Gets or sets where this control is scrolled to inScrollControlIntoView(Control).

---

### AutoSize
This property is not relevant for this class.

---

### BackColor
Gets or sets the background color for the control.

---

### BackgroundImage
Gets or sets the background image displayed in the control.

---

### BackgroundImageLayout
Gets or sets the background image layout as defined in theImageLayoutenumeration.

---

### BindingContext
Gets or sets theBindingContextfor the control.

---

### Bottom
Gets the distance, in pixels, between the bottom edge of the control and the top edge of its container's client area.

---

### Bounds
Gets or sets the size and location of the control including its nonclient elements, in pixels, relative to the parent control.

---

### CanEnableIme
---

### CanFocus
Gets a value indicating whether the control can receive focus.

---

### CanRaiseEvents
Determines if events can be raised on the control.

---

### CanSelect
Gets a value indicating whether the control can be selected.

---

### Capture
Gets or sets a value indicating whether the control has captured the mouse.

---

### CausesValidation
Gets or sets a value indicating whether the control causes validation to be performed on any controls that require validation when it receives focus.

---

### ClientRectangle
Gets the rectangle that represents the client area of the control.

---

### ClientSize
Gets or sets the height and width of the client area of the control.

---

### CompanyName
Gets the name of the company or creator of the application containing the control.

---

### Container
Gets theIContainerthat contains theComponent.

---

### ContainsFocus
Gets a value indicating whether the control, or one of its child controls, currently has the input focus.

---

### ContextMenu
Gets or sets the shortcut menu associated with the control.

---

### ContextMenuStrip
Gets or sets theContextMenuStripassociated with this control.

---

### Controls
Gets the collection of controls contained within the control.

---

### Created
Gets a value indicating whether the control has been created.

---

### CreateParams
Gets the required creation parameters when the control handle is created.

---

### Cursor
Gets or sets the cursor that is displayed when the mouse pointer is over the control.

---

### DataBindings
Gets the data bindings for the control.

---

### DefaultCursor
Gets or sets the default cursor for the control.

---

### DefaultImeMode
Gets the default Input Method Editor (IME) mode supported by the control.

---

### DefaultMargin
Gets the space, in pixels, that is specified by default between controls.

---

### DefaultMaximumSize
Gets the length and height, in pixels, that is specified as the default maximum size of a control.

---

### DefaultMinimumSize
Gets the length and height, in pixels, that is specified as the default minimum size of a control.

---

### DefaultPadding
Gets the internal spacing, in pixels, of the contents of a control.

---

### DefaultSize
Gets the default size of the control.

---

### DesignMode
Gets a value that indicates whether theComponentis currently in design mode.

---

### DeviceDpi
---

### DisplayRectangle
Gets the rectangle that represents the display area of the control.

---

### Disposing
Gets a value indicating whether the baseControlclass is in the process of disposing.

---

### Dock
Gets or sets which control borders are docked to its parent control and determines how a control is resized with its parent.

---

### DocumentControl
The DocumentControl that this view displays

**Syntax:**
```csharp
public DocumentControl DocumentControl { get; set; }
```

---

### DoubleBuffered
Gets or sets a value indicating whether this control should redraw its surface using a secondary buffer to reduce or prevent flicker.

---

### Enabled
Gets or sets a value indicating whether the control can respond to user interaction.

---

### Events
Gets the list of event handlers that are attached to thisComponent.

---

### Focused
Gets a value indicating whether the control has input focus.

---

### Font
Gets or sets the font of the text displayed by the control.

---

### FontHeight
Gets or sets the height of the font of the control.

---

### ForeColor
Gets or sets the foreground color of the control.

---

### FullScreen
**Syntax:**
```csharp
public bool FullScreen { get; set; }
```

---

### Handle
Gets the window handle that the control is bound to.

---

### HasChildren
Gets a value indicating whether the control contains one or more child controls.

---

### Height
Gets or sets the height of the control.

---

### ImeMode
Gets or sets the Input Method Editor (IME) mode of the control.

---

### ImeModeBase
---

### InvokeRequired
Gets a value indicating whether the caller must call an invoke method when making method calls to the control because the caller is on a different thread than the one the control was created on.

---

### IsAccessible
Gets or sets a value indicating whether the control is visible to accessibility applications.

---

### IsDisposed
Gets a value indicating whether the control has been disposed of.

---

### IsHandleCreated
Gets a value indicating whether the control has a handle associated with it.

---

### IsMirrored
Gets a value indicating whether the control is mirrored.

---

### LayoutEngine
Gets a cached instance of the control's layout engine.

---

### Left
Gets or sets the distance, in pixels, between the left edge of the control and the left edge of its container's client area.

---

### Location
Gets or sets the coordinates of the upper-left corner of the control relative to the upper-left corner of its container.

---

### Margin
Gets or sets the space between controls.

---

### MaximumSize
Gets or sets the size that is the upper limit thatGetPreferredSize(Size)can specify.

---

### MinimumSize
Gets or sets the size that is the lower limit thatGetPreferredSize(Size)can specify.

---

### Name
Gets or sets the name of the control.

---

### Padding
Gets or sets padding within the control.

---

### Parent
Gets or sets the parent container of the control.

---

### PreferredSize
Gets the size of a rectangular area into which the control can fit.

---

### ProductName
Gets the product name of the assembly containing the control.

---

### ProductVersion
Gets the version of the assembly containing the control.

---

### RecreatingHandle
Gets a value indicating whether the control is currently re-creating its handle.

---

### Region
Gets or sets the window region associated with the control.

---

### RenderRightToLeft
---

### ResizeRedraw
Gets or sets a value indicating whether the control redraws itself when resized.

---

### Right
Gets the distance, in pixels, between the right edge of the control and the left edge of its container's client area.

---

### RightToLeft
Gets or sets a value indicating whether control's elements are aligned to support locales using right-to-left fonts.

---

### ScaleChildren
Gets a value that determines the scaling of child controls.

---

### ShowFocusCues
Gets a value indicating whether the control should display focus rectangles.

---

### ShowKeyboardCues
Gets a value indicating whether the user interface is in the appropriate state to show or hide keyboard accelerators.

---

### Site
Gets or sets the site of the control.

---

### Size
Gets or sets the height and width of the control.

---

### TabIndex
Gets or sets the tab order of the control within its container.

---

### TabStop
Gets or sets a value indicating whether the user can give the focus to this control using the TAB key.

---

### Tag
Gets or sets the object that contains data about the control.

---

### Text
Gets or sets the text associated with this control.

---

### Top
Gets or sets the distance, in pixels, between the top edge of the control and the top edge of its container's client area.

---

### TopLevelControl
Gets the parent control that is not parented by another Windows Forms control. Typically, this is the outermostFormthat the control is contained in.

---

### UseWaitCursor
Gets or sets a value indicating whether to use the wait cursor for the current control and all child controls.

---

### View
Gets a reference to the Navisworks View

**Syntax:**
```csharp
public View View { get; }
```

---

### Visible
Gets or sets a value indicating whether the control is displayed.

---

### Width
Gets or sets the width of the control.

---

### WindowTarget
---

## Methods

### AccessibilityNotifyClients
Notifies the accessibility client applications of the specifiedAccessibleEventsfor the specified child control.

---

### AccessibilityNotifyClients
Notifies the accessibility client applications of the specifiedAccessibleEventsfor the specified child control .

---

### BeginInvoke
Executes the specified delegate asynchronously on the thread that the control's underlying handle was created on.

---

### BeginInvoke(Delegate,array<Object>[]()[][])
Executes the specified delegate asynchronously with the specified arguments, on the thread that the control's underlying handle was created on.

---

### BringToFront
Brings the control to the front of the z-order.

---

### Contains
Retrieves a value indicating whether the specified control is a child of the control.

---

### CreateAccessibilityInstance
Creates a new accessibility object for the control.

---

### CreateControl
Forces the creation of the control, including the creation of the handle and any child controls.

---

### CreateControlsInstance
Creates a new instance of the control collection for the control.

---

### CreateGraphics
Creates theGraphicsfor the control.

---

### CreateHandle
Creates a handle for the control.

---

### CreateObjRef
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.

---

### DefWndProc
Sends the specified message to the default window procedure.

---

### DestroyHandle
Destroys the handle associated with the control.

---

### Dispose()()()
Releases all resources used by theComponent.

---

### Dispose
**Syntax:**
```csharp
[HandleProcessCorruptedStateExceptionsAttribute]
protected override void Dispose(
	bool A_0
)
```

---

### DoDragDrop
Begins a drag-and-drop operation.

---

### DrawToBitmap
Supports rendering to the specified bitmap.

---

### EndInvoke
Retrieves the return value of the asynchronous operation represented by theIAsyncResultpassed.

---

### Equals
Determines whether the specifiedObjectis equal to the currentObject.

---

### Finalize
Releases unmanaged resources and performs other cleanup operations before theComponentis reclaimed by garbage collection.

---

### FindForm
Retrieves the form that the control is on.

---

### Focus
Sets input focus to the control.

---

### GetAccessibilityObjectById
Retrieves the specifiedAccessibleObject.

---

### GetAutoSizeMode
Retrieves a value indicating how a control will behave when itsAutoSizeproperty is enabled.

---

### GetChildAtPoint
Retrieves the child control that is located at the specified coordinates.

---

### GetChildAtPoint
Retrieves the child control that is located at the specified coordinates, specifying whether to ignore child controls of a certain type.

---

### GetContainerControl
Returns the nextContainerControlup the control's chain of parent controls.

---

### GetHashCode
Serves as a hash function for a particular type.GetHashCode()()()()is suitable for use in hashing algorithms and data structures like a hash table.

---

### GetLifetimeService
Retrieves the current lifetime service object that controls the lifetime policy for this instance.

---

### GetNextControl
Retrieves the next control forward or back in the tab order of child controls.

---

### GetPreferredSize
Retrieves the size of a rectangular area into which a control can be fitted.

---

### GetScaledBounds
Retrieves the bounds within which the control is scaled.

---

### GetService
Returns an object that represents a service provided by theComponentor by itsContainer.

---

### GetStyle
Retrieves the value of the specified control style bit for the control.

---

### GetTopLevel
Determines if the control is a top-level control.

---

### GetType
Gets theTypeof the current instance.

---

### Hide
Conceals the control from the user.

---

### InitializeLifetimeService
Obtains a lifetime service object to control the lifetime policy for this instance.

---

### InitLayout
Called after the control has been added to another container.

---

### Invalidate()()()
Invalidates the entire surface of the control and causes the control to be redrawn.

---

### Invalidate
Invalidates the specified region of the control (adds it to the control's update region, which is the area that will be repainted at the next paint operation), and causes a paint message to be sent to the control.

---

### Invalidate
Invalidates a specific region of the control and causes a paint message to be sent to the control. Optionally, invalidates the child controls assigned to the control.

---

### Invalidate
Invalidates the specified region of the control (adds it to the control's update region, which is the area that will be repainted at the next paint operation), and causes a paint message to be sent to the control.

---

### Invalidate
Invalidates the specified region of the control (adds it to the control's update region, which is the area that will be repainted at the next paint operation), and causes a paint message to be sent to the control. Optionally, invalidates the child controls assigned to the control.

---

### Invalidate
Invalidates the specified region of the control (adds it to the control's update region, which is the area that will be repainted at the next paint operation), and causes a paint message to be sent to the control. Optionally, invalidates the child controls assigned to the control.

---

### Invoke
Executes the specified delegate on the thread that owns the control's underlying window handle.

---

### Invoke(Delegate,array<Object>[]()[][])
Executes the specified delegate, on the thread that owns the control's underlying window handle, with the specified list of arguments.

---

### InvokeGotFocus
Raises theGotFocusevent for the specified control.

---

### InvokeLostFocus
Raises theLostFocusevent for the specified control.

---

### InvokeOnClick
Raises theClickevent for the specified control.

---

### InvokePaint
Raises thePaintevent for the specified control.

---

### InvokePaintBackground
Raises the PaintBackground event for the specified control.

---

### IsInputChar
Determines if a character is an input character that the control recognizes.

---

### IsInputKey
Determines whether the specified key is a regular input key or a special key that requires preprocessing.

**Syntax:**
```csharp
protected override bool IsInputKey(
	Keys keyData
)
```

---

### LogicalToDeviceUnits
---

### LogicalToDeviceUnits
---

### MemberwiseClone()()()
Creates a shallow copy of the currentObject.

---

### MemberwiseClone
Creates a shallow copy of the currentMarshalByRefObjectobject.

---

### NotifyInvalidate
Raises theInvalidatedevent with a specified region of the control to invalidate.

---

### OnAutoSizeChanged
Raises theAutoSizeChangedevent.

---

### OnBackColorChanged
Raises theBackColorChangedevent.

---

### OnBackgroundImageChanged
Raises theBackgroundImageChangedevent.

---

### OnBackgroundImageLayoutChanged
Raises theBackgroundImageLayoutChangedevent.

---

### OnBindingContextChanged
Raises theBindingContextChangedevent.

---

### OnCausesValidationChanged
Raises theCausesValidationChangedevent.

---

### OnChangeUICues
Raises theChangeUICuesevent.

---

### OnClick
Raises theClickevent.

---

### OnClientSizeChanged
Raises theClientSizeChangedevent.

---

### OnContextMenuChanged
Raises theContextMenuChangedevent.

---

### OnContextMenuStripChanged
Raises theContextMenuStripChangedevent.

---

### OnControlAdded
Raises theControlAddedevent.

---

### OnControlRemoved
Raises theControlRemovedevent.

---

### OnCreateControl
Raises theCreateControl()()()()event.

---

### OnCursorChanged
Raises theCursorChangedevent.

---

### OnDockChanged
Raises theDockChangedevent.

---

### OnDoubleClick
Raises theDoubleClickevent.

---

### OnDpiChangedAfterParent
---

### OnDpiChangedBeforeParent
---

### OnDragDrop
Raises theDragDropevent.

---

### OnDragEnter
Raises theDragEnterevent.

---

### OnDragLeave
Raises theDragLeaveevent.

---

### OnDragOver
Raises theDragOverevent.

---

### OnEnabledChanged
Raises theEnabledChangedevent.

---

### OnEnter
Raises theEnterevent.

---

### OnFontChanged
Raises theFontChangedevent.

---

### OnForeColorChanged
Raises theForeColorChangedevent.

---

### OnGiveFeedback
Raises theGiveFeedbackevent.

---

### OnGotFocus
Raises theGotFocusevent.

---

### OnHandleCreated
Raises theHandleCreatedevent.

---

### OnHandleDestroyed
Raises theHandleDestroyedevent.

---

### OnHelpRequested
Raises theHelpRequestedevent.

---

### OnImeModeChanged
Raises theImeModeChangedevent.

---

### OnInvalidated
Raises theInvalidatedevent.

---

### OnKeyDown
Raises theKeyDownevent.

---

### OnKeyPress
Raises theKeyPressevent.

---

### OnKeyUp
Raises theKeyUpevent.

---

### OnLayout
Raises theLayoutevent.

---

### OnLeave
Raises theLeaveevent.

---

### OnLocationChanged
Raises theLocationChangedevent.

---

### OnLostFocus
Raises theLostFocusevent.

---

### OnMarginChanged
Raises theMarginChangedevent.

---

### OnMouseCaptureChanged
Raises theMouseCaptureChangedevent.

---

### OnMouseClick
Raises theMouseClickevent.

---

### OnMouseDoubleClick
Raises theMouseDoubleClickevent.

---

### OnMouseDown
Raises theMouseDownevent.

---

### OnMouseEnter
Raises theMouseEnterevent.

---

### OnMouseHover
Raises theMouseHoverevent.

---

### OnMouseLeave
Raises theMouseLeaveevent.

---

### OnMouseMove
Raises theMouseMoveevent.

---

### OnMouseUp
Raises theMouseUpevent.

---

### OnMouseWheel
Raises theMouseWheelevent.

---

### OnMove
Raises theMoveevent.

---

### OnNotifyMessage
Notifies the control of Windows messages.

---

### OnPaddingChanged
Raises thePaddingChangedevent.

---

### OnPaint
Raises thePaintevent.

---

### OnPaintBackground
Paints the background of the control.

---

### OnParentBackColorChanged
Raises theBackColorChangedevent when theBackColorproperty value of the control's container changes.

---

### OnParentBackgroundImageChanged
Raises theBackgroundImageChangedevent when theBackgroundImageproperty value of the control's container changes.

---

### OnParentBindingContextChanged
Raises theBindingContextChangedevent when theBindingContextproperty value of the control's container changes.

---

### OnParentChanged
Raises theParentChangedevent.

---

### OnParentCursorChanged
Raises theCursorChangedevent.

---

### OnParentEnabledChanged
Raises theEnabledChangedevent when theEnabledproperty value of the control's container changes.

---

### OnParentFontChanged
Raises theFontChangedevent when theFontproperty value of the control's container changes.

---

### OnParentForeColorChanged
Raises theForeColorChangedevent when theForeColorproperty value of the control's container changes.

---

### OnParentRightToLeftChanged
Raises theRightToLeftChangedevent when theRightToLeftproperty value of the control's container changes.

---

### OnParentVisibleChanged
Raises theVisibleChangedevent when theVisibleproperty value of the control's container changes.

---

### OnPreviewKeyDown
Raises thePreviewKeyDownevent.

---

### OnPrint
Raises thePaintevent.

---

### OnQueryContinueDrag
Raises theQueryContinueDragevent.

---

### OnRegionChanged
Raises theRegionChangedevent.

---

### OnResize
Raises theResizeevent.

---

### OnRightToLeftChanged
Raises theRightToLeftChangedevent.

---

### OnSizeChanged
Raises theSizeChangedevent.

---

### OnStyleChanged
Raises theStyleChangedevent.

---

### OnSystemColorsChanged
Raises theSystemColorsChangedevent.

---

### OnTabIndexChanged
Raises theTabIndexChangedevent.

---

### OnTabStopChanged
Raises theTabStopChangedevent.

---

### OnTextChanged
Raises theTextChangedevent.

---

### OnValidated
Raises theValidatedevent.

---

### OnValidating
Raises theValidatingevent.

---

### OnVisibleChanged
Raises theVisibleChangedevent.

---

### PerformLayout()()()
Forces the control to apply layout logic to all its child controls.

---

### PerformLayout
Forces the control to apply layout logic to all its child controls.

---

### PointToClient
Computes the location of the specified screen point into client coordinates.

---

### PointToScreen
Computes the location of the specified client point into screen coordinates.

---

### PreProcessControlMessage
Preprocesses keyboard or input messages within the message loop before they are dispatched.

---

### PreProcessMessage
Preprocesses keyboard or input messages within the message loop before they are dispatched.

---

### ProcessCmdKey
Processes a command key.

---

### ProcessDialogChar
Processes a dialog character.

---

### ProcessDialogKey
Processes a dialog key.

---

### ProcessKeyEventArgs
Processes a key message and generates the appropriate control events.

---

### ProcessKeyMessage
Processes a keyboard message.

---

### ProcessKeyPreview
Previews a keyboard message.

---

### ProcessMnemonic
Processes a mnemonic character.

---

### RaiseDragEvent
Raises the appropriate drag event.

---

### RaiseKeyEvent
Raises the appropriate key event.

---

### RaiseMouseEvent
Raises the appropriate mouse event.

---

### RaisePaintEvent
Raises the appropriate paint event.

---

### RecreateHandle
Forces the re-creation of the handle for the control.

---

### RectangleToClient
Computes the size and location of the specified screen rectangle in client coordinates.

---

### RectangleToScreen
Computes the size and location of the specified client rectangle in screen coordinates.

---

### Refresh
Forces the control to invalidate its client area and immediately redraw itself and any child controls.

---

### RescaleConstantsForDpi
---

### ResetBackColor
---

### ResetBindings
---

### ResetCursor
---

### ResetFont
---

### ResetForeColor
---

### ResetImeMode
---

### ResetMouseEventArgs
Resets the control to handle theMouseLeaveevent.

---

### ResetRightToLeft
---

### ResetText
Resets theTextproperty to its default value.

---

### ResumeLayout()()()
Resumes usual layout logic.

---

### ResumeLayout
Resumes usual layout logic, optionally forcing an immediate layout of pending layout requests.

---

### RtlTranslateAlignment
Converts the specifiedHorizontalAlignmentto the appropriateHorizontalAlignmentto support right-to-left text.

---

### RtlTranslateAlignment
Converts the specifiedLeftRightAlignmentto the appropriateLeftRightAlignmentto support right-to-left text.

---

### RtlTranslateAlignment
Converts the specifiedContentAlignmentto the appropriateContentAlignmentto support right-to-left text.

---

### RtlTranslateContent
Converts the specifiedContentAlignmentto the appropriateContentAlignmentto support right-to-left text.

---

### RtlTranslateHorizontal
Converts the specifiedHorizontalAlignmentto the appropriateHorizontalAlignmentto support right-to-left text.

---

### RtlTranslateLeftRight
Converts the specifiedLeftRightAlignmentto the appropriateLeftRightAlignmentto support right-to-left text.

---

### Scale
---

### Scale
Scales the control and all child controls by the specified scaling factor.

---

### Scale
---

### ScaleBitmapLogicalToDevice
---

### ScaleControl
Scales a control's location, size, padding and margin.

---

### ScaleCore
---

### Select()()()
Activates the control.

---

### Select
Activates a child control. Optionally specifies the direction in the tab order to select the control from.

---

### SelectNextControl
Activates the next control.

---

### SendToBack
Sends the control to the back of the z-order.

---

### SetActiveView
Sets this as the active view for the purposes of the DocumentControl

**Syntax:**
```csharp
public void SetActiveView()
```

---

### SetAutoSizeMode
Sets a value indicating how a control will behave when itsAutoSizeproperty is enabled.

---

### SetBounds
Sets the bounds of the control to the specified location and size.

---

### SetBounds
Sets the specified bounds of the control to the specified location and size.

---

### SetBoundsCore
Performs the work of setting the specified bounds of this control.

---

### SetClientSizeCore
Sets the size of the client area of the control.

---

### SetStyle
Sets the specified style bit to the specified value.

---

### SetTopLevel
Sets the control as the top-level control.

---

### SetVisibleCore
Sets the control to the specified visible state.

---

### Show
Displays the control to the user.

---

### SizeFromClientSize
Determines the size of the entire control from the height and width of its client area.

---

### SuspendLayout
Temporarily suspends the layout logic for the control.

---

### ToString
Returns aStringcontaining the name of theComponent, if any. This method should not be overridden.

---

### Update
Causes the control to redraw the invalidated regions within its client area.

---

### UpdateBounds()()()
Updates the bounds of the control with the current size and location.

---

### UpdateBounds
Updates the bounds of the control with the specified size and location.

---

### UpdateBounds
Updates the bounds of the control with the specified size, location, and client size.

---

### UpdateStyles
Forces the assigned styles to be reapplied to the control.

---

### UpdateZOrder
Updates the control in its parent's z-order.

---

### WndProc
When overridden provides access to specific windows messages handled by the control during its lifetime.

**Syntax:**
```csharp
[SecurityPermissionAttribute(SecurityAction.LinkDemand, Flags = SecurityPermissionFlag.UnmanagedCode)]
protected override void WndProc(
	ref Message m
)
```

---

## Events

### AutoSizeChanged
This event is not relevant for this class.

---

### BackColorChanged
Occurs when the value of theBackColorproperty changes.

---

### BackgroundImageChanged
Occurs when the value of theBackgroundImageproperty changes.

---

### BackgroundImageLayoutChanged
Occurs when theBackgroundImageLayoutproperty changes.

---

### BindingContextChanged
Occurs when the value of theBindingContextproperty changes.

---

### CausesValidationChanged
Occurs when the value of theCausesValidationproperty changes.

---

### ChangeUICues
Occurs when the focus or keyboard user interface (UI) cues change.

---

### Click
Occurs when the control is clicked.

---

### ClientSizeChanged
Occurs when the value of theClientSizeproperty changes.

---

### ContextMenuChanged
Occurs when the value of theContextMenuproperty changes.

---

### ContextMenuStripChanged
Occurs when the value of theContextMenuStripproperty changes.

---

### ControlAdded
Occurs when a new control is added to theControl..::..ControlCollection.

---

### ControlRemoved
Occurs when a control is removed from theControl..::..ControlCollection.

---

### CursorChanged
Occurs when the value of theCursorproperty changes.

---

### Disposed
Adds an event handler to listen to theDisposedevent on the component.

---

### DockChanged
Occurs when the value of theDockproperty changes.

---

### DoubleClick
Occurs when the control is double-clicked.

---

### DpiChangedAfterParent
---

### DpiChangedBeforeParent
---

### DragDrop
Occurs when a drag-and-drop operation is completed.

---

### DragEnter
Occurs when an object is dragged into the control's bounds.

---

### DragLeave
Occurs when an object is dragged out of the control's bounds.

---

### DragOver
Occurs when an object is dragged over the control's bounds.

---

### EnabledChanged
Occurs when theEnabledproperty value has changed.

---

### Enter
Occurs when the control is entered.

---

### FontChanged
Occurs when theFontproperty value changes.

---

### ForeColorChanged
Occurs when theForeColorproperty value changes.

---

### GiveFeedback
Occurs during a drag operation.

---

### GotFocus
Occurs when the control receives focus.

---

### HandleCreated
Occurs when a handle is created for the control.

---

### HandleDestroyed
Occurs when the control's handle is in the process of being destroyed.

---

### HelpRequested
Occurs when the user requests help for a control.

---

### ImeModeChanged
Occurs when theImeModeproperty has changed.

---

### Invalidated
Occurs when a control's display requires redrawing.

---

### KeyDown
Occurs when a key is pressed while the control has focus.

---

### KeyPress
Occurs when a key is pressed while the control has focus.

---

### KeyUp
Occurs when a key is released while the control has focus.

---

### Layout
Occurs when a control should reposition its child controls.

---

### Leave
Occurs when the input focus leaves the control.

---

### LocationChanged
Occurs when theLocationproperty value has changed.

---

### LostFocus
Occurs when the control loses focus.

---

### MarginChanged
Occurs when the control's margin changes.

---

### MouseCaptureChanged
Occurs when the control loses mouse capture.

---

### MouseClick
Occurs when the control is clicked by the mouse.

---

### MouseDoubleClick
Occurs when the control is double clicked by the mouse.

---

### MouseDown
Occurs when the mouse pointer is over the control and a mouse button is pressed.

---

### MouseEnter
Occurs when the mouse pointer enters the control.

---

### MouseHover
Occurs when the mouse pointer rests on the control.

---

### MouseLeave
Occurs when the mouse pointer leaves the control.

---

### MouseMove
Occurs when the mouse pointer is moved over the control.

---

### MouseUp
Occurs when the mouse pointer is over the control and a mouse button is released.

---

### MouseWheel
Occurs when the mouse wheel moves while the control has focus.

---

### Move
Occurs when the control is moved.

---

### PaddingChanged
Occurs when the control's padding changes.

---

### Paint
Occurs when the control is redrawn.

---

### ParentChanged
Occurs when theParentproperty value changes.

---

### PreviewKeyDown
Occurs before theKeyDownevent when a key is pressed while focus is on this control.

---

### QueryAccessibilityHelp
Occurs whenAccessibleObjectis providing help to accessibility applications.

---

### QueryContinueDrag
Occurs during a drag-and-drop operation and enables the drag source to determine whether the drag-and-drop operation should be canceled.

---

### RegionChanged
Occurs when the value of theRegionproperty changes.

---

### Resize
Occurs when the control is resized.

---

### RightToLeftChanged
Occurs when theRightToLeftproperty value changes.

---

### SizeChanged
Occurs when theSizeproperty value changes.

---

### StyleChanged
Occurs when the control style changes.

---

### SystemColorsChanged
Occurs when the system colors change.

---

### TabIndexChanged
Occurs when theTabIndexproperty value changes.

---

### TabStopChanged
Occurs when theTabStopproperty value changes.

---

### TextChanged
Occurs when theTextproperty value changes.

---

### Validated
Occurs when the control is finished validating.

---

### Validating
Occurs when the control is validating.

---

### VisibleChanged
Occurs when theVisibleproperty value changes.

---

## Explicit Interface Implementation

### IDropTarget..::..OnDragDrop
---

### IDropTarget..::..OnDragEnter
---

### IDropTarget..::..OnDragLeave
---

### IDropTarget..::..OnDragOver
---
