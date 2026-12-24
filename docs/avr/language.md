# The language on AVR chips

The language is the one of the desktop: classes, inheritance, interfaces, events, exceptions,
strings and dynamic arrays all work. This page lists exactly what is available on AVR chips and
what is not. Everything here was checked against the compiler. When you use something that is
not available, the build names it, for example "the program uses what 8-bit chips like the
ATmega328P do not have: Format".

## Program structure

- A project is a folder with the project file (`.tsbnbproj`) and one `.tsbnb` file per class,
  module or interface.
- The application class inherits from `EmbeddedApplication`. Its event `Run` is the program;
  see [hardware.md](hardware.md#the-application-embeddedapplication).
- Interrupt routines are `Interrupt Sub` methods in modules, named after their vector; see
  [registers.md](registers.md#interrupt-routines).
- Code outside `Run` lives in your own classes and modules:

```vb
' file Settings.tsbnb
Module Settings
  Const Version As String = "1.2"
  Property Brightness As Integer = 128
  Function Clamp(v As Integer) As Integer
    Return Max(0, Min(255, v))
  End Function
End Module
```

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Settings.Brightness = Settings.Clamp(300)
    Print "version " + Settings.Version + ", brightness " + Str(Settings.Brightness)
  End Function
End Class
```

## Data types

| Type | Size | Range and notes |
|---|---|---|
| `Boolean` | 1 byte | `True`, `False` |
| `Int8`, `UInt8` | 1 byte | −128…127, 0…255 |
| `Int16`, `UInt16` | 2 bytes | −32768…32767, 0…65535 |
| `Int32`, `UInt32` | 4 bytes | ±2,147,483,647, 0…4,294,967,295 |
| `Integer`, `UInteger` | 4 bytes, or 2 with `IntegerBits = 16` | like `Int32`, or like `Int16` |
| `Int64`, `UInt64` | 4 bytes | **only 32 bits wide**: 3,000,000,000 in an `Int64` becomes −1,294,967,296 |
| `Single`, `Double` | 4 bytes | both are 32-bit floating point with about 7 significant digits, computed in software |
| `String` | 2 bytes + text on the heap | bytes; constants stay in the flash |
| classes, interfaces | 2 bytes (a reference) | objects live on the heap |
| arrays | 2 bytes (a reference) | see [Arrays](#arrays) |

- **Overflow wraps around** without an error: a `UInt8` holding 250 becomes 4 after `+ 10`.
- **Integer division by zero** gives 0 and no exception; check the divisor yourself.
- **Use the smallest type that fits.** `UInt8` and `Int16` make code smaller and faster than
  32-bit `Integer`. `IntegerBits = 16` makes every `Integer` 16 bits wide; then `Integer` goes
  only up to 32767.
- **Floating point costs flash.** The first `Double` in a program adds the floating point
  routines: about 3 KB, 6 KB with `Val` and division (measured on the ATmega328P). Fixed point often does the job: keep millivolts instead of volts,
  or tenths of a degree in an `Integer`.

Not available: `Currency`, `Variant`, `Structure`, `Ptr`/`MemoryBlock`, `Color`, `Date`/`DateTime`.

## Operators

| Operators | Notes |
|---|---|
| `+ - * /` | `/` always gives a `Double` (floating point): `17 / 4` is 4.25 |
| `\` `Mod` | integer division and remainder: `17 \ 5` is 3, `-7 Mod 3` is −1, `-7 \ 2` is −3 |
| `= <> < > <= >=` | also for strings |
| `And Or Xor Not` | logical on `Boolean`, bitwise on integers: `(flags And &h04) <> 0` |
| `+` on strings | joins strings: `"a" + Str(3)` |
| `&h`, `&b` | hexadecimal and binary constants: `&hFF`, `&b1010` |
| `If(c, a, b)` | `a` when `c` is true, else `b` |
| `Is`, `IsA` | same object, type test: `If shape IsA Circle Then` |

There is no power operator (`^`) and no shift function. Multiply by powers of two instead:
`x * 16` is a shift by 4. The compiler turns multiplications and divisions by constant powers of
two into shifts.

## Statements

All control statements work as on the desktop:

- `If … Then … ElseIf … Else … End If`, also on one line: `If x > 3 Then y = 0`
- `Select Case` on numbers and strings, with `Case 2, 3`, `Case Else`
- `For … To … Step … Next`, `For Each … In …`
- `While … Wend`, `Do … Loop`, `Do Until …`, `Loop While …`
- `Exit For`, `Exit Do`, `Exit While`, `Continue`, `Return`, `GoTo label`
- `Dim a, b As Integer`, `Dim x As Integer = 5`, `Const Limit = 10`

## Strings

A string is a sequence of bytes. String constants stay in the flash and need no RAM; strings made
while the program runs live on the heap.

| Function | Example | Result |
|---|---|---|
| `Str(n)` | `Str(42)`, `Str(2.5)` | "42", "2.5" |
| `Val(s)` | `Val("42") + 1` | 43 (a `Double`) |
| `Hex(n)`, `Oct(n)`, `Bin(n)` | `Hex(255)` | "FF" |
| `Len(s)` | `Len("abc")` | 3 |
| `Left`, `Right`, `Mid` | `Mid("hello", 2, 3)` | "ell" |
| `InStr(s, find)` | `InStr("hello", "l")` | 3 (0: not found) |
| `InStrRev(s, find)`, `s.LastIndexOf(find)` | `InStrRev("hello", "l")` | 4 (the last place; `LastIndexOf` counts from 0, -1: not found) |
| `Trim(s)` | `Trim("  a ")` | "a" |
| `Uppercase`, `Lowercase` | `Uppercase("ab")` | "AB" |
| `Replace(s, old, new)` | `Replace("aXb", "X", "-")` | "a-b" |
| `NthField(s, sep, n)`, `CountFields(s, sep)` | `NthField("a,b,c", ",", 2)` | "b" |
| `Chr(n)`, `Asc(s)` | `Chr(66)` | "B" |
| `ChrB`, `AscB`, `MidB`, `LeftB`, `RightB`, `LenB` | `AscB(MidB(s, 2, 1))` | byte 2 of `s` |
| `CStr(x)` | `CStr(7)` | "7" |

**Not available:** `Format`, `Split`, `Join`, regular expressions, text encodings. Instead of
`Split`, use `NthField` and `CountFields`:

```vb
Dim line As String = "12,34,56"
For i As Integer = 1 To CountFields(line, ",")
  Print Str(Val(NthField(line, ",", i)) * 2)
Next
```

`Str` of a `Double` shows up to 7 significant digits: `Str(1.0 / 3.0)` is "0.3333333".

## Numbers and maths

Available: `Max`, `Min`, `Str`, `Val`, the operators above, `^`, `Mod` with decimals, and `Abs`, `Sign`,
`Sqrt`, `Round`, `Floor`, `Ceil`/`Ceiling`, `Pow`, `Exp`, `Log` (natural logarithm), `Sin`, `Cos`, `Tan`,
`ASin`, `ACos`, `ATan`, `ATan2` (angles in radians), `Rnd`.

- They calculate with 32 bits (about 7 significant digits). The error is at most 3 units of the last
  binary digit, for powers with large exponents 5; `Sqrt`, `Round`, `Floor`, `Ceil`, `Abs` and `Mod` have
  none. A whole power that fits into 24 bits is exact: `2 ^ 10` is 1024.
- A function takes flash only when the program uses it.
- `Rnd` gives numbers from 0 to below 1. Its start value is the time since the start of the chip at the
  first call: a program that always calls it at the same moment always gets the same numbers. Never use
  it for keys or passwords.

Not available: the class `Random`. Without floating point numbers the program is smaller and faster:

```vb
Dim r As Integer = (v * 10 + 5) \ 10                  ' rounding a value in tenths
' file Rand.tsbnb: a small pseudo random generator (xorshift), Rand.NextValue Mod 6 for a die
Module Rand
  Property State As UInt32 = 2463534242
  Function NextValue() As UInt32
    State = State Xor (State * 8192)
    State = State Xor (State \ 131072)
    State = State Xor (State * 32)
    Return State
  End Function
End Module
```

## Arrays

```vb
Dim values() As Integer                 ' empty, grows
values.Append 10
values.Append 20
Dim table() As Integer = Array(1, 2, 4, 8)
Dim buffer(15) As UInt8                 ' 16 elements, 0..15

For Each v As Integer In table
  Print Str(v)
Next
For i As Integer = 0 To buffer.LastIndex
  buffer(i) = 0
Next
```

| Available | Not available |
|---|---|
| `Dim a() As T`, `Dim a(n) As T`, `Array(…)` | arrays with two or more dimensions (`Dim a(2, 3)`) |
| `a(i)`, `a.Count`, `a.LastIndex`, `UBound(a)` | `Sort`, `IndexOf`, `Shuffle` |
| `Append`, `Insert`, `Remove`, `Redim` | `Split`, `Join` |
| `For Each`, arrays as parameters and results | |
| arrays of numbers, strings and objects | |

- `Array(…)` makes an `Integer` array; for other element types, `Dim` the array and fill it.
- An index outside the array raises an `OutOfBoundsException`.
- Every element needs RAM: an `Integer` array of 100 elements takes 400 bytes, a fifth of the RAM
  of an ATmega328P.

## Classes, modules, interfaces

All of these work:

- classes with properties, computed properties (`Computed … Get … Set`), constructors (also with
  parameters), destructors, `Shared` members and constants;
- inheritance with overriding, `Super`, `Self`, `IsA`, and casts;
- interfaces (`Implements`);
- events: a class declares `Event Pressed(n As Integer)` and raises it with `RaiseEvent`; a
  subclass handles it with `Handles Sub Pressed(…)`;
- modules with properties, constants, methods and `Enum`s;
- overloading, optional parameters (`b As Integer = 10`), `ByRef` parameters.

**Not available:** `AddHandler`, `AddressOf` and delegates. Events are handled only by a subclass
(`Handles`). Also not available: `Declare`, which calls C functions.

```vb
' file Sensor.tsbnb
Class Sensor
  Event Changed(value As Integer)
  Private Property mLast As Integer = -1
  Sub Update(value As Integer)
    If value <> mLast Then
      mLast = value
      RaiseEvent Changed(value)
    End If
  End Sub
End Class

' file PotSensor.tsbnb
Class PotSensor Inherits Sensor
  Handles Sub Changed(value As Integer)
    Print "pot changed: " + Str(value)
  End Sub
End Class
```

## Memory

An ATmega328P has 2048 bytes of RAM. Global variables, the heap (objects, strings, arrays) and
the stack share it.

- **Constants cost no RAM:** text constants, class descriptions and method tables stay in the
  flash. On tinyAVR, megaAVR 0 and AVR Dx/Ex the flash is mapped into the data space, so they are
  read directly.
- **Objects, strings and arrays live on the heap.** They are freed by reference counting as soon
  as nothing refers to them any more, and a destructor runs at that moment. A cycle (A refers to
  B, B to A) is never freed: break it by setting a property to `Nil`.
- **Only what the program uses is built in.** A method nobody calls is not in the firmware,
  including methods of the built-in classes.
- **Out of memory:** when the heap is full, the program stops and prints
  `fatal: OutOfMemoryException: no free RAM left`. This cannot be caught, because no memory is
  left to handle it. `EmbeddedSystem.FreeMemory` shows what is free; watch it while testing in the
  simulator.
- **The stack** holds local variables and return addresses. The simulator prints the deepest
  stack use (`stack: at most 133 bytes`).

Ways to save RAM:

- build strings in `Print` instead of keeping them;
- use `UInt8`/`Int16` arrays instead of `Integer` arrays;
- create objects once at the start, not in a loop.

## Exceptions

`Try … Catch … Finally`, `Raise` and your own exception classes work as on the desktop:

```vb
' file SensorError.tsbnb
Class SensorError Inherits RuntimeException
End Class
```

```vb
Try
  If Not bus.Probe(&h76) Then Raise New SensorError("no BME280", 1)
  ' …
Catch e As SensorError
  Print e.Message + " (" + Str(e.ErrorNumber) + ")"
Catch e As IOException
  Print "bus error: " + e.Message
Finally
  Print "done"
End Try
```

| Exception | Raised by |
|---|---|
| `OutOfBoundsException` | an array index outside the array; `EEPROM.Read/Write` outside the EEPROM |
| `NilObjectException` | using a property or method of `Nil` |
| `IOException` | a pin, analog input or PWM output the chip does not have; an I2C device that does not answer |
| `UnsupportedOperationException` | `PullDown`; I2C or SPI on a chip without them |
| `IllegalCastException` | a cast to the wrong class |
| `InvalidArgumentException`, `TypeMismatchException`, `KeyNotFoundException`, `EndException` | available for your own use |

An exception nobody catches goes to the `UnhandledException` event of the application. Without
it, the program prints "An exception of class … was not handled" and ends (chips with 2 KB of flash
or less stop without a text).

## Not available on AVR chips

Beyond what is named above, the following do not exist on 8-bit chips, and the compiler reports
them:

- `Dictionary`, `JSONItem`, `Thread`, `Variant`;
- files and folders, network, databases, user interface, `Declare`.

Interrupts are handled by `Interrupt Sub` routines on the chip's vectors, and registers are
names of the language: see [registers.md](registers.md).
