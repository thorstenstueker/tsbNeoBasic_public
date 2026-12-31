# Getting started with tsbNeoBasic

tsbNeoBasic by tsbSoftware is a compiler and IDE for an object-oriented BASIC dialect,
compatible with API 1 and Web 1. It compiles console, desktop and web programs into native
executables for Linux, Windows and macOS. It can also read and compile existing "API 1"
and "Web 1" text projects directly.

This page covers installation and your first console, desktop and web program. If you have never
programmed before, continue after the installation with [Learn programming](learn.md).

- [Command line compiler](cli.md)
- [Build targets](targets.md)
- [Project format](project-format.md)
- [IDE](ide.md)
- [Compatibility with API 1 / Web 1](compatibility.md)

## 1. Installation

There are three packages:

| Package | Archive | Runs on |
|---|---|---|
| Linux x64 | `.tar.gz` | 64-bit Intel/AMD Linux |
| Windows x64 | `.zip` | 64-bit Windows |
| macOS Apple Silicon | `.zip` | Macs with M-series processors |

Each package has everything it needs. Nothing else has to be installed:

- `tsbneobasic`: the command line compiler (`tsbneobasic.exe` on Windows)
- `tsbneobasic-ide`: the IDE
- `zig/`: a bundled copy of zig, used as the C compiler and linker for **every** target
- `runtime/`: the runtime library for every target (one subfolder per target triple)
- `licenses/`: license texts of the bundled third-party components

Unpack the archive anywhere you like, for example in your home folder or under
`C:\Tools`. **Keep the folder together.** The compiler looks for `runtime/` and `zig/`
next to its own executable.

### Linux

```sh
tar -xzf tsbNeoBasic-linux-x64.tar.gz
cd tsbNeoBasic-linux-x64
./tsbneobasic-ide
```

The package contains a `.desktop` file. You can use it for a menu entry. Desktop
programs you build use GTK 3, which is loaded when the program runs. Most desktop
distributions already have GTK 3 installed.

### Windows

Unpack the `.zip` and start `tsbneobasic-ide.exe`. To use the compiler from a terminal,
add the folder to your `PATH` or call it with its full path.

### macOS (Apple Silicon)

Unpack the `.zip`. The folder holds the same files as on the other systems, plus an app
bundle that starts the IDE next to it. The package is not notarized, so macOS blocks it
the first time it starts. To open it anyway, do one of these:

- Right-click (or Control-click) the app and choose **Open**, then confirm.
- Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
- Remove the quarantine flag in the Terminal. Do this if macOS says the app "is damaged". The
  package brings a script for it; run it in the unpacked folder:

  ```sh
  sh ifnotsigned.sh
  ```

  It removes the quarantine mark (`com.apple.quarantine`) of every file in that folder and
  nothing else; by hand: `xattr -dr com.apple.quarantine <path to the unpacked folder>`.

You can also start the IDE from the Terminal with `./tsbneobasic-ide` inside the folder.

### Check the installation

```sh
./tsbneobasic --version
./tsbneobasic --help
```

## 2. Your first console program

Create a new console project. The folder must not exist yet, or must be empty:

```sh
tsbneobasic new Temperatures --kind console
```

This creates `Temperatures/Temperatures.tsbnbproj` and `Temperatures/App.tsbnb`. The
project takes its name from the folder. Open `App.tsbnb` in any text editor and replace
its contents:

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    Print "Celsius -> Fahrenheit"
    For c As Integer = 0 To 100 Step 20
      Print Str(c) + " C = " + Format(c * 9 / 5 + 32, "0.0") + " F"
    Next
    If args.Ubound >= 1 Then
      Print "First argument: " + args(1)
    End If
    Return 0
  End Function
End Class
```

`App` inherits from `ConsoleApplication`. Its `Run` event is the program. `Handles`
marks the method as the handler of an event of the superclass. The value that `Run`
returns becomes the exit code of the process. `args(0)` is the program itself, and the
command line arguments start at `args(1)`.

Build and start it in one step. Everything after `--` goes to the program:

```sh
tsbneobasic run Temperatures -- hello
```

To build only:

```sh
tsbneobasic build Temperatures            # debug build for this computer
tsbneobasic build Temperatures --release  # optimized build
```

The executable is written to `Temperatures/build/<target>/`, for example
`Temperatures/build/linux-x64/Temperatures`.

## 3. Your first desktop program

```sh
tsbneobasic new Greeter --kind desktop
```

The new project has an `App` class (`Inherits Application`) and a window `Window1` with
one button. The project file names `Window1` as the default window, which opens when
the program starts. Replace `Window1.tsbnb` with a small greeting window:

```basic
Window Window1
  Layout As Window
    Size = 360, 140
    Title = "Greeter"
    Visible = True
    Resizeable = False
    Control NameField As TextField
      Frame = 20, 20, 220, 22
      Text = ""
    End Control
    Control GreetButton As PushButton
      Frame = 250, 20, 90, 22
      Caption = "Greet"
      Default = True
    End Control
    Control ResultLabel As Label
      Frame = 20, 60, 320, 20
      Text = ""
    End Control
  End Layout
  Private Property mCount As Integer
  Handles Sub GreetButton.Action()
    mCount = mCount + 1
    Dim who As String = NameField.Text.Trim
    If who = "" Then who = "stranger"
    ResultLabel.Text = "Hello, " + who + "! (" + Str(mCount) + ")"
  End Sub
End Window
```

The `Layout As Window … End Layout` block is the layout. The IDE's layout designer
reads and writes it, so you rarely type it by hand. Each control is a
`Control <Name> As <Type>` block; `Frame = left, top, width, height` is its position and
size. Below the layout are the window's members. `Handles Sub GreetButton.Action()` is
the handler of the `Action` event of the control `GreetButton`. See
[the project format](project-format.md#layouts) for the details.

```sh
tsbneobasic run Greeter
```

Desktop programs use the native toolkit of the system: GTK 3 on Linux, Win32 on
Windows and AppKit on macOS.

## 4. Your first web program

```sh
tsbneobasic new WebGreeter --kind web
```

A web project has `App` (`Inherits WebApplication`), `Session` (`Inherits WebSession`)
and a page `WebPage1`. Replace `WebPage1.tsbnb`:

```basic
WebPage WebPage1
  Layout As WebPage
    Size = 600, 400
    Title = "Greeter"
    Visible = True
    Control NameField As WebTextField
      Frame = 20, 20, 220, 26
      Text = ""
      Visible = True
    End Control
    Control GreetButton As WebButton
      Frame = 250, 20, 100, 26
      Caption = "Greet"
      Visible = True
    End Control
    Control ResultLabel As WebLabel
      Frame = 20, 60, 400, 22
      Text = ""
      Visible = True
    End Control
  End Layout
  Handles Sub GreetButton.Action()
    Dim who As String = NameField.Text.Trim
    If who = "" Then
      MsgBox "Please enter a name first."
      Return
    End If
    ResultLabel.Text = "Hello, " + who + "! You are visitor number " + Str(App.Visits) + "."
  End Sub
End WebPage
```

Then give `App` a counter that all sessions share (`App.tsbnb`):

```basic
Class App Inherits WebApplication
  Private Property mVisits As Integer
  Function Visits() As Integer
    mVisits = mVisits + 1
    Return mVisits
  End Function
End Class
```

Build and start it:

```sh
tsbneobasic build WebGreeter
./WebGreeter/build/linux-x64/WebGreeter --port=8080
```

The program has a built-in HTTP server. It prints
`Web application listening on http://localhost:8080/`. Open that address in a browser.
Each browser tab gets its own `Session` and its own instance of the page. `App` exists
once for the whole server. If you leave out `--port`, the port is 8080. HTTPS and the
other options are described in [targets.md](targets.md#web-applications).

## 5. The same in the IDE

Start `tsbneobasic-ide` and choose **File → New project → Console / Desktop / Web
project**. Enter a name and a location, then click **Create**. The project opens in the
project tree. **Run** (F5) builds the program for this computer and starts it. Output
appears in the **Errors & output** panel. For web projects, **Open in browser** opens
the address of the running server. See [ide.md](ide.md).

## 6. Existing API 1 / Web 1 projects

Text projects (`.xojo_project` with their item files) can be compiled as they are:

```sh
tsbneobasic check MyOldProject.xojo_project
tsbneobasic build MyOldProject.xojo_project --release
```

The IDE can also open and edit them in place. To move a project to the tsbNeoBasic
format, convert it. The original stays unchanged:

```sh
tsbneobasic import MyOldProject.xojo_project MyNewProject --verify
```

See [project-format.md](project-format.md) and [compatibility.md](compatibility.md).
