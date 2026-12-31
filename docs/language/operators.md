# Operators and expressions

## Precedence

From the tightest binding to the loosest. Operators on the same line have equal precedence
and are evaluated from left to right (except `:`).

| Level | Operators | Notes |
|-------|-----------|-------|
| 1 | `.member`, `(arguments)` | member access, calls, array indexes |
| 2 | `^` | exponentiation |
| 3 | unary `-`, unary `+` | `-2 ^ 2` is `-(2 ^ 2)` = -4 |
| 4 | `*`, `/` | |
| 5 | `\` | integer division |
| 6 | `Mod` | remainder |
| 7 | `+`, `-` | addition, subtraction, string concatenation |
| 8 | `=`, `<>`, `<`, `>`, `<=`, `>=`, `Is`, `IsA` | comparisons |
| 9 | `Not` | logical / bitwise negation |
| 10 | `And` | |
| 11 | `Or`, `Xor` | |
| 12 | `:` | builds a `Pair`; right-associative |

`New`, `AddressOf`, `WeakAddressOf`, `RaiseEvent`, `If(…)` and `CType(…)` are operands of
their own (level 1).

Consequences that are easy to overlook:

```basic
Print Str(7 \ 2 * 2)        ' 1   – the same as 7 \ (2 * 2)
Print Str(10 Mod 3 * 2)     ' 4   – the same as 10 Mod (3 * 2)
Print Str(2 + 3 * 4 Mod 5)  ' 4   – the same as 2 + ((3 * 4) Mod 5)
Dim ok As Boolean = Not count = 0   ' Not (count = 0)
```

Use parentheses whenever `\` or `Mod` meet `*` or `/`.

## Arithmetic operators

| Operator | Operands | Result |
|----------|----------|--------|
| `a + b` | numbers | sum |
| `a - b` | numbers | difference |
| `a * b` | numbers | product |
| `a / b` | numbers | quotient as `Double` (`Single` if both are `Single`) |
| `a \ b` | numbers | integer quotient, truncated towards zero |
| `a Mod b` | numbers | remainder; its sign follows `a` |
| `a ^ b` | numbers | power, always `Double` |
| `-a` | number | negation |

```basic
Print Str(7 / 2)       ' 3.5
Print Str(7 \ 2)       ' 3
Print Str(-7 \ 2)      ' -3
Print Str(7 Mod 2)     ' 1
Print Str(-7 Mod 3)    ' -1
Print Str(7.5 Mod 2)   ' 1.5   (floating-point remainder)
Print Str(2 ^ 10)      ' 1024
Print Str(2 ^ -1)      ' 0.5
```

Details:

* The result type of `+`, `-`, `*` and `Mod` follows the operand types as described in
  [types.md](types.md#result-type-of-integer-arithmetic): integer operands give an integer,
  any `Double` gives a `Double`.
* `\` converts floating-point operands to `Integer` (truncating) **before** dividing:
  `7.9 \ 2` is `3`.
* Integer `\` and `Mod` by zero give `0`. Floating-point `/` by zero gives `INF`, `-INF` or
  `NaN`.
* Integer overflow wraps around silently. This includes the smallest value of a signed type
  divided by `-1` (`Int32` −2147483648 `\ -1` gives −2147483648); the matching `Mod -1` is `0`.

## String concatenation

`+` concatenates two strings. A number is **not** converted automatically; use `Str`,
`Format` or `.ToString`:

```basic
Dim n As Integer = 3
Dim s As String = "Items: " + Str(n)           ' fine
' Dim t As String = "Items: " + n              ' error: operator Add cannot be applied to String and Integer
s += "!"
```

## Comparison operators

`=`, `<>`, `<`, `>`, `<=`, `>=` return a `Boolean`.

| Operands | Allowed comparisons | Rule |
|----------|---------------------|------|
| numbers (any mix) | all | numeric, after converting to a common type |
| strings | all | **case-insensitive**, character by character |
| `Boolean`, `Color`, `Ptr` | `=`, `<>` | equality |
| objects, `Nil` | `=`, `<>` | identity (same object), unless the class defines `Operator_Compare` |
| arrays, `Nil` | `=`, `<>` | identity |
| `Variant` with a typed value | all | the variant is converted to the other type |
| `Variant` with `Variant` | all | by content, see [types.md](types.md#variants-in-expressions) |

```basic
Print Str("Apple" = "APPLE")      ' True
Print Str("apple" < "Banana")     ' True
Print Str(StrComp("apple", "APPLE", 0))   ' 1  – binary, case-sensitive comparison
Print Str(3 = 3.0)                ' True
```

For a case-sensitive test use `StrComp(a, b, 0) = 0` or `a.Compare(b, 0) = 0` (see
[strings.md](strings.md#comparing-strings)).

Strings cannot be compared with `Nil`.

## `Is`

`a Is b` is `True` when both operands refer to the same object (or both are `Nil`). Unlike
`=`, it never calls an overloaded `Operator_Compare`.

```basic
Dim a As New Dictionary
Dim b As Dictionary = a
Dim c As New Dictionary
Print Str(a Is b)     ' True
Print Str(a Is c)     ' False
If c Is Nil Then Print "no dictionary"
```

## `IsA`

`expression IsA TypeName` tests at run time whether an object is an instance of a class (or
of a subclass of it), or implements an interface. `Nil` is never an instance of anything.
The left operand may also be a `Variant` holding an object.

```basic
Dim items() As Object
items.Append New Dictionary
items.Append New RuntimeException
For Each o As Object In items
  If o IsA RuntimeException Then Print "an exception"
Next

Dim v As Variant = New Dictionary
Print Str(v IsA Dictionary)          ' True
```

`Select Case` has a matching `Case IsA` form ([control-flow.md](control-flow.md#select-case)).

## Logical and bitwise operators

`And`, `Or`, `Xor` and `Not` work on `Boolean` values and on integers.

**On Booleans** they are logical operators. `And` and `Or` are **short-circuit**: the right
operand is evaluated only when needed.

```basic
If customer <> Nil And customer.IsActive Then   ' safe: IsActive is not read when customer is Nil
  Print "active"
End If
Print Str(True Xor False)    ' True
```

**On integers** they work bit by bit:

```basic
Print Str(12 And 10)     ' 8
Print Str(12 Or 3)       ' 15
Print Str(5 Xor 3)       ' 6
Print Str(Not 0)         ' -1
Dim flags As Integer = &b0101
If (flags And &b0100) <> 0 Then Print "bit 2 set"
```

Mixing a Boolean with an integer is an error. The functions `BitwiseAnd`, `BitwiseOr`,
`BitwiseXor` and the `Bitwise` module (`Bitwise.ShiftLeft`, `Bitwise.ShiftRight`,
`Bitwise.OnesComplement`, …) offer the same operations as calls; see the
[framework](../framework/core.md).

## The inline conditional `If()`

```
If(condition, valueIfTrue, valueIfFalse)
```

Evaluates `condition` and then **only** the selected branch.

```basic
Dim label As String = If(count = 1, "item", "items")
Dim safeRatio As Double = If(total = 0, 0.0, part / total)
```

Both branches must have compatible types: equal types, two numeric types (the result is the
wider type), or one type that converts directly to the other (for example a subclass and its
superclass, or `Nil` and an object type).

## `CType`

```
CType(expression, Type)
```

Converts explicitly. It accepts every conversion that would happen implicitly, an object cast
(checked at run time like `ClassName(x)`), and `Boolean` to an integer type (1 or 0).

```basic
Dim n As Integer = CType(3.9, Integer)      ' 3
Dim one As Int32 = CType(True, Int32)       ' 1
Dim d As Dictionary = CType(someObject, Dictionary)
```

`CType` does not parse strings; use `Val` or `.ToInteger` for that.

## `New`

`New ClassName[(arguments)]` creates an object and runs the matching constructor. It can be
used anywhere an expression is expected:

```basic
Dim parts() As Pair
parts.Append New Pair("width", 120)
Print New Date(2024, 5, 1).SQLDate
```

## `AddressOf` and `WeakAddressOf`

`AddressOf method` produces a reference to a method that can be stored in a delegate or passed
to `AddHandler`. `WeakAddressOf method` does the same without keeping the method's object alive.
See [delegates-events.md](delegates-events.md).

## The Pair operator

`left : right` creates a `Pair` object whose `Left` and `Right` properties are `Variant`s. The
operator has the lowest precedence and groups from the right, so `a : b : c` is
`a : (b : c)`.

```basic
Dim p As Pair = "width" : 640
Print p.Left.StringValue + " = " + p.Right.StringValue   ' width = 640

Dim d As New Dictionary("red" : &cFF0000, "green" : &c00FF00)
```

Because of this operator, a colon cannot be used to put two statements on one line.

## Compound assignment

`+=`, `-=`, `*=` and `/=` are statements, not operators; see
[variables.md](variables.md#assignment).

## Operator overloading

Classes can give `+`, `-`, comparisons and other operators their own meaning; see
[operator-overloading.md](operator-overloading.md).

## A note on parentheses at the start of a statement

A statement that starts with a method name followed by a parenthesis treats the parenthesis
as the method's argument list. `Print (a + b) * 2` is therefore read as `Print(a + b)`
followed by unexpected text. Write `Print Str((a + b) * 2)` or assign to a variable first.
