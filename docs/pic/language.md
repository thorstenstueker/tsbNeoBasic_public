# The language on PIC chips

PIC programs use the same language as the desktop, with a different memory model: **no heap**.
This page explains the model, lists what works and what does not, and shows how to write programs
that fit. Everything here was checked against the compiler. When a program uses something that
is not available, the build names it, for example "`format` is not available on PIC chips".

## The memory model

PIC chips have from 16 bytes to a few KB of RAM and keep return addresses in a hardware stack of
2 levels (baseline), 8 (midrange), 16 (enhanced midrange), 31 (PIC18) or 127 (PIC18 Q series).
The compiler therefore decides every address when it builds the program:

- **Local variables have fixed addresses.** Methods that are never active at the same time share
  their memory, so RAM is used about as much as with a stack.
- **No recursion.** A method may not call itself, directly or through other methods. The build
  says: "R.F calls itself (directly or through other methods): PIC chips have no data stack,
  recursion is not possible".
- **Every `New` has its own fixed memory and may run only once.** It may not be in a loop, and not
  in a method (or constructor) called from more than one place or from a loop. Create objects
  once at the start, and hand them to methods and constructors instead of creating them there. The build reports "New P may run
  more than once (in a loop or in a method called from several places)".
- **Objects stay alive** until the chip is switched off. Destructors never run.
- **Strings have fixed buffers.** A `String` variable holds the address of a text. Where a text made
  while the program runs can be stored, the variable has a buffer of a fixed size; see
  [Strings and Print](#strings-and-print).
- **The call depth must fit the hardware stack.** The compiler copies very small methods into
  their callers, and small ones where they are called once or only with constants. On baseline
  chips it copies every method whose call would need too many levels. The build reports the
  deepest chain (`call stack 5 of 16 levels`).

What this looks like in a program (the class `Debouncer` is in
[examples.md](examples.md#a-debounced-button)):

```vb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' objects: created once, before the main loop
    Dim led As New GPIOPin(Pins.RB5, GPIOPin.ModeOutput)
    Dim button As New Debouncer(Pins.RB0)
    Dim leds(3) As GPIOPin                        ' an array of objects:
    leds(0) = New GPIOPin(Pins.RC0, GPIOPin.ModeOutput)   ' every New written out,
    leds(1) = New GPIOPin(Pins.RC1, GPIOPin.ModeOutput)   ' not in a loop
    leds(2) = New GPIOPin(Pins.RC2, GPIOPin.ModeOutput)
    leds(3) = New GPIOPin(Pins.RC3, GPIOPin.ModeOutput)
    Do
      ' the main loop uses the objects; it creates none
      If button.Pressed Then led.Toggle
    Loop
  End Function
End Class
```

## Data types

| Type | Size | Range and notes |
|---|---|---|
| `Boolean` | 1 byte | `True`, `False` |
| `Int8`, `UInt8` | 1 byte | −128…127, 0…255: the natural size of a PIC |
| `Int16`, `UInt16` | 2 bytes | −32768…32767, 0…65535 |
| `Int32`, `UInt32` | 4 bytes | ±2,147,483,647, 0…4,294,967,295 |
| `Integer`, `UInteger` | 2 bytes, or 4 with `IntegerBits = 32` | like `Int16`, or like `Int32` |
| `Int64`, `UInt64` | as wide as `Integer` | **not 64 bits:** 100000 in an `Int64` becomes −31072 at the default width |
| `Single`, `Double` | 4 bytes | both 32 bits: about 7 digits, up to 3.4e38; see [below](#floating-point) |
| `String` | 2 bytes, with a buffer `StringBytes` + 3 | the address of a text, see [Strings and Print](#strings-and-print) |
| classes, interfaces | 2 bytes | the fixed address of the object |
| arrays | 2 bytes | the fixed address of the array |

- **`Integer` has 16 bits by default.** 30000 + 10000 gives −25536. Use `Int32`/`UInt32` where
  values grow larger, for example times in milliseconds (`UInt32`) or a `pot.Read * 5000`.
- **Overflow wraps around** without an error.
- **Division by zero** gives a meaningless result and no error; check the divisor yourself.
- **Small types make small, fast programs.** A PIC computes 8 bits at a time: `UInt8` takes one
  instruction where `Int32` takes several.
- **Multiplication and division** are helper routines. Division by a constant power of two is a
  shift.


Not available: `Currency`, `Variant`, `Structure`, `Ptr`/`MemoryBlock`.

### Floating point

`Single` and `Double` are the same type here: 32 bits, as on the AVR chips, with about 7 digits. The chip has no
instructions for them, so the program gets routines that compute with whole numbers. They come into the program
only when it uses them, and they are slow:

| A program with | Program memory (PIC16F1939) | Time of one call at 16 MHz, about |
|---|---|---|
| none of it, `Print` of a whole number | 1,400 words | |
| `+` and `-` | 3,000 words | 0.4 ms |
| `*`, or `/` | 2,700 words | 1 ms |
| `Sqrt` | 2,600 words | 1 ms |
| `Str` of a floating point number | 4,600 words | 10 ms |
| `Sin` (also `Cos`) | 5,700 words | 16 ms |
| `Log` | 6,900 words | 28 ms |
| `Pow`, `^` | 10,000 words | 50 ms, whole powers up to 10 faster |

The parts are shared: a program with all four operations, comparisons and `Str` needs about 6,000 words.

- **Available:** `+ - * /`, `Mod`, `^`, comparisons, `Str`, `Val`, conversion from and to whole numbers, `Abs`, `Sign`,
  `Round`, `Floor`, `Ceil`, `Sqrt`, `Pow`, `Exp`, `Log`, `Sin`, `Cos`, `Tan`, `ASin`, `ACos`, `ATan`, `ATan2`, `Min`, `Max`, `Rnd`.
- Sums, products, quotients and roots are rounded correctly; the other functions are exact to the last digit or two.
  Angles should stay below about 10,000.
- **Where whole numbers do, use them:** millivolts instead of volts, tenths of a degree in an `Int16`, as
  `AnalogInput.Millivolts` does.
- An integer type is often enough for the result: `Dim percent As Integer = level / 1023 * 100`.
- **Not on baseline chips** (PIC10F2xx, PIC12F5xx, PIC16F5x): the build says so.
- An interrupt routine and the main program cannot both compute with floating point (the build says so).

## Operators

| Operators | Notes |
|---|---|
| `+ - *` | integer arithmetic |
| `\` `Mod` | integer division and remainder: `300 \ 7` is 42, `300 Mod 7` is 6 |
| `/` `^` | give a floating point number, see [Floating point](#floating-point); for whole numbers use `\` |
| `= <> < > <= >=` | on numbers, Booleans and strings |
| `+` on strings | joins them, see [Strings and Print](#strings-and-print) |
| `And Or Xor Not` | logical on `Boolean`, bitwise on integers: `(flags And &h04) <> 0` |
| `&h`, `&b` | hexadecimal and binary constants |
| `If(c, a, b)` | `a` when `c` is true, else `b` |
| `Is`, `IsA` | same object, type test |

## Statements

All control statements work as on the desktop: `If … ElseIf … Else` (also on one line),
`Select Case` (on numbers and strings), `For … Next` with `Step`, `For Each` over arrays, `While … Wend`,
`Do … Loop` with `Until`/`While`, `Exit`, `Continue`, `Return`, `GoTo`, `Const`, `#If`.

## Strings and Print

A `String` is the address of a text. The text is a constant in the program memory, or it was made
while the program runs and lies in the RAM:

```vb
Dim state As String = "idle"                              ' a constant: only its address is stored
Dim line As String = "level " + Str(level)                ' made at run time: has a buffer
If running Then line = line + " " + state
Print line
Print "ok: " + Str(sensorFound) + ", value " + Str(v)     ' Print joins while it sends, no buffer
```

**Every place that can get a text made at run time has a fixed buffer:** a local variable, a
property, an array element, a parameter that is assigned to. The compiler finds these places itself.
Variables that only ever get constants take 2 bytes.

- **The project setting `StringBytes`** (4 to 60, default 32) is the longest text in bytes; a buffer
  takes one byte more. Constant texts may be longer as long as they are not put into a buffer.
- **A text that is too long ends the program** with "An exception of class OutOfMemoryException was not
  handled. The application must shut down." Nothing is cut off silently.
- **RAM is the limit.** Each such variable takes 35 bytes at the default, an array of ten takes 330.
  Set `StringBytes` to what the program needs: with 12, a program that builds and takes apart a short
  command needs about 105 bytes of RAM in all on a PIC16F628A.
- A variable or object with its buffers must fit into one RAM bank (80 bytes on midrange chips).

**Available:**

| Function | Notes |
|---|---|
| `+`, `= <> < > <= >=`, `Select Case` | comparisons ignore the case of A–Z, as on the desktop |
| `Str`, `ToString` | of integers and Booleans |
| `Len`, `LenB`, `Left`, `Right`, `Mid`, `LeftB`, `RightB`, `MidB` | characters (UTF-8) or bytes |
| `InStr`, `InStrB`, `InStrRev`, `LastIndexOf`, `Contains`, `BeginsWith`, `EndsWith` | ignore the case of A–Z |
| `Replace`, `ReplaceAll`, `Trim`, `LTrim`, `RTrim` | |
| `Uppercase`, `Lowercase` | A–Z only; other letters stay as they are |
| `NthField`, `CountFields` | instead of `Split` |
| `Chr`, `ChrB`, `Asc`, `AscB`, `Hex`, `Oct`, `Bin` | |
| `Val`, `ToInteger` | assigned to an integer variable or as `CType(Val(s), Int32)` a short routine for whole numbers: `"12.7"` gives 12. Else a `Double`: `"-3.25e2"` gives −325. `"&hFF"` gives 0. |
| `Input` | waits for a line from the serial port; the end of the line is not part of it. What is longer than `StringBytes` is lost. |

```vb
Dim command As String = "set;speed;40"
If NthField(command, ";", 1) = "set" Then
  Dim value As Integer = Val(NthField(command, ";", 3))
  Print NthField(command, ";", 2) + " is now " + Str(value)
End If
```

- **A zero byte ends a text**, so `ChrB(0)` adds nothing. Keep binary data in a `UInt8` array.
- **Not available:** `Split`, `Join`, `Format`. Use `NthField`, `CountFields` and `Str`.
- **Baseline chips** (PIC10F2xx, PIC12F5xx, PIC16F5x) have too little RAM and call stack for texts made
  at run time. There, `Print` joins texts, and constant texts can be compared and asked for `Len` or `AscB`.
- `Print` takes a string, so a number needs `Str`: `Print Str(42)`. It ends the line with LF (with CR and LF when the project has `SerialLineEnd = CRLF`).
- An `Interrupt Sub` may not use strings.

## Arrays

Arrays have a fixed size, which must be a constant:

```vb
Dim samples(15) As UInt8                       ' 16 elements, 0..15
Dim steps() As Integer = Array(50, 100, 200, 400)
For i As Integer = 0 To samples.LastIndex
  samples(i) = 0
Next
For Each s As Integer In steps
  Print Str(s)
Next
```

| Available | Not available |
|---|---|
| `Dim a(n) As T` with a constant `n`, `Array(…)` | `Append`, `Insert`, `Remove`, `Redim`: an array cannot grow |
| `a(i)`, `a.Count`, `a.LastIndex`, `UBound(a)`, `For Each` | arrays of arrays, two dimensions |
| arrays as parameters | `Sort`, `IndexOf` |
| arrays of numbers, Booleans, strings and objects | |

- **Indexes are checked.** An index outside the array ends the program with "An exception of class
  OutOfBoundsException was not handled. The application must shut down." (PIC programs cannot catch
  it). `Print` sends the parts of a line one after the other, so the parts before the failing index
  are already out. The check costs a few instructions per index and 2 bytes of RAM for the report.
- Each `Dim` of an array has its own fixed memory, cleared each time the `Dim` runs.
- `Array(…)` makes an `Integer` array; for `UInt8` elements, `Dim` the array and fill it.

## Classes, modules, interfaces

These work:

- classes with properties, computed properties, constructors (also with parameters), `Shared`
  members and constants;
- inheritance with overriding, `Super`, `Self`, `IsA`, and casts;
- interfaces (`Implements`), also on the smallest chips;
- events: `Event` and `RaiseEvent`, handled by a subclass with `Handles`;
- modules with properties (global variables), constants, methods and `Enum`s;
- overloading, optional parameters, `ByRef` parameters.

**Not available:** recursion, destructors (they never run), delegates (`AddressOf`),
`AddHandler`, `Declare`.

```vb
' file Blinker.tsbnb: a class with its own state, used for two LEDs
Class Blinker
  Private Property mPin As GPIOPin
  Private Property mInterval As UInt32
  Private Property mLast As UInt32

  ' the pin object comes from outside: the class creates none itself
  Sub Constructor(pin As GPIOPin, interval As UInt32)
    mPin = pin
    mInterval = interval
  End Sub

  Sub Update(now As UInt32)
    If now - mLast >= mInterval Then
      mLast = now
      mPin.Toggle
    End If
  End Sub
End Class
```

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim fast As New Blinker(New GPIOPin(Pins.RA0, GPIOPin.ModeOutput), 100)
    Dim slow As New Blinker(New GPIOPin(Pins.RA1, GPIOPin.ModeOutput), 700)
    Do
      Dim now As UInt32 = EmbeddedSystem.Milliseconds
      fast.Update(now)
      slow.Update(now)
    Loop
  End Function
End Class
```

The simulator shows RA0 changing every 100 ms and RA1 after 700 ms.

**Why the pins are created in `Run`:** a `New GPIOPin` inside the constructor would run once per
`New Blinker`. That is twice, from two places, which the PIC model does not allow: "New GPIOPin
may run more than once (in a loop or in a method called from several places)". So the class
takes the pin object as a parameter, and every `New` stands exactly once in `Run`. Use this
pattern for every class that needs other objects.

## Exceptions

PIC programs have no exceptions yet:

- `Raise` is reported by the build;
- `Try … Catch` compiles, but the `Catch` part never runs;
- the hardware classes return -1 or 0 where other targets raise an exception.

An array index outside the array ends the program with the report of an `OutOfBoundsException`
(see Arrays), a text longer than `StringBytes` with that of an `OutOfMemoryException`.

## Not available on PIC chips

Beyond what is named above:

- `Dictionary`, `JSONItem`, `Timer`, `Thread`;
- files, network, databases, user interface.

Interrupts are handled by one `Interrupt Sub` routine, and registers are names of the language:
see [registers.md](registers.md).

## Programs that fit

| Resource | How to save it |
|---|---|
| RAM | `UInt8`/`Int16` instead of `Integer` (32 bits) or `Int32`; arrays only as large as needed; constants as `Const`, which take no RAM; a small `StringBytes`, and `Print` with `+` instead of a String variable |
| program memory | avoid 32-bit arithmetic where 16 bits are enough; avoid computing the same thing in several places; the listing `build/<chip>/<name>.lst` shows the size of each method |
| call stack | fewer nested method levels; the compiler copies small methods into their callers |

On the smallest chips: a program with a `GPIOPin` and `Delay` needs about 45 bytes of RAM on a
baseline chip and about 60 bytes on a midrange chip; with `Print` of numbers and 32-bit
arithmetic about 70 bytes. Chips with 16 to 41 bytes of RAM (PIC10F200, PIC12F508/509, PIC16F54)
fit only very small programs. The build says how much RAM is missing.
