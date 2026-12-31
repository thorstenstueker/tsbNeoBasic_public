# The tsbNeoBasic project format

A tsbNeoBasic project is a folder with:

- one **project file** `<Name>.tsbnbproj`, which holds the settings and the list of
  pictures and sounds
- one **item file** `*.tsbnb` per item (class, module, interface, window, web page,
  menu bar)

All files are plain text. They are easy to read, to diff and to keep in version
control. The compiler and the IDE also read API 1 / Web 1 text projects (see the
[end of this page](#api-1--web-1-projects)). Both formats are loaded into the same
internal model and are compiled the same way.

Projects from earlier versions with `.tsbkproj` / `.tsbk` files are still read.

## Folder layout

```text
Shelf/
  Shelf.tsbnbproj
  App.tsbnb
  Book.tsbnb
  Priced.tsbnb
  Shelf.tsbnb
  Stock.tsbnb
  Resources/          (pictures and sounds, if any)
  build/              (output of the compiler; ignored when loading)
```

Every `*.tsbnb` file below the project folder belongs to the project, down to four
levels of subfolders, so you can sort items into folders. These are skipped:

- folders whose names start with `.`
- the `build` folder
- subfolders that contain a project file of their own

The IDE shows the folders in its project tree and can make, rename and delete them and move
items between them ([Folders](ide.md#folders)); `tsbneobasic add --folder` adds an item into
one.

The **name of an item comes from its header line**, not from the file name. Naming the
file after the item is still a good habit. Every item file holds exactly one item. A
module can contain nested classes, modules and interfaces.

## The project file

```text
tsbNeoBasic project 2
Type = Desktop
DefaultWindow = MainWindow
AppName = Jot
MajorVersion = 1
MinorVersion = 0
BugVersion = 3

Picture Logo = "Resources/Logo.png"
Sound Click = "Resources/click.wav"
```

- The first line identifies the format and its version (`tsbNeoBasic project 2`).
  Projects of version 1 are converted when they are opened (see
  [Projects of format version 1](#projects-of-format-version-1)).
- Empty lines and lines starting with `'` or `#` are ignored.
- `Key = Value` lines are settings.
- `Picture <Name> = "<path>"` and `Sound <Name> = "<path>"` add a picture or sound
  resource. The path is relative to the project folder. In code, the resource is
  available under its name, for example `Logo.Width` or `Click.Play`. The content of the file goes
  into the program when the code uses it; the file itself need not be delivered.

Settings the compiler uses:

| Setting | Meaning |
|---|---|
| `Type` | `Console`, `Desktop`, `Web`, `Mobile`, `Embedded` or `Library` (a shared library, see [Shared libraries](libraries.md)). Default: `Console`. |
| `LibraryDates` | Libraries only: `Number` (default; seconds since 1970 as `double`) or `Text` (ISO 8601), how dates cross the C interface (see [Dates as text](libraries.md#dates-as-text)). |
| `DefaultWindow` | The window (desktop), page (web) or screen (mobile) that opens at start. `DefaultWebPage` is accepted as well. |
| `AppName` | Name of the executable. `LinuxX86AppName`, `WindowsAppName` and `MacOSXAppName` take precedence if they are set. Default: the name of the project file. |
| `MajorVersion`, `MinorVersion`, `BugVersion`, `ShortVersion`, `LongVersion` | The version of the application, available to the program at run time. |
| `Manufacturer`, `ManufacturerURL`, `ManufacturerEmail`, `License` | For the program's [bill of materials](cli.md#build-compile-into-an-executable) (SBOM): who makes the program, how to reach them, and its licence – an SPDX expression (`MIT`, `LicenseRef-ACME-EULA`) or a text (`All rights reserved`). The Cyber Resilience Act and BSI TR-03183-2 ask for them; a `--release` build says when one is missing. |
| `Theme` | `Standard` (default) or `Glass`: the look of the controls of web and mobile programs, see-through glass over a soft background (light or dark as `Appearance` says). `App.Theme` switches it while the program runs; see [the web glass theme](framework/web.md#the-glass-theme) and [the mobile one](mobile/user-interface.md#the-glass-theme). In the IDE: the App properties. |
| `Appearance` | `System` (default), `Light` or `Dark`: the light or dark look when the program starts (desktop, web, mobile, embedded). `App.Appearance` switches it while the program runs; see [Light and dark appearance](framework/appearance.md). In the IDE: the App properties. |
| `WebPort` | Web: the HTTP port (default 8080). `--port` and `TSBNB_WEB_PORT` take precedence when the program starts. |
| `WebLivePort`, `WebSecurePort`, `WebProtocol`, `WebDebugPort` | Web, from projects of the original IDE: HTTP port (like `WebPort`), HTTPS port (started only with a certificate), protocol (0 HTTP, 1 HTTPS only, 2 both) and the port of "Run" in the IDE. See [web.md](framework/web.md#running-a-web-program). |

Mobile projects have more settings for the app (identifier, permission texts, icon,
launch screen); they are listed in
[mobile/building-and-running.md](mobile/building-and-running.md#app-settings).

The compiler keeps every other setting, for example settings imported from an API 1
project, but does not use it.

In desktop projects, the menu bar named `MainMenuBar` is the application's default
menu bar. If there is no menu bar with that name, the first menu bar is used.

## Item files

An item file starts with a header line and ends with the matching `End` line:

| Header | Ends with | Item |
|---|---|---|
| `Class <Name> [Inherits <Super>] [Implements <I1>, <I2>]` | `End Class` | a class |
| `Module <Name>` | `End Module` | a module |
| `Interface <Name>` | `End Interface` | an interface |
| `Window <Name> [Inherits <Super>]` | `End Window` | a desktop window or container control, with a layout |
| `WebPage <Name> [Inherits <Super>]` | `End WebPage` | a web page, web dialog or web container, with a layout |
| `MenuBar <Name>` | `End MenuBar` | a menu bar, with a layout |
| `Screen <Name>` | `End Screen` | a mobile or embedded screen (`Layout As MobileScreen`, `Layout As EmbeddedScreen`), with a layout |
| `Report <Name>` | `End Report` | a report for PDF documents (`Layout As PDFReport` with `ReportBand` controls and the elements in them), see [PDF documents](framework/pdf.md#reports) |

The header can start with a scope keyword (`Public`, `Protected`, `Private`, `Global`),
as in `Protected Class App Inherits Application`.

Between members, empty lines and lines starting with `'` or `//` are ignored. Inside a
member's code, comments are part of the code as usual.

### Layouts

Windows, pages, screens and menu bars carry their layout as a block right after the
header line:

```basic
Window SettingsWindow
  Layout As Window
    Size = 400, 200
    Title = "Settings"
    Visible = True
    Control NetworkBox As GroupBox
      Frame = 10, 10, 380, 80
      Caption = "Network"
      Control UseProxy As CheckBox
        Frame = 20, 40, 200, 20
        Caption = "Use a proxy"
      End Control
    End Control
  End Layout
  ' members follow here
End Window
```

- `Layout As <Type>` opens the layout. `<Type>` is the class of the window, page or
  screen (`Window`, `ContainerControl`, `WebPage`, `WebDialog`, `MobileScreen`, …) or
  `Menu` for a menu bar. `End Layout` closes it.
- `Control <Name> As <Type>` opens a control, and `End Control` closes it. Controls can
  be nested: a control inside a `GroupBox`, `TabPanel`, `PagePanel` or `Rectangle`. In a
  menu bar the entries are `Item <Name> As <Type> … End Item` (`MenuItem`,
  `QuitMenuItem`, …), and the entries of a menu are nested inside it.
- **Control arrays**: the elements share one name and carry their index in the
  `Control` line: `Control Choice(0) As RadioButton`, `Control Choice(1) As RadioButton`.
- Each line in between is `Property = Value`, with the names of the class's properties
  (`Caption`, `Text`, `Enabled`, …). Values: strings in quotes (`""` for a quote
  character), numbers, `True`/`False`, colors as `#RRGGBB` or `#RRGGBBAA` (with alpha).
- Position and size: `Frame = left, top, width, height`. When only some of them are set,
  `Position = left, top` and `Size = width, height` (windows usually have only a `Size`).
- Anchors: `Anchor = Left, Right` lists the edges the control keeps its distance to when
  its parent is resized (the properties `LockLeft`, `LockTop`, `LockRight`,
  `LockBottom`). `Not Top` turns one off explicitly; edges that are not listed keep the
  control's default.
- A nested control belongs to the control it is nested in; it needs no `Parent` line.
  A control directly inside a `TabPanel` or `PagePanel` names its page with
  `Panel = <n>` (counted from 0, the first tab is `Panel = 0`). Controls inside a
  `GroupBox` on a page need no `Panel` line: they are shown and hidden with the group box.
  `Frame` is always counted from the window's top left corner, also for nested controls.
- `Parent = "<Name>"` and `Panel = <n>` place a control of a flat layout (mobile
  screens) in a container and on a page of a `TabPanel`/`PagePanel`.
- The properties are applied in the order of the file. Position, size and anchors come
  first; the IDE writes them that way.
- The type of the layout decides what the item is. A `Window` item with
  `Layout As ContainerControl` is a container control. A `WebPage` item with
  `Layout As WebDialog` or `Layout As WebContainer` is a web dialog or web container.
- Without `Inherits` in the header, the item inherits from the type of its layout.
- Non-visual objects (timers, threads, sockets, databases and so on) are placed in the
  layout like controls. The designer shows them in a tray below the window.

The IDE's layout designer, the mobile and embedded designers and the menu editor read
and write this block. They change only the lines of the objects they edit.

### Members

Members are indented inside the item. The indentation is only for readability, and
the files are read the same way without it.

#### Properties

```basic
Property Title As String
Property Count As Integer = 10
Private Property mItems() As Book
Protected Property Owner As Customer
Property Shared Created As Integer
```

A property is one line. It can have an initial value and an array suffix. A scope
keyword (`Private`, `Protected`; nothing or `Public` means public) goes in front of
`Property`. A shared property, which belongs to the class and not to each instance,
is written `Property Shared <Name> As <Type>`.

#### Computed properties

```basic
Computed PriceCents As Integer
  Get
    Return Round(mPrice * 100)
  End Get
  Set
    mPrice = value / 100
  End Set
End Computed
```

`Get` and `Set` are both optional. In `Set`, the new value is called `value`.

#### Constants

```basic
Const kCurrency As String = "EUR"
Const kMaxItems As Number = 1000
Private Const kDebugLog As Boolean = Raw False
```

- The constant types are `String`, `Number`, `Boolean`, `Color` and `Text`. Without
  `As`, the type is `Number`.
- A value in quotes is taken as text. `""` inside it stands for one quote character.
- `Raw` takes the rest of the line unchanged.

A constant can have **instances**: different values per platform or language. They
are listed below the constant, and the constant then ends with `End Const`:

```basic
Const kGreeting As String = "Have a nice day"
  Instance Platform = Any, Language = de, Definition = "Schönen Tag noch"
  Instance Platform = Any, Language = fr, Definition = "Bonne journée"
End Const
```

#### Methods

```basic
Sub Add(p As Priced)
  mItems.Append(p)
End Sub

Private Function Total() As Double
  …
End Function

Shared Function Describe(b As Book) As String
  …
End Function

Sub Constructor(title As String)
  …
End Sub
```

Methods are written as in code: the signature line, the body, then `End Sub` or
`End Function`. The scope keyword is part of the signature line. `Shared` makes a
class method. `Constructor` and `Destructor` are the usual special names.

In an **interface**, a method is just its signature line. It can also be followed
directly by its `End` line:

```basic
Interface Priced
  Function Price() As Double
End Interface
```

#### Event handlers: `Handles`

`Handles` in front of a method makes it the handler of an event, not a new method.

```basic
Handles Sub Open()                     ' event of the superclass (here: Window.Open)
  …
End Sub

Handles Sub OkButton.Action()          ' event of the control OkButton in the layout
  …
End Sub

Handles Function Run(args() As String) As Integer    ' ConsoleApplication.Run
  …
End Function
```

For a control, put the control name in front of the event name, separated by a dot.
For a control array, the handler receives the `index` parameter like any other
parameter.

#### Menu handlers

A menu handler is a function with `Handles <MenuItem>.Action` at the end of its
signature. It returns `True` when it handled the menu item:

```basic
Function FileClear() As Boolean Handles FileClear.Action
  Notes.Text = ""
  Return True
End Function
```

Menu handlers can be in windows and in the `App` class.

#### Event definitions

```basic
Event Changed(count As Integer)
Event Validate(value As String) As Boolean
```

This declares a new event of the class. Code in the class raises it with
`RaiseEvent Changed(n)`. Subclasses handle it with `Handles`, and other objects with
`AddHandler`.

#### Delegates

```basic
Delegate Function Filter(p As Priced) As Boolean
Private Delegate Sub Progress(percent As Integer)
```

#### External methods (`Declare`)

```basic
Declare Function getpid Lib "libc" () As Int32
Soft Declare Sub Sleep Lib "Kernel32" (ms As UInt32)
```

The library is opened, and the function looked up, on the first call. If either is
missing, a `FunctionNotFoundException` is raised.

#### Enumerations

```basic
Enum Kind As Integer
  Paperback
  Hardcover = 5
End Enum
```

`As <integer type>` is optional.

#### Structures

```basic
Structure Range
  Low As Double
  High As Double
End Structure
```

#### Notes

```basic
Note About
  Free text. It is kept in the project and is not compiled.
End Note
```

#### Attributes (`@Key Value`)

A line `@Key Value` attaches an attribute to the member that follows. The import uses
this for the extra information that API 1 projects store with members (for example a
description or inspector settings), so nothing is lost:

```basic
@Description The books on one shelf.
Private Property mItems() As Priced
```

`@Flags` sets the scope flags directly. Normally this is not needed, because the scope
keyword says the same.

## A complete example project

A small console program with an interface, two classes, a module with a constant
(with a translation), an enumeration, a structure, a delegate, an event and a note.
It builds and runs as shown.

`Shelf.tsbnbproj`

```text
tsbNeoBasic project 2
Type = Console
AppName = shelf
MajorVersion = 1
MinorVersion = 2
```

`Priced.tsbnb`

```basic
Interface Priced
  Function Price() As Double
End Interface
```

`Book.tsbnb`

```basic
Class Book Implements Priced
  Property Title As String
  Property Kind As Stock.Kind = Stock.Kind.Paperback
  Property Shared Created As Integer
  Private Property mPrice As Double
  Const kCurrency As String = "EUR"
  Const kMaxPrice As Number = 1000
  Computed PriceCents As Integer
    Get
      Return Round(mPrice * 100)
    End Get
    Set
      mPrice = value / 100
    End Set
  End Computed
  Sub Constructor(title As String, price As Double)
    Self.Title = title
    mPrice = Min(price, kMaxPrice)
    Created = Created + 1
  End Sub
  Shared Function Describe(b As Book) As String
    Return b.Title + " (" + Format(b.Price, "0.00") + " " + kCurrency + ")"
  End Function
  Function Price() As Double
    Return mPrice
  End Function
End Class
```

`Shelf.tsbnb`

```basic
Class Shelf
  @Description The books on one shelf.
  Private Property mItems() As Priced
  Event Changed(count As Integer)
  Computed Count As Integer
    Get
      Return mItems.Ubound + 1
    End Get
  End Computed
  Sub Add(p As Priced)
    mItems.Append(p)
    RaiseEvent Changed(Count)
  End Sub
  Function Item(i As Integer) As Priced
    Return mItems(i)
  End Function
  Function Total() As Double
    Dim sum As Double
    For Each p As Priced In mItems
      sum = sum + p.Price
    Next
    Return sum
  End Function
End Class
```

`Stock.tsbnb`

```basic
Module Stock
  Const kGreeting As String = "Have a nice day"
    Instance Platform = Any, Language = de, Definition = "Schönen Tag noch"
  End Const
  Enum Kind As Integer
    Paperback
    Hardcover = 5
  End Enum
  Structure Range
    Low As Double
    High As Double
  End Structure
  Delegate Function Filter(p As Priced) As Boolean
  Sub Report(sender As Shelf, count As Integer)
    Print "shelf now holds " + Str(count)
  End Sub
  Function CountIn(s As Shelf, r As Range) As Integer
    Dim n As Integer
    For i As Integer = 0 To s.Count - 1
      Dim v As Double = s.Item(i).Price
      If v >= r.Low And v <= r.High Then n = n + 1
    Next
    Return n
  End Function
  Note About
    Helper code for the shelf example.
  End Note
End Module
```

`App.tsbnb`

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    Dim s As New Shelf
    AddHandler s.Changed, AddressOf Stock.Report
    s.Add(New Book("Blue Harbour", 12.5))
    s.Add(New Book("Night Train", 8))
    Dim b As New Book("Small Gardens", 21)
    b.Kind = Stock.Kind.Hardcover
    b.PriceCents = 1999
    s.Add(b)
    Print Book.Describe(b) + ", kind " + Str(CType(b.Kind, Integer))
    Print "Books created: " + Str(Book.Created)
    Print "Total: " + Format(s.Total, "0.00")
    Dim r As Stock.Range
    r.Low = 10
    r.High = 25
    Print "Between 10 and 25: " + Str(Stock.CountIn(s, r))
    Print Stock.kGreeting
    Return 0
  End Function
End Class
```

```sh
$ tsbneobasic run Shelf
shelf now holds 1
shelf now holds 2
shelf now holds 3
Small Gardens (19.99 EUR), kind 5
Books created: 3
Total: 40.49
Between 10 and 25: 2
Have a nice day
```

### A desktop example with a menu bar, a timer and a picture

`Jot.tsbnbproj`

```text
tsbNeoBasic project 2
Type = Desktop
DefaultWindow = MainWindow
AppName = Jot
MajorVersion = 1
MinorVersion = 0
BugVersion = 3

Picture Logo = "Resources/Logo.png"
```

`MainMenuBar.tsbnb`

```basic
MenuBar MainMenuBar
  Layout As Menu
    Item FileMenu As MenuItem
      Text = "&File"
      AutoEnable = True
      Visible = True
      Item FileClear As MenuItem
        Text = "&Clear"
        ShortcutKey = "K"
        Shortcut = "Cmd+K"
        MenuModifier = True
        AutoEnable = True
        Visible = True
      End Item
      Item FileQuit As QuitMenuItem
        Text = "&Quit"
        ShortcutKey = "Q"
        Shortcut = "Cmd+Q"
        MenuModifier = True
        AutoEnable = True
        Visible = True
      End Item
    End Item
  End Layout
End MenuBar
```

`App.tsbnb`

```basic
Class App Inherits Application
  Handles Sub Open()
    MainWindow.Status.Text = "Version " + Str(App.MajorVersion) + "." + Str(App.MinorVersion) + "." + Str(App.BugVersion) + ", logo " + Str(Logo.Width) + " px"
  End Sub
End Class
```

`MainWindow.tsbnb`

```basic
Window MainWindow
  Layout As Window
    Size = 480, 320
    Title = "Jot"
    Visible = True
    Resizeable = True
    Control Notes As TextArea
      Frame = 10, 10, 460, 270
      Anchor = Left, Top, Right, Bottom
    End Control
    Control Status As Label
      Frame = 10, 290, 460, 20
      Anchor = Left, Right, Bottom
      Text = ""
    End Control
    Control Clock As Timer
      Period = 1000
      Mode = 2
    End Control
  End Layout
  Function FileClear() As Boolean Handles FileClear.Action
    Notes.Text = ""
    Return True
  End Function
  Handles Sub Clock.Action()
    Status.Text = Str(Notes.Text.Len) + " characters"
  End Sub
End Window
```

`MainWindow` is used by name in `App.Open`. Like in API 1, every window has an
implicit instance under its own name.

## API 1 / Web 1 projects

The compiler also reads API 1 and Web 1 projects saved in the **text format**: a
`.xojo_project` manifest with `.xojo_code`, `.xojo_window`, `.xojo_menu` (and other) item
files. It compiles them directly, without converting them first.

The IDE does not edit these projects. When you open one, it asks for a folder and
converts the project into a new tsbNeoBasic project there, then opens that. The original
is not touched.

Binary projects (`.xojo_binary_project`) are supported only in part:

- If the folder of the binary file also contains text item files (a text export of the
  same project), those are used. The project type is taken from the application class.
  The IDE shows these items read-only.
- Otherwise the binary file itself is read. Items it cannot convert are skipped, and a
  note says which.

XML projects (`.xojo_xml_project`) are not read. Save them as text in the original
environment.

To change a project to the tsbNeoBasic format for good:

```sh
tsbneobasic import OldProject.xojo_project NewFolder --verify
```

or in the IDE: **File → Import API1/Web1 project …**. The original project is not
touched. See [cli.md](cli.md#import-convert-an-api-1--web-1-project).

## Projects of format version 1

Earlier versions of tsbNeoBasic wrote projects in format version 1
(`tsbNeoBasic project 1`). Their layouts were `Begin <Type> <Name> … End` blocks with
one property per line (`Left`, `Top`, `LockLeft`, `Index = -2147483648`, …). The compiler
still reads them.

The IDE converts such a project to the current format when it opens it. On the command
line:

```sh
tsbneobasic migrate MyProject
```

Only the layout blocks and the first line of the project file change. The code stays as
it is. Settings that only the original IDE used (`RBProjectVersion` and the like) are
removed. Every converted item is loaded again and compared with the original; if one
differs, nothing is changed. The original files are kept in the folder `.tsbnb-v1` in
the project (the compiler skips folders whose names start with `.`).
