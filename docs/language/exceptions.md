# Exceptions

Run-time errors are reported as **exceptions**: objects of class `RuntimeException` or one of its
subclasses. An exception travels up the call chain until a `Try … Catch` block or a method-level
`Exception` block handles it. If nothing handles it, the application's `UnhandledException`
event gets a last chance.

## Try … Catch … Finally

```
Try
  statements
[Catch [variable] [As ExceptionClass]
  statements]…
[Finally
  statements]
End Try
```

```basic
Try
  Dim f As FolderItem = SpecialFolder.Documents.Child("notes.txt")
  Dim t As TextInputStream = TextInputStream.Open(f)
  Print t.ReadAll
  t.Close
Catch e As NilObjectException
  Print "no documents folder"
Catch e As IOException
  Print "cannot read: " + e.Message
Finally
  Print "done trying"
End Try
```

Rules:

* The `Catch` arms are checked from top to bottom. An arm matches when the exception is an
  instance of its class **or a subclass**; the first matching arm runs. Put specific classes
  before general ones.
* `Catch e` without a class catches every exception; `e` is then typed `RuntimeException`.
  A bare `Catch` (no variable, no class) also catches everything.
* An exception that no arm matches continues upwards (after the `Finally` block has run).
* The `Finally` block runs after the `Try` block completes, after a `Catch` arm,
  when an exception that no arm matches leaves the block, and when the block is left with `Return`, `Exit` or
  `Continue`. **Exception:** up to 27.2.0 it does **not** run when the `Catch` arm itself raises an exception, see
  [below](#finally-when-the-catch-arm-raises).
* A `Try` block may have only `Finally` and no `Catch`.
* Variables declared in the `Try` block remain visible in the `Catch` and `Finally` blocks.
* `Try` blocks can be nested.

```basic
Function ReadPort(text As String) As Integer
  Try
    Return Parse(text)
  Finally
    Print "parsed " + text        ' also runs on the Return above
  End Try
End Function
```

### Finally when the Catch arm raises

If a `Catch` arm passes the exception on with `Raise`, or something it calls raises one, the `Finally` block of the
same `Try` is skipped (up to 27.2.0):

```basic
Try
  PumpOn
  Measure                     // raises an exception
Catch e As RuntimeException
  WriteLog(e.Message)
  Raise e                     // passed on
Finally
  PumpOff                     // does NOT run
End Try
```

Code that must run in every case (close a file, switch off an output) goes into an outer `Try` without a `Catch`:

```basic
Try
  Try
    PumpOn
    Measure
  Catch e As RuntimeException
    WriteLog(e.Message)
    Raise e
  End Try
Finally
  PumpOff                     // always runs
End Try
```

## Raise

```
Raise exceptionObject
```

`Raise` throws an exception. The operand must be an object of `RuntimeException` or a subclass.

```basic
Sub Withdraw(amount As Integer)
  If amount <= 0 Then
    Raise New InvalidArgumentException("amount must be positive")
  End If
  If amount > mBalance Then
    Dim e As New RuntimeException
    e.Message = "insufficient funds"
    e.ErrorNumber = 402
    Raise e
  End If
  mBalance = mBalance - amount
End Sub
```

Inside a `Catch` arm, `Raise e` passes the caught exception on (after doing local clean-up or
logging):

```basic
Try
  SaveAll
Catch e As IOException
  System.DebugLog("save failed: " + e.Message)
  Raise e
End Try
```

## Exception objects

`RuntimeException` provides:

| Member | Meaning |
|--------|---------|
| `Message As String` | description of the error |
| `ErrorNumber As Integer` | numeric code (0 if not set) |
| `Reason As String` | the same as `Message` (readable and writable) |
| `Stack() As String()` | the methods the exception passed through, innermost first (`"Parser.ReadToken"`, …) |
| `Constructor()` | an empty exception |
| `Constructor(message As String, errorNumber As Integer = 0)` | an exception with a message |

```basic
Try
  Raise New RuntimeException("connection lost", 104)
Catch e As RuntimeException
  Print e.Message + " (" + Str(e.ErrorNumber) + ")"
  Print Join(e.Stack, " < ")
End Try
```

## Exceptions in constructors

When a constructor raises an exception (or a property initializer or an argument of `New`
does), `New` gives no object: the exception goes to the caller, and the half-built object is
released – its `Destructor` runs, with the properties set so far.

```basic
Try
  Dim j As New JSONItem("{broken")   // raises a JSONException
Catch e As JSONException
  Print "not JSON: " + e.Message
End Try
```

## Defining your own exceptions

Subclass `RuntimeException` (or a more specific built-in class). The constructors of
`RuntimeException` are inherited when the subclass declares none.

```basic
Class ParseError Inherits RuntimeException
  Property Line As Integer

  Sub Constructor(msg As String, line As Integer)
    Super.Constructor(msg, 100 + line)
    Self.Line = line
  End Sub
End Class
```

```basic
Try
  Raise New ParseError("unexpected token", 12)
Catch e As ParseError
  Print e.Message + " at line " + Str(e.Line)      ' unexpected token at line 12
End Try
```

## Method-level Exception blocks

A method can end with handlers that cover its whole body. They are written before `End Sub` /
`End Function` with the keyword `Exception` instead of `Catch`, optionally followed by a
`Finally` block:

```
Sub Name()
  statements
Exception [variable As ExceptionClass]
  statements
[Exception …]
[Finally
  statements]
End Sub
```

```basic
Function SafeRatio(a As Integer, b As Integer) As Double
  If b = 0 Then Raise New InvalidArgumentException("b is zero")
  Return a / b
Exception err As InvalidArgumentException
  Print "warning: " + err.Message
  Return 0
Finally
  Print "SafeRatio finished"
End Function
```

This is the same as wrapping the body in a `Try` block; local variables of the body are visible
in the handlers.

## Built-in exception classes

Raised by the language and the core runtime:

| Class | Typical cause |
|-------|---------------|
| `NilObjectException` | using a member of a `Nil` object reference; invoking a `Nil` delegate |
| `OutOfBoundsException` | array index outside `0 … Ubound`; `Pop` on an empty array; `SortWith` with arrays of different size |
| `IllegalCastException` | `ClassName(obj)` / `CType` when the object is not of that class |
| `TypeMismatchException` | a `Variant` that holds no object used as an object |
| `KeyNotFoundException` | `Dictionary.Value(key)` for a missing key |
| `FunctionNotFoundException` | a `Declare`d function or its library cannot be found |
| `InvalidArgumentException` | invalid argument to a framework method |
| `UnsupportedOperationException` | an operation the object does not support |
| `IOException` | file and stream errors |
| `OutOfMemoryException`, `UnsupportedFormatException`, `PlatformNotSupportedException`, `EndException`, `StackOverflowException` | defined for compatibility and used by parts of the framework |

The framework adds more (for example `DatabaseException`, `JSONException`, `RegExException`,
`XmlException`, `IteratorException`, `ThreadEndException`); see the
[framework reference](../framework/core.md).

Messages of built-in exceptions name the problem, for example
`index 3 is out of bounds (Ubound = -1)` or `cannot cast Vehicle to Bicycle`. A
`NilObjectException` raised by the runtime has an empty message.

### Errors that do not raise exceptions

* Integer overflow wraps around.
* Integer division and `Mod` by zero return 0; floating-point division by zero gives `INF` or
  `NaN`.
* Exhausting the stack (endless recursion) ends the program with an "unhandled
  StackOverflowException" report on the standard error output and exit code 1. It cannot be
  caught, and `UnhandledException` is not raised (see
  [procedures.md](procedures.md#recursion)).

## Unhandled exceptions

An exception that leaves the outermost method (for example the `Run` event of a console
application, or an event handler of a desktop window) raises the `UnhandledException` event of
the application class:

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    Dim values() As Integer
    Print Str(values(0))          ' OutOfBoundsException
    Return 0
  End Function

  Handles Function UnhandledException(error As RuntimeException) As Boolean
    Print "fatal: " + error.Message
    Return True                   ' True: handled, no default report
  End Function
End Class
```

* If the handler returns `False` (or there is no handler), the runtime prints a report such as
  `An exception of class OutOfBoundsException was not handled: …` with the method chain to
  standard error.
* In a console application the `Run` event has been abandoned at that point, so the program
  ends with **exit code 1** in either case.
* In desktop and web applications, the event handler that raised the exception is abandoned,
  `UnhandledException` runs (for web applications the session's handler is asked first), and
  the event loop then continues with the next event.
