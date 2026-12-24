# Operator overloading

A class can define what operators mean for its objects by implementing methods with special
names. The compiler calls them whenever an operand of the operator is an object of that class.

## Overview

| Method | Used for |
|--------|----------|
| `Operator_Add`, `Operator_Subtract`, `Operator_Multiply`, `Operator_Divide`, `Operator_IntegerDivide`, `Operator_Modulo`, `Operator_Power` | `+`, `-`, `*`, `/`, `\`, `Mod`, `^` |
| `Operator_And`, `Operator_Or`, `Operator_Xor` | `And`, `Or`, `Xor` |
| the same names with the suffix `Right` (`Operator_AddRight`, …) | the operator when the object is the **right** operand |
| `Operator_Compare` | `=`, `<>`, `<`, `>`, `<=`, `>=` |
| `Operator_Convert` | conversion to and from other types |
| `Operator_Subscript` | `obj(index)` reading and writing |
| `Operator_Lookup` | `obj.AnyName` reading and writing |

All of them are ordinary instance methods. They are inherited by subclasses and may be
overloaded with different parameter types.

## Arithmetic and logical operators

For `a op b` where `a` is an object, the compiler looks for an instance method `Operator_Op` of
`a`'s class with one parameter that accepts `b`. If there is none, and `b` is an object, it
looks for `Operator_OpRight` of `b`'s class with a parameter that accepts `a`. The method's
result is the value of the expression.

```basic
Class Vector2
  Property X As Double
  Property Y As Double

  Sub Constructor(x As Double, y As Double)
    Self.X = x
    Self.Y = y
  End Sub

  Function Operator_Add(other As Vector2) As Vector2
    Return New Vector2(X + other.X, Y + other.Y)
  End Function

  Function Operator_Subtract(other As Vector2) As Vector2
    Return New Vector2(X - other.X, Y - other.Y)
  End Function

  Function Operator_Multiply(factor As Double) As Vector2      ' vector * number
    Return New Vector2(X * factor, Y * factor)
  End Function

  Function Operator_MultiplyRight(factor As Double) As Vector2 ' number * vector
    Return New Vector2(X * factor, Y * factor)
  End Function

  Function Length() As Double
    Return Sqrt(X * X + Y * Y)
  End Function

  Function Operator_Convert() As String
    Return "(" + Str(X) + ", " + Str(Y) + ")"
  End Function
End Class
```

```basic
Dim a As New Vector2(1, 2)
Dim b As New Vector2(4, 6)
Dim d As Vector2 = b - a
Print Str(d.Length)               ' 5
Dim e As Vector2 = 2 * a + b      ' Operator_MultiplyRight, then Operator_Add
Dim shown As String = e
Print shown                       ' (6, 10)
a += b                            ' a = a + b
```

In the `…Right` method, the parameter is the *left* operand and `Me` is the right one – for
non-commutative operators such as `-` and `/` compute `parameter op Me`.

## Comparison: Operator_Compare

```basic
Function Operator_Compare(other As T) As Integer
```

Return a negative number when `Me` is smaller than `other`, zero when they are equal and a
positive number when `Me` is larger. All six comparison operators use it: `a < b` becomes
`a.Operator_Compare(b) < 0`, `a = b` becomes `a.Operator_Compare(b) = 0`, and so on. When only the
right operand is an object, its `Operator_Compare` is called and the comparison is mirrored.

```basic
Class Version
  Property Major As Integer
  Property Minor As Integer

  Sub Constructor(major As Integer, minor As Integer)
    Self.Major = major
    Self.Minor = minor
  End Sub

  Function Operator_Compare(other As Version) As Integer
    If other Is Nil Then Return 1
    If Major <> other.Major Then Return Major - other.Major
    Return Minor - other.Minor
  End Function
End Class
```

```basic
Dim installed As New Version(2, 4)
Dim required As New Version(2, 10)
If installed < required Then Print "please update"
Print Str(installed = New Version(2, 4))    ' True – equal by value
Print Str(installed Is New Version(2, 4))   ' False – different objects
```

`Is` always compares identity and never calls `Operator_Compare`. The same holds
for a comparison with the literal `Nil`: `obj = Nil` and `obj <> Nil` only ask whether there is an
object. A variable that is `Nil` still reaches `Operator_Compare` as its argument, so handle `Nil`
inside the method; calling it on an object that is `Nil` raises a `NilObjectException`.

## Conversion: Operator_Convert

### From the object to another type

```basic
Function Operator_Convert() As T
```

Lets an object be used where a *T* is expected: in assignments, arguments, return values, next
to a string in `+` and comparisons, and next to a number or Boolean in arithmetic. A class may
define several of these methods with different return types – the only case in which overloads
may differ by return type alone.

```basic
Class Money
  Property Cents As Integer

  Sub Constructor(cents As Integer)
    Self.Cents = cents
  End Sub

  Function Operator_Convert() As String
    Return Str(Cents \ 100) + "." + Format(Cents Mod 100, "00")
  End Function

  Function Operator_Convert() As Double
    Return Cents / 100
  End Function
End Class
```

```basic
Dim price As New Money(1999)
Dim label As String = price        ' "19.99"
Dim amount As Double = price       ' 19.99
Print "Price: " + price            ' string context
Print Str(price * 2)               ' numeric context: 39.98
```

### From another type to the object

```basic
Sub Operator_Convert(value As T)
```

Lets a value of type *T* be assigned where an object of the class is expected. The compiler
creates a **new object without calling a constructor** (properties get their default values)
and then calls this method on it with the value.

```basic
' in class Money
Sub Operator_Convert(text As String)
  Cents = Val(text) * 100
End Sub
```

```basic
Dim fee As Money = "4.50"
Print Str(fee.Cents)              ' 450
```

`MemoryBlock` uses both directions to convert to and from `String` and `Ptr`.

## Indexing: Operator_Subscript

```basic
Function Operator_Subscript(index As T1 [, …]) As R
Sub Operator_Subscript(index As T1 [, …], Assigns value As R)
```

Makes `obj(index)` readable and, with the `Assigns` overload, writable. The index parameters may
be of any type and there may be several.

```basic
Class SparseRow
  Private Property mCells As New Dictionary

  Function Operator_Subscript(column As Integer) As Double
    Return mCells.Lookup(column, 0.0)
  End Function

  Sub Operator_Subscript(column As Integer, Assigns value As Double)
    mCells.Value(column) = value
  End Sub
End Class
```

```basic
Dim row As New SparseRow
row(1000) = 3.5
Print Str(row(1000) + row(7))      ' 3.5
```

## Dynamic members: Operator_Lookup

```basic
Function Operator_Lookup(name As String) As R
Sub Operator_Lookup(name As String, Assigns value As R)
```

When `obj.Name` refers to a member that the class does not have, the compiler calls
`Operator_Lookup` with the member name as a string. The `Assigns` overload handles
`obj.Name = value`.

```basic
Class Bag
  Private Property mValues As New Dictionary

  Function Operator_Lookup(name As String) As Variant
    Return mValues.Lookup(name, Nil)
  End Function

  Sub Operator_Lookup(name As String, Assigns value As Variant)
    mValues.Value(name) = value
  End Sub
End Class
```

```basic
Dim config As New Bag
config.Port = 8080
config.Host = "localhost"
Print config.Host.StringValue + ":" + config.Port.StringValue    ' localhost:8080
```

Real members always win over `Operator_Lookup`. Because every unknown name is accepted, typing
mistakes in member names of such a class are no longer reported by the compiler.

## Not overloadable

* The unary operators `-` and `Not`.
* `Is`, `IsA`, `+=`-style statements (they use the binary operator) and the `:` Pair operator.
* Assignment itself.
