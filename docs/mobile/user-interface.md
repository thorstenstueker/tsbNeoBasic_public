# The user interface of mobile apps

Mobile apps have their own user interface toolkit. The controls are drawn by the runtime,
so they look the same on Android and on iOS, in a light and a dark theme. Screens and their
controls are normally designed in the IDE's layout designer; everything shown here can also
be done from code.

Positions and sizes (`Left`, `Top`, `Width`, `Height`) are in **dp** (density-independent
pixels, 160 per inch). Text sizes are in **sp**, which are scaled the same way. Colors are
ordinary `Color` values.

* [The application](#the-application)
* [Screens and navigation](#screens-and-navigation)
* [Controls: common members](#controls-common-members)
* [Controls](#controls) – MobileLabel, MobileButton, MobileRectangle, MobileTextField,
  MobileTextArea, MobilePopupMenu, MobileSwitch, MobileCheckBox, MobileSlider,
  MobileProgressBar, MobileActivityIndicator, MobileImageView, MobileCanvas,
  MobileSegmentedButton, MobileTable, MobileTabBar
* [Messages and toasts](#messages-and-toasts) – MobileMessageBox, ShowToast
* [Built-in icons](#built-in-icons)
* [Layout: edge anchors and device sizes](#layout-edge-anchors-and-device-sizes)
* [Dark mode and accent color](#dark-mode-and-accent-color)
* [The glass theme](#the-glass-theme)

---

## The application

The application class of a mobile project (usually `App`) inherits from
`MobileApplication`, which inherits from `Application`. The common members of the
application object are in [core.md](../framework/core.md#the-application-object).

When the app starts, `App` raises `Opening`, then the default screen (the project setting
`DefaultWindow`, else the first screen) is shown. The app runs until the system ends it;
on Android, BACK on the first screen leaves the app.

| Member | Signature | Description |
|--------|-----------|-------------|
| Opening | `Event Opening()` | Start-up, before the first screen is shown. |
| AccentColor | `Property AccentColor As Color` | Color of filled buttons, switches, sliders, selections and the focus line of text fields. Without it, a blue that fits the light or dark theme is used. |
| Theme | `Property Theme As Integer` | The look of the controls: `MobileApplication.ThemeStandard` (default) or `MobileApplication.ThemeGlass`; see [the glass theme](#the-glass-theme). |
| DarkMode, IsDarkMode | `Function DarkMode() As Boolean` | `True` while the dark look is in effect (`Appearance`, or the device's setting). |
| Appearance | `Computed Appearance As AppearanceModes` | `System` (default), `Light` or `Dark`; start value from the project setting `Appearance`, assigning switches at once. |
| AppearanceChanged | `Event AppearanceChanged(darkMode As Boolean)` | The look in effect changed. |
| CurrentScreen | `Function CurrentScreen() As MobileScreen` | The screen on display (the top one, if screens were pushed). |

An exception that an event handler does not catch is passed to `App.UnhandledException`.
If that does not handle it, it is written to the app's output. The app keeps running.

```basic
Class App Inherits MobileApplication
  Handles Sub Opening()
    AccentColor = Color.RGB(0, 140, 110)
  End Sub
End Class
```

---

## Screens and navigation

A **screen** fills the display: a navigation bar at the top with the title, and the
controls below it. Every screen is a class derived from `MobileScreen`, kept in an item file
`Screen <Name> … End Screen`. Like windows in desktop programs, each screen class has an
**implicit instance**: the class name used like a variable (`Detail.Person = "Ada"`,
`PushTo(Detail)`) refers to one instance that is created on first use. Its `Opening` event
(and the `Opening` events of its controls) is raised when it is created.

If the content is taller than the display, the screen scrolls with the finger (with a
scroll indicator while it moves). Controls locked to the bottom edge stay in place
([see below](#layout-edge-anchors-and-device-sizes)).

### Navigation

There are two ways to show a screen:

- **`Show`** makes the screen the only one. Screens that were open before are gone (no
  back arrow).
- **`PushTo(other)`** puts another screen on top of the current one. It slides in from the
  right, and its navigation bar gets a **back arrow**. The back arrow, the Android **BACK**
  key or a call of `Close` on the top screen slide it out again and return to the screen
  below it, which keeps its scroll position. Screens can be pushed onto each other as deep
  as you like.

The Android BACK key works step by step: it first closes an open message box (as if it was
dismissed), then hides the keyboard, then closes the top screen. On the first screen it
leaves the app.

```basic
// Screen1: a table of people; a row opens the detail screen
Handles Sub People.RowPressed(index As Integer)
  Detail.Person = People.RowTitle(index)
  PushTo(Detail)
End Sub
```

```basic
// Detail: fill the controls each time the screen is shown
Property Person As String

Handles Sub Shown()
  NameLabel.Text = Person
End Sub

Handles Sub DoneButton.Pressed()
  Close   // back to Screen1
End Sub
```

### MobileScreen

| Member | Signature | Description |
|--------|-----------|-------------|
| Opening | `Event Opening()` | The screen was created (once, on first use). |
| Shown | `Event Shown()` | The screen was shown with `Show` or pushed with `PushTo`. |
| Closed | `Event Closed()` | The screen was closed (`Close`, back arrow, BACK key). |
| Show | `Sub Show()` | Show this screen as the only one. |
| PushTo | `Sub PushTo(other As MobileScreen)` | Show `other` on top of this screen; it raises `Shown`. |
| Close | `Sub Close()` | Close this screen, if it is on top of another one. |
| ShowToast | `Sub ShowToast(message As String)` | A short message at the bottom of the display ([toasts](#toasts)). |
| Title | `Property Title As String` | Text of the navigation bar. |
| NavigationBarVisible | `Property NavigationBarVisible As Boolean = True` | Show the navigation bar. The bar is only shown when the screen also has a `Title`. |
| BackgroundColor | `Property BackgroundColor As Color` | Background of the screen; default: the theme's background. |

`Width` and `Height` of a screen are the size it was designed for (the content area below
the navigation bar). On the device, the screen always fills the display, and the controls
are placed by their edge anchors.

---

## Controls: common members

All controls inherit from `MobileControl`. Controls can be placed directly on a screen or
inside a `MobileRectangle`.

| Member | Signature | Description |
|--------|-----------|-------------|
| Opening | `Event Opening()` | The control was created with its screen. |
| Name | `Property Name As String` | The name from the layout. |
| Left, Top | `Property … As Integer` | Position in dp, relative to the screen's content area (also for controls inside a rectangle). |
| Width, Height | `Property … As Integer` | Size in dp. |
| LockLeft, LockTop | `Property … As Boolean = True` | Keep the distance to the left / top edge. |
| LockRight, LockBottom | `Property … As Boolean = False` | Keep the distance to the right / bottom edge. |
| LockHorizontal, LockVertical | `Property … As Boolean = False` | Keep the control centered horizontally / vertically (its offset from the middle stays the same). |
| Visible | `Property Visible As Boolean = True` | Show the control. Hidden controls take no touches and do not count for scrolling. |
| Enabled | `Property Enabled As Boolean = True` | A disabled control is drawn faded and takes no touches. |

Hardware objects (`MobileLocation`, `MobileSensor`, …) can also be placed on a screen in
the designer. They are not visible; see [hardware.md](hardware.md).

---

## Controls

### MobileLabel

Text on a screen. Long text wraps at the control's width; lines that do not fit into the
height are cut off.

| Member | Signature | Description |
|--------|-----------|-------------|
| Text | `Property Text As String` | The text. |
| TextSize | `Property TextSize As Double = 16` | Size in sp. |
| TextColor | `Property TextColor As Color` | Default: the theme's text color. |
| Bold | `Property Bold As Boolean` | Bold text. |
| Alignment | `Property Alignment As Integer` | 0 left, 1 centered, 2 right. |

### MobileButton

A button with a caption, an icon, or both.

| Member | Signature | Description |
|--------|-----------|-------------|
| Pressed | `Event Pressed()` | The button was tapped. |
| Caption | `Property Caption As String` | The text. |
| Style | `Property Style As Integer` | 0 filled (accent color), 1 tonal (a light shade of the accent color), 2 outlined, 3 text only, 4 floating action button (a rounded square with an icon, with a shadow). |
| Icon | `Property Icon As String` | A [built-in icon](#built-in-icons) before the caption; without a caption, the icon alone in the middle. |
| TextSize | `Property TextSize As Double = 16` | Size of the caption in sp. |
| CornerRadius | `Property CornerRadius As Double` | Rounding of the corners in dp. Not set: fully rounded ends. |
| BackgroundColor | `Property BackgroundColor As Color` | Fill of a filled button (style 0) or a floating action button (style 4); default: the accent color, or a light shade of it for style 4. |
| TextColor | `Property TextColor As Color` | Caption and icon color of styles 0 and 4. |

A floating action button is usually placed in the lower right corner with **LockRight**
and **LockBottom** (and LockLeft, LockTop off), so it stays there while the screen
scrolls. Toasts appear above it.

```basic
Handles Sub AddButton.Pressed()
  People.AddRow("New contact", "just added", "person", True)
  ShowToast("Contact added")
End Sub
```

### MobileRectangle

A surface with rounded corners and a shadow (a card). Controls can be placed on it; they
move with it.

| Member | Signature | Description |
|--------|-----------|-------------|
| FillColor | `Property FillColor As Color` | Default: the theme's surface color (white or dark gray). |
| BorderColor | `Property BorderColor As Color` | Color of the border. |
| BorderWidth | `Property BorderWidth As Double` | Border in dp; 0 = no border. |
| CornerRadius | `Property CornerRadius As Double = 16` | Rounding of the corners in dp. |
| Elevation | `Property Elevation As Double = 1` | Depth of the shadow; 0 = flat. |

### MobileTextField

A one-line text field. Tapping it gives it the focus and shows the system keyboard. The
field shows a caret and, while empty, the hint.

| Member | Signature | Description |
|--------|-----------|-------------|
| TextChanged | `Event TextChanged()` | The text was changed by typing. |
| ActionKeyPressed | `Event ActionKeyPressed()` | The Enter / action key of the keyboard was pressed. |
| FocusReceived, FocusLost | `Event …()` | The field got / lost the focus. |
| SetFocus | `Sub SetFocus()` | Give the field the focus and show the keyboard. |
| ClearFocus | `Sub ClearFocus()` | Remove the focus and hide the keyboard. |
| Text | `Property Text As String` | The text. |
| Hint | `Property Hint As String` | Gray text shown while the field is empty. |
| Password | `Property Password As Boolean` | Show dots instead of the characters. |
| TextSize | `Property TextSize As Double = 16` | Size in sp. |
| MaximumCharacterCount | `Property MaximumCharacterCount As Integer` | Most characters that can be typed; 0 = no limit. |

Tapping somewhere else on the screen takes the focus away and hides the keyboard.

```basic
Handles Sub NameField.TextChanged()
  Greeting.Text = If(NameField.Text = "", "Hello!", "Hello, " + NameField.Text + "!")
End Sub

Handles Sub NameField.ActionKeyPressed()
  NameField.ClearFocus
End Sub
```

### MobileTextArea

A text field with several lines. The text wraps at the field's width; ENTER on the keyboard
starts a new line. A text longer than the field scrolls inside it: drag it with the finger
(the screen does not move then). While the field has the focus, the end of the text (where
typing goes) stays in view.

| Member | Signature | Description |
|--------|-----------|-------------|
| TextChanged | `Event TextChanged()` | The text was changed by typing. |
| FocusReceived, FocusLost | `Event …()` | The field got / lost the focus. |
| SetFocus | `Sub SetFocus()` | Give the field the focus and show the keyboard. |
| ClearFocus | `Sub ClearFocus()` | Remove the focus and hide the keyboard. |
| Text | `Property Text As String` | The text; lines are separated by `Chr(10)` (`EndOfLine` and CR LF are turned into it). |
| AppendText, AddText | `Sub AppendText(s As String)` | Add text at the end and show the end. |
| ScrollToEnd, ScrollToTop | `Sub ScrollToEnd()` | Show the last or the first lines. |
| Hint | `Property Hint As String` | Gray text shown while the field is empty. |
| ReadOnly | `Property ReadOnly As Boolean` | The text can be read and scrolled, but not changed (no keyboard). |
| TextSize | `Property TextSize As Double = 16` | Size in sp. |
| MaximumCharacterCount | `Property MaximumCharacterCount As Integer` | Most characters that can be typed (line breaks count); 0 = no limit. |

```basic
Handles Sub Notes.TextChanged()
  Counter.Text = Str(Len(Notes.Text)) + " characters"
End Sub

Sub Log(line As String)
  History.AppendText(line + EndOfLine)   ' History: a MobileTextArea with ReadOnly = True
End Sub
```

### MobilePopupMenu

A field that shows the chosen row and a small arrow. A tap opens a menu with all rows below
the field (above it when there is more room there); a tap on a row chooses it, a tap outside
or BACK closes the menu without a change. A menu with more rows than fit scrolls.

| Member | Signature | Description |
|--------|-----------|-------------|
| SelectionChanged | `Event SelectionChanged()` | Another row was chosen – by the user, or by code setting `SelectedIndex` / `Text`. |
| AddRow | `Sub AddRow(text As String [, tag As Variant])` | Add a row at the end (with a tag). |
| AddRows | `Sub AddRows(ParamArray items As String)`, `Sub AddRows(items() As String)` | Add several rows. |
| InsertRow | `Sub InsertRow(index As Integer, text As String)` | Insert a row; the chosen row stays chosen. |
| RemoveRow | `Sub RemoveRow(index As Integer)` | Remove a row; removing the chosen row leaves none chosen. |
| RemoveAllRows, DeleteAllRows | `Sub RemoveAllRows()` | Remove all rows. |
| RowCount, ListCount | `Function RowCount() As Integer` | Number of rows. |
| LastRowIndex | `Function LastRowIndex() As Integer` | Index of the last row (-1: none). |
| RowText, List | `Function RowText(index As Integer) As String`, assignable | The text of a row. |
| RowTag | `Function RowTag(index As Integer) As Variant`, assignable | A value kept with a row. |
| IndexOfRow | `Function IndexOfRow(text As String) As Integer` | The first row with this text; -1 = none. |
| SelectedIndex, ListIndex, SelectedRowIndex | `Property SelectedIndex As Integer = -1` | The chosen row; -1 = none. |
| Text, SelectedRowText | `Property Text As String` | The text of the chosen row; assigning chooses the first row with this text. |
| InitialValue | `Property InitialValue As String` | All rows at once, separated by `|` or line breaks: `"Small|Medium|Large"` (replaces the rows). |
| Hint | `Property Hint As String` | Gray text shown while no row is chosen. |
| TextSize | `Property TextSize As Double = 16` | Size in sp (field and menu). |
| ShowMenu | `Sub ShowMenu()` | Open the menu as a tap does. |

```basic
Handles Sub Opening()
  Size.AddRows("Small", "Medium", "Large")
  Size.SelectedIndex = 1
End Sub

Handles Sub Size.SelectionChanged()
  Price.Text = Format(Array(2.5, 3.2, 3.9)(Size.SelectedIndex), "0.00")
End Sub
```

### MobileSwitch and MobileCheckBox

An on/off switch with its caption at the left, and a check box with its caption at the
right. Tapping the control (also its caption) changes the value.

| Member | Signature | Description |
|--------|-----------|-------------|
| ValueChanged | `Event ValueChanged()` | The user changed the value. |
| Value | `Property Value As Boolean` | On / checked. |
| Caption | `Property Caption As String` | The text. |

```basic
Handles Sub Agree.ValueChanged()
  Save.Enabled = Agree.Value
End Sub
```

### MobileSlider

A slider between `Minimum` and `Maximum`. Drag the knob or tap the track. When both limits
are whole numbers, the value moves in whole steps.

| Member | Signature | Description |
|--------|-----------|-------------|
| ValueChanged | `Event ValueChanged()` | The value changes while the user drags. |
| Value | `Property Value As Double` | The current value. |
| Minimum | `Property Minimum As Double = 0` | Lowest value. |
| Maximum | `Property Maximum As Double = 100` | Highest value. |

### MobileProgressBar

| Member | Signature | Description |
|--------|-----------|-------------|
| Value | `Property Value As Double` | Progress from 0 to `Maximum`. |
| Maximum | `Property Maximum As Double = 100` | The value of a full bar. |
| Indeterminate | `Property Indeterminate As Boolean` | A moving bar, for work whose duration is unknown. |

### MobileActivityIndicator

A spinning circle while something is busy. Hide it with `Visible = False` when the work
is done.

| Member | Signature | Description |
|--------|-----------|-------------|
| TintColor | `Property TintColor As Color` | Color of the circle; default: the accent color. |

### MobileImageView

Shows a `Picture`.

| Member | Signature | Description |
|--------|-----------|-------------|
| Image | `Property Image As Picture` | The picture; `Nil` = empty. |
| ScaleMode | `Property ScaleMode As Integer = 1` | 0 fit inside (whole picture visible), 1 fill (the control is filled, the picture is cropped). |
| CornerRadius | `Property CornerRadius As Double` | Rounding in dp; half the size makes a circle. |

```basic
Handles Sub Opening()
  Dim p As New Picture(144, 144)
  Dim g As Graphics = p.Graphics
  g.DrawingColor = Color.RGB(255, 140, 60)
  g.FillOval(0, 0, 144, 144)
  Avatar.Image = p
End Sub
```

A photo from the camera or the photo library comes from `MobileImagePicker`
([hardware.md](hardware.md#mobileimagepicker)).

### MobileCanvas

A surface the program draws on. `Paint` gets a `Graphics` (the same class as for pictures,
[graphics](../framework/graphics.md)) whose coordinates are in **dp**, like the layout:
`g.Width` and `g.Height` are the canvas' size in dp, and the drawing is sharp at the device's
real resolution. Whatever is not painted stays transparent (the screen shows through).

`Paint` is raised when the canvas is shown first, when its size changes (turning the device,
edge anchors) and after `Invalidate`. Draw everything in `Paint` from the program's data; to
change the picture, change the data and call `Invalidate`.

The finger: `PointerDown`, `PointerDrag` and `PointerUp` report where the finger is, in dp
from the canvas' top left corner; `Pressed` follows `PointerUp` when the finger stayed about
where it went down (a tap). A finger that goes down on a canvas does not scroll the screen.

| Member | Signature | Description |
|--------|-----------|-------------|
| Paint | `Event Paint(g As Graphics)` | Draw the canvas. |
| PointerDown | `Event PointerDown(x As Double, y As Double)` | A finger went down on the canvas. |
| PointerDrag | `Event PointerDrag(x As Double, y As Double)` | The finger moved (also outside the canvas, until it is lifted). |
| PointerUp | `Event PointerUp(x As Double, y As Double)` | The finger was lifted. |
| Pressed | `Event Pressed(x As Double, y As Double)` | A tap at (x, y). |
| Invalidate, Refresh | `Sub Invalidate()` | Paint again before the next frame. |

```basic
Private Property Dots() As Double

Handles Sub Pad.Paint(g As Graphics)
  g.DrawingColor = &cEEF2FA
  g.FillRoundRect(0, 0, g.Width, g.Height, 24, 24)
  g.DrawingColor = &cD32F2F
  For i As Integer = 0 To Dots.Ubound - 1 Step 2
    g.FillOval(Dots(i) - 8, Dots(i + 1) - 8, 16, 16)
  Next
  g.DrawingColor = &c333333
  g.TextSize = 14
  g.DrawString(Str((Dots.Ubound + 1) \ 2) + " dots", 12, g.Height - 12)
End Sub

Handles Sub Pad.Pressed(x As Double, y As Double)
  Dots.Append x
  Dots.Append y
  Pad.Invalidate
End Sub
```

`Paint` draws into a picture of the canvas' size in pixels; on a big tablet a full-screen
canvas has a few million pixels. Painting on every `PointerDrag` is fine for drawings and
signatures; for fast animations keep the canvas small.

### MobileSegmentedButton

A row of buttons side by side; one of them is selected.

| Member | Signature | Description |
|--------|-----------|-------------|
| SelectionChanged | `Event SelectionChanged()` | The user selected another segment. |
| Segments | `Property Segments As String` | The captions, separated by `|`: `"Day|Week|Month"`. |
| SelectedIndex | `Property SelectedIndex As Integer = -1` | The selected segment (0 = first); -1 = none. |
| TextSize | `Property TextSize As Double = 14` | Size in sp. |

```basic
Handles Sub Tabs.SelectionChanged()
  Info.Text = "Showing " + Array("day", "week", "month")(Tabs.SelectedIndex)
End Sub
```

### MobileTable

A list of rows in rounded sections. A row has a title, an optional second line (detail),
an optional icon at the left and an optional chevron at the right (it leads somewhere). A
table is always as tall as its rows: the screen scrolls, not the table. `Height` in the
layout is only the smallest height.

| Member | Signature | Description |
|--------|-----------|-------------|
| RowPressed | `Event RowPressed(index As Integer)` | A row was tapped. |
| RowSwiped | `Event RowSwiped(index As Integer)` | A row was swiped far enough to the left (only with `SwipeToDelete`). |
| AddSection | `Sub AddSection(title As String)` | Start a new section with a heading. |
| AddRow | `Sub AddRow(title As String, detail As String = "", icon As String = "", chevron As Boolean = False)` | Add a row at the end. `icon` is a [built-in icon](#built-in-icons) name. |
| SetRow | `Sub SetRow(index As Integer, title As String, detail As String = "")` | Change the texts of a row. |
| RemoveRow | `Sub RemoveRow(index As Integer)` | Remove a row. |
| RemoveAllRows | `Sub RemoveAllRows()` | Remove all rows and sections. |
| RowCount | `Function RowCount() As Integer` | Number of entries, section headings included. |
| RowTitle | `Function RowTitle(index As Integer) As String` | Title of an entry. |
| SwipeToDelete | `Property SwipeToDelete As Boolean` | Rows can be swiped to the left. |

**Indexes count section headings too.** In a table with the section "Team" and three rows,
the first row has index 1. `RowPressed` and `RowSwiped` report indexes the same way, so
they can be passed to `RowTitle`, `SetRow` and `RemoveRow` directly.

Swiping a row does not remove it by itself. Remove it in `RowSwiped` (or ask first):

```basic
Handles Sub Opening()
  People.AddSection("Team")
  People.AddRow("Ada Lovelace", "Mathematics", "person", True)
  People.AddRow("Grace Hopper", "Compilers", "person", True)
  People.AddSection("Places")
  People.AddRow("Office", "Main street 1", "home", True)
End Sub

Handles Sub People.RowSwiped(index As Integer)
  Dim name As String = People.RowTitle(index)
  People.RemoveRow(index)
  ShowToast(name + " deleted")
End Sub
```

#### Tables with columns

With `ColumnCount` 2 or more the rows are shown as a grid: every row has one text per
column, and the column headings stand above the table. Columns are set in the layout
(inspector) or in code, rows with `AddRowCells`. Sections (`AddSection`) work as before:
each section is a card of its own, and sorting sorts every section by itself.

| Member | Signature | Description |
|--------|-----------|-------------|
| ColumnCount | `Property ColumnCount As Integer` | Number of columns; 2 or more shows the grid. |
| ColumnHeadings | `Property ColumnHeadings As String` | The headings, separated by `\|`: `"Item\|Qty\|Price"`. |
| ColumnWidths | `Property ColumnWidths As String` | Widths as in a ListBox, separated by commas: dp (`96`), percent (`30%`) or shares of the rest (`*`, `2*`). Empty: equal widths. |
| ColumnAlignments | `Property ColumnAlignments As String` | `left`, `center` or `right` per column, separated by `\|`. |
| HasHeading | `Property HasHeading As Boolean` | Shows the headings (default `True`, when there are headings). |
| AllowSorting | `Property AllowSorting As Boolean` | A tap on a heading sorts the rows by that column; a second tap sorts descending. Numbers (also with a decimal comma) are compared as numbers. An arrow at the heading shows the order. |
| AddRowCells | `Sub AddRowCells(ParamArray cells As String)` | Add a row with one text per column (also `AddRowCells(cells() As String)`). |
| Cell | `Function Cell(row As Integer, column As Integer) As String` | The text of a cell; `Cell(row, column) = "…"` changes it. |
| SortByColumn | `Sub SortByColumn(column As Integer, descending As Boolean = False)` | Sort in code. |
| CellPressed | `Event CellPressed(row As Integer, column As Integer)` | A cell was tapped (after `RowPressed`). |
| HeaderPressed | `Event HeaderPressed(column As Integer)` | A heading was tapped (after sorting, when sorting is allowed). |

Row indexes count section headings, as above.

```basic
// layout: ColumnCount = 3, ColumnHeadings = "Item|Qty|Price",
//         ColumnWidths = "*,64,96", ColumnAlignments = "left|right|right", AllowSorting = True
Handles Sub Opening()
  Orders.AddSection("Drinks")
  Orders.AddRowCells("Coffee", "2", "5.80")
  Orders.AddRowCells("Water", "1", "2.10")
  Orders.AddSection("Food")
  Orders.AddRowCells("Pretzel", "4", "6.00")
End Sub

Handles Sub Orders.CellPressed(row As Integer, column As Integer)
  Info.Text = Orders.Cell(row, 0) + ": " + Orders.Cell(row, column)
End Sub
```

The designer shows a table with columns with its headings and the column grid.

### MobileTabBar

A bar of tabs with an icon and a caption each, usually at the bottom of the screen. Lock
it to the left, right and bottom edges (LockTop off): then it spans the width and stays at
the bottom while the screen scrolls.

| Member | Signature | Description |
|--------|-----------|-------------|
| SelectionChanged | `Event SelectionChanged()` | The user tapped another tab. |
| Tabs | `Property Tabs As String` | The tabs, separated by `|`, each `icon:Caption`: `"person:Contacts|star:Favorites|settings:Settings"`. Without `icon:` the star is shown. |
| SelectedIndex | `Property SelectedIndex As Integer = 0` | The selected tab (0 = first). |

The tab bar only reports the selection. What the tabs show is up to the program, for
example by hiding and showing controls, or by changing the rows of a table.

```basic
Handles Sub Tabs.SelectionChanged()
  People.Visible = (Tabs.SelectedIndex = 0)
  SettingsCard.Visible = (Tabs.SelectedIndex = 2)
End Sub
```

---

## Messages and toasts

### MobileMessageBox

A message with buttons, shown over a darkened screen. Create it with `New`, set the texts,
connect `ButtonPressed` with `AddHandler`, and call `Show`. While it is open, the screen
below takes no touches.

| Member | Signature | Description |
|--------|-----------|-------------|
| ButtonPressed | `Event ButtonPressed(index As Integer)` | A button was tapped (0 = first); -1: dismissed with the BACK key. The box closes by itself. |
| Show | `Sub Show()` | Show the box. |
| Close | `Sub Close()` | Close it from code (no event). |
| Title | `Property Title As String` | The heading. |
| Message | `Property Message As String` | The text below the heading (style 0). |
| Buttons | `Property Buttons As String` | The captions, separated by `|`: `"Cancel|Delete"`. |
| Style | `Property Style As Integer` | 0 a **dialog** in the middle, with the buttons right-aligned as text buttons; 1 an **action sheet** that slides up from the bottom, with the title and one full-width row per button. |
| DestructiveIndex | `Property DestructiveIndex As Integer = -1` | This button is shown in red (for deleting and the like); -1 = none. |

Keep the box in a property, so that it lives while it is shown. The handler gets the box
as its first parameter:

```basic
Property Person As String
Property Index As Integer        // the row of Screen1's table
Property Ask As MobileMessageBox

Handles Sub DeleteButton.Pressed()
  Ask = New MobileMessageBox
  Ask.Title = "Delete contact?"
  Ask.Message = Person + " will be removed from your contacts."
  Ask.Buttons = "Cancel|Delete"
  Ask.DestructiveIndex = 1
  AddHandler Ask.ButtonPressed, AddressOf AskDone
  Ask.Show
End Sub

Sub AskDone(box As MobileMessageBox, index As Integer)
  If index = 1 Then
    Screen1.People.RemoveRow(Index)
    Close
  End If
End Sub
```

An action sheet for a choice of actions:

```basic
Property Sheet As MobileMessageBox

Handles Sub More.Pressed()
  Sheet = New MobileMessageBox
  Sheet.Style = 1
  Sheet.Title = Person
  Sheet.Buttons = "Send message|Add to favorites|Cancel"
  AddHandler Sheet.ButtonPressed, AddressOf SheetDone
  Sheet.Show
End Sub

Sub SheetDone(box As MobileMessageBox, index As Integer)
  If index = 1 Then
    ShowToast(Person + " is a favorite now")
  End If
End Sub
```

### Toasts

`ShowToast(message)` of a screen shows a short message in a pill near the bottom of the
display. It fades in, stays about three seconds and fades out. Several toasts are shown one
after the other. A toast appears above a tab bar or floating button at the bottom and does
not block touches.

```basic
ShowToast("Saved")
Screen1.ShowToast("Contact deleted")   // from another screen
```

---

## Built-in icons

Buttons (`Icon`), table rows (`AddRow`) and tab bars (`Tabs`) use icons by name. They are
simple line symbols, drawn in the color of the control, and scale to every screen density.
The names are not case-sensitive. An unknown name draws nothing (in a tab bar an empty
name draws the star).

| Name (and other names) | Symbol |
|---|---|
| `home` | a house |
| `search` | a magnifying glass |
| `person`, `account`, `profile` | a person |
| `settings`, `gear` | a gear wheel |
| `star` | a star |
| `heart`, `favorite` | a heart |
| `list`, `menu` | three lines |
| `add`, `plus` | a plus sign |
| `close` | a cross |
| `check`, `done` | a check mark |
| `back` | an arrow to the left |
| `forward`, `chevron` | a chevron to the right |
| `delete`, `trash` | a waste bin |
| `bell`, `notifications` | a bell |
| `mail`, `email` | an envelope |
| `calendar`, `event` | a calendar sheet |
| `camera`, `photo` | a camera |
| `info` | an "i" in a circle |
| `more` | three dots |
| `share` | the share symbol |
| `edit`, `pencil` | a pencil |

---

## Layout: edge anchors and device sizes

A screen is designed for one size (its `Width` and `Height`), but runs on phones and
tablets of every size, upright and turned. The **edge anchors** decide where each control
goes. For each direction:

| Locked | What happens when the screen is wider (or taller) than designed |
|---|---|
| Left only (default) | The control keeps its distance to the left edge and its width. |
| Left and Right | The control keeps both distances: it grows and shrinks with the screen. |
| Right only | The control keeps its distance to the right edge and moves with it. |
| LockHorizontal | The control stays centered (its offset from the middle stays the same). |

Vertically it is the same with `LockTop` (default), `LockBottom` and `LockVertical`.
Controls inside a `MobileRectangle` follow the rectangle's edges the same way.

Some rules that come with it:

- **Scrolling.** The screen can scroll as far as the lowest visible control (plus a small
  margin), so a design taller than the display simply scrolls.
- **Bottom bars stay.** A control locked to the bottom and not to the top (a tab bar, a
  floating action button, a button bar) is kept at the bottom of the display and does not
  scroll with the content.
- **Tables grow.** A `MobileTable` is as tall as its rows. Controls below it should be
  placed so that they still make sense when the table gets longer, or be locked to the
  bottom.
- **Turning the device.** Apps can be used upright and in landscape (on the iPad also
  upside down). When the device is turned, the layout is computed again with the same
  rules.

A typical full-width layout: text fields, labels and buttons with **LockLeft** and
**LockRight**; a floating button with only **LockRight** and **LockBottom**; a tab bar with
**LockLeft**, **LockRight** and **LockBottom**.

```text
    Control Tabs As MobileTabBar
      Frame = 0, 560, 360, 80
      Anchor = Not Top, Right, Bottom
      Tabs = "person:Contacts|star:Favorites|settings:Settings"
    End Control
```

In the IDE, the mobile designer shows the screen on a phone. It can switch the design to
other device sizes and to landscape (the controls move by their locked edges), and it can
preview the layout on another device without changing it. See
[the IDE](../ide.md#mobile-screens).

---

## Dark mode and accent color

By default the look follows the system setting for light or dark appearance and changes at
once when the user switches it. The project setting `Appearance` (`System`, `Light`, `Dark`;
in the IDE: the App's properties) fixes it for the start, and `App.Appearance` switches it
while the app runs:

```basic
App.Appearance = AppearanceModes.Dark     ' always dark
App.Appearance = AppearanceModes.System   ' follow the device again
```

`App.AppearanceChanged(darkMode)` reports every switch; see
[the framework's page on appearance](../framework/appearance.md). Colors that you do not set (text, backgrounds, surfaces, borders,
the navigation bar) come from the theme, so they fit both. Colors you set yourself
(`TextColor`, `FillColor`, `BackgroundColor`, …) are used in both themes; check
`App.DarkMode` if they should differ:

```basic
Handles Sub Opening()
  If App.DarkMode Then
    Banner.FillColor = Color.RGB(40, 60, 90)
  Else
    Banner.FillColor = Color.RGB(220, 232, 250)
  End If
End Sub
```

`App.AccentColor` changes the color of filled and tonal buttons, switches, check boxes,
sliders, progress bars, the selection of segmented buttons and tab bars, and the focus of
text fields, for the whole app.

## The glass theme

`App.Theme = MobileApplication.ThemeGlass` gives the controls a look of glass: surfaces
are see-through, show what is behind them blurred, bend it a little at their rim and catch
light on their edges. It exists in a light and a dark variant and follows `Appearance` like
the standard theme. Assigning `Theme` switches at once; `ThemeStandard` goes back.

In the IDE choose it in the App's properties (**Theme: Glass**); this writes `Theme = Glass`
to the project file and applies before `Opening`. In code:
```basic
Class App Inherits MobileApplication
  Handles Sub Opening()
    Theme = MobileApplication.ThemeGlass
  End Sub
End Class
```

What changes:

* The screen's background is a soft color gradient made from the accent color (unless the
  screen has its own `BackgroundColor`).
* Cards (`MobileRectangle` without `FillColor`), table sections, text fields, text areas,
  popup menus, segmented buttons and switches are made of glass; filled buttons are glass
  tinted with the accent color, tonal buttons slightly tinted.
* The navigation bar is clear; once the content scrolls under it, it turns to glass and
  shows the content blurred. The back arrow sits on a small round glass button.
* A tab bar floats as a capsule of glass above the content; the chosen tab is a brighter
  drop of glass. The floating action button is round glass.
* Dialogs, action sheets, the menus of popup menus and toasts are glass over the blurred
  screen.

Colors you set yourself (`FillColor`, `BackgroundColor`, `TextColor`) are used as they are
and are not see-through. Pictures and canvases are drawn as they are.

The blur is made on the graphics chip, a few times per frame at a quarter of the screen's
resolution; it costs little, but on very old devices the standard theme is the faster one.

