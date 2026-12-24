# Desktop programs

Desktop programs have windows, controls and menus. They use the native toolkit of each
platform:

| Platform | Toolkit |
|----------|---------|
| Linux | **GTK 3**. The library is loaded when the program starts, so the program itself has no build-time dependency on GTK; the computer that runs it needs GTK 3 installed (it is on practically every desktop Linux). |
| Windows | **Win32** windows with the common controls (visual styles), DPI aware. |
| macOS | **AppKit** (Cocoa) windows and controls. |

Without a display, or with the environment variable `TSBNB_NO_GUI=1`, a desktop program runs
**headless**: windows and controls exist only in memory, their properties and events can be used
from code, and timers and sockets keep working. This is useful for automated tests.

Coordinates are in logical pixels relative to the window (or to the enclosing container
control). Windows and their controls are normally designed in the layout editor; everything
shown here can also be done from code.

* [Application](#application)
* [Global functions](#global-functions)
* [Window](#window)
* [Controls: common members](#controls-common-members)
* [Buttons and labels](#buttons-and-labels) – PushButton, BevelButton, Label, GroupBox, Separator
* [Text input](#text-input) – TextField, TextArea, StyledText
* [Choices](#choices) – CheckBox, RadioButton, PopupMenu, ComboBox, SegmentedButton/SegmentedControl, DisclosureTriangle, UpDownArrows
* [Ranges](#ranges) – Slider, ScrollBar, ProgressBar, ProgressWheel/ChasingArrows
* [ListBox](#listbox)
* [Panels](#panels) – PagePanel, TabPanel, ContainerControl
* [Drawing](#drawing) – Canvas, ImageWell, shapes, OpenGLSurface
* [Other controls](#other-controls) – HTMLViewer, MoviePlayer, NotePlayer, OLEContainer, Toolbar, TrayItem
* [Menus](#menus)
* [Dialogs](#dialogs)
* [Clipboard, Keyboard, Screen](#clipboard-keyboard-screen)
* [Drag and drop](#drag-and-drop)
* [Printing](#printing)

---

## Application

The application class of a desktop project inherits from `Application`. The common members
(`UnhandledException`, `Close`, versions, `DoEvents`, …) are in
[core.md](core.md#the-application-object).

When the program starts, the application raises `Open`, then `OpenDocument` for every command
line argument that names an existing file, opens the default window (chosen in the project
settings), and raises `NewDocument` if no document was given. The program ends when the last
window closes (if `AutoQuit` is `True`) or when `Quit` is called.

| Member | Signature | Description |
|--------|-----------|-------------|
| Open, Opening | `Event Open()` | Start-up. |
| Close, Closing | `Event Close()` | The program ends. |
| CancelClose, CancelClosing | `Event CancelClose() As Boolean` | Return `True` to refuse quitting. |
| Activate/Activated, Deactivate/Deactivated | events | The application came to the front (one of its windows became active) / went to the background (no window or dialog of it is active any more; the focus moving between its own windows and dialogs changes nothing). |
| OpenDocument, DocumentOpened | `Event OpenDocument(item As FolderItem)` | A file was passed on the command line. |
| NewDocument, DocumentCreated | `Event NewDocument()` | Started without a document. |
| EnableMenuItems | `Event EnableMenuItems()` | Before a menu opens: enable the items that apply. |
| MenuSelected | `Event MenuSelected()` | A menu was selected. |
| HandleAppleEvent | `Event HandleAppleEvent(…) As Boolean` | Declared for compatibility. |
| AutoQuit, AllowAutoQuit | `Property … As Boolean = True` | Quit when the last window closes (one property under two names). |
| MenuBar | `Property MenuBar As MenuItem` | The default menu bar. |
| MouseCursor | `Property MouseCursor As MouseCursor` | Cursor for the whole application (`Nil` = normal). |
| WindowCount | `Function WindowCount() As Integer` | Number of open windows. |
| Window | `Function Window(index As Integer) As Window` | Open window by index (0 = frontmost). |
| FrontmostWindow | `Function FrontmostWindow() As Window` | The front window. |
| Quit | `Sub Quit()` | Ends the program (closing all windows). |
| Executable | `Function Executable() As FolderItem` | The executable. |
| YieldToNextThread | `Sub YieldToNextThread()` | Lets other threads and events run. |
| CurrentThread | `Function CurrentThread() As Thread` | The `Thread` whose code is running; `Nil` on the main thread. |
| AddTrayItem, RemoveTrayItem | `Function AddTrayItem(t As TrayItem) As Boolean` | Registers a tray item (see TrayItem). |
| Appearance | `Computed Appearance As AppearanceModes` | Light or dark look: `System` (default), `Light`, `Dark`. Start value from the project setting `Appearance`; assigning switches all windows at once. See [appearance.md](appearance.md). |
| IsDarkMode, SystemIsDarkMode | `Function IsDarkMode() As Boolean` | The look in effect is dark / the system's own setting. |
| AppearanceChanged | `Event AppearanceChanged(darkMode As Boolean)` | The look in effect changed (by code or by the system). |

---

## Global functions

| Function | Description |
|----------|-------------|
| `MsgBox(message As String, buttons As Integer = 0, title As String = "") As Integer` | Message box. `buttons`: 0 OK, 1 OK/Cancel, 2 Abort/Retry/Ignore, 3 Yes/No/Cancel, 4 Yes/No, 5 Retry/Cancel; add 16 (stop icon), 32 (question), 48 (caution) or 64 (note); add 256 or 512 to make the second or third button the default. Result: 1 OK, 2 Cancel, 3 Abort, 4 Retry, 5 Ignore, 6 Yes, 7 No. |
| `MessageBox(message As String)` | Message box with an OK button. |
| `Quit(code As Integer = 0)` | Ends the program. |
| `WindowCount() As Integer` | Number of open windows. |
| `FrontWindow() As Window` | The frontmost visible window. |
| `ScreenCount() As Integer`, `Screen(index As Integer) As Screen` | Displays (see below). |
| `Beep` | Alert sound. |
| `ShowURL(url As String)` | Opens a URL in the default browser (or a file in its application). |
| `SelectColor(ByRef c As Color, prompt As String) As Boolean` | Color chooser; `True` if the user picked a color, which is then in `c`. `Color.SelectedFromDialog(c, prompt)` is the same. |
| `GetOpenFolderItem(filter As String) As FolderItem` | Open-file dialog (`Nil` if cancelled). |
| `GetSaveFolderItem(filter As String, defaultName As String) As FolderItem` | Save dialog. |
| `SelectFolder() As FolderItem` | Folder chooser. |
| `GetTemporaryFolderItem() As FolderItem` | A new unique temporary file. |
| `IsDarkMode() As Boolean` | The look in effect is dark (`App.Appearance`, or the system's setting when it follows the system); see [appearance.md](appearance.md). |
| `TextColor`, `FillColor`, `HighlightColor`, `DisabledTextColor`, `FrameColor`, `DarkBevelColor`, `LightBevelColor`, `DarkTingeColor`, `LightTingeColor` | System colors of the look in effect, light or dark (also as `Color.TextColor` …). |
| `AppSupportsHiDPI() As Boolean` | High-resolution support. |

```basic
Select Case MsgBox("Save changes to ""Budget""?", 3 + 48, "Close")
Case 6   // Yes
  SaveDocument
Case 7   // No
  // discard
Case 2   // Cancel
  Return True
End Select
```

---

## Window

A `Window` is a top-level window. Windows designed in the layout editor are classes derived
from `Window`. By default each such class has an **implicit instance**: the window class name
used like a variable (`PrefsWindow.Show`) refers to a single instance that is created on first
use. With `New` you create additional, independent instances.

```basic
PrefsWindow.Show                 // the implicit instance

Var doc As New DocumentWindow    // a second document window
doc.Title = "Untitled 2"
doc.Show
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| Title | `String` | Window title. |
| Name | `String` | The name of the window's class. |
| Left, Top, Width, Height | `Integer` | Position and size of the content area. |
| Bounds | `Rect` | Position and size together. |
| MinWidth/MinimumWidth, MinHeight/MinimumHeight | `Integer` (64) | Minimum size. |
| MaxWidth/MaximumWidth, MaxHeight/MaximumHeight | `Integer` (32000) | Maximum size. |
| Visible | `Boolean` | Shown or hidden. |
| Resizeable, Resizable | `Boolean` | The user can resize the window. |
| Frame, Type | `Integer` | Window type: `FrameDocument` (0), `FrameMovableModal` (1), `FrameModal` (2), `FrameFloating` (3), `FramePlainBox` (4), `FrameShadowedBox` (5), `FrameRounded` (6), `FrameGlobalFloating` (7), `FrameSheet` (8), `FrameModeless` (9). |
| CloseButton/HasCloseButton, MinimizeButton/HasMinimizeButton, MaximizeButton/HasMaximizeButton | `Boolean` | Title bar buttons. |
| FullScreen, FullScreenButton/HasFullScreenButton | `Boolean` | Full-screen mode. |
| BackColor/BackgroundColor | `Color` | Background color (used when `HasBackColor` is `True`). |
| HasBackColor/HasBackgroundColor | `Boolean` | Use the background color. |
| Backdrop | `Picture` | Background picture. |
| MenuBar | `MenuItem` | Menu bar of this window. |
| MenuBarVisible | `Boolean` | Show the menu bar. |
| MouseCursor | `MouseCursor` | Cursor over the window. |
| Focus | `RectControl` | The control with the keyboard focus. |
| MouseX, MouseY | `Integer` (read-only) | Mouse position in the window. |
| Changed, ContentsChanged | `Boolean` | Document has unsaved changes (your code sets it; one property under two names). A change raises the `ContentsChanged` event. |
| DocumentFile | `FolderItem` | The document shown in the window (your code sets it). |
| Placement, DefaultLocation | `Integer` | Initial placement (from the layout). |
| ScaleFactor | `Double` (read-only) | Display scale (1 or 2 …). |
| Handle | `Integer` (read-only) | Native window handle. |
| ImplicitInstance | `Boolean` | From the layout settings. |

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| Show | `Sub Show()` | Shows the window and brings it to the front. |
| ShowModal | `Sub ShowModal()` | Shows the window and waits until it is closed or hidden. |
| ShowModalWithin, ShowWithin | `Sub ShowModalWithin(parent As Window)` | Modal dialog for a parent window. |
| Hide | `Sub Hide()` | Hides the window. |
| Close | `Sub Close()` | Closes the window (`CancelClose`, then `Close` events). Code after `Self.Close` in the same handler still runs. |
| Minimize, Maximize, Restore | `Sub …()` | Window state. |
| Refresh, Invalidate | `Sub Refresh(eraseBackground As Boolean = True)` | Repaints (Paint event). |
| RefreshRect | `Sub RefreshRect(x, y, w, h As Integer, eraseBackground As Boolean = True)` | Repaints a part. |
| UpdateNow | `Sub UpdateNow()` | Paints what is waiting to be repainted (`Refresh`, `Invalidate`) right now, before the method returns. |
| SetFocus | `Sub SetFocus()` | Activates the window. |
| ControlCount, Control/ControlAt | `Function ControlAt(index As Integer) As Control` | Controls of the window. |
| Controls | `Function Controls() As Control()` | All controls. |
| DrawInto | `Sub DrawInto(g As Graphics, x As Integer, y As Integer)` | Renders the window content into a Graphics. |
| BitmapForCaching | `Function BitmapForCaching(w As Integer, h As Integer) As Picture` | A picture suitable for off-screen drawing. |
| AcceptFileDrop, AcceptTextDrop, AcceptPictureDrop, AcceptRawDataDrop | `Sub AcceptFileDrop(type As String)`, `Sub AcceptRawDataDrop(type As String)` | Lets files, text, pictures or data of a type be dropped on the window (see [Drag and drop](#drag-and-drop)). |
| NewDragItem | `Function NewDragItem(x, y, w, h As Integer) As DragItem` | A drag item to fill and `Drag` out of the window. |
| TrueWindow | `Function TrueWindow() As Window` | The window itself. |

### Events

| Event | Description |
|-------|-------------|
| `Open` / `Opening` | The window and its controls have been created (controls' `Open` events have run). |
| `CancelClose(appQuitting As Boolean) As Boolean` / `CancelClosing` | Return `True` to keep the window open. |
| `Close` / `Closing` | The window closes. |
| `Activate`/`Activated`, `Deactivate`/`Deactivated` | Became / stopped being the front window. |
| `Resizing`, `Resized`, `Moved` | Size or position changed (by the user or by code). |
| `Minimize`, `Maximize`, `Restore` | The window was minimized, maximized, or restored from either (by the user or by code), once the window manager has done it. |
| `Paint(g As Graphics, areas() As Rect)` | Draw the window background. |
| `MouseDown(x, y) As Boolean` | A click on the window's background (not on a control). Return `True` to receive `MouseDrag`/`MouseUp`. |
| `MouseUp(x, y)`, `MouseDrag(x, y)`, `MouseMove(x, y)`, `MouseEnter`, `MouseExit` | Mouse (`MouseEnter`/`MouseExit` when the mouse crosses the window's edge). |
| `MouseWheel(x, y, deltaX, deltaY) As Boolean` | Scroll wheel. |
| `KeyDown(key As String) As Boolean`, `KeyUp(key As String)` | Keys not handled by a control: the focused control's `KeyDown` comes first, and the window's only when it returned `False`. Text fields, text areas, combo boxes and lists keep every key but Escape. Menu shortcuts come before both. Return `True` from `KeyDown` to consume the key. |
| `EnableMenuItems` | Before a menu opens. |
| `MenuSelected` | A menu was selected. |
| `ConstructContextualMenu(base As MenuItem, x, y) As Boolean` | A context click on the window's background: fill `base` with items and return `True` to show a context menu. |
| `ContextualMenuAction(hitItem As MenuItem) As Boolean` / `ContextualMenuItemSelected` | A context menu item was chosen. |
| `DragEnter(obj, action) As Boolean`, `DragOver(x, y, obj, action) As Boolean`, `DragExit(obj, action)`, `DropObject(obj As DragItem, action As Integer)` | Drag and drop; return `True` from `DragEnter`/`DragOver` to refuse the drag. |
| `ContentsChanged` | The `ContentsChanged`/`Changed` property changed. |

---

## Controls: common members

All controls derive from `Control`; visible controls from `RectControl`.

### Control

| Member | Description |
|--------|-------------|
| `Name As String` | Name from the layout. |
| `Index As Integer` | Index in a control set (`-2147483648` if not part of a set). |
| `Window As Window`, `TrueWindow As Window` (read-only) | The window the control is on. |
| `Handle As Integer` (read-only) | Native handle. |
| `MouseX`, `MouseY` (read-only) | Mouse position relative to the control. |
| `Close()` | Removes the control (also from the window's `ControlCount`/`Control(index)`). |
| `Open`/`Opening`, `Close`/`Closing` (events) | Created / removed. |

### RectControl

| Member | Description |
|--------|-------------|
| `Left`, `Top`, `Width`, `Height As Integer`, `Bounds As Rect` | Position and size. |
| `Enabled As Boolean`, `Visible As Boolean` | State. `IsVisible` (read-only) is `True` only if the control is actually shown (its panel page is selected). |
| `HelpTag`/`Tooltip`/`BalloonHelp As String` | Tooltip. |
| `LockLeft`, `LockTop`, `LockRight`, `LockBottom As Boolean` | Anchors: the control moves/resizes with the window. |
| `TabIndex As Integer` | Place in the Tab order, lowest first. It counts among the controls of the same parent (window, `ContainerControl`, `GroupBox`, `TabPanel`); the controls inside a parent come right after it. Controls with the same `TabIndex` (0 unless set) follow from top to bottom and left to right. Can be changed at any time. |
| `TabStop As Boolean` | `False`: Tab and Shift+Tab skip the control; it can still be clicked and get the focus with `SetFocus`. The default is `True`. For a `ContainerControl` it concerns only its own surface, not the controls inside. |
| `TabPanelIndex`/`PanelIndex As Integer` | Page of the enclosing PagePanel/TabPanel. |
| `Parent As RectControl` | Enclosing control (panel, group box, container). |
| `MouseCursor As MouseCursor` | Cursor over the control. |
| `AutoDeactivate`/`AllowAutoDeactivate`, `UseFocusRing`/`AllowFocusRing`, `AcceptFocus`, `Transparent`, `DataSource`, `DataField`, `TextUnit`, `FontUnit` | Further layout properties (the pairs are one property under two names). |
| `ScaleFactor As Double` (read-only) | Display scale. |
| `SetFocus()` | Gives the control the keyboard focus. |
| `Refresh`/`Invalidate([eraseBackground])`, `RefreshRect(x, y, w, h)`, `Invalidate(x, y, w, h)`, `UpdateNow` | Repainting. |
| `DrawInto(g, x, y)` | Renders the control into a Graphics. |
| `AcceptFileDrop(type)`, `AcceptTextDrop`, `AcceptPictureDrop`, `AcceptRawDataDrop(type)`, `NewDragItem(x, y, w, h) As DragItem` | Drag and drop. |
| `AddActionNotificationReceiver(r)`, `RemoveActionNotificationReceiver(r)` | Notify objects implementing `actionNotificationReceiver` when the control acts. |

| Event | Description |
|-------|-------------|
| `GotFocus`, `LostFocus` | Keyboard focus. |
| `KeyDown(key As String) As Boolean`, `KeyUp(key As String)` | Keys; return `True` to consume. |
| `MouseEnter`, `MouseExit`, `MouseMove(x, y)`, `MouseWheel(x, y, deltaX, deltaY) As Boolean` | Mouse. |
| `ConstructContextualMenu(base, x, y) As Boolean`, `ContextualMenuAction(hitItem) As Boolean` | Context menu. |
| `DragEnter`, `DragOver`, `DragExit`, `DropObject` | Drag and drop. |

### Text style

Labels, buttons, text and list controls also have `TextFont`/`FontName`,
`TextSize`/`FontSize`, `Bold`, `Italic`, `Underline` and `TextColor`.

---

## Buttons and labels

### PushButton

| Member | Description |
|--------|-------------|
| `Caption As String` | Button text. |
| `Default As Boolean` | Activated by the Return key, also from a text field (after its `Action`). |
| `Cancel As Boolean` | Activated by the Escape key, unless `KeyDown` consumes it. |
| `ButtonStyle`, `MacButtonStyle As Integer` | Style (from the layout). |
| `Push()` / `Press()` | Clicks the button from code. |
| `Action()` / `Pressed()` (events) | The button was clicked. |
| `MouseDown(x, y) As Boolean`, `MouseUp(x, y)` (events) | Mouse. Returning `True` from `MouseDown` keeps the click from the button (no `Action`) and brings `MouseUp`. On macOS these events are not raised yet. |

### BevelButton

A `PushButton` with an optional icon and drop-down menu.

| Member | Description |
|--------|-------------|
| `Icon As Picture` | The picture in the button; `Nil` removes it. It can change while the window is open and is grey when the button is disabled. |
| `CaptionPlacement As Integer` | Where the caption is: 2 right of the icon, 3 left of it, 4 below, 5 above; 0 and 1 (default): as `IconAlign` says. |
| `IconAlign As Integer` | With a caption: 3, 8, 9 icon at the right, 4 above, 5 below, else at the left. Without a caption the place in the button: 0/1 center, 2 left, 3 right, 4 top, 5 bottom, 6 top left, 7 bottom left, 8 top right, 9 bottom right (on Windows and macOS only the nearest edge). |
| `CaptionAlign As Integer` | 0 left, 1 right, 2/3 center (default). |
| `IconDX`, `IconDY As Integer` | Move the icon by these points. |
| `CaptionDelta As Integer` | More distance between icon and caption. |

On Windows the icon stands at the edge of the button, on Linux and macOS next to the caption.

Further members: `Bevel`, `ButtonType`, `HasMenu`, `Menu As MenuItem`, `MenuValue`, `AddRow(s)`, `DeleteAllRows`/`RemoveAllRows`,
`List(index)`, `Value As Boolean` (toggle state), `BackColor`, `HasBackColor`; events
`MenuSelected(selectedItem)` / `DropDownMenuAction(hitItem)`.

### Label

| Member | Description |
|--------|-------------|
| `Text`/`Caption`/`Value As String` | The text. |
| `TextAlign`/`Alignment`/`TextAlignment As Integer` | 0 default, 1 left, 2 center, 3 right. |
| `Multiline As Boolean` | Wrap long text. |
| `Selectable`, `Border`, `HasBackColor`, `BackColor` | Appearance. |
| `MouseDown(x, y) As Boolean`, `MouseUp(x, y)` (events) | Mouse. `MouseUp` comes only when `MouseDown` returned `True`. On macOS these events are not raised yet. |

### GroupBox and Separator

`GroupBox` draws a frame with a `Caption` around other controls. `Separator` is a line.

---

## Text input

`TextField` (one line) and `TextArea` (several lines) share the members of `TextEdit`:

| Member | Description |
|--------|-------------|
| `Text`/`Value As String` | The content. |
| `ReadOnly As Boolean` | No editing. |
| `Alignment`/`TextAlignment As Integer` | Text alignment. |
| `LimitText`/`MaximumCharactersAllowed As Integer` | Maximum length (0 = no limit). |
| `SelStart`/`SelectionStart`, `SelLength`/`SelectionLength As Integer` | Selection (0-based characters). |
| `SelText`/`SelectedText As String` | Selected text; assigning replaces it. |
| `Insertionpoint As Integer` | Caret position. |
| `BackColor`/`BackgroundColor`, `HasBackColor`/`HasBackgroundColor`, `Border` | Appearance. |
| `Format`, `Mask`, `ValidationMask`, `AutomaticallyCheckSpelling`, `HideSelection`, `Border`/`HasBorder` | Stored layout properties. |
| `SelectAll()`, `Copy()`, `Cut()`, `Paste()` | Editing. `Cut` and `Paste` raise `TextChange` when they change the text. |
| `AppendText(s)`/`AddText(s)` | Appends text. |
| `CharPosAtXY(x, y)`/`CharacterPosition(x, y)`, `LineNumAtCharPos(pos)`/`LineNumber(pos)` | Position helpers. Lines count from 0; CR LF, LF and CR end a line. |
| `Validate() As Boolean` | `True` (no mask validation). |
| `TextChange()`/`TextChanged()` (events) | The text changed. |
| `SelChange()`/`SelectionChanged()` (events) | The selection changed. |
| `MouseDown(x, y) As Boolean`, `MouseUp(x, y)` (events) | Mouse. Returning `True` from `MouseDown` keeps the click from the field and brings `MouseUp`. On macOS these events are not raised yet. |

**TextField** adds `Password As Boolean` (hide the input, also when set while the window
is open), `CueText`/`Hint`/`HintText` (one placeholder under three names),
`AcceptTabs`/`AllowTabs` (one property, see TextArea), and the `Action()` event (Return
pressed).

**TextArea** adds `Multiline`, `ScrollbarVertical`/`HasVerticalScrollbar`,
`ScrollbarHorizontal`/`HasHorizontalScrollbar`, `AcceptTabs`/`AllowTabs`, `LineHeight`,
`LineSpacing`, `Styled`/`AllowStyledText`, `StyledText As StyledText`,
`ScrollPosition`/`VerticalScrollPosition` (the line at the top; setting it scrolls that
line to the top, and it reads back at once). The API 1 name and the 2019r2 name of each
pair are one property. The scroll bar properties are stored for the program; the platform
shows its own scroll bars. With `AcceptTabs = True` the Tab key types a tab, and Shift+Tab goes
back to the previous control; with `False` (default) Tab moves to the next control.

A `StyledText` is text in **style runs**: pieces of text with their own bold, italic,
underline, size, font and color, plus an alignment per paragraph. `New StyledText` gives one of
your own; `TextArea.StyledText` is the text area's content: changes show in the control at once,
and what the user types is in it (typed text takes the style of the text around it).

| Member | Description |
|--------|-------------|
| `Text As String` | The text (assigning keeps the style of the first run). |
| `Bold(start, length)`, `Italic(…)`, `Underline(…)` `As Boolean` | Style of the characters `start` … `start + length - 1` (assign to change it; reading gives the style at `start`). |
| `Size(start, length)`/`FontSize` `As Double`, `Font(start, length)`/`FontName` `As String`, `TextColor(start, length) As Color` | Size in points (0 = the control's), font (`"System"` = the control's), color. |
| `ParagraphAlignment(index) As Integer` | Alignment of paragraph `index`: 0 default, 1 left, 2 center, 3 right. |
| `StyleRunCount`, `StyleRun(index) As StyleRun` | The runs (copies; neighbours with the same style are one run). |
| `AppendStyleRun(r)`/`AddStyleRun`, `InsertStyleRun(r, index)` | Adds a run at the end or before run `index`. |
| `ParagraphCount`, `Paragraph(index) As Paragraph` | Paragraphs (lines): `StartPosition`, `Length`, `EndPosition`, `Alignment`. |
| `RTFData As String` | The text as RTF (fonts, sizes, bold, italic, underline, colors, paragraph alignment, pictures). Assigning RTF from other programs also reads style sheets (the formatting of paragraph and character styles is applied), tables (one paragraph per row, the cells separated by tabs) and pictures (PNG, JPEG, EMF, WMF, DIB; Word's `\shppict` form is preferred over its fallback). A picture is the character U+FFFC in `Text` and a style run of its own; a TextArea shows it at the size the RTF gives, and `RTFData` writes it out again unchanged. Plain text assigned is taken as it is. |
| `StyledTextPrinter(g, width) As StyledTextPrinter` | Draws the styled text, wrapped at `width`, in blocks: `DrawBlock(x, y, height)` draws as much as fits and continues there next time; `EOF` is `True` when all is drawn. |

**TextArea** also has the styles of the selection: `SelBold`, `SelItalic`, `SelUnderline`,
`SelTextColor`, `SelTextSize`, `SelTextFont` and `SelAlignment` (reading gives the style at the
start of the selection). On Windows a text area becomes a RichEdit control when it first shows
styles.

```basic
Handles Sub NameField.TextChanged()
  OkButton.Enabled = NameField.Text.Trim <> ""
End Sub
```

---

## Choices

### CheckBox

| Member | Description |
|--------|-------------|
| `Caption As String` | Text. |
| `Value As Boolean` | Checked. |
| `State`/`VisualState As CheckBox.CheckedStates` | `Unchecked`, `Checked`, `Indeterminate`. |
| `Action()` / `ValueChanged()` (events) | The state changed. |

### RadioButton

`Caption`, `Value As Boolean`, events `Action()`/`ValueChanged()`. Radio buttons with the same
parent (window, group box, panel page or container) form a group: selecting one deselects the
others.

### PopupMenu

The control keeps the width of its frame; an entry that is too long is cut off.

| Member | Description |
|--------|-------------|
| `AddRow(s)`, `AddRow(s, tag)`, `AddRows(items())`/`AddAllRows(items())` | Adds entries. |
| `InsertRow(index, s)`/`AddRowAt(index, s)` | Inserts an entry. |
| `RemoveRow(index)`, `DeleteAllRows`/`RemoveAllRows` | Removes entries. |
| `ListCount`/`RowCount As Integer` | Number of entries. |
| `ListIndex`/`SelectedRowIndex As Integer` | Selected entry (-1 = none). |
| `Text`/`SelectedRowValue As String` | Text of the selected entry. |
| `List(index)`/`RowValueAt(index)` | Text of an entry (`List` is assignable). |
| `RowTag(index)`/`RowTagAt(index)`, `SelectedRowTag` | Tag values. |
| `LastIndex`/`LastAddedRowIndex`, `LastRowIndex` | The row added last (by `AddRow`, `AddRows`, `InsertRow` or `AddRowAt`; -1 after `DeleteAllRows`), the last row. |
| `InitialValue As String` | Entries from the layout (one per line). |
| `Change()` / `SelectionChanged()` (events) | The selection changed (also when changed by code). |

### ComboBox

A `PopupMenu` with an editable text field: adds `Text`/`Value` (the typed text), `Hint`
(the placeholder), `AutoComplete`/`AllowAutoComplete` (one property), and the events
`TextChange()`/`TextChanged()`. They come whenever the text changes: typed, set by code, or
by a row chosen by the user or by code.

### SegmentedButton and SegmentedControl

A row of buttons. `SegmentedButton` (2019r2) has `SegmentAt(index) As Segment`,
`SegmentCount`, `AddSegment(s)`, `AddSegmentAt(index, s)`, `RemoveSegmentAt(index)`,
`SelectedSegmentIndex`, `SelectionStyle` (`SelectionStyles.One`, `Multiple`, `None`),
`ResizeSegmentsToFit`, and the event `Pressed(segmentIndex As Integer)`.
`SegmentedControl` (classic) has `Items(index) As SegmentedControlItem`, `Count`, `AddItem`,
`Segments` (the layout text: a line per segment, a tab and `True` after a selected one; reading it gives
the current segments back), `SelectionType`, and the event `Action(itemIndex As Integer)`.
`SegmentedButton.SegmentsCount` is the number of segments, like `SegmentCount`.
A `Segment` has `Caption`/`Title`, `Selected`, `Enabled`, `Width`, `Icon`, `HelpTag`.

### DisclosureTriangle and UpDownArrows

`DisclosureTriangle`: `Value As Boolean` (open), `Facing`, event `Action()`.
`UpDownArrows`: events `Up()`/`UpPressed()` and `Down()`/`DownPressed()`.

---

## Ranges

| Control | Members |
|---------|---------|
| `Slider` | `Value`, `Minimum`/`MinimumValue`, `Maximum`/`MaximumValue` (a new range moves the value into it, with `ValueChanged`), `LineStep`, `PageStep`, `LiveScroll`, `TickStyle`/`TickMarkStyle`; event `ValueChanged()`. |
| `ScrollBar` | Same as Slider, drawn as a scroll bar. |
| `ProgressBar` | `Value`, `Maximum`/`MaximumValue`, `Indeterminate As Boolean`. |
| `ProgressWheel`, `ChasingArrows` | A spinning activity indicator (shown while `Visible`). |

```basic
Handles Sub VolumeSlider.ValueChanged()
  VolumeLabel.Text = Str(VolumeSlider.Value) + " %"
End Sub
```

---

## ListBox

A list with one or more columns, optional headings, check boxes, editable cells and
hierarchical (folder) rows. Rows and columns are 0-based.

### Columns and headings

| Member | Description |
|--------|-------------|
| `ColumnCount As Integer` | Number of columns. |
| `ColumnWidths As String` | Widths, e.g. `"60%, 20%, *"` or `"120, 80"`. |
| `HasHeading`/`HasHeader As Boolean` | Show the heading row. |
| `Heading(col)`/`HeaderAt(col)` get/assign | Heading text. `Heading(-1)` with tab-separated text sets all headings. |
| `ColumnType(col)`/`ColumnTypeAt(col)` | Cell type of a column: `TypeNormal`, `TypeCheckbox`, `TypeEditableTextField`, `TypeEditableTextArea` (enumeration `CellTypes`). |
| `ColumnAlignment(col)`/`ColumnAlignmentAt(col)`, `ColumnAlignmentOffset(col)` | `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignDecimal` (the decimal point at two thirds of the column width); the offset moves the text by that many pixels. |
| `ColumnSortDirection(col)`, `SortedColumn`, `HeadingIndex` | Sorting state (`SortAscending`, `SortDescending`, `SortNone`). |
| `Column(col)`/`ColumnAt(col)` | Column object with `WidthExpression`, `WidthActual`, `MinWidth`, `MaxWidth`, `UserResizable`. |
| `ColumnsResizable`/`AllowResizableColumns` | The user can resize columns. |
| `InitialValue As String` | Rows from the layout (lines; cells separated by tabs). |

### Rows and cells

| Member | Description |
|--------|-------------|
| `AddRow(ParamArray cells As String)`, `AddRow(cells() As String)` | Appends a row. |
| `InsertRow(row, s[, depth])`/`AddRowAt` | Inserts a row. |
| `AddFolder(s)`/`AddExpandableRow(s)`, `InsertFolder`/`AddExpandableRowAt` | Hierarchical rows (`Hierarchical = True`). |
| `RemoveRow(row)`/`RemoveRowAt(row)`, `DeleteAllRows`/`RemoveAllRows` | Removes rows (a folder's children go with it). |
| `ListCount`/`RowCount`, `LastIndex`/`LastAddedRowIndex`, `LastRowIndex`, `LastColumnIndex` | Counts and indexes. |
| `Cell(row, col)`/`CellValueAt(row, col)` get/assign | Cell text. |
| `List(row)`/`RowValueAt(row)` | Text of the first column. |
| `RowTag(row)`/`RowTagAt(row)`, `CellTag(row, col)`/`CellTagAt(row, col)` get/assign | Attached values. |
| `CellCheck(row, col)`/`CellCheckBoxValueAt(row, col)`, `CellState(row, col)` | Check box cells. |
| `CellType(row, col)`/`CellTypeAt` | Per-cell type (for example a check box cell). |
| `CellAlignment(row, col)`/`CellAlignmentAt`, `CellAlignmentOffset(row, col)` | Alignment of one cell (overrides the column's; `AlignDefault` uses the column's). |
| `CellBold`, `CellItalic`, `CellUnderline` (also `…At`) | Font style of one cell. |
| `CellTextColor(row, col)` | Text color of one cell. |
| `CellHelpTag(row, col)`/`CellTooltipAt` | Tooltip of one cell. |
| `CellBorderBottom(row, col)`/`CellBorderBottomAt` | Line below the cell: `BorderNone`, `BorderThinDotted`, `BorderThinSolid`, `BorderThickSolid`, `BorderDoubleThinSolid`. |
| `RowPicture(row)`/`RowImageAt(row)` | Picture before the text of the first column (scaled to the row height). |

Formats, pictures and the paint events belong to the row: they move with it when the list is
sorted. As soon as a list uses one of them (or a column alignment other than left, or the
events `CellBackgroundPaint`/`CellTextPaint`), the program draws the list's cells itself with
the framework's `Graphics` over the toolkit's drawing; check box cells keep the toolkit's
drawing. The text of such cells uses the toolkit's font and size (with the list's `TextFont`
"System" and `TextSize` 0), with its kerning and its whole-pixel glyph advances, so it lines up
with the lists the toolkit draws.
| `RowDepth(row)`/`RowDepthAt`, `RowIsFolder(row)`/`RowExpandableAt`, `Expanded(row)`/`RowExpandedAt` | Hierarchy. |
| `EditCell(row, col)`/`EditCellAt` | Starts editing a cell, any cell (also in a column whose type is not editable), also right after `AddRow`. While a cell is edited, `ActiveCell`/`ActiveTextControl` is the editor: a `TextField` whose `Text`, `SelStart` etc. can be read and set (on macOS it is the table's field editor). It is `Nil` before `CellGotFocus` and again after `CellLostFocus`. |
| `InvalidateCell(row, col)` | Repaints a cell. |
| `RowHeight`, `DefaultRowHeight` | Row height. |

### Selection and scrolling

| Member | Description |
|--------|-------------|
| `ListIndex`/`SelectedRowIndex As Integer` | Selected row (-1 = none). |
| `SelectionType`/`RowSelectionType` | `SelectionSingle`, `SelectionMultiple`, `SelectionNone`. |
| `Selected(row)`/`RowSelectedAt(row)` get/assign | Selection state of a row. |
| `SelCount`/`SelectedRowCount` | Number of selected rows. |
| `Text`/`SelectedRowValue` | First cell of the selected row. |
| `SelectAll()` | Selects all rows (with `SelectionSingle`: the first row) and raises `Change`/`SelectionChanged` once. |
| `ScrollPosition`/`ScrollPositionY`, `ScrollPositionX` | First visible row / horizontal scroll. A new `ScrollPosition` can be read back at once, also right after `AddRow`. `RowFromXY` counts from it. |
| `VisibleRowCount` | Rows that fit. |
| `RowFromXY(x, y)`, `ColumnFromXY(x, y)` | Hit testing: `x`, `y` relative to the list, the heading included (as `MouseDown` gives them); -1 over the heading or below the last row. |
| `Sort()`, `SortingColumn(col)` | Sorts by `SortedColumn` (uses `CompareRows`). In hierarchical lists each level is sorted on its own: the rows of an expanded folder stay below it and are sorted among themselves. |
| `GridLinesHorizontal`, `GridLinesVertical`, `Border`/`HasBorder`, scroll bar properties, `RequiresSelection`, drag properties | Appearance and behaviour. |

### Events

| Event | Description |
|-------|-------------|
| `Change()` / `SelectionChanged()` | The selection changed. |
| `DoubleClick()` / `DoubleClicked()` | A row was double-clicked. |
| `CellAction(row, column)` | A cell was edited or a check box toggled. |
| `CellClick(row, column, x, y) As Boolean` / `CellPressed` | A cell was clicked (`x`, `y` relative to the cell); return `True` to stop the default handling. |
| `CellTextChange(row, column)`, `CellGotFocus(row, column)`, `CellLostFocus(row, column)`, `CellKeyDown(row, column, key) As Boolean` | Cell editing, whether the user or `EditCell` starts it. `CellGotFocus` comes when the editor opens. `CellKeyDown` comes for each key typed in it; returning `True` drops the key. `CellTextChange` comes for each change while typing. When the text is taken (Return, focus leaves), `CellAction` comes first, then `CellLostFocus`. With Escape, only `CellLostFocus` comes. |
| `HeaderPressed(column) As Boolean`, `SortColumn(column) As Boolean`, `ColumnSorted` | Heading clicks / sorting. |
| `CompareRows(row1, row2, column, ByRef result) As Boolean` / `RowComparison` | Custom sort order. |
| `ExpandRow(row)`/`RowExpanded`, `CollapseRow(row)`/`RowCollapsed` | Folder rows. Add the children in `ExpandRow`. |
| `CellBackgroundPaint(g, row, column) As Boolean` | Draws the background of a cell; `g` is the cell (`g.Width` × `g.Height`), already filled with the list's background or selection color. |
| `CellTextPaint(g, row, column, x, y) As Boolean` | Draws the text of a cell; `x`, `y` is where the text would go (baseline, after alignment and picture). Return `True` when you drew the text yourself. |
| `DragOverRow(x, y, obj, action, ByRef row, ByRef parentRow, ByRef location) As Boolean`, `DropObjectOnRow(x, y, obj, action, row, parentRow, location)` | A drop on the list (after `AcceptTextDrop` etc.): the row under the mouse (`-1` and `AfterAllRows` below the last row), its folder row; `DragOverRow` may change them or return `True` to refuse. `DropObject` follows. |
| `DragRow`, `DragReorderRows` | With `EnableDrag` (`AllowRowDragging`) dragging a row raises `DragRow(drag, row)`: fill `drag` (`Text`, `RawData` …) and return `True`, and the row is dragged out (to another control, window or program). With `EnableDragReorder` (`AllowRowReordering`) the user moves rows within the list: a drop line shows where the row goes, and on release `DragReorderRows(newPosition, parentRow)` is raised; return `True` to keep the order, otherwise the row (with the deeper rows below it) moves there. With both, a row `DragRow` does not drag out is moved within the list. |
| `ColumnResized(column)` | The user dragged a column divider (on macOS it comes while the divider moves); `ColumnWidths` holds the new width of the column. |
| `MouseDown`/`MouseUp`/`MouseDrag` | Mouse, `x`, `y` relative to the list with its heading. `MouseDown` comes first; returning `True` keeps the click from the list (no `CellClick`, no selection) and brings `MouseDrag`/`MouseUp`. |

```basic
// three columns with a heading
Contacts.ColumnCount = 3
Contacts.HasHeading = True
Contacts.Heading(0) = "Name"
Contacts.Heading(1) = "Phone"
Contacts.Heading(2) = "Active"
Contacts.ColumnType(2) = ListBox.TypeCheckbox
Contacts.ColumnWidths = "50%, 35%, 15%"

Contacts.AddRow("Rosa Fink", "0316 123456")
Contacts.RowTag(Contacts.LastIndex) = 1001       // database id
Contacts.CellCheck(Contacts.LastIndex, 2) = True

Handles Sub Contacts.DoubleClick()
  If Contacts.ListIndex >= 0 Then OpenContact(Contacts.RowTag(Contacts.ListIndex))
End Sub
```

---

## Panels

### PagePanel and TabPanel

A `PagePanel` shows one of several pages; controls on it have `TabPanelIndex` = their page.
`TabPanel` adds tabs. Only the controls of the selected page are shown, from the moment the
window opens; controls inside a `GroupBox` on a page follow the group box. In the layout of a
`.tsbnb` file the controls are nested inside the panel and carry `Panel = <n>` (counted from 0;
see [project format](../project-format.md)).

| Member | Description |
|--------|-------------|
| `Value`/`SelectedPanelIndex As Integer` | The visible page. |
| `PanelCount`, `LastPanelIndex` | Number of pages. |
| `Append`/`AddPanel`, `Insert(index)`, `Remove(index)` | Pages (TabPanel: `Append(caption)`/`AddPanel(caption)`/`AddTab(caption)`). The controls on later pages move with their pages; the controls on a removed page close; the page shown stays the same. |
| `Caption(index)`/`CaptionAt(index)`, `PanelAt(index)` | Tab captions (TabPanel). |
| `TabDefinition`, `SmallTabs`, `Facing`, `Bold`, `Italic`, `Underline`, `TextFont`, `TextSize` | Tab appearance (TabPanel). |
| `Change()` / `PanelChanged()` (events) | The page changed. |

### ContainerControl

A `ContainerControl` is a reusable group of controls, designed like a window and placed on
windows (in the layout, or at run time with `EmbedWithin`). Controls inside a container are
positioned relative to it.

| Member | Description |
|--------|-------------|
| `EmbedWithin(w As Window, left = 0, top = 0, width = -1, height = -1)` | Places the container on a window. |
| `EmbedWithin(c As ContainerControl, …)`, `EmbedWithin(c As RectControl, …)` | Places it inside another container or control. |
| `EmbedWithinPanel(p As PagePanel, page As Integer, …)` | Places it on a panel page (counted from 0, for a TabPanel too). |
| `Close()` | Removes it again. |
| `ControlCount`, `Control(index)` | Its controls. |
| `BackColor`, `HasBackColor`, `Backdrop`, `EraseBackground`, `DoubleBuffer`, `Composited`, `AcceptFocus`, `AcceptTabs`, `Title` | Appearance. |
| `Paint(g, areas())`, `MouseDown`/`MouseUp`/`MouseDrag`, `Resizing`/`Resized`, `EnableMenuItems` (events) | Drawing and interaction. `Resized` also comes when code changes `Width`, `Height` or `Bounds`. |

```basic
// one AddressBlock container per address, stacked vertically
Var y As Integer = 10
For Each a As Address In customer.Addresses
  Var block As New AddressBlock
  block.Show(a)                          // a method of the container
  block.EmbedWithin(Self, 10, y)
  y = y + block.Height + 8
Next
```

---

## Drawing

### Canvas

A `Canvas` is an empty area that your code draws in its `Paint` event. It is the basis for custom
controls.

| Member | Description |
|--------|-------------|
| `Paint(g As Graphics, areas() As Rect)` (event) | Draw the content. Drawing outside `Paint` is not kept; call `Invalidate`/`Refresh` to request a repaint. |
| `MouseDown(x, y) As Boolean` | Return `True` to receive `MouseDrag` and `MouseUp`. |
| `MouseUp`, `MouseDrag`, `DoubleClick`/`DoubleClicked(x, y)`, `Activate`, `Deactivate` (events) | Interaction; `Activate`/`Deactivate` come when the canvas' window becomes or stops being the front window. |
| `Backdrop As Picture` | Background picture. |
| `DoubleBuffer`, `EraseBackground`, `AcceptFocus`, `AcceptTabs`, `UseFocusRing` | Behaviour. |
| `Graphics As Graphics` (read-only) | Graphics for immediate drawing (not kept). |
| `Scroll(dx, dy, …)` | Scrolls the content (repaints). |

```basic
// a simple sparkline control: Class Sparkline Inherits Canvas
Property Values() As Double

Handles Sub Paint(g As Graphics, areas() As Rect)
  g.DrawingColor = &cFFFFFF
  g.FillRectangle(0, 0, g.Width, g.Height)
  If Values.LastIndex < 1 Then Return
  Var hi As Double = Values(0)
  For Each v As Double In Values
    hi = Max(hi, v)
  Next
  g.DrawingColor = &c1565C0
  g.PenSize = 2
  For i As Integer = 1 To Values.LastIndex
    Var x1 As Double = (i - 1) * g.Width / Values.LastIndex
    Var x2 As Double = i * g.Width / Values.LastIndex
    g.DrawLine(x1, g.Height - Values(i - 1) / hi * g.Height, x2, g.Height - Values(i) / hi * g.Height)
  Next
End Sub
```

### ImageWell and shapes

`ImageWell` shows a picture (`Image`, `Border`). The shape controls `Rectangle`,
`RoundRectangle` (`OvalWidth`/`CornerWidth`, `OvalHeight`/`CornerHeight`), `Oval` and `Line`
(`X1`, `Y1`, `X2`, `Y2`) draw simple figures with `FillColor`, `BorderColor`, `BorderWidth`
and `LineWidth` (another name of `BorderWidth`; of a `Line`, its thickness). A change of these
properties shows at once.

### OpenGLSurface

An area for OpenGL drawing (OpenGL 1.x compatibility profile). Draw with the
[OpenGL module](graphics.md#opengl) in the `Render() As Boolean` event; call `Render` to request a
redraw and `MakeCurrent` before using OpenGL outside `Render`. Further members: `DepthSize`
(16), `DoubleBuffer`, `Resized`, mouse events like Canvas.

---

## Other controls

### HTMLViewer

A web view. Its engine is the one the system provides: **WebKitGTK** on Linux
(`libwebkit2gtk-4.1`, else `-4.0`; on Debian/Raspberry Pi OS the package
`libwebkit2gtk-4.1-0`), the **WebBrowser control** (MSHTML) on Windows and **WKWebView** on
macOS. The engine is loaded when the first HTMLViewer is created; without it `IsAvailable` is
`False` and the control shows the page source (or the address) as read-only text.

| Member | Description |
|--------|-------------|
| `LoadURL(url)` | Loads an address (`https:`, `http:`, `file:` …). |
| `LoadPage(source, base As FolderItem)`, `LoadPage(source)` | Shows HTML text; relative addresses in it are resolved against `base` (a file or folder). |
| `LoadPage(f As FolderItem)` | Loads a file. |
| `ExecuteJavaScript(script)` | Runs JavaScript in the page; the result is dropped. |
| `GoBack`, `GoForward`, `CanGoBack`, `CanGoForward`, `Refresh`, `Cancel` | History and loading. |
| `ZoomTextIn`, `ZoomTextOut` | Zoom in or out by 10 %. |
| `Print` | Prints the page through the print dialog (with `TSBNB_PRINT_FILE` set: into that PDF without a dialog on Linux and macOS; nothing on Windows). |
| `URL` | The address shown now. |
| `Title` | The page's title (updated before `TitleChanged`). |
| `UserAgent` | The user agent sent (on Windows for all web requests of the program). |
| `IsAvailable` | A web engine is there. |
| `Renderer` | Kept for compatibility; the engine is always the system's. |

| Event | When |
|-------|------|
| `CancelLoad(url) As Boolean` | Before a page is loaded in the viewer (links, scripts, `LoadURL`, `GoBack` …); `True` stops it. |
| `DocumentBegin(url)` | A page starts loading. |
| `DocumentComplete(url)` | A page has loaded. The order of `DocumentComplete` and `TitleChanged` is the engine's. |
| `DocumentProgressChanged(url, percent)`, `ProgressChanged(percent)` | Loading progress. |
| `TitleChanged(newTitle)` | The page's title changed. |
| `NewWindow() As Object` | A link or script wants a new window. Return an HTMLViewer to load the address in it; otherwise it is not opened. |
| `Error(errorNumber, errorMessage)` | A page could not be loaded (the codes are the engine's). |
| `StatusChanged(newStatus)` | The link under the mouse (its full address; empty when the mouse leaves it). |
| `SecurityChanged(isSecure)` | The page's connection is (not) secure. |
| `JavaScriptRequest(method, parameters())` | The page called `executeInTsbnb(method, arg1, …)`. Strings, numbers, booleans and `null` arrive as Variants; the return value is not passed back. |

```basic
// in the page: <button onclick="executeInTsbnb('save', document.getElementById('n').value)">
Function JavaScriptRequest(method As String, parameters() As Variant) As Variant
  If method = "save" Then
    SaveName(parameters(0).StringValue)
  End If
End Function
```

On Windows the control runs in IE 11 document mode: the runtime sets this for the program under
`HKEY_CURRENT_USER\Software\Microsoft\Internet Explorer\Main\FeatureControl\FEATURE_BROWSER_EMULATION`
unless a value for the program exists already. Pages shown with `LoadPage` get
`executeInTsbnb` as their first script, so their own scripts can call it while the page loads;
other pages get it when their document is made. `window.external.executeInTsbnb(…)` works at
any time.
Show foreign content only with care: pages can call the program through `executeInTsbnb`.

### MoviePlayer and Movie

Plays video and sound with the system's player: **GStreamer** on Linux (`playbin` with the
`gtksink` video widget; on Debian/Raspberry Pi OS the packages `gstreamer1.0-gtk3` and the
`gstreamer1.0-plugins-*` for the formats wanted), **Windows Media Player** on Windows and
**AVKit** on macOS. Without a player the control stays empty and `IsAvailable` is `False`.

| Member | Description |
|--------|-------------|
| `Movie.Open(f As FolderItem) As Movie` | A movie file (`Nil` if it does not exist). |
| `Movie.OpenURL(url) As Movie` | A movie on the network (`https:`, `rtsp:` … as far as the player supports them). |
| `Movie.Duration` | Seconds; set when the movie is given to a MoviePlayer. |
| `Movie` | The movie shown; setting it loads it (the first picture shows). |
| `Play`, `Stop` | Start and pause; `Play` at the end starts again from the beginning. |
| `IsPlaying` | The movie is playing. |
| `Position` | Seconds from the start (get and set). |
| `Duration` | Seconds. |
| `AutoPlay` | Start as soon as a movie is set. |
| `Looping`, `AutoRepeat` | Start again at the end. |
| `Rate` | Speed (1 normal). |
| `Volume` | 0–100; also what the user set with the volume control. |
| `AutoAdjustToMovieSize` | The control takes the video's own size (plus the controller bar) when a movie is set. |
| `HasStepControls` | Frame step buttons (one frame back, one frame forward) in the controller. |
| `Palindrome` | With `Looping`: at the end the movie plays backwards to the start, then forwards again. |
| `PlaySelection` | `Play` plays only the selection made in the controller and stops at its end. Linux and Windows: Shift+click on the position slider sets the start, a second Shift+click the end (shown as marks or a range on the slider). macOS: setting `PlaySelection` shows AVKit's trim controls, with which the user chooses the part. |
| `Speaker` | The volume control in the controller (Linux, Windows; AVKit on macOS always shows it). |
| `Muted` | No sound. |
| `Controller` | 0 hides the player's controls (play/pause and position); other values show them. |
| `IsAvailable` | A player is there. |

On Linux and Windows the controller bar is the program's own (the same on both): play/pause,
step buttons, position slider, volume slider. Backwards (`Palindrome`) is shown frame by frame
by seeking, which works with every format; AVKit on macOS plays backwards itself where the
format allows it, otherwise it starts again at the beginning.

### NotePlayer

Plays General MIDI notes. `Instrument` is the General MIDI instrument (1–128, e.g. 1 piano,
17 organ, 25 guitar, 41 violin); `PlayNote(note, velocity)` starts note 0–127 (60 = middle C)
with velocity 1–127, velocity 0 ends it. Each NotePlayer has its own MIDI channel, so several
can play different instruments at the same time.

| System | Sound |
|---|---|
| Windows | the system's MIDI synthesizer (MIDI mapper) |
| macOS | Apple's DLS synthesizer |
| Linux | a built-in synthesizer (simple sounds per instrument family), played through PulseAudio/PipeWire or `aplay` |

With the environment variable `TSBNB_AUDIO_FILE` set to a path, the built-in synthesizer
writes a WAV file there instead of playing (on every system; for tests).

### OLEContainer

An ActiveX control in a window (**Windows**). `ProgramID` names the control
(`"Shell.Explorer.2"`, `"WMPlayer.OCX"`, a vendor's control …); with `AutoActivate` (the
default) it is created when the window opens, otherwise by the first `Content`. `Content`
returns its [OLEObject](system.md#ole-automation-windows); `ShowPropertyPages` shows the
control's own settings dialog. The control's events arrive in
`EventTriggered(eventName, parameters())`; objects among the parameters are `OLEObject`s,
dates `Date`s, and a value returned by the handler goes back to the control. On other
systems the control is an empty area and `Content` raises `OLEException`.

### Toolbar

A toolbar drawn at the top of the window. Items are `ToolButton`s (also `ToolbarButton`) with
`Caption`, `Name`, `Icon`, `Enabled`, `Visible`, `HelpTag`, `Tag`, `Style`/`ButtonStyle`
(`ToolStylePushButton`, `ToolStyleToggleButton`, `ToolStyleDropDown`, `ToolStyleSeparator`,
`ToolStyleSpace`, `ToolStyleFlexibleSpace`, `ToolStyleSeparatorDropDown`), `Pushed`, and
`DropDownMenu`/`Menu`.

| Member | Description |
|--------|-------------|
| `Count`/`ButtonCount`, `Item(i)`/`ButtonAt(i)` | Items. |
| `Append(t)`/`AddButton(t)`, `Insert(i, t)`/`AddButtonAt(i, t)`, `Remove(i)`/`RemoveButtonAt(i)` | Changing the items. |
| `Action(item As ToolItem)` / `Pressed(item)` (events) | A button was clicked. |
| `DropDownMenuAction(item, hitItem)` / `MenuItemSelected(item, hitItem)` (events) | A drop-down menu item was chosen. |

### TrayItem

An icon in the system's notification area. Subclass `TrayItem`, set `Icon` (a `Picture`) and
`HelpTag`/`Tooltip`, and show it with `App.AddTrayItem(item)` (returns `False` when the
system has no notification area); `App.RemoveTrayItem(item)` removes it.

| Member | Description |
|---|---|
| `Icon As Picture` | The icon (scaled to the size of the notification area). |
| `HelpTag`, `Tooltip As String` | The tooltip. |
| `Action(cause As Integer)` (event) | A click: `TrayItem.LeftMouseButton` (0), `RightMouseButton` (1), `DoubleClick` (2). |

A context menu is shown the usual way, with `MenuItem.PopUp` in the `Action` event:

```vb
Handles Sub Action(cause As Integer)
  If cause = TrayItem.RightMouseButton Then
    Dim m As New MenuItem
    m.Append(New MenuItem("Show"))
    m.Append(New MenuItem("Quit"))
    Dim chosen As MenuItem = m.PopUp
    If chosen <> Nil And chosen.Text = "Quit" Then Quit
  End If
End Sub
```

| Platform | Notification area |
|---|---|
| Linux | StatusNotifierItem over D-Bus (KDE Plasma, GNOME with the AppIndicator extension, Xfce, Cinnamon, also on Wayland). The panel draws the context menu (`PopUp` hands it over and returns the chosen item). Without a StatusNotifierItem host: the X11 system tray. `DoubleClick` is not reported. |
| Windows | The notification area of the taskbar. |
| macOS | A status item in the menu bar (right click or Control-click: `RightMouseButton`). |

A program whose only user interface is a tray item sets `App.AutoQuit = False`, so it keeps
running without windows.

---

## Menus

A menu bar is a tree of `MenuItem` objects. Menu bars are normally designed as a menu bar
item in the project; every menu item there becomes a named `MenuItem`. Selecting an item calls
its **menu handler**, a function in the window or application named after the item, which
returns `True` if it handled the item:

```basic
Function FileExport() As Boolean Handles FileExport.Action
  ExportCurrentDocument
  Return True
End Function
```

Before a menu of the menu bar opens (and before a menu shortcut is handled), `EnableMenuItems`
runs in the front window, in the containers on it and in the application (a `MenuItem`
subclass gets `EnableMenu` first); popup and contextual menus do not raise it. Items
with `AutoEnable = True` are enabled automatically; others must be enabled there:

```basic
Handles Sub EnableMenuItems()
  EditDelete.Enabled = Contacts.ListIndex >= 0
End Sub
```

When an item is chosen, its own `Action` event runs first (for subclasses of `MenuItem`), then
the menu handler of the front window, then the one of the application. A `QuitMenuItem`
without a handler quits the program.

### MenuItem

| Member | Description |
|--------|-------------|
| `Constructor(text As String, tag As Variant = Nil)` | New item. Text `"-"` (`MenuItem.TextSeparator`) makes a separator. |
| `Text`/`Value As String`, `Name As String`, `Tag As Variant` | Identification. |
| `Enabled`, `AutoEnable`, `Visible As Boolean` | State. |
| `Checked`/`HasCheckMark As Boolean` | Check mark. |
| `ShortcutKey`/`KeyboardShortcut As String`, `MenuModifier`, `AlternateMenuModifier`, `MacControlKey` | Keyboard shortcut (e.g. `"S"` with `MenuModifier` = Ctrl/Cmd+S). |
| `Icon As Picture`, `HelpTag As String` | Extras. |
| `Append(item)`/`AddMenu(item)`, `Insert(index, item)`/`AddMenuAt(index, item)` | Adds sub-items. |
| `Remove(index)`, `Remove(item)`, `RemoveMenuAt(index)` | Removes sub-items. |
| `Count`, `LastRowIndex`, `Item(index)`/`MenuAt(index)` | Sub-items. |
| `Child(name)`, `Find(name)` | Sub-item by name (`Find` searches the whole tree). |
| `Clone()` | Copy of the item and its sub-items. |
| `Popup(x = -1, y = -1) As MenuItem` | Shows the item's children as a context menu at the mouse (or at x, y) and returns the chosen item (`Nil` if none). |
| `Trigger() As Boolean` | Runs the item's action as if it were chosen. |
| `Enable()`, `Disable()` | Shortcuts for `Enabled`. |
| `Action() As Boolean` / `MenuItemSelected() As Boolean` (events) | Raised on subclasses of MenuItem when chosen. |
| `EnableMenu()` (event) | Raised before the menu opens. |

`QuitMenuItem`, `PrefsMenuItem`, `AppleMenuItem` and `ApplicationMenuItem` are special
subclasses placed according to platform conventions.

```basic
// context menu built in code
Handles Function ConstructContextualMenu(base As MenuItem, x As Integer, y As Integer) As Boolean
  base.AddMenu(New MenuItem("Rename", "rename"))
  base.AddMenu(New MenuItem(MenuItem.TextSeparator))
  base.AddMenu(New MenuItem("Delete", "delete"))
  Return True
End Function

Handles Function ContextualMenuAction(hitItem As MenuItem) As Boolean
  Select Case hitItem.Tag.StringValue
  Case "rename"
    StartRename
  Case "delete"
    DeleteSelection
  End Select
  Return True
End Function
```

---

## Dialogs

### MessageDialog

| Member | Description |
|--------|-------------|
| `Title`, `Message`, `Explanation As String` | Texts. |
| `Icon As Integer` | `GraphicNone`, `GraphicNote` (default), `GraphicCaution`, `GraphicStop`, `GraphicQuestion`. |
| `ActionButton`, `CancelButton`, `AlternateActionButton As MessageDialogButton` | Buttons with `Caption`, `Visible`, `Default`, `Cancel`. The action button is visible by default. |
| `ShowModal() As MessageDialogButton` | Shows the dialog; returns the button that was clicked. |
| `ShowModalWithin(w As Window) As MessageDialogButton` | Same, attached to a window. |
| `MessageDialog.Show(message)` (shared) | One-line message. |

```basic
Var d As New MessageDialog
d.Icon = MessageDialog.GraphicCaution
d.Message = "Delete 3 selected invoices?"
d.Explanation = "This cannot be undone."
d.ActionButton.Caption = "Delete"
d.CancelButton.Visible = True
If d.ShowModalWithin(Self) = d.ActionButton Then DeleteSelected
```

### File dialogs

`OpenDialog` (also `OpenFileDialog`), `SaveAsDialog` (also `SaveFileDialog`) and
`SelectFolderDialog` derive from `FolderItemDialog`:

| Member | Description |
|--------|-------------|
| `Title`, `PromptText`, `ActionButtonCaption`, `CancelButtonCaption` | Texts. The button captions show on Linux (both) and macOS (the action button); Windows' standard dialogs keep their own. `PromptText` shows on macOS and in the Windows folder dialog. |
| `Filter As String` | File types (a `FileType`, or several combined with `+`). |
| `InitialDirectory`/`InitialFolder As FolderItem` | Starting folder. |
| `SuggestedFileName As String` | Proposed name (save dialog). |
| `ShowModal() As FolderItem`, `ShowModalWithin(w) As FolderItem` | Shows the dialog; `Nil` if cancelled. |
| `Result As FolderItem` | The chosen item. |
| `MultiSelect`/`AllowMultipleSelections` (OpenDialog) | Allow several files; then `Count`, `Item(index)`, `SelectedFiles()`. |
| `Left`, `Top` | Stored for compatibility. |

```basic
Var dlg As New SaveAsDialog
dlg.Title = "Export"
dlg.SuggestedFileName = "contacts.csv"
dlg.InitialFolder = SpecialFolder.Documents
Var target As FolderItem = dlg.ShowModalWithin(Self)
If target <> Nil Then WriteCSV(target)
```

The functions `GetOpenFolderItem`, `GetSaveFolderItem`, `SelectFolder` and the shared methods
`FolderItem.ShowOpenFileDialog` etc. are shortcuts for these dialogs.

---

## Clipboard, Keyboard, Screen

### Clipboard

| Member | Description |
|--------|-------------|
| `Text As String` | Text on the clipboard (assignable). |
| `SetText(s)`, `TextAvailable() As Boolean` | Text helpers. |
| `Picture As Picture`, `PictureAvailable() As Boolean` | Pictures. |
| `RawData(type)`, `RawDataAvailable(type)`, `AddRawData(data, type)` | Data of other types. |
| `Close()` | Finishes the access. |

Everything one `Clipboard` object puts on the clipboard (`AddRawData`, `Text`, `Picture`) is
there together, so other programs pick the type they understand; a new object starts over.
Types are named as the system names them: MIME types on Linux (`text/html`), registered
clipboard format names on Windows (`HTML Format`, `Rich Text Format`), UTIs on macOS
(`public.html`, `public.rtf`). Pictures go to the clipboard as PNG (Windows: also as a bitmap) and
are read from PNG or the system's own picture format.

```basic
Var c As New Clipboard
c.Text = Contacts.Cell(Contacts.ListIndex, 1)
c.Close
```

### Keyboard

Module with the state of the modifier keys: `Keyboard.ShiftKey`, `ControlKey`, `AltKey`,
`OptionKey`, `CommandKey`, `OSKey` and the `Async…` variants (`AsyncShiftKey` …), plus
`AsyncKeyDown(keyCode As Integer)`.

### Screen

`Screen(index)` returns a `Screen` with `Left`, `Top`, `Width`, `Height`, `AvailableLeft`,
`AvailableTop`, `AvailableWidth`, `AvailableHeight` (without task bars), `Depth` and
`ScaleFactor`. `ScreenCount` is the number of displays.

```basic
// centre a window on the main screen
Var s As Screen = Screen(0)
w.Left = s.AvailableLeft + (s.AvailableWidth - w.Width) \ 2
w.Top = s.AvailableTop + (s.AvailableHeight - w.Height) \ 2
```

---

## Drag and drop

Call `AcceptFileDrop`, `AcceptTextDrop`, `AcceptPictureDrop` or `AcceptRawDataDrop(type)`
(e.g. in `Open`) to allow dropping on a window or control. While something is dragged over it,
the control under the mouse that accepts it (otherwise the window) gets `DragEnter`, `DragOver`
(return `True` to refuse) and `DragExit`; the dropped data arrives in
`DropObject(obj As DragItem, action)`. `action` is `DragItem.DragActionCopy` (1), `…Move` (2)
or `…Link` (3) as the user chose with the modifier keys. Text fields and text areas also take
text drops themselves, as native controls do.

| DragItem member | Description |
|-----------------|-------------|
| `TextAvailable`, `FolderItemAvailable`, `PictureAvailable`, `RawDataAvailable(type)` | What is offered. |
| `Text`, `FolderItem`, `Picture`, `RawData(type)` | The data. |
| `NextItem() As Boolean` | Moves to the next item when several files were dropped. |
| `DropLeft`, `DropTop` | Where the mouse is, in the coordinates of the control (or window) receiving the drop. |
| `DropWidth`, `DropHeight` | Size of the item (outgoing drags). |
| `PrivateRawData` | Data that only drops inside the same program receive. |
| `Destination` | The control or window the item was dropped on (inside the program; also on the item of `Drag` after it returns). |
| `MouseCursor` | Kept for compatibility: the system shows its own drag cursor for the action. |

To drag data out — to another control, window or program — create the item with
`NewDragItem(x, y, w, h)` of the control or window (usually in `MouseDown` or `MouseDrag`),
set `Text`, `FolderItem` (`AddItem` for one more file), `Picture`, `RawData(type) = data` or
`AddRawData(data, type)`, optionally `DragPicture` (the picture shown while dragging; on Windows through the shell's
drag image helper), and call `Drag`. `Drag` returns when the item was dropped or the drag was cancelled;
`Action` is then the action the target chose (0 = nothing was dropped).

```basic
Handles Sub Open()
  Me.AcceptFileDrop("")
End Sub

Handles Sub DropObject(obj As DragItem, action As Integer)
  Do
    If obj.FolderItemAvailable Then ImportFile(obj.FolderItem)
  Loop Until Not obj.NextItem
End Sub
```

---

## Printing

`OpenPrinterDialog(setup, w)` shows the system's print dialog and returns a `Graphics` for the
first page (`Nil` when the dialog is cancelled); `OpenPrinter(setup)` prints to the default
printer (or the one of `setup`) without a dialog. Draw each page, call `g.NextPage` for the next
one; the pages are printed when the `Graphics` is gone (the variable goes out of scope or is set
to `Nil`).

```vb
Dim ps As New PrinterSetup
If ps.PageSetupDialog Then            ' optional: paper and orientation
  Dim g As Graphics = OpenPrinterDialog(ps)
  If g <> Nil Then
    g.TextSize = 14
    g.DrawString("Page 1", 0, 20)
    g.NextPage
    g.DrawString("Page 2", 0, 20)
  End If                              ' g goes out of scope: printed
End If
```

The `Graphics` covers the printable area: `g.Width`/`g.Height` = `ps.Width`/`ps.Height`, in
points (1/72 inch). With `ps.MaxHorizontalResolution = 300` (or `-1`: 300 dpi) the units are
dots of that resolution instead. Pages are rendered at 288 dpi, so lines and text are sharp.

| PrinterSetup member | Description |
|---|---|
| `PageSetupDialog`/`ShowPageSetupDialog` | Paper size and orientation; `False` when cancelled. |
| `Landscape As Boolean` | Orientation (can be set). |
| `Width`, `Height` | The printable area. |
| `PageWidth`, `PageHeight`, `PageLeft`, `PageTop` | The paper; `PageLeft`/`PageTop` (≤ 0): its corner seen from the printable area. |
| `HorizontalResolution`, `VerticalResolution` | Units per inch (72 unless `MaxHorizontalResolution` asks for more). |
| `SetupString As String` | Printer, paper and orientation as text: store it to reuse the setup later. |

Printing uses GTK on Linux (with its print dialog, also "Print to File" as PDF), the Windows
print dialog and drivers, and the macOS print panel (pages printed as PDF). Set the environment
variable `TSBNB_PRINT_FILE` to a file name to write the pages there as PDF instead (Linux,
macOS; no dialog), for automatic tests.

`StyledTextPrinter` is available for compatibility.
