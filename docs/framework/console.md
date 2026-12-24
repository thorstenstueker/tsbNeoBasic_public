# Console programs

A console program has no user interface of its own; it reads from the standard input and
writes to the standard output. Console programs run on every target, including small ARM
boards without a display.

* [ConsoleApplication](#consoleapplication)
* [ServiceApplication](#serviceapplication)
* [Output: Print, StdOut, StdErr](#output-print-stdout-stderr)
* [Input: Input, StdIn](#input-input-stdin)
* [The event loop in console programs](#the-event-loop-in-console-programs)
* [Example](#example)

---

## ConsoleApplication

The application class of a console project inherits from `ConsoleApplication`.

| Member | Signature | Description |
|--------|-----------|-------------|
| Run | `Event Run(args() As String) As Integer` | The program. `args(0)` is the program path, the following elements are the command line arguments. The return value is the exit code of the process. |

The members common to all application classes (`UnhandledException`, `Close`, `DoEvents`,
version information, …) are listed in [core.md](core.md#the-application-object).

An exception that is not handled in `Run` (and not handled by `UnhandledException`) ends the
program with exit code 1 after printing the exception to the standard error output.

`MsgBox` in a console program writes the message as a line to the standard output and
returns 1 (OK) without waiting; button set and title are ignored. For error messages write to
`StdErr` instead.

---

## ServiceApplication

A `ServiceApplication` is a console application intended to run as a background service
(daemon). It runs exactly like a `ConsoleApplication`: start it from the service manager of
the operating system (for example a systemd unit on Linux).

| Member | Signature | Description |
|--------|-----------|-------------|
| Daemonize | `Function Daemonize() As Boolean` | Returns `True`; the process stays in the foreground, as service managers expect. |
| Pause, Resume, Stop | `Event Pause()`, `Event Resume()`, `Event Stop(shuttingDown As Boolean)` | Declared for compatibility; not raised by the runtime. Use the `Close` event for clean-up. |

---

## Output: Print, StdOut, StdErr

| Statement | Description |
|-----------|-------------|
| `Print(s)` / `Print s` | Writes `s` and a line break to the standard output. Without argument: an empty line. |
| `StdOut.Write(s)` | Writes `s` without a line break. |
| `StdOut.WriteLine(s)` | Same as `Print`. |
| `StdOut.Flush` | Forces buffered output out (useful before long operations, or for prompts). |
| `StdErr.Write(s)` | Writes to the standard error output. |
| `StdErr.WriteLine(s)` | Writes with a line break. |
| `System.DebugLog(s)` | Writes a line to the standard error output. |

Standard output is buffered; it is flushed automatically when the program reads input, ends,
or reports an exception.

---

## Input: Input, StdIn

| Function | Description |
|----------|-------------|
| `Input` | Reads one line from the standard input (without the line ending). Pending output is flushed first. |
| `StdIn.ReadLine` | Same as `Input`. |
| `StdIn.EOF` | `True` when the standard input has no more data (end of file or closed pipe). |

While a program waits for input, its threads continue to run.

```basic
// filter: number every line of the input
Var n As Integer
While Not StdIn.EOF
  Var line As String = StdIn.ReadLine
  n = n + 1
  Print Format(n, "0000") + "  " + line
Wend
```

---

## The event loop in console programs

Timers, sockets, URLConnection requests and thread user-interface updates deliver their events
only while the program processes events. In a console program that happens in
`App.DoEvents(ms)`, which waits up to `ms` milliseconds for events and handles them. A typical
pattern is a loop that runs until the work is done:

```basic
While Not finished
  App.DoEvents(50)
Wend
```

`App.SleepCurrentThread(ms)` (or the global `SleepCurrentThread`) pauses without handling
events.

---

## Example

A small interactive unit converter:

```basic
Handles Function Run(args() As String) As Integer
  Print "Celsius to Fahrenheit. Empty line ends."
  Do
    StdOut.Write("> ")
    Var s As String = Input
    If s.Trim = "" Or StdIn.EOF Then Exit
    If Not IsNumeric(s) Then
      StdErr.WriteLine("not a number: " + s)
      Continue
    End If
    Var c As Double = Val(s)
    Print Format(c, "-0.0") + " °C = " + Format(c * 9 / 5 + 32, "-0.0") + " °F"
  Loop
  Return 0
End Function
```
