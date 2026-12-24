# Program structure

A tsbNeoBasic program is a **project**: a set of *items*. Every item is a class, a module, an
interface, or one of the special class kinds a designer edits (windows, web pages, menu bars).
There is no free-standing code outside of items: every statement lives inside a method,
an event handler or a property accessor of some item.

## Items and members

| Item kind | Contains | See |
|-----------|----------|-----|
| Class | properties, computed properties, methods, constructors, destructor, event definitions, event handlers, constants, enumerations, structures, delegates | [classes.md](classes.md) |
| Module | properties (global variables), methods, constants, enumerations, structures, delegates, nested classes | [modules.md](modules.md) |
| Interface | method signatures only | [interfaces.md](interfaces.md) |
| Window / WebPage / container | a class with a designed layout; its controls are properties and their event handlers are members of the window | [framework: desktop](../framework/desktop.md), [framework: web](../framework/web.md) |

Members are the building blocks inside an item:

* **Property** – a variable that belongs to an object (or to a module / to the class as a whole
  when it is `Shared`).
* **Computed property** – a property implemented by a `Get` and/or a `Set` block.
* **Method** – a `Sub` (no result) or a `Function` (returns a value).
* **Event definition** – declares an event that subclasses or handlers may implement.
* **Event handler** – the implementation of an event that a superclass defines.
* **Constant**, **enumeration**, **structure**, **delegate**, **external method** (`Declare`).

## The two source formats

The compiler reads two equivalent formats. They describe the same items and members; only
the file layout differs.

* **API 1 / Web 1 text projects** (`.xojo_project` with one `.xojo_code`, `.xojo_window`, … file
  per item). Members are wrapped in tag lines such as `#tag Method, Flags = &h0` …
  `#tag EndMethod`. The IDE that created such a project normally manages these lines; the
  method bodies inside them are ordinary code as described in this reference.
* **tsbNeoBasic projects** (a `.tsbnbproj` file plus one `.tsbnb` file per item). This is a
  plain, readable text format meant to be written by hand. All complete examples in this
  reference use it.

A `.tsbnb` item file looks like this:

```basic
Class Invoice Inherits Document Implements Printable
  Property Number As Integer
  Private Property mLines() As String
  Property Shared NextNumber As Integer = 1000

  Const kCurrency As String = "EUR"

  Computed LineCount As Integer
    Get
      Return mLines.Ubound + 1
    End Get
  End Computed

  Event Printed(pages As Integer)

  Sub Constructor()
    Number = NextNumber
    NextNumber = NextNumber + 1
  End Sub

  Sub AddLine(text As String)
    mLines.Append text
  End Sub

  Handles Sub Opened()          ' handler for an event defined by Document
    Print "invoice " + Str(Number) + " opened"
  End Sub
End Class
```

Rules of the item format:

* The first non-comment line starts the item: `Class`, `Module`, `Interface`, `Window`,
  `WebPage` or `MenuBar`, followed by the name and, for classes, optional
  `Inherits Parent` and `Implements I1, I2`. A scope word (`Protected`, `Private`, `Public`,
  `Global`) may precede it. The item ends with `End Class`, `End Module`, … .
* Each member starts on its own line: `Property`, `Computed … End Computed`, `Const`,
  `Event`, `Delegate`, `Declare`/`Soft Declare`, `Sub … End Sub`, `Function … End Function`,
  `Handles Sub|Function … End Sub|End Function`, `Enum … End Enum`,
  `Structure … End Structure`, `Note … End Note`.
* `Private`, `Protected`, `Public` or `Global` may precede a member. A shared property is
  written `Property Shared Name As Type` (or `Shared Property Name As Type`; likewise
  `Shared Computed …`); a shared method `Shared Sub …` / `Shared Function …`.
* A module may contain nested `Class`, `Module` or `Interface` blocks.
* Lines starting with `@Name value` attach an attribute to the next member.
* One item per file.

See [project-format.md](../project-format.md) for the project file and for windows, pages and
resources.

## The entry point

Every project has exactly one application class, conventionally named `App`. Its superclass
determines the kind of program:

| Superclass | Program kind | Entry point |
|------------|--------------|-------------|
| `ConsoleApplication` | console program | the `Run` event; its return value becomes the process exit code |
| `Application` | desktop program | the `Open`/`Opening` event, then the event loop |
| `WebApplication` | web application | sessions and pages, see the web framework |

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    If args.Ubound < 1 Then
      Print "usage: greet <name>"
      Return 2
    End If
    Print "Hello, " + args(1)
    Return 0
  End Function
End Class
```

`args(0)` is the program path; the command-line arguments follow from index 1.

An exception that is not caught anywhere reaches the `UnhandledException` event of the
application class; see [exceptions.md](exceptions.md#unhandled-exceptions).

## Statements and lines

* One statement per line. There is no statement separator; a colon is the `Pair` operator
  (see [operators.md](operators.md#the-pair-operator)).
* A line ending in `_` continues on the next line (see [lexical.md](lexical.md#line-continuation)).
* The single-line `If … Then … [Else …]` form is the only way to put two statements on one line
  (see [control-flow.md](control-flow.md#single-line-if)).
