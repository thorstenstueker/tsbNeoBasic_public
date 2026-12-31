# System services

* [The System object](#the-system-object)
* [Command line and environment](#command-line-and-environment)
* [Shell](#shell)
* [Sound](#sound)
* [MouseCursor and System.Cursors](#mousecursor-and-systemcursors)
* [Keychain](#keychain)
* [OLE automation (Windows)](#ole-automation-windows)
* [Game controllers](#game-controllers)
* [Scripts](#scripts)
* [Compatibility-only classes](#compatibility-only-classes)

The application object (`App`) and its common members are described in
[core.md](core.md#the-application-object); the project-type specific application classes are
in [console.md](console.md), [desktop.md](desktop.md) and [web.md](web.md).

---

## The System object

`System` is a built-in object with information about the computer and the running program.

| Member | Result | Description |
|--------|--------|-------------|
| `System.Microseconds` | Double | Microseconds since the program started. |
| `System.Ticks` | Integer | Sixtieths of a second since the program started. |
| `System.EnvironmentVariable(name)` | String | Value of an environment variable ("" if not set). |
| `System.DebugLog(message)` | – | Writes a line to the standard error output. |
| `System.Log(level, message)` | – | Writes to the system log with a priority: syslog/journald on Linux (`journalctl -t <program>`), the unified log on macOS and iOS, logcat on Android, the event log (Application, source = program name) on Windows, the serial console on the ESP32. `level`: `System.LogLevelEmergency` (0), `LogLevelAlert` (1), `LogLevelCritical` (2), `LogLevelError` (3), `LogLevelWarning` (4), `LogLevelNotice` (5), `LogLevelInformation` and `LogLevelSuccess` (6), `LogLevelDebug` (7) – the syslog priorities. |
| `System.CommandLine` | String | The program as it was started: the program name as it was invoked (first command-line argument) followed by the arguments, separated by spaces; an argument that contains a space is put in double quotes. |
| `System.Version` | String | Version of the operating system: on Windows "major.minor.build" (e.g. "10.0.22631"), on macOS and iOS the product version (e.g. "15.1"), on Linux the kernel release (e.g. "6.11.4-…"); `""` if it cannot be read. |
| `System.Random` | Random | A new random number generator. |
| `System.NetworkInterfaceCount` | Integer | Number of network adapters. |
| `System.GetNetworkInterface(i)`, `System.NetworkInterface(i)` | NetworkInterface | Adapter information (see [networking.md](networking.md#networkinterface)). |
| `System.FontCount`, `System.FontAt(i)`, `System.Font(i)` | Integer / String | Installed font families, sorted. Read once, when first used. |
| `System.IsFunctionAvailable(name, lib)` | Boolean | `True` if the native library `lib` exists and exports `name` (see [declares.md](declares.md)). |
| `System.ReleaseCallback(delegate)` | – | A native library no longer uses this callback: its calls do nothing from now on, the program no longer keeps the object (see [Callbacks](../language/declares.md#callbacks)). |
| `System.Beep` | – | Plays the system alert sound (desktop). |
| `System.Cursors` | object | Standard mouse cursors (see below). |
| `System.MouseX`, `System.MouseY` | Integer | Desktop programs: mouse position on the screen. |
| `System.MouseDown` | Boolean | Desktop programs: a mouse button is pressed. |
| `System.SerialPortCount`, `System.SerialPort(i)` | Integer / SerialPort | The computer's serial ports (see [Serial ports](#serial-ports)). |
| `System.LastErrorCode` | Integer | The error code the last system call left: `errno` on Linux and macOS, `GetLastError` on Windows. Read it right after the `Declare` call it belongs to (other calls in between may change it). |
| `System.Gestalt(selector, ByRef result)` | Boolean | Always `False` (classic macOS call). |
| `System.KeychainCount`, `System.Keychain` | – | The user's credential store (count 1), see [Keychain](#keychain). |
| `System.Network` | Object | `Nil`. |

```basic
Dim home As String = System.EnvironmentVariable("HOME")
If home = "" Then home = System.EnvironmentVariable("USERPROFILE")
System.DebugLog("started in " + home)
```

---

## Command line and environment

Console and service programs receive the command line arguments in the `Run` event of the
application class; `args(0)` is the program itself.

```basic
Handles Function Run(args() As String) As Integer
  If args.Ubound < 1 Then
    StdErr.WriteLine("usage: wordcount <file>")
    Return 2
  End If
  Dim f As New FolderItem(args(1))
  Dim t As TextInputStream = TextInputStream.Open(f)
  Print Str(t.ReadAll.Split(" ").Count)
  Return 0     // exit code of the process
End Function
```

Web applications receive their arguments in `WebApplication.Open(args() As String)`; desktop
programs can read the environment through `System.EnvironmentVariable`.

Related functions:

| Function | Description |
|----------|-------------|
| `Quit([code As Integer])` | Ends the program with an exit code (default 0). |
| `App.ExecutableFile` | The executable as a FolderItem. |
| `SpecialFolder.CurrentWorkingDirectory` | The working directory. |

Environment variables read by the runtime itself all start with `TSBNB_` (for example
`TSBNB_NO_GUI` for desktop programs and `TSBNB_WEB_PORT` for web programs, see the respective
chapters).

---

## Shell

Runs operating-system commands. On Linux and macOS the command is run by `/bin/sh -c`, on
Windows by `cmd /C`.

| Member | Signature | Description |
|--------|-----------|-------------|
| Execute | `Sub Execute(command As String, parameters As String = "")` | Runs `command` (with `parameters` appended, separated by a space). |
| Mode, ExecuteMode | `Property Mode As Integer` | `Shell.ModeSynchronous` (0, wait until the command ends), `ModeAsynchronous` (1, run in the background), `ModeInteractive` (2, background with input through `Write`). Also as enumeration `Shell.ExecuteModes`. |
| TimeOut | `Property TimeOut As Integer = -1` | Synchronous mode: maximum run time in milliseconds (-1 = no limit). A command still running then is ended; `ExitCode` is -1 and `Result` holds the output up to that point. |
| Result | `Computed Result As String` (read-only) | Output (standard output and error) of a synchronous command. |
| ExitCode, ErrorCode | `Computed ExitCode As Integer` (read-only) | Exit status of the command. |
| IsRunning | `Computed IsRunning As Boolean` (read-only) | An asynchronous command is still running. |
| ReadAll | `Function ReadAll() As String` | Output produced so far by an asynchronous command. |
| Write, WriteLine | `Sub Write(s As String)` | Sends input to an interactive command. |
| Close | `Sub Close()` | Ends a running command. |
| Arguments, Backend | `Property … As String` | Accepted for compatibility. |
| Poll | `Sub Poll()` | Asynchronous and interactive mode: checks for new output and the end of the command at once (raises `DataAvailable`/`Completed`) instead of waiting for the next 50 ms check. |
| DataAvailable | event | Asynchronous and interactive mode: new output is ready for `ReadAll`. The output is checked every 50 ms on the main thread (by a timer, so the program must be handling events). |
| Completed | event | Asynchronous and interactive mode: the command has ended and its whole output has arrived (raised once, after a last `DataAvailable` for remaining output). A process the command left in the background can keep the output open: then it comes two seconds after the end of the command; `IsRunning` is `True` until then. |
| ResultReturned | event | Declared for compatibility; not raised. |

```basic
// synchronous
Dim sh As New Shell
sh.TimeOut = 10000
sh.Execute("df -h /")
If sh.ExitCode = 0 Then Print sh.Result

// asynchronous, collecting output while it runs
Dim job As New Shell
job.Mode = Shell.ModeAsynchronous
job.Execute("ping -c 3 127.0.0.1")
Dim output As String
While job.IsRunning
  App.DoEvents(100)
  output = output + job.ReadAll
Wend
output = output + job.ReadAll
Print output
```

### Warning: Shell is direct access to the operating system

> **`Shell` hands its text unchecked to the command interpreter of the operating system
> (`/bin/sh`, `cmd`) and runs it with all rights of the program. Never fill the command or its
> parameters directly with data of users or other foreign sources.**

The command interpreter evaluates the whole text: `;`, `&`, `&&`, `|`, `` ` ``, `$( )`, `>`,
`%VAR%`, quotes. Text from input, a database, a file, the network or a web page put together
into a command is therefore run as a command of its own:

```basic
// DANGEROUS: the input becomes part of the command
sh.Execute("ping -c 3 " + AddressField.Text)
// input "127.0.0.1; rm -rf ~"  ->  the program deletes the user's files
```

`Shell` itself is not restricted: any command the program writes itself may be run. The rules
below are about one thing only – data that does not come from the program itself:

- Write commands as **constants**, with the **full path** of the program
  (`/usr/bin/ping`, `C:\Windows\System32\ping.exe`), not a name looked up in `PATH`.
- A value that has to come from outside is **checked against the exact form it may have** before
  it is used, and rejected otherwise – not "cleaned": an IP address only digits and dots, a
  number only digits, a file name only from a fixed list or chosen in a file dialog.
- Where the framework offers the function itself, use it instead of a command: files and folders
  (`FolderItem`), network (`URLConnection`, `TCPSocket`), printing, opening documents
  (`FolderItem.Launch`).
- In web programs every input comes from the network: a `Shell` command never contains a value of
  a web page.

```basic
// safe: fixed program, value checked against its exact form
Dim addr As String = AddressField.Text
Dim re As New RegEx
re.SearchPattern = "^[0-9]{1,3}(\.[0-9]{1,3}){3}$"
If re.Search(addr) = Nil Then
  MsgBox("not an IPv4 address")
  Return
End If
sh.Execute("/usr/bin/ping", "-c 3 " + addr)
```

---

## Sound

Plays sound files through the system's command-line players (`paplay`, `aplay` or `ffplay` on
Linux, `afplay` on macOS).

| Member | Signature | Description |
|--------|-----------|-------------|
| Open | `Shared Function Open(f As FolderItem) As Sound` | A sound for a file. |
| Play | `Sub Play()` | Plays once. |
| PlayLooping | `Sub PlayLooping()` | Plays repeatedly until `Stop`. |
| Stop | `Sub Stop()` | Stops playing. |
| IsPlaying | `Function IsPlaying() As Boolean` | Still playing. |
| Clone | `Function Clone() As Sound` | Another sound for the same file. |
| Volume, Pan | `Property … As Integer` | Stored; not applied by the players. |

```basic
Dim ding As Sound = Sound.Open(SpecialFolder.Resources.Child("ding.wav"))
ding.Play
```

A sound of the project (`Sound Ding = "Resources/ding.wav"` in the project file) is in the program and played by its
name: `Ding.Play`, `Ding.Stop`.

---

## Serial ports

`Serial` (and its newer form `SerialConnection`) talks to devices on a serial port: RS-232/RS-485
adapters, USB serial converters (`/dev/ttyUSB0`, `/dev/ttyACM0`), the UART of a Raspberry Pi
(`/dev/serial0`, `/dev/ttyAMA0`), `COM` ports on Windows, `/dev/cu.*` on macOS. Received data
arrives in the background; `DataAvailable` is raised on the main thread (in console programs
while the program waits in `App.DoEvents`, as with sockets).

```basic
Dim s As New MySerial            // a subclass with a DataAvailable handler
s.SerialPort = System.SerialPort(0)  // or: New SerialPort("/dev/ttyUSB0") / ("COM3")
s.Baud = Serial.Baud115200
s.Bits = Serial.Bits8
s.Parity = Serial.ParityNone
s.Stop = Serial.StopBits1
If Not s.Open Then
  MsgBox "cannot open: " + s.LastErrorMessage
  Return
End If
s.Write("status?" + EndOfLine.Windows)
```

```basic
// MySerial
Handles Sub DataAvailable()
  Buffer = Buffer + Me.ReadAll
End Sub
```

| Member | Description |
|--------|-------------|
| `SerialPort As SerialPort` | The port to open. `System.SerialPortCount` / `System.SerialPort(i)` list the computer's ports (`Name`, `Path`); `New SerialPort(path)` names one directly. |
| `Baud` | `Baud300` … `Baud230400` (constants 0 … 15), or any rate as a number, e.g. `250000` or `921600` (Linux, macOS, Windows). |
| `Bits` | `Bits5` … `Bits8` (default `Bits8`). |
| `Parity` | `ParityNone`, `ParityOdd`, `ParityEven`, `ParityMark`, `ParitySpace`. macOS has no mark/space parity in its drivers: it is sent as one more data bit that is always 1 or 0 (the same on the wire); with 8 data bits mark parity becomes a second stop bit, and space parity is not possible (`Open` fails). |
| `Stop` | `StopBits1`, `StopBits15`, `StopBits2`. |
| `CTS`, `DTR`, `XON` | Handshakes: RTS/CTS, DTR/DSR, XON/XOFF. Set before `Open`. DTR/DSR is done by the driver on Windows and macOS; on Linux the program does it: data is sent in pieces of 64 bytes, each only while the device signals DSR (an error after 30 s without DSR), and DTR is switched off while 16 KiB of received data have not been read. |
| `Open() As Boolean` | Opens the port exclusively with the settings above. `False`: see `LastErrorCode` / `LastErrorMessage`. |
| `Connect()` | Like `Open`, but raises an `IOException` (message and `ErrorNumber`). |
| `Close()`, `IsConnected` | Closes the port (also when the object is destroyed); whether it is open. |
| `Write(data)` | Sends the bytes (blocking until the driver took them). |
| `ReadAll`, `Read(count)`, `Lookahead`, `BytesAvailable` | The received bytes, as with sockets (optional `TextEncoding`). |
| `XmitWait()`, `Flush()` | Wait until everything written has left the port. |
| `Reset()` | Discards unsent and unread data. |
| `SetBreak()`, `ClearBreak()` | Break condition on the transmit line. |
| `DataTerminalReady`, `RequestToSend` | Output lines: read and set (also before `Open`; applied when opening). |
| `ClearToSend`, `DataSetReady`, `DataCarrierDetect`, `RingIndicator` | Input lines (read only). |
| `LineChangeNotification(lines…)` | `Serial`: the lines (`LineCTS`, `LineDCD`, `LineDSR`, `LineRI` …) whose changes raise `LineChanged` / `LineStateChanged(changedLines())`. |
| `LastErrorCode` | `NoError` (0), `PortNotFound` (100), `AccessDenied` (101, also: port in use), `InvalidSettings` (102), `IOError` (103, e.g. adapter unplugged), `PortNotOpen` (104). |

Events of `Serial`: `DataAvailable` (also `DataReceived`), `Error` (no parameter; see
`LastErrorCode`), `LineChanged`, `LineStateChanged(changedLines() As Integer)`.

`SerialConnection` has the same members and the events `DataReceived`,
`Error(e As RuntimeException)` (an `IOException`) and `LineStateChanged(changedLines() As Integer)`
for every line change. Its port is `Device As SerialDevice`; `SerialDevice.Count`,
`SerialDevice.LastIndex` and `SerialDevice.At(i)` list the ports. `StopBit` is the same as `Stop`.

### Example: request and answer by lines

Many devices answer a command with one line. Collect the received bytes and take whole lines
out of the buffer – a line can arrive in several pieces, and several lines in one piece:

```basic
// class DeviceSerial Inherits Serial
Property Pending As String

Handles Sub DataAvailable()
  Pending = Pending + Me.ReadAll(Encodings.ASCII)
  Dim p As Integer = InStr(Pending, EndOfLine.Windows)
  While p > 0
    Dim line As String = Left(Pending, p - 1)
    Pending = Mid(Pending, p + 2)
    HandleLine(line)
    p = InStr(Pending, EndOfLine.Windows)
  Wend
End Sub

Handles Sub Error()
  System.DebugLog("serial port: " + Me.LastErrorMessage)
End Sub

Sub HandleLine(line As String)
  // e.g. "T=21.5"
End Sub
```

```basic
Dim dev As New DeviceSerial
dev.SerialPort = New SerialPort("/dev/ttyUSB0")
dev.Baud = 115200                   // a number works as well as Serial.Baud115200
If dev.Open Then
  dev.Write("MEASURE?" + EndOfLine.Windows)
End If
```

Keep the object in a property (of the window, the app or the web session) as long as the port
is to stay open: when the last reference goes away, the port is closed.

### Choosing the port

```basic
For i As Integer = 0 To System.SerialPortCount - 1
  Dim p As SerialPort = System.SerialPort(i)
  PortMenu.AddRow(p.Name)           // "ttyUSB0", "ttyAMA0", "COM3", "usbserial-1420" …
  PortMenu.RowTag(PortMenu.ListCount - 1) = p
Next
```

USB adapters get their name when they are plugged in, and the number can change. On Linux the
stable names under `/dev/serial/by-id/` (e.g.
`/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A50285BI-if00-port0`) can be given to
`New SerialPort(path)`.

### Console, desktop and web programs

The events arrive on the main thread in every kind of program: in desktop and web programs from
the event loop, in console programs while the program waits in `App.DoEvents`.
Web programs: the port belongs to the application, not to a
session – open it in `App` (or a module) and hand the data to the sessions.

### Raspberry Pi

- The UART on the pin header (GPIO 14 TX, GPIO 15 RX) is `/dev/serial0`. Enable it with
  `raspi-config` → *Interface Options* → *Serial Port*: login shell **no**, serial hardware
  **yes** (otherwise the Linux console uses the port).
- On models with Bluetooth `/dev/serial0` is the mini UART, whose baud rate follows the CPU
  clock; for exact rates use `dtoverlay=disable-bt` (or `miniuart-bt`) in `config.txt`, so that
  the PL011 UART (`/dev/ttyAMA0`) is on the pins.
- The user that runs the program must be in the group `dialout`
  (`sudo usermod -aG dialout <user>`, then log in again).
- RS-485 transceivers whose direction is switched with RTS: set `RequestToSend = True` before
  `Write`, `XmitWait`, then `RequestToSend = False`.

Notes:

- Linux: the user needs access to the device (usually group `dialout`, on Fedora/Arch `uucp`).
  The port list contains the ttys with hardware behind them (built-in UARTs without a chip
  are left out).
- Windows: `COM10` and above are opened correctly (the `\\.\` prefix is added).
- An adapter that is unplugged while open raises `Error` with `IOError`; open it again after
  plugging it back in.
- Android and iOS: apps normally have no access to serial devices (`Open` returns `False`; listed
  ports cannot be opened). ESP32: the class raises `UnsupportedOperationException`; use the `UART` class there
  (see [embedded hardware](../embedded/hardware.md)).

---

## MouseCursor and System.Cursors

`System.Cursors` offers the standard cursors as properties: `StandardPointer`, `Wait`, `IBeam`,
`FingerPointer`, `HandOpen`, `HandClosed`, `ArrowAllDirections`, `ArrowNorthSouth`,
`ArrowEastWest`, `ArrowNorthwestSoutheast`, `ArrowNortheastSouthwest`, `ArrowNorth`,
`ArrowSouth`, `ArrowEast`, `ArrowWest`, `Copy`, `MagnifyLarger`, `MagnifySmaller`,
`SplitterNorthSouth`, `SplitterEastWest`, `Hidden`, `InvisibleCursor`. Each is one object:
`App.MouseCursor Is System.Cursors.Wait` tells whether the wait cursor is set.

Assign one to the `MouseCursor` property of the application, a window or a control (desktop):

```basic
App.MouseCursor = System.Cursors.Wait
DoLongWork
App.MouseCursor = Nil
```

`MouseCursor` objects can also be created from a picture:
`New MouseCursor(p As Picture, hotX As Integer, hotY As Integer)`.

---

## Assert

Checks for tests (`tsbneobasic test`, [cli.md](../cli.md#test-run-the-projects-tests)). Each
raises an `AssertionFailedException` (a `RuntimeException`) when it does not hold; the test then
fails with the message `<message>: expected …, got …`. The message is optional.

| Member | Fails when |
|---|---|
| `Assert.AreEqual(expected, actual [, message])` | the values differ: `Integer`, `Double`, `Boolean`, `String` (texts compared exactly: upper and lower case differ, unlike `=`) |
| `Assert.AreEqual(expected As Double, actual As Double, tolerance As Double [, message])` | `Abs(expected - actual) > tolerance` |
| `Assert.AreNotEqual(unexpected, actual [, message])` | the values are equal (`Integer`, `String`) |
| `Assert.IsTrue(condition [, message])`, `Assert.IsFalse(…)` | |
| `Assert.IsNil(o [, message])`, `Assert.IsNotNil(…)` | |
| `Assert.Fail([message])` | always (code a test must not reach) |

A project that brings its own `Assert` (a class or module of a unit test library) keeps it: an
item of the project with this name replaces the framework's module instead of clashing.

## LoginThrottle

Protection against guessing (brute force) for logins, PINs, card readers: after `MaxFailures`
failed attempts within `WindowSeconds` a key – a user name, an address, a card number – is
locked for `LockSeconds`; each further lock of the same key doubles the time, up to
`MaxLockSeconds`. A success resets the key. Times come from the monotonic clock: setting the
system time changes nothing. At most `MaxKeys` keys are remembered (a flood of new names does
not fill the memory; unlocked keys with old failures are forgotten first).

```basic
' a property of the App (one throttle for all sessions)
Property Logins As New LoginThrottle(5, 30)

Sub TryLogin(user As String, password As String)
  Dim key As String = user + "@" + Session.RemoteAddress
  If App.Logins.IsLocked(key) Then
    MessageLabel.Text = "Locked, try again in " + Str(Ceil(App.Logins.SecondsLeft(key))) + " s"
    Return
  End If
  If Users.Check(user, password) Then
    App.Logins.Succeeded(key)
    ...
  ElseIf App.Logins.Failed(key) Then
    MessageLabel.Text = "Too many attempts: locked for a while"
  End If
End Sub
```

| Member | Description |
|---|---|
| `Constructor()`, `Constructor(maxFailures As Integer, lockSeconds As Double)` | defaults: 5 failures, 30 s |
| `MaxFailures As Integer` (5), `WindowSeconds As Double` (900), `LockSeconds As Double` (30), `MaxLockSeconds As Double` (3600), `MaxKeys As Integer` (100000) | |
| `Function Failed(key) As Boolean` | counts a failed attempt; True if the key is locked now |
| `Sub Succeeded(key)`, `Sub Reset(key)` | the key starts afresh |
| `Function IsLocked(key) As Boolean`, `Function SecondsLeft(key) As Double`, `Function Failures(key) As Integer` | |
| `Function KeyCount() As Integer` | keys remembered |

## SecurityLog

A log whose later changes can be found: every line carries a hash over the previous line's hash
and its own content – HMAC-SHA256 with a key, SHA-256 without – so a changed, inserted or
deleted line breaks the chain from there on. Each line is on the disk (fsync) when `Write`
returns. Lines: number, time (UTC, ISO 8601), event, detail and hash, separated by tabs (tabs
and line breaks in the texts are written as `\t`, `\n`).

```basic
Dim log As New SecurityLog(SpecialFolder.ApplicationData.Child("door.log"), Keys.kLogKey)
log.Write("door opened", "door 3, card 0815")
...
If SecurityLog.Verify(f, Keys.kLogKey) <> 0 Then
  ' the log was changed from that line on
End If
```

| Member | Description |
|---|---|
| `Constructor(f As FolderItem, key As String = "")` | an existing log is continued |
| `Sub Write(eventName As String, detail As String = "")` | appends a line; `IOException` if it cannot be written |
| `Function Verify() As Integer`, `Shared Function Verify(f, key = "") As Integer` | 0: intact; else the number of the first line that does not fit (from 1); −1: cannot be read |
| `Function LastHash() As String` | the hash of the last line |

What it shows and what not: without a key, someone who can write the file can compute a new
chain; with a key (best an `@Secret` constant, or one kept outside the program) that is not
possible without the key. That lines were cut off at the end cannot be seen in the file itself:
keep `LastHash` somewhere else from time to time (another device, a server, a print-out) to
prove it. Several programs must not write the same file at the same time.

## Keychain

`Keychain` keeps passwords in the credential store of the system, encrypted and tied to the
user's login:

| System | Store |
|---|---|
| macOS, iOS | the keychain (generic passwords) |
| Windows | Credential Manager (generic credentials, target `ServiceName/AccountName`) |
| Linux | the Secret Service of the desktop (GNOME Keyring, KWallet …) through libsecret |
| Android, ESP32 | none: every operation raises `KeychainException` with -25291 |

```basic
Dim item As New KeychainItem
item.ServiceName = "MyApp"
item.AccountName = "anna@example.com"
item.Label = "MyApp mail login"
Try
  Dim pw As String = System.Keychain.FindPassword(item)
Catch e As KeychainException
  If e.ErrorNumber = -25300 Then System.Keychain.AddPassword(item, newPassword)
End Try
```

An item is identified by `ServiceName` and `AccountName`. `Label`, `Comment` and
`Description` are stored with a new item where the store has room for them (macOS all three;
Windows the comment or else the description; Linux the label).

| Member | Description |
|---|---|
| `System.Keychain`, `New Keychain`, `New Keychain(0)` | The user's credential store. `System.KeychainCount` is 1. |
| `AddPassword(item, password)` | Adds an item; -25299 if it exists already. |
| `FindPassword(item) As String` | The password; -25300 if there is none. |
| `KeychainItem.ChangePassword(newPassword)` | Replaces the password of an existing item. |
| `KeychainItem.Delete` | Removes the item. |
| `Lock`, `Unlock` | Nothing to do: the system unlocks the store when it is used (it may ask the user); `Unlock` returns `True`. |

Errors raise `KeychainException`; `ErrorNumber` has the same codes on every system: -25300
not found, -25299 already there, -25291 no credential store available (e.g. no Secret
Service running on Linux), -25293 access refused. On Linux the password is text (a `Chr(0)`
in it is dropped).

---

## OLE automation (Windows)

`OLEObject` controls other programs and components through COM automation (late bound, as
in VBScript): unknown members are looked up at run time.

```basic
Dim excel As New OLEObject("Excel.Application", True)   ' True: a new instance
excel.Visible = True
Dim book As OLEObject = excel.Workbooks.Add
book.ActiveSheet.Range("A1").Value = "Total"
Dim count As Integer = excel.Workbooks.Count
Dim name As String = book.Value("Name")
```

* `New OLEObject(progID[, newInstance])` creates the object (`"Scripting.Dictionary"`,
  `"Word.Application"`, a class ID in braces …). Without `newInstance` (or `False`) a running
  instance of the program is used if there is one.
* `obj.Name(args…)` calls a method or reads a property and returns an `OLEObject`; assigned to
  a `String`, `Integer`, `Double`, `Boolean` or `Date`, or with `.StringValue`,
  `.IntegerValue` … it gives the plain value. `obj.Name = value` sets a property (an object
  value is set by reference if the property wants that).
* `Value(name[, args…])` returns a `Variant` (objects as `OLEObject`, dates as `Date`);
  `Value(name[, index]) = v` sets a (indexed) property.
* `Invoke(name, args…)` calls a method; `Invoke(name, params() As OLEParameter)` passes
  parameters in the order of their `Position`, converted to `Type` (`ParamType…`) and, with
  `PassByRef`, by reference (their `Value` holds the result afterwards).
* `TypeName` is the class name from the object's type information, `Handle` the `IDispatch`
  pointer.
* Values: Integer, Double, Currency, Boolean, String, Date, `Color` (as an OLE colour,
  `&h00BBGGRR`), Nil (empty), and OLE objects; numbers of other COM types come back as the
  nearest type, `DECIMAL` as text. Arrays (`SAFEARRAY`) are not converted (Nil).
* Errors raise `OLEException`: `Message` has the error description of the component,
  `ErrorNumber` the HRESULT.

`ExcelApplication`, `WordApplication` and `PowerPointApplication` start a new instance of the
Office program; their members are late bound like those of `OLEObject` (`excel.Workbooks.Add`,
`word.Documents.Open(path)` …), and module `Office` has the usual constants. For ActiveX
controls in a window see [OLEContainer](desktop.md#olecontainer).

On other systems creating an `OLEObject` raises `OLEException`.

---

## Game controllers

`GameInputManager` finds the joysticks and game pads connected to the computer (Linux:
the input devices with joystick or pad buttons, which the system makes accessible to the
logged-in user; Windows: the joystick API, which includes XInput pads; macOS: HID joysticks,
pads and multi-axis controllers).

```basic
Dim m As New GameInputManager
For i As Integer = 0 To m.DeviceCount - 1
  Dim pad As GameInputDevice = m.Device(i)
  pad.Poll
  For j As Integer = 0 To pad.ElementCount - 1
    Dim e As GameInputElement = pad.Element(j)
    Print pad.Name + ": " + e.Name + " = " + Str(e.Value)
  Next
Next
```

| Class | Members |
|---|---|
| `GameInputManager` | `DeviceCount`, `Device(i)` / `DeviceAt(i)`, `Update` (looks for devices again) |
| `GameInputDevice` | `Name`, `Manufacturer`, `Connected` (`False` once unplugged), `ElementCount`, `Element(i)` / `ElementAt(i)`, `Poll` (reads the current values into the elements), `StartListening` / `StopListening` |
| `GameInputElement` | `Name` (`X`, `Y`, `Rz`, `Hat 0 X`, `A`, `Start`, `Button 3` …), `Type` (1 axis or hat, 2 button), `MinimumValue`, `MaximumValue`, `Value`, `Cookie` |

Values are those of the device (an axis e.g. -32768 … 32767, a button 0 or 1); call `Poll`
regularly, e.g. from a `Timer`. Android, iOS and ESP32 have no devices.

---

## Scripts

`XojoScript` runs code given as text at run time, e.g. formulas or rules that users of the
program write. The script is written in the same language as the program, parsed with the
compiler's own parser and run by an interpreter in the runtime; `IsSupported` returns `True`
on every platform.

```vb
Dim s As New MyScript            ' a subclass of XojoScript with the events
s.Context = settings             ' the script reads and calls its members
s.Source = "Print Str(Limit * 2)" + EndOfLine + "Limit = Limit + 1"
s.Run
```

| Member | Meaning |
|---|---|
| `Source` | The script |
| `Context` | An object of the program: the script uses its public properties and methods by name, as if they were its own (`Limit = Limit + 1`, `Log("text")`) |
| `Precompile` | Checks the syntax and prepares the script; `False` after a compile error. `Run` does it when `Source` changed |
| `Run` | Runs the script. Afterwards `State` is `Complete`, or `Aborted` after an error |
| `Reset` | Forgets the compiled script; `State` becomes `Ready` |
| `State` | `Ready`, `Running`, `Complete`, `Aborted` |
| Event `Print(msg)` | The script called `Print` |
| Event `Input(prompt) As String` | The script called `Input`; the result is what it gets |
| Event `CompilerError(location, error, errorInfo) As Boolean` | A syntax error, an undefined identifier or a `Declare`: `location.Line` / `Column` / `Character`, `errorInfo.Value("Message")` |
| Event `RuntimeError(error)` | An exception that the script did not catch ended it |

What a script can contain:

- `Dim` / `Var` (also without type), `Const`, the types `Integer` (and the sized integer types), `Double`, `Currency`, `String`, `Boolean`, `Color`, `Variant`, `Object` and one-dimensional arrays (`Append`/`Add`, `Insert`, `Remove`, `Pop`, `IndexOf`, `Sort`, `Ubound`, `Count`, `Redim`)
- expressions with all operators, `If(…)`, `IsA`, `Is`, `New`
- `If`, `Select Case`, `For`/`Next`, `For Each`, `While`, `Do`/`Loop`, `Exit`, `Continue`, `Try`/`Catch`/`Finally`, `Raise`
- its own `Sub`s and `Function`s (overloads, optional parameters, `ByRef`, `ParamArray`, recursion) and `Class`es (properties, constants, methods, `Constructor`, `Inherits` another class of the script, `Super`)
- the string, math and conversion functions (`Len`, `Left`, `Mid`, `InStr`, `Replace`(All), `Split`, `Join`, `NthField`, `CountFields`, `Trim`, `Uppercase`, `Str`, `Format`, `Val`, `Chr`, `Asc`, `Hex`, `Abs`, `Sqrt`, `Round`, `Min`, `Max`, `Rnd`, …), also as methods (`s.Uppercase`, `s.Len`)
- the exception classes of the framework (`Raise New RuntimeException("message", 42)`, `Catch e As OutOfBoundsException`)

A script does not reach the rest of the program, the files or the system: only the
`Context`, and through it the objects its properties and methods return. It cannot use
`Declare`, modules, interfaces, structures, `GoTo` or `AddHandler`. A member of the
`Context` takes precedence over a built-in function of the same name. Methods of the
`Context` with `ByRef`, `ParamArray`, array or structure parameters cannot be called from a
script.

Inside a subclass of `XojoScript`, `Print` names the class's own event: write program output
there with `StdOut.WriteLine` (console) or into a control.

---

## Compatibility-only classes

The following classes exist so that existing projects compile. They do not provide their
function in tsbNeoBasic.

| Classes | Behaviour |
|---------|-----------|
| `Report`, `RBReportDocument`, interface `DataSet` | The report layout engine is not available; reports run without output. |

For hardware access (USB devices …) or system services not covered by the framework,
use [Declares](declares.md) to call the operating system or a native library, or run a helper
program with `Shell`.
