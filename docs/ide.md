# The IDE `tsbneobasic-ide`

The IDE is a native program for Linux, Windows and macOS. It uses the same compiler as
the command line, in the background while you type and in the foreground when you build.

```sh
tsbneobasic-ide                         # start screen with recent projects
tsbneobasic-ide MyApp/MyApp.tsbnbproj   # open a project file …
tsbneobasic-ide MyApp                   # … or the folder that contains it
tsbneobasic-ide Old/Old.xojo_project    # API 1 / Web 1 projects are converted first
```

## The window

```text
┌ File  Edit  Insert  Project  View  Help ───────────────────────────────────┐
│ Open  Save │ Insert │ Check  Build  for: Linux x64 · Debug  ▶ Run  Project │
├──────────────┬──────────────────────────────────────────┬─────────────────┤
│ Project tree │ Editor tabs (code, constant, layout)     │ Properties      │
│ (filter)     │                                          │ (designer only) │
├──────────────┴──────────────────────────────────────────┴─────────────────┤
│ Errors (n) │ Output                                                       │
└───────────────────────────────────────────────────────────────────────────┘
```

### Collapsible panels

The project tree on the left, the property inspector on the right and the errors &
output panel at the bottom can each be folded away. A folded panel becomes a thin
strip:

- Click the **arrow** at the edge of a panel to fold it or open it again.
- Or use **View → Project items / Properties (designer) / Errors & output**.
- Or press **Ctrl+1**, **Ctrl+2** or **Ctrl+3** (⌘ on macOS).

The IDE remembers which panels are folded. When you build or run, the output panel
opens by itself.

## Menus

| Menu | Entries |
|---|---|
| **File** | New project (Desktop / Web / Console / Mobile), Open …, Open recent, Save, Save all, Close tab, Import API1/Web1 project …, Quit |
| **Edit** | Undo / Redo of project changes (see [Undo and redo](#undo-and-redo)), Find in project … (see [Finding text in the project](#finding-text-in-the-project)) |
| **Insert** | New project item (the kinds that fit the project type), Folder …, [Insert Add …](#inserting-adds). Then, for the item selected on the left: methods, properties, constants and the other member kinds, Event handler ▸, Menu handler ▸ |
| **Project** | Build settings …, Open output folder, Check, Build, Run, Run without debugger, Run tests, Stop, Open in browser |
| **View** | the three panels, Language (Deutsch / English), Appearance (Follow system / Light / Dark), Size (100 % … 250 %) |
| **Help** | Help (F1), Getting started, Language reference, Framework reference, Mobile apps, The IDE, Compatibility, Keyboard shortcuts …, About tsbNeoBasic … (the version, the build date and the copyright notice, and – from the menu – the manufacturer with the addresses for support and for security incidents; at start the splash screen shows the version and the build date for three seconds, a click or a key closes it) |

The toolbar below the menus has the most used commands: Open, Save (saves all), Insert,
Check, Build, the current build settings ("for: …", click to change them), **Run** (red arrow)
or, while a program runs, **Stop** (black square on a light green button) and the buttons of the
[debugger](#debugger), and Open in browser
while a web program runs. The project name is on the right. Long names
are shortened.

## Projects

**File → New project** asks for the kind (Desktop, Web, Console, Mobile), a name and a location.
The default location is next to the last project, or `tsbNeoBasic` in your home
folder. The project is created in `<location>/<name>/` with the same starting files as
`tsbneobasic new` (see [cli.md](cli.md#new-create-a-project)), and is then opened.

**File → Import API1/Web1 project …** asks for a `.xojo_project` (or
`.xojo_binary_project`) file and a target folder. It converts the project into a new
tsbNeoBasic project, checks the result item by item and opens it. Differences, if
any, are listed in the output panel. The original is not changed.

Opening an API 1 / Web 1 project (from **Open …**, the recent list or the command line)
does the same: the IDE asks for a target folder and converts it. The IDE only edits
projects in its own format.

A tsbNeoBasic project of format version 1 is converted to the current format when it is
opened; the status line says how many files changed, and the originals are kept in
`.tsbnb-v1` (see [Projects of format version 1](project-format.md#projects-of-format-version-1)).

## The project tree

The tree shows each item, sorted by name. Under each item are its members in groups, sorted
alphabetically: Constants, Controls, Delegates, Enums, Event Definitions, Events, External
Methods, Menu Handlers, Methods, Notes, Properties, Structures (the German names sort
differently). Windows and pages have a **Layout** entry on top and their controls, each with
its event handlers. Pictures and sounds of the project are listed too.

Each item has a background colour by its kind, so they can be told apart at a glance:
application orange, session yellow, pages and windows blue, dialogs violet blue, containers
aqua, classes mint, modules lavender, interfaces sand, styles rose, menus and toolbars sage,
pictures peach, reports steel blue. On a dark theme the same hues are darker.

- The **filter** field at the top shows only nodes whose name contains the text.
- **Click** a member to open it in a tab. Every method, event handler, property or note
  is a tab of its own. Middle-click a tab to close it.
- **Right-click** an item or control for its context menu: **Insert** (new members),
  **Event handler ▸** (only events that do not have a handler yet), **Menu handler ▸**,
  **Rename …** and **Delete**.
- A **web style** has the entry **Look (colors, font …)**, which opens the
  [style editor](#the-style-editor); a **menu bar** has **Edit menu**, which opens the
  [menu editor](#the-menu-editor).

### Folders

Larger projects can sort their items into folders. The folders are ordinary folders on disk
below the project folder (see [Folder layout](project-format.md#folder-layout)); the tree
shows them first, folded, with the number of items in them, then the items of the project
folder.

- The folder button next to **+** (or **Insert → Folder …**) makes a new folder in the
  project folder.
- **Right-click a folder**: **New item in this folder …** (the "Add item" dialog with this
  folder chosen), **New subfolder …**, **Rename …** and **Delete** (only an empty folder).
  Right-click below the tree for the same entries for the project folder.
- **Right-click an item → Move to folder ▸** moves its file into another folder (or back
  into the project folder). For a picture or sound, its entry in the project file follows;
  renaming a folder changes these entries as well.
- The "Add item" dialog has a **Folder** field when the project has folders.

Items are read from four levels of folders at most; folders starting with `.`, the folder
`build` and folders with a project of their own are not part of the project and are not
shown. Making, renaming, deleting folders and moving items can be undone like every other
change.

### App properties

Click the application class (`App`) in the tree: the panel **App properties** opens on the
right. Its values are settings of the project file and apply when the program starts.

| Property | Projects | Project setting | Meaning |
|---|---|---|---|
| **Appearance** | Desktop, Web, Mobile, Embedded | `Appearance = System \| Light \| Dark` | the look at the start: follow the system, always light or always dark |
| **Theme** | Web, Mobile | `Theme = Standard \| Glass` | the look of the controls: the standard look or see-through glass (light and dark as *Appearance* says); `App.Theme` switches it while the program runs. The mobile designer shows the glass look too |
| **Port** | Web | `WebPort = 8000` | the HTTP port (empty: 8080; `--port` at start wins) |
| **Largest upload (MiB)** | Web | `WebMaxUpload = 20` | the largest file a `WebFileUploader` takes (empty: 256; `--maxupload` at start wins); it is kept in memory until `UploadComplete` |
| **Mode** | Web | `WebMode = MaxPerformance` | *Compatibility* (default, no line in the project file): all actions run one after the other. *Max performance*: actions of different sessions run at the same time; every session has its own module data ([framework/web.md](framework/web.md#max-performance-mode)). Applies from the next build |
| **Microcontroller** | Embedded | `MCU`, `ClockHz`, `Baud`, `SerialLineEnd`, `IntegerBits`, `SerialPin` (AVR, PIC), `SerialRxPin` (AVR), `SerialTX` … `EepromBytes` (SAM), `EspChip` … (ESP32) | ESP32 or a chip without an operating system (AVR, PIC, SAM); see below |

**Microcontroller (embedded projects):** choose *ESP32* or *chip without an operating
system*. For the latter, type part of its name into the search field (`atmega328`, `16f877`,
`samd21g18`); the scrollable list holds all 1546 chips of the definition files, with flash and RAM, and opens at the chosen chip.
**Clock** offers the usual values of the chip's family: its internal oscillator (on a PIC only
when the chip has one), common crystals and the crystals that give exact baud rates
(3.6864, 7.3728, 11.0592, 14.7456, 18.432 MHz); any other value can be typed in Hz. On classic
AVRs the clock comes from the fuses, so the setting must match them; **Fuses …** in the toolbar reads them
from the chip and changes them (through an Arduino as ISP or UPDI, not through a bootloader). Fields that could
lock the programmer out are shown but cannot be changed there. **Baud** offers the usual
rates. For a SAM chip the list holds exactly the possible clocks, and there
are fields for the pins of the serial port, I2C and SPI, the bootloader and the EEPROM
([sam/building-and-running.md](sam/building-and-running.md)). The same choice is in *Project →
Build settings … → Microcontroller*.

Changes are saved at once; another chip makes the IDE load that chip's pins and classes and
check the program again. In code, `App.Appearance = AppearanceModes.Dark` (or `Light`,
`System`) switches the look while the program runs; see
[Light and dark appearance](framework/appearance.md).

### Renaming and deleting

**Rename …** in the context menu of an item (class, window, page, module, menu bar …) asks for
the new name. It changes the item's declaration and layout, its file name (when the file is
named after the item) and the project file (for example `DefaultWindow`). With **Also rename
the references in the whole project** (on by default) every use of the name in the code and
layouts is changed too – not inside strings and comments.

Members (methods, properties, constants, event definitions …) can be renamed the same way;
there only the declaration changes, calls in the code are left to you. Event handlers and menu
handlers have the names of their events and menu items and cannot be renamed.

**Delete** removes a member, or a whole item with its file (after a confirmation in the
submenu). Both can be undone.

### Undo and redo

**Edit → Undo** (**Ctrl+Z**) takes back the last change to the project: inserting or deleting
members and items, renaming, adding an item, folders and moving items, and saving. **Edit → Redo** (**Ctrl+Y** or
Ctrl+Shift+Z) does it again. The menu names the change (for example *Undo: Rename Window1 to
Main*). The IDE keeps the last 100 changes of the open project.

Ctrl+Z works on the project when no text field has the keyboard focus. In the code editor,
Ctrl+Z undoes your typing; the layout designer, the style editor and the menu editor have their
own undo. Unsaved changes have to be saved first.

### Inserting items

**Insert → New project item** or **Ctrl+N** opens the "Add item" dialog. The kinds
offered depend on the project:

| Project | Item kinds |
|---|---|
| Desktop | Window, Container control, Menu bar |
| Web | Web page, Web dialog, Web container, Web style |
| Mobile | Screen |
| all except ESP32 | Report (PDF) |
| all | Class, Subclass of …, Thread, Timer (class), Module, Interface |

A name is suggested (`Class1`, `Window1`, …). **Folder** (shown when the project has
folders) chooses where the item's file goes. For **Subclass of …**, enter the
superclass or pick a common one from **Choose …** (for example `TCPSocket`, `Canvas`,
`ListBox`, `WebContainer`). After **Add**, the new item opens: its layout for windows
and pages, its `Run` or `Action` handler for threads and timers.

### Inserting Adds

An [Add](adds/README.md) is a folder with source code that extends a project: a database driver,
charts, a QR code. **Insert → Insert Add …** copies Adds into the project:

1. **Folder with the Adds**: type or choose the folder in which the Adds are, for example where
   you unpacked `addInstall.zip`. The IDE remembers it.
2. The list shows the Adds that fit the type of the project (all of them with **show Adds for other
   project types too**), each with its version. Click a name to read its **description**: the
   `LIESMICH.md` or `README.md` in the folder of the Add.
3. Tick the Adds you want and press **Insert**. Adds they need come along (the dialog names
   them). An Add that is in the project already, or that cannot be combined with another one,
   cannot be ticked; the reason is next to it.

The folders are copied next to the project file, and the project is checked at once. Nothing is
copied when a name of the Add is taken in the project, or when a file of the Add does not match
its `SHA256SUMS`. **Undo** takes the Add out again (its documents stay in the folder). Newer
versions: [`tsbneobasic adds update`](cli.md#adds-source-code-that-extends-a-project).

Own Adds work the same way: a folder with `.tsbnb` files and a description. How the description
tells the version, the project types and the Adds it needs is explained
[there](cli.md#adds-source-code-that-extends-a-project).

### Inserting members

Select an item (click it in the tree), then use **Insert** or the item's context menu:

| Item | Member kinds |
|---|---|
| Class, window, page | Method, Shared method, Property, Shared property, Computed property, Constant, Event definition, Delegate, Enumeration, Structure, External method (Declare), Note |
| Module | Method, Property, Computed property, Constant, Delegate, Enumeration, Structure, External method (Declare), Note |
| Interface | Method |

The new member gets a free name such as `NewMethod`, and opens so that you can edit it.
**Event handler ▸** lists the events of the superclass (or of the selected control)
that are not handled yet. **Menu handler ▸** lists the menu items of the project's menu
bars that the window or `App` does not handle yet.

Constants open in a form instead of a code editor. The form has Name, Type (String,
Number, Boolean, Color, Text), Value, Localizable and Scope.

## The code editor

- **Syntax highlighting**, with a monospaced font and no line wrapping.
- **Line numbers per method**: line 1 is the first line of the opened member. Error
  messages refer to the same numbering.
- **Automatic indentation**, two spaces per block level (`If`, `For`, `While`, `Do`,
  `Select Case`, `Try`, `#If`, `Get`/`Set` …). It is applied when you press Return and
  when you save.
- **Live error checking**: half a second after you stop typing, the whole project is
  checked in the background, with your unsaved changes, by the real compiler (syntax
  and types). Errors are underlined in the code and listed in the **Errors** tab.
  Click an entry to jump to the place.
- **Automatic completion**:
  - After `.`, a list of the members of the expression in front of it. This works for
    `Me`/`Self`, locals, parameters, properties, controls, implicit windows and pages,
    `App`, `Session`, chains like `a.b.`, and `Extends` methods. Inherited members are
    included.
  - While you type a name (from its second letter), the matching names that are visible
    at that place.
  - **Ctrl+Space** opens the list at any time.
  - **↑/↓** choose, **Tab** accepts, **Esc** closes. **Enter** accepts only in a list
    opened with `.` or Ctrl+Space. In a list that opened while you typed, Enter starts a
    new line as usual.
- **Saving**: **Ctrl+S** saves the current tab, **Ctrl+Shift+S** saves all. Only the
  lines of that member are replaced in the item file. The rest of the file stays
  unchanged byte for byte, including line endings. Tabs with unsaved changes cannot be
  closed, and the IDE does not quit while there are unsaved changes.

## Errors and output

The **Errors** tab lists the problems of the whole project. Every entry names the place:
item, method or event, the line within it (counted like the line numbers in the editor) and the
file with its line, for example

```text
App.Opening, line 2: type mismatch: expected Integer, found String   (App.tsbnb:3)
```

Click an entry to open the method at that line. The **Output** tab shows the build steps, the
output of the running program and – with the same place information – the compiler errors of
a build; click such a line to jump there.

Text can be copied from both tabs: **Copy all** copies the whole list, a right-click on a line
offers **Copy** / **Copy line**, and lines of the output can be selected with the mouse and
copied with Ctrl+C. **Clear** empties the output.

### Finding text in the project

**Edit → Find in project …** (**Ctrl+Shift+F**) opens the **Find** tab next to Errors and
Output and puts the cursor into its field. The search runs while you type, through every line
of every item: code, declarations, notes and layouts. What you typed but did not save yet is
searched too, in place of what is on disk. Upper and lower case are ignored, as in the language
itself; **Match case** and **Whole word** narrow the search.

Each hit names its place like an error does, then shows the line with the found text marked:

```text
App.HandleURL, line 4: Request.Print("<html><body>map " + …
StartPage, layout: Title = "E2E"
```

Click a hit to open the method at that line; a hit in a layout opens the layout designer.
**Copy all** copies the list. At most 2000 hits are listed; the count above the list says how
many there are in all.

**Replace all** replaces every match the search finds (with the same **Match case** and
**Whole word**) by the text of the field **Replace with**: in the files, as one step that
**Edit → Undo** takes back, and in editors with unsaved changes, which then stay unsaved
(save them; Undo of the files works once no editor has unsaved changes). While a layout, style
or menu of a file concerned has unsaved changes in its designer, nothing is replaced: save it
first. Files that are not UTF-8 are left out and named. The status line says how much was
replaced where.

### Go to definition

**F12** in the code editor opens what the word under the cursor names: a method, property,
constant or event of the project (inherited members at the class that declares them, also
after `a.b.`), a class, module, window or page (a window or page opens its layout), or – for a
local variable or parameter – the line that declares it. Names of the framework are not part of
the project: the status line says so, and **F1** shows their help.

## The layout designer

Click a window's or page's **Layout** entry to open the designer.

### Palette

The palette on the left lists the controls of the project type, grouped into Buttons,
Text, Choice, Containers, Display & graphics and Non-visual. Each entry shows a small
preview of the control. Hover over it for a larger preview and a hint. The search
field filters the list. Only controls that the framework provides are listed.

There are also a few ready-made variants: a password field (a text field with
`Password = True`), and vertical scroll bars and sliders. In web projects, *Timer
(server)* and *Thread (server)* run on the server, while `WebTimer` runs in the
browser.

To place a control:

- **Drag** it from the palette onto the surface, or
- **click** it in the palette, then click the surface. **Esc** cancels.

### Editing on the surface

- Click to select, drag to move, and drag the handles to resize.
- The **arrow keys** move the selected control by 1 pixel, or by 10 with **Shift**.
- **Delete** (or Backspace) removes the control, together with its event handlers.
  If other controls of the same control array remain, the handlers stay.
- Containers (`GroupBox`, `TabPanel`, `PagePanel`, `Rectangle`, containers) move
  together with their contents. Tabs of a `TabPanel` can be switched in the designer.
- **Undo** / **Redo**: Ctrl+Z / Ctrl+Y (or Ctrl+Shift+Z), or the buttons above the
  surface.
- **Double-click** a control to open its default event handler. The handler is
  created if it does not exist yet.
- **Tray**: non-visual objects (Timer, Thread, sockets, `Shell`, `Serial`
  and others) and dialogs placed on a web page are shown in a strip
  below the window, not on the surface. Double-click a dialog there to open its own
  layout.

### Zoom

- **Ctrl+mouse wheel** zooms the surface.
- The buttons above the surface zoom in and out. The percentage button returns to the
  actual size (100 %), and **Fit** shows the whole window or page.
- Pan with the middle or right mouse button, or with the wheel.
- The zoom stays the same when the panels or the IDE window change size.

### Edge anchors

Every control can keep a fixed distance to the edges of its window, page or container. Select
a control: a round pin appears outside each of its four edges, with a line to the edge of the
parent. A **locked** edge shows a solid line and the distance in pixels; a free edge a faint
dashed line. Click a pin to lock or free that edge – or use the **Lock edges** buttons at the
top of the inspector (Left, Top, Right, Bottom).

- Locked left and right: the control grows and shrinks with its parent.
- Locked right only: the control moves with the right edge.
- Locked bottom (with or without top): the same vertically.

The anchors are the `LockLeft`, `LockTop`, `LockRight` and `LockBottom` properties (in the
item file one line, for example `Anchor = Left, Right`). Desktop
windows apply them when the window is resized, web pages when the browser window changes
size (pages fill the browser window and are at least as big as designed).

### Inspector

The **Properties** panel on the right shows the selected control (or the window or
page itself, when nothing is selected):

- **Name**: renaming changes the layout and the control's event handlers. References in
  your own code must be adjusted by hand, and the status line reminds you of this.
- **All properties** of the control's class, with a fitting editor: a checkbox for
  `True`/`False`, a color picker for colors, a text field for everything else. The ones set in
  the layout come first; the others follow in grey with their default value and are written
  to the layout only when you change them. Hover over a grey name to see its type.
- For a radio group, a **radio button editor**: one option per line, and a selection
  for the option that is initially chosen.
- For a segmented control (`WebSegmentedControl`, desktop `SegmentedControl`, mobile
  `MobileSegmentedButton`), a **segment table**: one row per segment with its caption,
  *selected*, and on the web *enabled* and *width* (0 = automatic), buttons to move a segment
  up or down or remove it, and **+ Segment**. The table writes `InitialValue` and
  `SegmentCount` (web) or `Segments` (desktop, mobile) – these do not appear as raw text.
  The design surface shows the segments with their captions.

The designer changes the layout block of the item file in memory. Save writes it, and
only the changed lines are rewritten.

### Mobile screens

In a mobile project, a screen's **Layout** opens the mobile designer. The screen is shown
inside a phone, with the status bar and the navigation bar with the title. The controls
look as they will on the device (in the light theme).

- The **palette** has the mobile controls (also ready-made variants: tonal and outlined
  buttons, the floating action button, a password field) and the hardware objects
  (`MobileLocation`, `MobileSensor`, `MobileBluetoothLE`, `MobileBluetooth`,
  `MobileImagePicker`, `MobilePermissions`), which go into the tray, plus timers, threads,
  sockets and databases.
- **Device**: the size the screen is designed for. The list has small, normal and large
  phones and two tablet sizes (in dp). **Landscape** / **Portrait** turns the design.
  When you change the device or turn it, the controls move and resize by their locked
  edges, exactly as the app does on a device. This can be undone.
- **Preview**: shows the layout on another device, upright or turned, with the edge
  anchors applied, without changing the design. The preview cannot be edited; choose
  **Preview: off** to edit again.

The edge anchors are set as described above. How the app applies them is explained in
[mobile/user-interface.md](mobile/user-interface.md#layout-edge-anchors-and-device-sizes).

### Reports

A report's **Layout** opens the report designer: the page at real size in points (1/72 inch;
A4 is 595 × 842), white, with guides for the left and right margin. Texts are drawn in the
font of the PDF.

- **Bands** carry everything: drag a band from the palette onto the page – it spans the
  page between the margins. **Page header** and **page footer** appear on every page exactly
  where they are drawn; **report header** and **report footer** once at the start and the
  end; a **detail band** repeats for every record of its `DataSource` (the name under which
  the program passes an array or a `RowSet`) and flows over as many pages as needed.
  **Group header** and **group footer** go directly above / below a detail band: before and
  after every group of records with the same `GroupBy` field (e.g. subtotals per category);
  without `GroupBy` they are a table header / footer, and `RepeatOnEveryPage` repeats a header
  on every page. Each band shows its kind on its lower edge; moving a band moves what is in it.
- **Elements** go into a band (dropped outside one, the designer says so): **Text**,
  **Data field**, **Total**, **Page number**, **Line**, **Rectangle**, **Picture**
  (`Image`: a picture of the project, or `DataField`: a field of the data), **QR code**, **Barcode**
  (`BarcodeType`, `Data` also with fields; with fields the designer shows a sample code). Texts contain fields in
  square brackets – `[Customer.Name]`, `[Price:#,##0.00]`, totals like `[sum(Price)]` and
  `[count()]`, per page `[pagesum(Price)]`, running `[runsum(Price)]` (in the page header the
  amount carried over), `[page]`, `[pages]`, `[date]` – shown in blue on the surface. The
  space between bands on the page is kept in the PDF. Elements and bands with a `Condition`
  (`[Price] > 100`) carry a `?` in the corner, a red `?!` if the condition cannot be read.
- **Paper**: A4, A5, A3, Letter, Legal; **Landscape** / **Portrait** turns the page.
- **Preview** lays the report out with Typst exactly as the program does, with sample data:
  every field shows its name, every detail band four records in two groups, totals add up the
  sample numbers. Errors in the report are
  shown in the preview window.
- **Word** and **Excel** write the report with the same sample data as a .docx or .xlsx file
  (as `DOCXDocument(New Report)` / `XLSXWorkbook(New Report)` in the program) and open it in
  the desktop's program for these files.
- The inspector shows the properties of the page (`Title`, `Language` – decimal comma for
  German and other languages), of the bands (`Kind`, `DataSource`, `GroupBy`, `RepeatOnEveryPage`) and of the elements
  (font, size, bold, alignment, colors, line width …).

How a program uses a report: [PDF documents](framework/pdf.md#reports).
The data comes only through `Data` and is printed as text, never run – the rules are in
[Using reports and data safely](framework/pdf.md#using-reports-and-data-safely).

## The style editor

A web style's **Look (colors, font …)** entry opens a form instead of code:

| Setting | |
|---|---|
| Background, Text color | on/off and a color picker (with transparency) |
| Font, Font size | a font list such as `Arial, sans-serif`; a size like `14px` or `120%` (buttons for common sizes) |
| Font style | bold, italic, underlined, struck out |
| Alignment | default, left, center, right |
| Opacity | on/off and a slider |
| Border, Corner radius, Padding | width and color, radius, inner distance in pixels |
| Other CSS | any further CSS declarations (`box-shadow: …`), kept as written |

The tabs **Normal** and **Mouse over** hold the two looks; *mouse over* only needs what should
change. The preview on the right shows both, and **Resulting CSS** shows what the style
produces. **Ctrl+S** saves. New web styles open in this editor. A control gets the style
through its `Style` property in the layout.

## The menu editor

A menu bar's **Edit menu** entry opens the menu editor. It shows the menus as they will appear:

- At the top the **menu bar** with its menus (File, Edit, …). Click a menu to open it.
- Below it the **entries** of that menu, with their shortcuts, check marks, separators and a
  `>` for submenus. Click an entry to choose it; an entry with a submenu opens its entries as
  a further column to the right.
- On the right the **settings** of the chosen menu or entry.

| Button | |
|---|---|
| **+ Menu** | a new menu in the bar, after the chosen one |
| **+ Entry** | a new entry below the chosen one |
| **+ Separator** | a separator line below the chosen entry |
| **+ Submenu** | an entry inside the chosen entry, which becomes a submenu |
| **left / right**, **up / down** | move the chosen menu or entry |
| **Delete** | the chosen menu or entry with everything in it |
| **Undo / Redo** | also Ctrl+Z / Ctrl+Y |

| Setting | |
|---|---|
| Text | the caption; `&` before a letter makes it the access key (Alt+letter) |
| Name | the name for menu handlers and code (`FileQuit`) |
| Shortcut | a key (letter, digit, F1 … F12) with **Ctrl/Cmd** and **Shift**, for example *Ctrl+Shift+K* |
| Check mark | the entry starts with a check mark |
| Enabled | *enabled automatically* (`AutoEnable`); off: only when `EnableMenuItems` turns it on |
| Visible | |
| Kind | normal entry, Quit, Preferences, or an entry of the app menu (these move to the application menu on the Mac) |
| Help text | |

**Ctrl+S** saves. What an entry does is written in a menu handler: right-click the window or
`App` in the project tree → **Menu handler ▸**. When you rename an entry, rename its menu
handlers too. A menu bar called `MainMenuBar` (otherwise the first one) is the menu bar of all
windows; a window can use another one with `Self.MenuBar = OtherMenu`.

## Building and running

**Project → Build settings …**, or a click on "for: …" in the toolbar, sets for each
project:

- **Targets**: any combination of Linux x64, Linux ARM64, Linux ARM 32-bit (Raspberry
  Pi), Windows x64, macOS Intel, macOS Apple Silicon. The computer you are using is
  marked "(this computer)" and is the default.
- **Kind**: Debug (builds faster, with checks) or Release (optimized, to ship).
- **Manufacturer and license**: version, manufacturer, web site, e-mail and license for the
  program's bill of materials (SBOM, see [cli.md](cli.md#build-compile-into-an-executable)).
- **Output folder**: default `<project folder>/build`. Each target gets its own
  subfolder in it (for example `windows-x64`).
- **Theme** (web and mobile projects): *Standard* or *Glass* (see-through, blurred surfaces;
  light or dark as the appearance says). It is stored in the project file (`Theme = Glass`),
  the same setting as in the App properties.

The other settings are stored per project in the IDE's settings file.

### Mobile projects

For a mobile project the build settings dialog offers only the Android targets (phones
and tablets, emulator) and the iOS targets (iPhone/iPad, simulators; Mac only). Both
Android targets together make one APK. The dialog has an additional **App** section with
the app's name, identifier, version, app icon, launch screen color and picture, and the
texts that iOS shows when the app asks for a permission. These are stored in the project
file (see [mobile/building-and-running.md](mobile/building-and-running.md#app-settings)).

For an **AVR** project the toolbar has the choice between the *Simulator* and a board on a serial
port. With a board chosen, **Run** writes the program to it and, for boards with a USB serial
port of their own, shows its output. Which programmer is used is set in **Project → Build
settings …** ([avr/building-and-running.md](avr/building-and-running.md#flashing)).

For a **PIC** project the choice is between the *Simulator* and the *Chip on the programmer*
([pic/building-and-running.md](pic/building-and-running.md#flashing)).

For a mobile project the toolbar has a **device list** next to Run: *Automatic* (a running emulator or a
connected device, else the first virtual device is started), the connected Android
devices, the running and the not yet started Android emulators, on a Mac the iOS
simulators (mobile apps do not run on the desktop – see
[mobile/building-and-running.md](mobile/building-and-running.md#not-on-the-desktop)). **Run** gets the chosen device ready (starting an emulator or simulator if
needed), builds the app for it, installs and starts it, and shows its output (program
output, errors, crashes) in the output panel. **Stop** ends the app on the device. Details
are in [mobile/building-and-running.md](mobile/building-and-running.md#running-from-the-ide).

| Command | What it does |
|---|---|
| **Check** | Checks the whole project now (the background check also runs while you type). |
| **Build** (Ctrl+B) | Saves all changes, then builds for every chosen target, one after the other, with progress in the output panel. |
| **Run** (F5) | Saves all changes, builds for **this computer** (Debug or Release as chosen) and starts the program – a debug build of a console, desktop or web project in the [debugger](#debugger). Its standard output and error output appear in the output panel. It gets no standard input. |
| **Run without debugger** (Ctrl+F5) | The same without the debugger: the ordinary debug build. |
| **Run tests** (Shift+F5, button **Tests**) | Saves all changes and runs the methods marked `@Test`, as [`tsbneobasic test`](cli.md#test-run-the-projects-tests) does: built into a folder of their own (removed afterwards), without windows. Each test gives a line `ok` or `FAIL` (red, with the reason) in the output panel; **click a line to open the test**. For console, desktop and web projects. |
| **Stop** | Ends the running program and every program it started (`Shell` commands, helper programs): first asking them to end, by force after two seconds. Closing the IDE does the same – also when the IDE crashes or is killed – so a web program started from the IDE never keeps running in the background and blocking its port. A program that ends by itself leaves what it started running, as in a terminal. |
| **Open in browser** | For a running web program: opens the address it reported (`http://localhost:8080/` by default) in the default browser. |
| **Open output folder** | Opens the folder of the last build in the file manager. |

## Debugger

**F5** starts console, desktop and web programs in the debugger when the build settings say
*Debug*, and mobile apps on an Android device or emulator. Release builds, microcontrollers and
libraries run without it.

**Breakpoints.** Click beside a line number, or press **F9** for the line of the cursor. A
right-click there offers **Condition and hits …** (stop only if an expression is true, or only from
the n-th time on), switching the breakpoint off, and **Run to here**. A breakpoint on a line
without a statement (blank, comment, `End If` …) goes to the next statement. Breakpoints move with
the text when you edit, and are kept with the project's settings. The statement `Break` in the
source stops as well.

**When the program is stopped**, the line is marked yellow, the lines of the calling methods
green. Holding the mouse over a variable shows its value. The tab **Debugger** below shows:

| | |
|---|---|
| **Calls** | the methods that are running, innermost first. Click one to go to its line and see its variables. Below it all breakpoints with a tick to switch them off. |
| **Variables** | parameters and variables of the method, `Me` and – in the event handlers of a control – `Self`. Objects, arrays, `Dictionary`, `JSONItem` and `MemoryBlock` open level by level; *Modules and shared properties* shows those of the whole project. Values that changed since the last stop are orange. |
| **Watch** | expressions of your own, evaluated at every stop. |

A double click on a number, text, Boolean, Currency or Color **changes the value**. Local variables
can be changed in the innermost method, properties and array elements everywhere.

| Keys | |
|---|---|
| F5 | Continue |
| F10 | Step over: the next line, methods it calls in one go |
| F11 | Step into: the next line, also in a called method |
| Shift+F11 | Step out: to the end of this method |
| Ctrl+F10 | Run to the cursor |
| Shift+F5 | Stop the program |

**Pause** in the toolbar stops at the next statement of the project's own code. A program that
waits – for a click, a timer, the network – stops when it does something again.

**Web programs.** The headline of the panel names the session whose code is running: its number, the
address of the browser and the start of `Session.Identifier`. Without this it is code outside of
sessions, as `App.Open`.

**`System.DebugLog`** goes to the tab **Output** in blue. *Only System.DebugLog* there hides all other
lines.

**On another computer (Raspberry Pi).** Beside the Run button, choose *This computer → another
computer* and enter `user@host`. Run then builds for the system of that computer (Linux on x64, arm64 or
armhf), copies the program to `~/.tsbneobasic-run/<program>` there, starts it and shows its output. The
debugger works as here, *Stop* ends the program there, and the page of a web program opens in the browser
of this computer. It needs:

- `ssh` on this computer and a connection that works without a password (`ssh-copy-id user@host`; ports
  and keys come from `~/.ssh/config`);
- the port of a web program free on both computers;
- for desktop programs a screen on that computer: the window opens there (display `:0`).

Everything, also the debugger's connection, goes through the encrypted SSH connection; no port is open
to the network.

**On an Android device.** F5 with a device or emulator chosen starts the app in the debugger, over the USB
connection of `adb`. Such an APK is marked *debuggable* and must not be published; an ordinary build is
not. While the app is stopped it does not react, and after a few seconds Android asks whether to close
it: choose *Wait*.

**Exceptions.** By default the program stops where an exception is raised that no `Catch` will
take; *Stop on exceptions* can be set to all or none. Stopping does not change whether and where
the exception is caught. An exception that only a last resort takes (`App.UnhandledException`,
the framework's own handling in events) counts as unhandled.

**Expressions** (conditions, watch, new values) know variables, properties, array elements
(`a(3)`, `grid(1, 2)`), module properties, numbers, `"text"`, `True`, `False`, `Nil`, the
operators `+ - * / \ Mod = <> < <= > >= Is And Or Not` and brackets. They call no methods and no
computed properties: looking at a program must not change it.

**Good to know**

- While the program is stopped, all its threads, timers and connections stand still. The window of
  a desktop program does not redraw, a browser waits for the answer of a web program.
- The debugger shows the source of the project, not the inside of the framework.
- A program built for the debugger is larger and slower than an ordinary debug build. It has to be
  built by F5 or with `tsbneobasic build --debugger` and is not meant to be passed on.
- The program connects to the IDE through `127.0.0.1` with a key that is new for every
  run; it opens no port itself. Without the IDE it runs normally.
- When you change the source while the program runs, the lines shown can differ until the next start.

## Help

**Help → Help** (**F1**) opens the documentation inside the IDE – the same pages as in the
`docs` folder, built into the IDE:

- On the left the **contents**: the pages grouped into the general pages, Language,
  Framework and Mobile apps; under the page shown, its sections.
- On the right the **page**, with its tables, code examples and links. Links lead to the other
  pages; **◀ Back** returns. Text can be selected and copied.
- **Search** finds a word in all pages; headings that are exactly the word come first (for
  example `MobileTable`, `Shell`, `ListBox`). Click a result to open the page at that section.
- **F1 in the code editor** looks up the word under the cursor – a class, a method, a keyword –
  and opens the best match; the other results are listed on the left.

The other entries of the Help menu open the main pages directly.

## The Claude assistant

The IDE has an AI assistant built in: **Claude Code**. **View → Claude assistant**, the
**Claude** button in the toolbar or **Ctrl+4** shows it as a panel on the right. Type a question
and press **Send** (or Ctrl+Enter). Claude can explain the language and the framework, explain
and fix compiler errors, and write or restructure code in the open project.

At the start of each session Claude gets, in addition to its own instructions, a short fixed text
(about 6,500 tokens):

- the **compatibility rule**: the source code is **API 1 / Web 1 compatible** – including the
  names that were added to API 1 in its last releases – and uses **nothing of later versions** (no
  Web 2.0, no `Desktop…` controls). For **mobile projects only the language** is the same: they use
  tsbNeoBasic's own mobile framework, not the original iOS framework. The text lists the typical
  mistakes to avoid, and tsbNeoBasic's own additions (`PDFDocument`, the office files, mobile,
  embedded), which have their own API even where a later version of the original uses the same
  name;
- for **embedded projects** the chip family (ESP32, AVR, PIC or SAM) and the pages to read first,
  with the limits of the small chips;
- the **rules for changes**: Claude changes only what it was asked for, says what else it would
  change instead of doing it, and ends every answer that changed files with a list of the changed
  files, items and methods – what and why;
- the security rules for the code it writes (data into PDF documents, SQL, `Shell`, `Declare`);
- the list of all documentation pages and the complete [compatibility page](compatibility.md).

The documentation itself (the pages of the Help window, without the validation records) is
written once to a cache folder (`~/.cache/tsbneobasic-ide/ai-docs-…` on Linux,
`%LOCALAPPDATA%\tsbneobasic-ide\…` on Windows, `~/Library/Caches/tsbneobasic-ide/…` on macOS).
Claude may read it and looks up the pages and sections it needs. This keeps a session small and
fast, and Claude does not mix in code of later versions of the language or of the original iOS
framework.

- **Send open tab & errors** (on by default) sends the item and method open in the editor along
  with each question, and the compiler errors when they changed since the last question.
- Before a question is sent, unsaved changes are saved. Claude changes the project's files
  directly and checks them with the compiler next to the IDE (`tsbneobasic check …`). Before it
  uses a class or member, it asks the compiler what really exists (`tsbneobasic api …`, see
  [cli.md](cli.md#api-what-the-framework-has)). It may run no other commands. After each answer the IDE reloads the project and checks it again.
- **Read only** (before the first question of a session): Claude may read the project, but not
  change files.
- **Regulated project**: for software from a regulated process, for example a medical device
  under IEC 62304. The mark is the file `tsbneobasic-regulated.txt` in the project folder, so it
  travels with the project and shows in version control. In a regulated project every session
  starts read-only: Claude proposes changes as text. If you switch read-only off, it changes
  nothing that was not asked for – not even formatting. For each change it names the behavior
  affected and what to test, for the change record. It does not touch the mark, version numbers
  or validation and test records unless asked for exactly that. Every change still has to be
  reviewed and verified by you.
- **Model**: Claude Code's default, or *haiku* (fast, cheap), *sonnet* or *opus* (for large
  changes). Applies from the next session.
- **New session** ends the conversation; the next question starts a new one. Starting a new
  session for each task keeps the conversation short. Opening another project also starts a new
  session. **Cancel** stops Claude while it works.
- **Continue previous** (shown when no session runs) makes the next question continue the last
  conversation in this project (`claude --resume`): Claude knows what was said and done before.
  The IDE remembers the last session of each project in its cache folder
  (`claude-sessions.txt`).

The assistant needs the **Claude Code** command line program (`claude`), installed and signed in
(see <https://claude.com/claude-code>); it uses the user's own Claude account. The IDE looks for
it on the `PATH`; the environment variable `TSBNB_CLAUDE` can name the program instead.

## Settings

| | Where |
|---|---|
| **Language** | View → Language: Deutsch or English. The default follows the system language. |
| **Appearance** | View → Appearance: Follow system, Light or Dark |
| **Size** | View → Size (100 % to 250 %), or Ctrl + / Ctrl − |

The settings, the recently opened projects (up to 10), the folded panels, the folder of the Adds
and the build settings, breakpoints and watch expressions of each project are kept in a small text file:

| System | File |
|---|---|
| Linux | `$XDG_CONFIG_HOME/tsbneobasic-ide/settings.txt` (usually `~/.config/…`) |
| Windows | `%APPDATA%\tsbneobasic-ide\settings.txt` |
| macOS | `~/Library/Application Support/tsbneobasic-ide/settings.txt` |

## Keyboard shortcuts

On macOS, ⌘ takes the place of Ctrl. **Help → Keyboard shortcuts …** shows the list
inside the IDE.

| Keys | Action |
|---|---|
| Ctrl+O | Open project |
| Ctrl+S | Save tab |
| Ctrl+Shift+S | Save all |
| Ctrl+W | Close tab |
| Ctrl+N | Insert item |
| Ctrl+B | Build |
| F5 | Run (in the debugger); while stopped: continue |
| Ctrl+F5 | Run without debugger |
| Shift+F5 | Run tests; while a program is being debugged: stop it |
| F9 | Set or remove a breakpoint |
| F10 / F11 / Shift+F11 | Debugger: step over / into / out |
| Ctrl+F10 | Debugger: run to the cursor |
| Ctrl+Space | Complete |
| F12 | In the code editor: go to the definition of the word under the cursor |
| F1 | Help; in the code editor: help for the word under the cursor |
| Ctrl+1 / Ctrl+2 / Ctrl+3 | Project items / Properties / Errors & output on or off |
| Ctrl+4 | Claude assistant on or off |
| Ctrl+Shift+F | Find in project |
| Ctrl+Enter | In the Claude assistant: send the question |
| Ctrl + / Ctrl − | Larger / smaller |
| Ctrl+mouse wheel | Zoom the designer |
| Ctrl+Z / Ctrl+Y | Undo / redo: in the designer, style and menu editor their own changes; elsewhere (no text field focused) changes to the project |
| Arrow keys (+Shift) | Move the selected control by 1 (10) pixels |
| Delete | Delete the selected control |
| Ctrl+Q | Quit |
