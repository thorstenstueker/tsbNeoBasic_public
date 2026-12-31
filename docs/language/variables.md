# Variables and constants

## Declaring local variables: `Dim` and `Var`

```
Dim name [ (bounds) ] As Type [ = expression ]
Dim name As New ClassName [ ( arguments ) ]
Dim name = expression
Dim name1, name2, … As Type [ = expression ]
Dim declaration, declaration, …
```

`Var` is a synonym of `Dim` and may be used anywhere `Dim` is allowed.

```basic
Dim count As Integer
Dim title As String = "Report"
Var ratio As Double = 0.75
Dim today As New Date
Dim header As New Dictionary
```

A declaration can appear anywhere in a method, not only at the beginning. The variable exists
from that line to the end of the enclosing block (see [Scope](#scope)).

### Type inference

When the type is omitted, an initial value is required and the variable takes the type of
that value:

```basic
Var answer = 42            ' Integer
Var factor = 1.5           ' Double
Var greeting = "hi"        ' String
Var items = Array(1, 2, 3) ' Integer()
```

`Var x = Nil` is an error ("cannot infer the variable type"). A declaration without both type
and value (`Dim x`) is a syntax error.

### Several variables in one statement

Names that share one `As` clause all get that type:

```basic
Dim x, y, z As Double
```

An initial value after a shared `As` clause applies to **every** name of the group:
`Dim low, high As Integer = 10` sets both to 10. The initial expression is evaluated once for
each variable, so `Dim a, b As Integer = NextNumber()` calls `NextNumber` twice.

Separate clauses with commas to declare variables of different types in one statement:

```basic
Var row As Integer = 1, label As String = "A", done As Boolean
```

### Default values

A variable that is declared without an initial value starts with the default value of its
type:

| Type | Default |
|------|---------|
| integer types, `Single`, `Double`, `Currency` | `0` |
| `Boolean` | `False` |
| `String` | `""` |
| `Color` | `&c000000` |
| object types, `Variant`, `Ptr`, delegates | `Nil` |
| arrays | an empty array (`Ubound` = -1) |
| structures | a structure with all fields zero (ready to use) |

Local variables are initialised every time their declaration is executed, so a `Dim` inside a
loop starts fresh in each iteration:

```basic
For i As Integer = 1 To 3
  Dim seen As Integer
  seen = seen + i
  Print Str(seen)         ' 1, 2, 3 – not 1, 3, 6
Next
```

### `As New`

`Dim v As New ClassName(arguments)` declares the variable and assigns a new instance in one
step. It is the same as `Dim v As ClassName = New ClassName(arguments)`.

```basic
Dim log As New TextLog("app.log")
Dim cache As New Dictionary
```

`As New` requires a class type.

### Array variables

Bounds in parentheses after the name declare an array; see [arrays.md](arrays.md).

```basic
Dim scores(9) As Integer      ' 10 elements, indexes 0 … 9
Dim names() As String         ' empty
Dim grid(2, 3) As Double      ' 3 × 4 elements
```

## Scope

* A local variable is visible from its declaration to the end of the block that contains it.
  Blocks are the bodies of `If`/`ElseIf`/`Else`, `Select Case` arms, loops, `Try`/`Catch`/
  `Finally`, and the method itself.
* A loop variable declared in the loop header (`For i As Integer = …`, `For Each s As String
  In …`) is visible only inside the loop.
* `#If` blocks do **not** open a scope: a variable declared inside an `#If` arm remains visible
  after `#EndIf`.
* Inside a method, unqualified names are looked up in this order: local variables and
  constants (innermost block first), members of the class (including inherited ones),
  members of an enclosing module, global module members, then class, module and enumeration
  names.
* A local variable may shadow a property of the same name; use `Me.Name` / `Self.Name` to
  reach the property.

```basic
Sub Configure(name As String)
  Me.Name = name          ' property Name gets parameter name
End Sub
```

* Declaring the same name again in the same block is allowed and creates a new variable from
  that point on (avoid it; it is easy to misread).

## `Static` variables

```
Static name As Type [ = expression ]
```

A `Static` variable is declared inside a method but keeps its value between calls. It is
initialised once, the first time the declaration is executed.

```basic
Function NextTicket() As Integer
  Static last As Integer = 100
  last = last + 1
  Return last
End Function
' NextTicket → 101, then 102, 103, …
```

A static variable exists once per method, not once per object: all instances of a class share
the static variables of its methods.

## Constants

### Local constants

```
Const name [ As Type ] = literal-expression
```

```basic
Const kMaxRetries = 5
Const kUnit As String = "kg"
Const kHalf As Double = 0.5
```

The value of a local constant must be a literal (a leading minus sign is allowed) or the name
of another constant; expressions such as `kA * 3` are rejected with "constant value must be a
literal". Assigning to a constant is a compile-time error.

### Class and module constants

Constants can also be members of a class or a module. In the `.tsbnb` format:

```basic
Module Limits
  Const kMaxUsers As Integer = 250
  Const kProduct As String = "Inventory"
  Const kDebugColor As Color = &cFF00FF
End Module
```

The `As` part may be `Integer`, `Double`, `Boolean`, `Color`, `String` or `Text`; without it the
constant is a number whose type follows from its value. Unlike local constants, class and
module constants may be expressions over literals and other constants
(`Const kTwice As Integer = kMaxUsers * 2`); they are evaluated at compile time. Use them qualified (`Limits.kMaxUsers`)
or, for public members of a module, unqualified (`kMaxUsers`); see [modules.md](modules.md).

A constant may have platform-specific values. In the `.tsbnb` format they are listed as
`Instance` lines:

```basic
  Const kShell As String = "sh"
    Instance Platform = Windows, Language = Default, Definition = "cmd.exe"
    Instance Platform = Linux, Language = Default, Definition = "bash"
  End Const
```

The instance whose platform matches the build target replaces the default value. (Only the
platform selects an instance; instances for a specific language are ignored. Platform names:
`Windows`, `Linux`, `Mac OS`/`macOS`.)

### Secret constants (`@Secret`)

Text in a program can be read with `strings` or any hex editor – a password or API key written
as a literal is visible to everyone who has the program. `@Secret` before a String constant of a
class or module stores its text encrypted instead; the program decrypts it each time the
constant is used:

```basic
Module Service
  @Secret
  Const kApiKey As String = "sk-7Hq2…"
End Module

  request.SetRequestHeader("Authorization", "Bearer " + Service.kApiKey)
```

What this protects against, honestly: the text is not found by searching the program. It is
**obfuscation, not protection** – the key to decrypt it is in the program too, and anyone
with a debugger, or who watches the program's memory or its network traffic, gets the text.
After use the decrypted text is an ordinary String in memory (the runtime overwrites only its
own working buffers; see [Secrets in memory](#secrets-in-memory)). For more, keep secrets outside the program: in the system's key store
(`Keychain`), in a configuration file with restricted rights, or bound to the device by your
own code (for example derived from a serial number).

Only String constants can be `@Secret`; it is not available on microcontrollers. The encrypted
form is derived from the constant itself, so a project still builds into a bit-identical
program ([targets.md](../targets.md), "Deterministic builds"). A constant marked `@Secret` is
a call at run time, so it cannot be used in `#If`.

`tsbneobasic check` and `build` warn about texts that look like secrets and are not marked:
String constants and variables named like `password`, `apikey`, `secret`, `token` that get a
text, PEM private keys, and long random-looking texts ([cli.md](../cli.md#check-check-without-building)).

### Secrets in memory

A String cannot be overwritten: it never changes, and several variables may share it. When the last
one is gone, its memory is freed, but the bytes stay there until something else uses the place. A
memory dump taken in the meantime contains them. The bytes of a `MemoryBlock` can be overwritten:

```basic
For i As Integer = 0 To key.Size - 1
  key.UInt8Value(i) = 0
Next
```

That helps only as long as the secret never becomes a String, for example a key that you get from
and pass to a library by `Declare`. The functions of `Crypto` take keys as String, and text typed by
the user or read from a file is a String as well. Therefore keep the time short – a local variable
instead of a property – and switch off memory dumps on systems that need it (Linux: `ulimit -c 0`, or
`LimitCORE=0` in the systemd unit).

## Properties and global variables

Variables that live longer than a method call are **properties**:

* instance properties belong to one object ([classes.md](classes.md#properties)),
* shared properties belong to a class as a whole ([classes.md](classes.md#shared-members)),
* module properties are global variables ([modules.md](modules.md#module-properties)).

## Assignment

```
target = expression
target += expression      ' also -=, *=, /=
```

```basic
Dim total As Double = 10
total += 2.5        ' 12.5
total *= 2          ' 25
total -= 5          ' 20
total /= 4          ' 5
```

`a += b` is short for `a = a + b`, so it also works for string concatenation
(`text += "!"`). The target can be a variable, a property, an array element, a computed
property with a `Set` block, or a method with an `Assigns` parameter (see
[procedures.md](procedures.md#assigns)).

The `=` sign is the assignment operator only at the start of a statement; inside an
expression it is the equality comparison:

```basic
Dim isZero As Boolean
isZero = count = 0     ' assigns the result of the comparison count = 0
```
