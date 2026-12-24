# Enumerations and structures

## Enumerations

An **enumeration** gives names to a set of integer values.

```basic
Module Calendar
  Enum Weekday As Int8
    Monday = 1
    Tuesday
    Wednesday
    Thursday
    Friday
    Saturday
    Sunday
  End Enum

  Enum Priority
    Low = -1
    Normal
    High
  End Enum
End Module
```

* An enumeration is declared inside a module or a class with `Enum Name [As IntegerType]` …
  `End Enum`. The underlying type defaults to `Integer`; any integer type may be given.
* Each line names one value. Without `= value`, a member is one more than the previous member;
  the first member is 0. Explicit values must be integer literals (negative ones allowed).
* Members are used qualified with the enumeration name, which in turn may be qualified with its
  owner: `Weekday.Friday`, `Calendar.Weekday.Friday`, `Task.Priority.High`. Inside the owning
  class or module, the owner prefix can be omitted.

```basic
Dim today As Calendar.Weekday = Calendar.Weekday.Wednesday
Select Case today
Case Weekday.Saturday, Weekday.Sunday
  Print "weekend"
Case Else
  Print "working day " + Str(today)     ' working day 3
End Select
```

### Enumerations are integers

An enumeration value **is** a value of its underlying integer type:

* it converts to and from integers implicitly;
* `Str(value)` and `value.ToString` give the number, not the member name;
* arithmetic and comparisons work as for integers.

`EnumName(n)` converts an integer explicitly, which documents the intent:

```basic
Dim d As Weekday = Weekday(7)          ' Sunday
Dim n As Integer = Weekday.Friday      ' 5
```

> **Difference:** because an enumeration type is not distinct from its integer type, the
> compiler does not stop you from assigning an arbitrary integer (`d = 42`) or mixing
> enumerations. Overloads that differ only in an enumeration parameter versus an integer
> parameter cannot be told apart.

To print member names, keep a lookup array or a `Select Case`:

```basic
Function DayName(d As Weekday) As String
  Dim names() As String = Array("", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun")
  Return names(d)
End Function
```

## Structures

A **structure** is a fixed-size block of fields with a C-compatible memory layout. Structures
exist mainly to exchange data with native libraries ([declares.md](declares.md)) and to read
and write binary records.

```basic
Module Wire
  Structure Header
    Magic As UInt32
    Version As UInt16
    Flags As UInt16
    Length As Int64
  End Structure

  Structure Sample
    Id As UInt16
    Label As String*12
    Origin As Point2D
    Channels(3) As Int16
    Gain As Single
  End Structure

  Structure Point2D
    X As Int32
    Y As Int32
  End Structure
End Module
```

### Declaring fields

Each line is `Name As Type` or `Name(upperBound) As Type`.

| Field type | Size in bytes |
|------------|---------------|
| `Int8`, `UInt8`/`Byte`, `Boolean` | 1 |
| `Int16`/`Short`, `UInt16`/`UShort` | 2 |
| `Int32`/`Long`, `UInt32`, `Single`, `Color` | 4 |
| `Int64`, `UInt64`, `Double` | 8 |
| `Integer`, `UInteger`, `Ptr`, `CString`, `WString`, `CGFloat` | pointer size (8 on 64-bit, 4 on 32-bit targets) |
| `String*n` (also `CString*n`, `WString*n`) | *n* (fixed-length text, NUL padded) |
| another structure | its size |

* `Name(n) As Type` is an inline array of *n* + 1 elements, accessed as `s.Name(i)`.
* Fields are aligned to their natural alignment (like a C compiler does), and the total size is
  rounded up to the largest alignment. A structure attribute `StructureAlignment = 1` (in
  `.tsbnb`: an `@Attributes "StructureAlignment = 1"` line before the structure) packs the fields
  without padding.
* `StructName.Size` is a constant with the size in bytes.

```basic
Print Str(Wire.Header.Size)     ' 16
```

### Using structures

A structure variable is ready to use as soon as it is declared; no `New` is needed. All fields
start at zero.

```basic
Dim h As Header
h.Magic = &h54534231
h.Version = 2
h.Length = 1024
```

A `String*n` field stores at most *n* bytes; longer text is cut off, shorter text is padded with
zero bytes (which are removed again when the field is read).

The raw bytes of a structure are available through `StringValue(littleEndian As Boolean)`, which
can be read and assigned:

```basic
Dim bytes As String = h.StringValue(True)
Print Str(LenB(bytes))           ' 16
Dim copy As Header
copy.StringValue(True) = bytes
Print Str(copy.Version)          ' 2
```

Structures can be properties of classes (they are created together with the object), elements
of arrays, parameters and function results, and they can be passed to native functions
([declares.md](declares.md#structures)).

### Copying and comparing structures

Structures are values. An assignment and a `Dim` with an initial value **copy** the structure:

```basic
Dim a As Point2D
a.X = 1
Dim b As Point2D = a
b.X = 99
Print Str(a.X)          ' 1 – b is a copy
```

Writing a field of a nested structure changes the outer structure, also over several levels:

```basic
Dim s As Sample
s.Origin.X = 5
Print Str(s.Origin.X)     ' 5
```

> **Difference:** passing a structure to a method and appending it to an array
> (`arr.Append a`) do **not** copy it: the method or the array element works on the same
> memory as the caller's variable, so a change made there is visible in the variable. Assign
> the structure to a new variable first when an independent copy is needed.

> **Difference:** `=` on two structure variables compares identity, not contents: two separate
> structures with the same field values are not equal. Compare
> `a.StringValue(True) = b.StringValue(True)` to compare contents.
