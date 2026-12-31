# tsbNeoBasic language reference

This part of the documentation describes the **language** that tsbNeoBasic compiles: its
syntax, its types, its statements and its object model. The classes, modules and global
objects that come with the compiler (Dictionary, FolderItem, sockets, controls, …) are
described in the [framework reference](../framework/README.md).

tsbNeoBasic implements an object-oriented BASIC dialect compatible with API 1 and Web 1. Existing
"API 1" and "Web 1" text projects compile unchanged in most cases; where the compiler behaves
differently from what programmers of those projects may expect, the pages below say so in a
**Differences** or **Notes** section.

## Contents

| Page | Topic |
|------|-------|
| [program-structure.md](program-structure.md) | Projects, items, members, the entry point, the two source formats |
| [lexical.md](lexical.md) | Comments, line continuation, identifiers, literals, keywords |
| [types.md](types.md) | Built-in types, conversions, Variant, value and reference types |
| [variables.md](variables.md) | `Dim`/`Var`, `Static`, `Const`, scope, default values, `As New` |
| [units.md](units.md) | Units of measure: `Double In mg`, checked dimensions, conversions, `In` |
| [operators.md](operators.md) | Arithmetic, comparison, Boolean and bitwise operators, `IsA`, `Is`, `If()`, `CType`, precedence |
| [control-flow.md](control-flow.md) | `If`, `Select Case`, `For`, `For Each`, `While`, `Do`, `Exit`, `Continue`, `Return` |
| [procedures.md](procedures.md) | `Sub` and `Function`, parameters, `ByRef`, `Optional`, `ParamArray`, `Assigns`, `Extends`, overloading |
| [arrays.md](arrays.md) | Array declaration, `Redim`, array methods, multi-dimensional arrays, `Array()` |
| [strings.md](strings.md) | String functions and string methods, comparison rules, encodings |
| [classes.md](classes.md) | Classes, properties, computed properties, constructors, destructors, inheritance, `Shared`, object lifetime |
| [interfaces.md](interfaces.md) | Interfaces, `Implements`, interface inheritance, iteration with `Iterable` |
| [modules.md](modules.md) | Modules, global and protected members, module properties, nested classes |
| [enums-structures.md](enums-structures.md) | Enumerations and structures |
| [delegates-events.md](delegates-events.md) | Delegates, `AddressOf`, event definitions, `RaiseEvent`, `AddHandler` |
| [exceptions.md](exceptions.md) | `Try`/`Catch`/`Finally`, `Raise`, method-level `Exception` blocks, built-in exception classes, unhandled exceptions |
| [operator-overloading.md](operator-overloading.md) | `Operator_Add` and friends, `Operator_Compare`, `Operator_Convert`, `Operator_Subscript`, `Operator_Lookup` |
| [preprocessor.md](preprocessor.md) | `#If`/`#ElseIf`/`#Else`/`#EndIf`, target constants, `#Pragma` |
| [declares.md](declares.md) | Calling native libraries with `Declare`, `Soft Declare`, `Ptr` |
| [threads-timers.md](threads-timers.md) | How threads interact with the language (short overview) |

## Conventions used in this reference

* Code is shown in `basic` blocks. Keywords are written with an initial capital letter, but
  the language is not case-sensitive: `dim`, `Dim` and `DIM` are the same word.
* In syntax summaries, `[ … ]` marks an optional part, `…` a repetition and `|` a choice.
  *Italic* words are placeholders.
* Most examples are statements that you can paste into a method body, for example into the
  `Run` event of a console application. Whole classes and modules are shown in the
  tsbNeoBasic item format (`.tsbnb` files, see [program-structure.md](program-structure.md)).
* `Print` writes a line to standard output in console applications and is used throughout the
  examples to show results. The expected output is shown in a comment.
* Several names often do the same, because existing projects use them. The examples keep to one:
  `Dim` (not `Var`), `Append` (not `Add` or `AddRow`) and `Ubound` (not `LastIndex`) for arrays,
  `MsgBox` (not `MessageBox`), `Str` and `Val` for numbers as text. The other names are listed in the
  tables and work equally well.

## A first look

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    Dim names() As String = Array("Lena", "Omar", "Ida")
    names.Sort
    For Each n As String In names
      Print "Hello, " + n
    Next
    Return 0      ' becomes the exit code of the program
  End Function
End Class
```
