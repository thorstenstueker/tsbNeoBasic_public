# Types

tsbNeoBasic is statically typed: every variable, property, parameter and function result has
a type that is known at compile time. `Variant` is the one exception – it holds a value of any
type and carries the actual type at run time.

## Overview of the built-in types

| Type name(s) | Kind | Size | Default value |
|--------------|------|------|---------------|
| `Integer`, `Int64` | signed integer | 64 bit | `0` |
| `Int32` | signed integer | 32 bit | `0` |
| `Int16`, `Short` | signed integer | 16 bit | `0` |
| `Int8` | signed integer | 8 bit | `0` |
| `UInteger`, `UInt64` | unsigned integer | 64 bit | `0` |
| `UInt32` | unsigned integer | 32 bit | `0` |
| `UInt16` | unsigned integer | 16 bit | `0` |
| `UInt8`, `Byte` | unsigned integer | 8 bit | `0` |
| `Single` | floating point (IEEE 754) | 32 bit | `0` |
| `Double` | floating point (IEEE 754) | 64 bit | `0` |
| `Currency` | see [Currency](#currency) | 64 bit | `0` |
| `Boolean` | truth value | 1 byte | `False` |
| `String` | text (UTF-8), reference counted, immutable | – | `""` |
| `Text`, `CString`, `WString`, `CFStringRef` | synonyms of `String` | – | `""` |
| `Color` | 32-bit RGBA value | 32 bit | `&c000000` (black) |
| `Ptr` | raw memory address | pointer | `Nil` |
| `Variant`, `Auto` | any value, tagged at run time | – | `Nil` |
| `Object` | root of all classes | reference | `Nil` |
| class / interface names | object reference | reference | `Nil` |
| *Type*`()` | array of *Type* | reference | empty array |

Type names are case-insensitive. Enumerations, structures and delegates are described in
[enums-structures.md](enums-structures.md) and [delegates-events.md](delegates-events.md).

## Integer types

`Integer` is always 64 bits wide, on 32-bit targets too. The other integer types exist for
compact storage, for structures and for calls into native libraries.

```basic
Dim population As Integer = 8100000000
Dim level As UInt8 = 200
Dim delta As Int16 = -1200
```

Integer arithmetic **wraps around** on overflow; no exception is raised.

```basic
Dim big As Integer = 9223372036854775807
big = big + 1
Print Str(big)          ' -9223372036854775808

Dim b As UInt8 = 250
b = b + 10
Print Str(b)            ' 4
```

Assigning a value that does not fit into a smaller integer type keeps the low bits
(`Dim x As Int8 = 300` stores 44).

### Result type of integer arithmetic

* Two operands of the **same** type give that type: `Int8 + Int8` is an `Int8` and wraps at
  127. Assign to a wider variable *before* calculating when you need the range:

  ```basic
  Dim a As Int8 = 100
  Dim b As Int8 = 100
  Dim wrong As Integer = a + b              ' -56: the sum is computed as Int8
  Dim right As Integer = a
  right = right + b                          ' 200
  ```

* Two **different** integer types give the wider of the two, but at least 32 bits; the result
  is signed if either operand is signed (`Int8 + UInt16` → `Int32`, `Int32 + Int64` → `Int64`).

Integer division `\` and `Mod` with a zero divisor return `0` instead of raising an exception.
Dividing the smallest value of a signed type by `-1` wraps around as well:
`Int64.MinimumValue \ -1` is `Int64.MinimumValue` again, and `MinimumValue Mod -1` is `0`.

## Floating-point types

`Double` is the default floating-point type: every literal with a decimal point or exponent is
a `Double`. `Single` uses half the memory and has about 7 significant digits.

* `Single op Single` stays `Single`; any other combination involving a `Single` or a `Double`
  is computed in `Double`.
* Floating-point division by zero follows IEEE 754: `5 / 0` is `INF`, `0 / 0` is `NaN`.
* Assigning a floating-point value to an integer variable **truncates** towards zero:
  `Dim n As Integer = 3.7` stores `3`, `-3.7` gives `-3`. Use `Round`, `Floor` or `Ceiling`
  when another rule is wanted.

### Currency

`Currency` is an exact decimal fixed-point type with **four decimal places**. It is stored as
a 64-bit integer holding the value × 10,000, so the range is about ±922 trillion
(±922,337,203,685,477.5807). Amounts such as `0.1` are exact:

```basic
Dim price As Currency = 19.99
Dim total As Currency = price * 3        ' 59.97
Dim a As Currency = 0.1
Print Str(a + 0.2 = 0.3)                 ' True
```

* **Literals** are taken from their text: `123456789012345.6789` keeps all its digits.
* **Mixed arithmetic:** `Currency` with `Double`, `Single` or an integer type gives `Currency`.
  A Double is converted through its shortest decimal text and rounded to four decimals, so
  `0.1 + 0.2` (as Double) becomes exactly `0.3`.
* **Multiplication and division** are computed with 128-bit intermediate values and rounded
  commercially (half away from zero) to four decimals: `CType(10, Currency) / 3` is `3.3333`,
  `CType(0.00015, Currency) / 2` is `0.0001`.
* **`\` and `Mod`:** `c \ d` gives the whole-numbered quotient as `Integer`, `c Mod d` the
  remainder as `Currency`; both give 0 when `d` is 0, like integers.
* **Overflow raises `OutOfBoundsException`** instead of wrapping around: a result outside the
  range, a division by zero with `/`, or a Double that is too large (`NaN` raises
  `InvalidArgumentException`).
* **Conversions:** to `Double` the nearest floating-point value; to an integer type the
  whole-numbered part (toward zero), like a Double. `^` and the math functions (`Sqrt`, `Round`
  …) work on the value as Double.
* **Text:** `Str(c)` gives the exact digits without trailing zeros (`12.5`, `-0.0001`);
  `Format(c, "#,##0.00")` rounds the exact value. `Val` and `CDbl` return Double.
* `MemoryBlock.CurrencyValue` and `BinaryStream.ReadCurrency`/`WriteCurrency` store the
  value × 10,000 as an Int64. In databases a Currency is stored as `REAL` (exact up to about
  900 billion); `DatabaseColumn.CurrencyValue` rounds the stored number to four decimals.

`CGFloat` is also accepted and is a `Double`.

## Boolean

`Boolean` has the values `True` and `False`. Conditions in `If`, `While`, `Do … Loop` and
`If()` must be `Boolean` (or a `Variant`); numbers are not treated as truth values:

```basic
Dim count As Integer = 3
If count > 0 Then Print "not empty"   ' fine
' If count Then …                     ' error: expected a Boolean condition
```

There is no implicit conversion between `Boolean` and numbers. Use
`CType(flag, Integer)` (gives 1 or 0) or `If(flag, 1, 0)`.

`Str(True)` and `True.ToString` give `"True"`.

## String

A `String` holds text encoded as UTF-8. Strings are reference counted and **immutable**:
assigning a string to another variable is cheap, and changing one variable never affects
another. Lengths and positions in the character functions (`Len`, `Mid`, `InStr`, …) count
characters; the `…B` variants count bytes. See [strings.md](strings.md).

`Text`, `CString`, `WString` and `CFStringRef` are synonyms of `String`. Code written for the
newer text classes of API 1 therefore compiles, with `Text` values behaving like strings.
`CString` and `WString` matter only in [external declarations](declares.md).

A `String` cannot be `Nil`; comparing a string with `Nil` is a compile-time error. Test for
the empty string instead: `If name = "" Then` or `If name.IsEmpty Then`.

## Color

A `Color` packs red, green, blue and alpha into 32 bits. Alpha `0` is opaque, `255` fully
transparent.

```basic
Dim c As Color = &c3366CC
Print Str(c.Red) + "," + Str(c.Green) + "," + Str(c.Blue)   ' 51,102,204
Dim c2 As Color = RGB(255, 128, 0)
Dim c3 As Color = Color.RGB(0, 0, 255, 128)                  ' with alpha
Dim c4 As Color = Color.HSV(0.5, 1.0, 1.0)
Print Str(Color.Red = &cFF0000)                              ' True
```

Members on a color value: `Red`, `Green`, `Blue`, `Alpha` (0–255) and `Hue`, `Saturation`,
`Value`, `Cyan`, `Magenta`, `Yellow` (0.0–1.0). `Color` converts implicitly to and from
integers; colors support only `=` and `<>` comparisons. Named colors (`Color.Black`,
`Color.White`, `Color.Red`, `Color.Green`, `Color.Blue`, `Color.Yellow`, `Color.Cyan`,
`Color.Magenta`, `Color.Orange`, `Color.Purple`, `Color.Brown`, `Color.Gray`,
`Color.LightGray`, `Color.DarkGray`, `Color.Teal`, `Color.Clear`) are listed in the
[graphics framework](../framework/graphics.md).

## Ptr

`Ptr` is a raw memory address, used with [external declarations](declares.md) and
`MemoryBlock`. It converts implicitly to and from integers and from a `MemoryBlock`. Memory
can be read and written through a pointer with typed accessors:

```basic
Dim mb As New MemoryBlock(8)
mb.Int32Value(0) = 1234
Dim p As Ptr = mb
Print Str(p.Int32(0))        ' 1234
Print Str(p.Byte(0))         ' 210 (low byte, little endian)
p.Int32(4) = 99              ' writes bytes 4 to 7 of the block
Print Str(mb.Int32Value(4))  ' 99
```

Accessors: `Byte`/`UInt8`, `Int8`, `Int16`/`Short`, `UInt16`/`UShort`, `Int32`/`Long`,
`UInt32`/`ULong`, `Int64`, `UInt64`, `Integer` (pointer-sized), `Ptr`, `Boolean`, `Single`,
`Double`, `CString`/`String`, `WString` (UTF-16 text); each takes an optional byte offset.

The numeric accessors, `Ptr` and `Boolean` can also be assigned: `p.Double(8) = 2.5`. The text
accessors (`CString`, `String`, `WString`) are read-only; to write text, use a `MemoryBlock`
(see the [framework](../framework/core.md)). Accesses through a `Ptr` are not bounds-checked.

## Variant

A `Variant` holds one value of any type together with a type tag. `Auto` is a synonym.

```basic
Dim v As Variant = 42
Print Str(v.Type)            ' 3  (integer)
v = "forty-two"
Print v.StringValue          ' forty-two
v = New Dictionary
If v IsA Dictionary Then Print "holds a Dictionary"
```

### Putting values in

Every type converts implicitly to `Variant`. The stored tag is:

| Stored value | `Type` / `VarType` code |
|--------------|-------------------------|
| `Nil` (an empty variant) | 0 |
| any integer type | 3 |
| `Single`, `Double` | 5 |
| `Currency` | 6 |
| `String` | 8 |
| object | 9 |
| `Boolean` | 11 |
| `Color` | 16 |
| array | 4096 + code of the element type |

All integer types are stored as 64-bit integers and both floating-point types as `Double`, so a
variant does not remember whether it was given an `Int32` or a `UInt8`. Named constants for
the codes exist as `Variant.TypeNil`, `Variant.TypeInt64`, `Variant.TypeDouble`,
`Variant.TypeString`, `Variant.TypeObject`, `Variant.TypeBoolean`, `Variant.TypeColor`,
`Variant.TypeArray`, … .

> **Note:** because every integer is stored with code 3, compare `v.Type` with
> `Variant.TypeInt64`, not with `Variant.TypeInteger`/`Variant.TypeInt32` (code 2), which a
> variant never reports.

### Taking values out

A `Variant` converts implicitly to any type when it is assigned, passed or returned:

```basic
Dim v As Variant = "12"
Dim n As Integer = v          ' 12 (the string is parsed like Val)
Dim d As Double = v           ' 12.0
Dim s As String = v           ' "12"
```

The accessor properties do the same explicitly: `StringValue`, `IntegerValue`, `Int64Value`,
`Int32Value`, `DoubleValue`, `SingleValue`, `CurrencyValue`, `BooleanValue`, `ColorValue`,
`ObjectValue`. Further members: `Type`, `IsNull`, `IsNumeric`, `IsArray`, `Hash`.

Conversion rules at run time:

* to a number: integers and colors keep their value, doubles are truncated when an integer is
  wanted, `Boolean` gives 0/1, strings are parsed like `Val`, anything else gives 0;
* to `Boolean`: non-zero numbers are `True`, strings are `True` only for the text `"true"`
  (any case), objects are `True`, `Nil` is `False`;
* to `String`: numbers are formatted like `Str`, `Boolean` gives `"True"`/`"False"`, a color
  gives `&h00RRGGBB`, an object gives its class name, `Nil` gives `""`;
* to an object type: the stored object (a run-time type check happens on use); a variant that
  holds a non-object value raises `TypeMismatchException`.

### Variants in expressions

* A `Variant` combined with a typed value takes the **type of the other operand**:
  `v + 1` is integer addition, `v + "x"` is string concatenation, `v = "Red"` is a string
  comparison. A `UInt64` from 2^63 in a variant is therefore compared with another `UInt64`, not
  with an `Integer`.
* `+` between two variants joins them when both hold strings (`"1" + "2"` gives `"12"`). When
  both hold integers (or `Boolean` values) it is an integer addition; any other combination
  (for example a string and a number) is added as `Double`.
* In the other arithmetic operations, two variants are both converted to `Double`.
* Two variants in a comparison are compared by content: numerically when both are numbers (or
  one is a number and the other a numeric string), objects by identity, otherwise as strings
  without regard to case.
* `v = Nil`, `v Is Nil` and `IsNull(v)` test for an empty variant.

## Objects and Nil

Variables of a class or interface type hold a **reference** to an object or `Nil`. See
[classes.md](classes.md). `Object` is the common superclass of every class; any object can be
stored in an `Object` variable.

## Value types and reference types

| Behaves like a value (copied on assignment) | Behaves like a reference (shared on assignment) |
|---------------------------------------------|-------------------------------------------------|
| integers, `Single`, `Double`, `Boolean`, `Color`, `Ptr`, enumerations | objects, arrays, delegates |
| `String` (immutable, so sharing is invisible) | |
| `Variant` (the box is copied; an object inside it is shared) | |

```basic
Dim a() As Integer = Array(1, 2, 3)
Dim b() As Integer = a        ' b and a are the same array
b.Append 4
Print Str(a.Ubound)           ' 3
```

## Implicit conversions

The compiler converts automatically in assignments, argument passing and return statements
in these cases:

| From | To |
|------|----|
| any integer type | any other integer type, `Single`, `Double`, `Color`, `Ptr` |
| `Single`, `Double` | the other floating-point type; integer types (truncating) |
| `Color`, `Ptr` | integer types |
| `Nil` | object types, `Variant`, `Ptr`, arrays, delegates |
| a class | any of its superclasses and any interface it implements |
| anything | `Variant` |
| `Variant` | anything |
| `MemoryBlock` | `Ptr`, `String` (and back) |
| an object with `Operator_Convert` | the type it converts to (see [operator-overloading.md](operator-overloading.md)) |
| a method address (`AddressOf`) | a compatible delegate type |

Everything else needs an explicit conversion. In particular there is **no** implicit conversion
between numbers and strings, between `Boolean` and numbers, or from a superclass to a
subclass.

```basic
Dim n As Integer = 7
Dim s As String = Str(n)          ' number → string
Dim back As Integer = Val(s)      ' string → number (decimals are cut off)
Dim o As Object = New Dictionary
Dim d As Dictionary = Dictionary(o) ' explicit downcast
```

## Explicit conversions

| Expression | Result |
|------------|--------|
| `Str(x)`, `CStr(x)`, `x.ToString` | number or Boolean as text |
| `Str(x, format)`, `Format(x, format)` | number formatted with a pattern (see [strings.md](strings.md#numbers-and-text)) |
| `Val(s)`, `CDbl(s)`, `s.ToDouble` | text as `Double` (leading number, `&h`/`&b`/`&o` prefixes understood, 0 if none) |
| `s.ToInteger`, `s.ToInt64` | text as `Integer`, exact over the whole range |
| `Integer.FromString(s)`, `Integer.Parse(s)`, `Double.FromString(s)`, `Boolean.FromString(s)` | parse helpers of the framework |
| `CType(x, T)` | conversion to *T* where an implicit one exists, a checked object cast, or `Boolean` → integer (1/0) |
| `ClassName(obj)` | checked downcast; raises `IllegalCastException` if `obj` is not a *ClassName* |
| `EnumName(n)` | integer as an enumeration value |
| `Ptr(n)` | integer as an address |

```basic
Dim shapes() As Object
shapes.Append New Dictionary
Try
  Dim wrong As FolderItem = FolderItem(shapes(0))
Catch e As IllegalCastException
  Print e.Message                 ' cannot cast Dictionary to FolderItem
End Try
```
