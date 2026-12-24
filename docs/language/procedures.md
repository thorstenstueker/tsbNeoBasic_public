# Methods: Sub and Function

A **method** is a named block of statements. A `Sub` performs an action; a `Function` also
returns a value. Methods are members of a class, a module or a window; there are no free
functions outside of items and no methods nested inside other methods.

## Declaring methods

```
[Private | Protected | Public | Global] [Shared] Sub Name ( [parameters] )
  statements
End Sub

[Private | Protected | Public | Global] [Shared] Function Name ( [parameters] ) As Type
  statements
End Function
```

```basic
Sub Greet(person As String)
  Print "Hello, " + person
End Sub

Function Area(width As Double, height As Double) As Double
  Return width * height
End Function

Function Primes(limit As Integer) As Integer()   ' a function may return an array
  Dim found() As Integer
  For n As Integer = 2 To limit
    Dim isPrime As Boolean = True
    For d As Integer = 2 To n - 1
      If n Mod d = 0 Then
        isPrime = False
        Exit For
      End If
    Next
    If isPrime Then found.Append n
  Next
  Return found
End Function
```

The parentheses of an empty parameter list may be omitted in the declaration.

`Shared` makes a method of a class callable without an instance
([classes.md](classes.md#shared-members)). Access modifiers are discussed in
[classes.md](classes.md#visibility) and [modules.md](modules.md#visibility-of-module-members).
An `Attributes( … )` clause in front of the declaration is accepted and ignored.

## Calling methods

Arguments can be written with or without parentheses when the call is a statement of its own:

```basic
Greet("Ana")
Greet "Ana"
Resize 800, 600
Resize(800, 600)
```

When a call is part of an expression, parentheses are required around the arguments. A
method without parameters is called by its name alone, with or without `()`:

```basic
Dim a As Double = Area(3, 4)
Dim now As Double = Microseconds
Dim n As Integer = names.Ubound()
```

A `Function` can be called as a statement; its result is then discarded. `Call` makes this
explicit:

```basic
Call db.Connect           ' ignore the success flag
Twice(4)                  ' also allowed
```

If a property and a method share a name, a use **with** arguments calls the method, a use
without arguments reads the property.

## Returning values

`Return value` ends the function and delivers its result, converted to the declared return
type. A function that reaches `End Function` without `Return` (or leaves with `Exit Function`)
returns the default value of its type: `0`, `""`, `False`, `Nil` or an empty array.

## Parameters

```
[ByVal | ByRef] [Optional] [ParamArray] [Assigns] [Extends] name [()] As Type [= default]
```

### ByVal (default)

Arguments are passed **by value**: the method receives a copy of the value and assignments to
the parameter do not affect the caller. For objects and arrays the *reference* is copied, so the
method can still change the object or the array contents:

```basic
Sub Fill(values() As Integer)
  values(0) = 99          ' visible to the caller: the array itself is shared
  values = Array(1, 2)    ' not visible: only the local reference changes
End Sub
```

### ByRef

A `ByRef` parameter is an alias of the caller's variable; assignments inside the method change
it.

```basic
Sub Swap(ByRef a As Integer, ByRef b As Integer)
  Dim t As Integer = a
  a = b
  b = t
End Sub

Dim x As Integer = 1
Dim y As Integer = 2
Swap(x, y)              ' x = 2, y = 1
```

Rules for `ByRef` arguments:

* the argument must be a storage location: a local variable, a property, a module property or
  an array element;
* its type must match the parameter type exactly (for objects a subclass is also accepted);
  an `Int32` variable cannot be passed to a `ByRef … As Integer` parameter.

### Optional parameters and default values

A parameter with `= default` may be left out by the caller. `Optional` without a default value
uses the default value of the type (`0`, `""`, `False`, `Nil`).

```basic
Function Repeat(text As String, count As Integer = 2, separator As String = " ") As String
  Dim parts() As String
  For i As Integer = 1 To count
    parts.Append text
  Next
  Return Join(parts, separator)
End Function

Print Repeat("ha")              ' ha ha
Print Repeat("ha", 3)           ' ha ha ha
Print Repeat("ha", 3, "-")      ' ha-ha-ha

Sub LogMessage(message As String, Optional level As Integer)
  Print "[" + Str(level) + "] " + message
End Sub
```

Arguments are matched by position; there are no named arguments and no way to skip a
parameter in the middle. Put optional parameters at the end. Default values are evaluated at
each call.

### ParamArray

The last parameter can collect any number of arguments into an array:

```basic
Function Average(ParamArray values As Double) As Double
  If values.Ubound < 0 Then Return 0
  Dim sum As Double
  For Each v As Double In values
    sum = sum + v
  Next
  Return sum / (values.Ubound + 1)
End Function

Print Str(Average(1, 2, 3, 4))   ' 2.5
Print Str(Average())             ' 0
Dim data() As Double = Array(10.0, 20.0)
Print Str(Average(data))         ' 15 – an array of the right type is passed as is
```

Inside the method the parameter is an ordinary array (`Double()` above).

### Array parameters

`name() As Type` (or `name As Type()`) declares a one-dimensional array parameter;
`name(,) As Type` a two-dimensional one. See [arrays.md](arrays.md#arrays-as-parameters-and-results).

### Assigns

A method whose **last** parameter is marked `Assigns` is called with assignment syntax. The
value on the right of `=` becomes that parameter; the other arguments go in parentheses.
Together with a function of the same name this makes a method behave like a property – also
one with parameters:

```basic
' in a class
Private Property mSettings As New Dictionary

Function Setting(key As String) As String
  Return mSettings.Lookup(key, "")
End Function

Sub Setting(key As String, Assigns value As String)
  mSettings.Value(key) = value
End Sub
```

```basic
prefs.Setting("theme") = "dark"       ' calls Setting("theme", "dark")
Print prefs.Setting("theme")          ' calls the function: dark
```

A method with an `Assigns` parameter cannot be called with ordinary call syntax, and
`Assigns` is only allowed on the last parameter.

### Extends

A **module** method whose first parameter is marked `Extends` can be called as if it were a
method of that parameter's type. This adds methods to built-in types and to classes you cannot
change.

```basic
Module TextHelpers
  Function Shout(Extends s As String) As String
    Return s.Uppercase + "!"
  End Function

  Function Clamp(Extends value As Integer, low As Integer, high As Integer) As Integer
    Return Max(low, Min(high, value))
  End Function

  Sub TrimInPlace(Extends ByRef s As String)  ' ByRef: changes the caller's variable
    s = Trim(s)
  End Sub
End Module
```

```basic
Print "hello".Shout                 ' HELLO!
Dim n As Integer = 140
Print Str(n.Clamp(0, 100))          ' 100
Dim input As String = "  data  "
input.TrimInPlace                   ' input is now "data"
```

* `Extends` is only allowed on the first parameter.
* An extension method may also take an `Assigns` parameter, which enables
  `value.Name = x` syntax.
* On objects, members of the class take precedence over extension methods of the same name.
* On values of built-in types (strings, numbers, arrays, …) an extension method **replaces** a
  built-in method of the same name. An extension `Function Trim(Extends s As String)` would
  also be called by `s.Trim` inside its own body – choose distinct names.

## Overloading

Several methods in the same class or module may have the same name if their parameter lists
differ. The compiler chooses the overload whose parameters accept the arguments with the
cheapest conversions (an exact match beats a widening integer conversion, which beats an
integer-to-floating-point conversion, and so on). Subclasses add overloads to those
inherited from their superclasses; a method with the same parameter types *overrides* the
inherited one (see [classes.md](classes.md#overriding-methods)).

```basic
Function Describe(v As Integer) As String
  Return "whole number"
End Function

Function Describe(v As Double) As String
  Return "decimal number"
End Function

Function Describe(v As String) As String
  Return "text"
End Function

Dim small As Int8 = 4
Print Describe(small)    ' whole number (Int8 → Integer is cheaper than Int8 → Double)
Print Describe(2.5)      ' decimal number
Print Describe("x")      ' text
```

If no overload accepts the arguments the compiler reports "no overload of `Name` accepts (…)".
Overloads that differ only in their return type are not distinguished, except for
`Operator_Convert` ([operator-overloading.md](operator-overloading.md#conversion-operator_convert)).

## Recursion

Methods may call themselves directly or indirectly:

```basic
Function Fib(n As Integer) As Integer
  If n < 2 Then Return n
  Return Fib(n - 1) + Fib(n - 2)
End Function
```

The stack depth is limited by the operating system's thread stack. Exhausting it (for
example by endless recursion) ends the program: it writes the report "An exception of class
StackOverflowException was not handled: the stack is exhausted (endless recursion?). The
application must shut down." to the standard error output and exits with code 1. This
exception **cannot be caught**: `Try`/`Catch`, `Finally` blocks and the application's
`UnhandledException` event are not run.

## Local declarations inside methods

Besides variables and constants ([variables.md](variables.md)), a method body may contain
`Declare` statements for native functions that are used only there
([declares.md](declares.md)).

## CurrentMethodName

Inside a method, `CurrentMethodName` is a string constant with the containing item and method
name, for example `"Parser.ReadToken"`. It is handy in log messages.
