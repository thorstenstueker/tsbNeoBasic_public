# Arrays

An array is an ordered, resizable sequence of elements of one type. Indexes start at **0**.
Arrays are reference types: assigning an array to another variable or passing it to a method
shares the same array.

## Declaring arrays

```
Dim name(upperBound) As Type
Dim name() As Type [= arrayExpression]
Dim name(upper1, upper2 [, upper3 [, upper4]]) As Type
```

The number in parentheses is the **upper bound** (the highest index), not the element count.

```basic
Dim temperatures(6) As Double     ' 7 elements: indexes 0 … 6, all 0
Dim names() As String             ' empty array, Ubound = -1
Dim board(7, 7) As Integer        ' 8 × 8 elements
Dim primes() As Integer = Array(2, 3, 5, 7, 11)
Dim words() As String = Split("one two three", " ")
```

An upper bound of `-1` creates an empty array. The bounds may be any integer expressions.

Elements start with the default value of the element type (`0`, `""`, `False`, `Nil`, …).

Array **properties** are declared the same way:

```basic
Class Histogram
  Property Buckets(9) As Integer       ' 10 buckets, created with the object
  Property Labels() As String          ' starts empty
End Class
```

## Accessing elements

```basic
Dim days() As String = Array("Mon", "Tue", "Wed")
Print days(0)            ' Mon
days(2) = "Wednesday"
Print Str(days.Ubound)   ' 2
```

Every access is bounds-checked. An index outside `0 … Ubound` raises an
`OutOfBoundsException` whose message names the index and the upper bound:

```basic
Try
  Print days(5)
Catch e As OutOfBoundsException
  Print e.Message        ' index 5 is out of bounds (Ubound = 2)
End Try
```

## Size: Ubound, Count, Redim

| Expression | Result |
|------------|--------|
| `a.Ubound`, `Ubound(a)`, `a.LastIndex`, `a.LastRowIndex` | highest index (-1 for an empty array) |
| `a.Count` | number of elements (`Ubound + 1`) |
| `a.FirstRowIndex` | always 0 |
| `Redim a(n)`, `a.ResizeTo(n)` | change the upper bound to *n* |

`Redim` on a one-dimensional array **keeps** the existing elements up to the new size; new
elements get the default value. `Redim a(-1)` empties the array.

```basic
Dim buffer() As Integer = Array(1, 2, 3)
Redim buffer(4)        ' 1, 2, 3, 0, 0
Redim buffer(1)        ' 1, 2
buffer.ResizeTo(-1)    ' empty
```

A `Dim` or `Redim` whose size does not fit into memory (also when the element count of a
multi-dimensional array would overflow) raises an `OutOfMemoryException`, which can be caught.
A `Redim` that fails leaves the array as it was.

## Adding and removing elements

| Statement / expression | Effect |
|------------------------|--------|
| `a.Append value`, `a.Add value`, `a.AddRow value` | add at the end |
| `a.Insert index, value`, `a.AddAt index, value`, `a.AddRowAt index, value` | insert before *index* (`index = Count` appends) |
| `a.Remove index`, `a.RemoveAt index`, `a.RemoveRowAt index` | remove the element at *index* |
| `a.Pop` | remove the last element and return it |
| `a.RemoveAll`, `a.RemoveAllRows` | remove all elements |

`Append`, `Insert` and their synonyms are statements; they cannot be used inside an expression.

```basic
Dim queue() As String
queue.Append "first"
queue.Append "second"
queue.Insert 0, "urgent"           ' urgent, first, second
queue.Remove 1                     ' urgent, second
Dim job As String = queue.Pop      ' job = "second"; queue = urgent
```

`Pop` on an empty array raises `OutOfBoundsException`.

## Searching and ordering

| Method | Effect |
|--------|--------|
| `a.IndexOf(value [, start])` | index of the first element equal to *value* (from *start*), or -1 |
| `a.Sort` | sort ascending |
| `a.Sort(AddressOf compare)` | sort with a comparison function (see below) |
| `a.SortWith(b [, c [, d]])` | sort `a` and reorder up to three other arrays of the same size in the same way |
| `a.Shuffle` | random order |

```basic
Dim scores() As Integer = Array(70, 95, 82)
Dim players() As String = Array("Kim", "Lou", "Max")
scores.SortWith(players)
' scores: 70, 82, 95   players: Kim, Max, Lou
Print Str(scores.IndexOf(95))   ' 2
```

Comparison rules:

* `IndexOf` and `Sort` compare strings **without regard to case** (`"b"` equals `"B"`).
* Numbers sort numerically; `Boolean` sorts `False` before `True`.
* Object arrays are searched by identity. `Sort` without arguments does not support object
  arrays; sort an array of keys with `SortWith` instead.
* `a.Sort(AddressOf compare)` sorts with a comparison function
  `Function compare(x As T, y As T) As Integer` (`T` is the element type): a negative result puts
  `x` first, a positive one `y`, `0` keeps their order. The sort is stable. A function with other
  parameter types is an error.
* `SortWith` raises `OutOfBoundsException` if the arrays differ in size.

## The `Array()` function

`Array(value, value, …)` builds a new one-dimensional array from its arguments. The element type
is the common type of the values: mixed integer and floating-point values give a `Double()`
array; values that cannot be unified (for example strings and numbers) are an error.

```basic
Dim mixed() As Double = Array(1, 2.5, 3)
Dim flags() As Boolean = Array(True, False)
```

To build a `Variant()` array with mixed contents, append the values one by one.

## Iterating

```basic
For i As Integer = 0 To scores.Ubound
  Print Str(i) + ": " + Str(scores(i))
Next

For Each s As Integer In scores
  Print Str(s)
Next
```

`For Each` gives a copy of each element; see [control-flow.md](control-flow.md#for-each--next).

## Splitting and joining strings

```basic
Dim fields() As String = Split("2024-05-17", "-")    ' "2024", "05", "17"
Dim csv As String = Join(fields, ";")                 ' 2024;05;17
Dim parts() As String = "a,b,,c".Split(",")           ' "a", "b", "", "c"
```

`Split` without a separator splits at spaces; `Join` without a separator joins with a space.
`Split` of the empty string returns an empty array. The separator is matched without regard to
case. See [strings.md](strings.md#fields-splitting-and-joining).

## Arrays as parameters and results

```basic
Function Sum(values() As Double) As Double
  Dim t As Double
  For Each v As Double In values
    t = t + v
  Next
  Return t
End Function

Function Squares(n As Integer) As Integer()
  Dim r() As Integer
  For i As Integer = 1 To n
    r.Append i * i
  Next
  Return r
End Function
```

The parameter type can also be written `values As Double()`. Because the array is passed by
reference, a method can modify the caller's elements (and resize the array). Use `ByRef` only
if the method should be able to replace the caller's array with a different one.

## Arrays and Nil

An array variable can be compared with `Nil` (and with another array, by identity).
A declared array is never `Nil`; it starts empty. After `a = Nil` it is: every use, also
`a.Add value`, raises a `NilObjectException` at that statement. Arrays can be stored in a `Variant`.

## Multi-dimensional arrays

Arrays with two to four dimensions are declared with several bounds separated by commas.
Elements are addressed with one index per dimension.

```basic
Dim grid(2, 3) As Integer           ' 3 rows × 4 columns
For r As Integer = 0 To Ubound(grid, 1)
  For c As Integer = 0 To Ubound(grid, 2)
    grid(r, c) = r * 10 + c
  Next
Next
Print Str(grid(2, 3))               ' 23
```

* `Ubound(a, dimension)` and `a.Ubound(dimension)` (also `LastIndex(dimension)`) return the upper bound of one dimension (dimensions count from 1).
* `Redim a(u1, u2)` changes the shape and **resets all elements** to their default value.
  `a.ResizeTo(u1, u2)` does the same.
* Each index is checked against its own dimension
  (`index 5 of dimension 1 is out of bounds (Ubound = 4)`).
* Parameters of a multi-dimensional array type are written `name(,) As Type` (two dimensions),
  `name(,,) As Type` (three).
* The list methods (`Append`, `Insert`, `Remove`, `Sort`, …) are meant for one-dimensional
  arrays.

```basic
Function Trace(m(,) As Double) As Double
  Dim t As Double
  For i As Integer = 0 To Min(Ubound(m, 1), Ubound(m, 2))
    t = t + m(i, i)
  Next
  Return t
End Function
```

## Not supported

* Arrays of arrays (`Dim jagged()() As Integer`). Use an array of objects that each hold an
  array, or a multi-dimensional array.
* More than four dimensions.
* Lower bounds other than 0.
