# Control flow

All conditions (`If`, `ElseIf`, `While`, `Do … Until/While`, `If()`) must be `Boolean`
expressions; a `Variant` is converted to `Boolean`. Numbers are not accepted as conditions.

## If … Then … End If

```
If condition Then
  statements
[ElseIf condition Then
  statements]…
[Else
  statements]
End If
```

```basic
If temperature > 30 Then
  Print "hot"
ElseIf temperature < 5 Then
  Print "cold"
Else
  Print "mild"
End If
```

`Else If` (two words) is accepted as a synonym of `ElseIf`. `End If` may be shortened to
`End` (the same applies to the other block statements).

### Single-line If

```
If condition Then statement [Else statement]
```

When something follows `Then` on the same line, the `If` ends at the end of that line and no
`End If` is written. Each branch holds exactly one statement.

```basic
If retries = 0 Then Return False
If value < 0 Then value = 0 Else value = value * 2
If Not found Then Print "missing" Else Print "found"
```

## Select Case

```
Select Case expression
Case pattern [, pattern]…
  statements
…
[Case Else
  statements]
End Select
```

The expression is evaluated **once**. The `Case` arms are tested from top to bottom and the
first matching arm runs; there is no fall-through to the next arm. `Case Else` (or a bare
`Else`) runs when no arm matched.

Patterns:

| Pattern | Matches when |
|---------|--------------|
| `value` | expression `=` value |
| `low To high` | low ≤ expression ≤ high |
| `Is op value` | expression *op* value, where *op* is `=`, `<>`, `<`, `>`, `<=` or `>=` |
| `IsA ClassName` | the expression (an object or a `Variant` holding one) is a *ClassName* |

Several patterns separated by commas match when any of them matches. The comparison rules of
the `=` operator apply, so string cases ignore case.

```basic
Select Case httpStatus
Case 200, 204
  Print "ok"
Case 300 To 399
  Print "redirect"
Case Is >= 500
  Print "server error"
Case Else
  Print "client error " + Str(httpStatus)
End Select

Select Case command
Case "quit", "exit"
  running = False
Case "help"
  ShowHelp
End Select
```

`Select Case True` with Boolean cases is a readable alternative to a long `ElseIf` chain:

```basic
Select Case True
Case age < 13
  category = "child"
Case age < 20
  category = "teen"
Else
  category = "adult"
End Select
```

`Case IsA` dispatches on the class of an object. Put subclasses before their superclasses,
because the first match wins:

```basic
For Each err As RuntimeException In problems
  Select Case err
  Case IsA NilObjectException
    Print "missing object"
  Case IsA OutOfBoundsException
    Print "bad index"
  Case IsA RuntimeException
    Print "other error: " + err.Message
  End Select
Next
```

## For … Next

```
For counter [As Type] = start To end [Step increment]
  statements
Next [counter]

For counter [As Type] = start DownTo end [Step decrement]
  statements
Next [counter]
```

```basic
For i As Integer = 1 To 5
  Print Str(i * i)
Next

For row As Integer = 10 DownTo 1 Step 3     ' 10, 7, 4, 1
  Print Str(row)
Next

For x As Double = 0 To 1 Step 0.25          ' 0, 0.25, 0.5, 0.75, 1
  Print Str(x)
Next
```

Rules:

* The counter must be numeric. With `As Type` it is a new variable that exists only inside
  the loop; without it an existing variable (local, property, …) is used and keeps its last
  value after the loop (the first value that failed the test).
* `start` and `Step` are evaluated once. The `end` expression is evaluated **before every
  iteration**, so `For i = 0 To list.Ubound` sees changes to the array made inside the loop.
* `Step` defaults to 1. With `To`, a negative step counts down (the loop runs while
  counter ≥ end). With `DownTo`, the step is subtracted and should be positive.
* If the start value is already past the end, the body does not run at all.
* `Next` may repeat the counter name (`Next i`); it is not checked.

## For Each … Next

```
For Each element [As Type] In collection
  statements
Next [element]
```

Iterates over

* the elements of a one-dimensional **array**, from index 0 to `Ubound`;
* the entries of a **Dictionary** (each element is a `DictionaryEntry` with `Key` and `Value`);
* any object that implements the **`Iterable`** interface (see
  [interfaces.md](interfaces.md#iteration-iterable-and-iterator)).

```basic
Dim fruits() As String = Array("apple", "pear", "plum")
For Each f As String In fruits
  Print f.Uppercase
Next

Dim stock As New Dictionary
stock.Value("apple") = 12
stock.Value("pear") = 3
For Each entry As DictionaryEntry In stock
  Print entry.Key.StringValue + ": " + entry.Value.StringValue
Next

For Each k As Variant In stock.Keys      ' Keys returns a Variant array
  Print k.StringValue
Next
```

The loop variable receives a **copy** of each element: assigning to it does not change the
array. When the element type is wider than the variable's type (for example an `Object()` array
iterated with `As Dictionary`), each element is cast with a run-time check
(`IllegalCastException` on a mismatch).

## While … Wend

```
While condition
  statements
Wend
```

The condition is tested before each iteration. `End While` may be used instead of `Wend`.

```basic
Dim n As Integer = 27
Dim steps As Integer
While n <> 1
  If n Mod 2 = 0 Then n = n \ 2 Else n = 3 * n + 1
  steps = steps + 1
Wend
Print Str(steps)       ' 111
```

## Do … Loop

```
Do [Until condition | While condition]
  statements
Loop [Until condition | While condition]
```

The condition can be tested at the top, at the bottom, at both places, or not at all (an
endless loop left with `Exit`). `Until` loops while the condition is `False`, `While` loops while
it is `True`.

```basic
Dim line As String
Do
  line = Input
Loop Until line <> ""

Do While queue.Ubound >= 0
  Process(queue.Pop)
Loop

Do
  If Ready Then Exit Do
  App.DoEvents(10)
Loop
```

## Exit

| Statement | Effect |
|-----------|--------|
| `Exit` | leaves the innermost loop; outside any loop it leaves the method |
| `Exit For`, `Exit While`, `Exit Do` | leaves the innermost loop of that kind |
| `Exit For counter` | the same; the counter name is allowed for readability |
| `Exit Sub`, `Exit Function` | leaves the method (like `Return` without a value) |
| `Exit Select` | leaves the innermost `Select Case`; execution continues after `End Select` |

```basic
For i As Integer = 0 To names.Ubound
  If names(i) = wanted Then
    foundAt = i
    Exit For
  End If
Next
```

A `Select Case` arm ends at the next `Case` anyway; `Exit Select` leaves it early. A plain
`Exit` (or `Continue`) inside a `Select Case` refers to the loop around it, not to the
`Select Case`.

## Continue

| Statement | Effect |
|-----------|--------|
| `Continue` | starts the next iteration of the innermost loop |
| `Continue For`, `Continue While`, `Continue Do` | the next iteration of the innermost loop of that kind |
| `Continue For counter` | the same, naming the loop by its counter |

```basic
For Each word As String In words
  If word.Length < 3 Then Continue
  Print word
Next
```

`Continue` in a `For` loop still performs the step; in a `Do … Loop Until` it evaluates the
bottom condition.

## Return

```
Return [expression]
```

`Return` leaves the current method. In a `Function` (and in a computed property's `Get` block)
it supplies the result; the value is converted to the declared return type. In a `Sub`, a
`Return` with a value is an error.

A function that ends without `Return` returns the default value of its result type (`0`,
`""`, `False`, `Nil`, …), as does a plain `Return` or `Exit Function` in a function.

```basic
Function Classify(n As Integer) As String
  If n < 0 Then Return "negative"
  If n = 0 Then Return "zero"
  Return "positive"
End Function
```

## Call

`Call expression` evaluates a function and discards its result. It is useful for functions
whose result is not needed:

```basic
Call db.Connect
```

A function call can also be written as a statement on its own without `Call` when it has no
parentheses-related ambiguity.

## GoTo

```
GoTo label
…
label:
```

`GoTo label` continues at the line `label:`. A label is a name followed by a colon, alone on its
line; label names are not case-sensitive. The label must be in the same method as the `GoTo`;
otherwise the compiler reports "`GoTo name`: there is no label `name:` in this method". A label
defined twice in one method is an error.

```basic
Sub FindFirst(grid(,) As Integer, wanted As Integer)
  For r As Integer = 0 To Ubound(grid, 1)
    For c As Integer = 0 To Ubound(grid, 2)
      If grid(r, c) = wanted Then GoTo found
    Next
  Next
  Print "not found"
  Return
found:
  Print "found"
End Sub
```

Prefer loops with `Exit` and `Continue` where they express the same thing. Jumps into a loop
body or into or out of a `Try` block are not described here; avoid them.

## Loops and threads

At the end of every loop iteration the program may switch to another cooperative thread. See
[threads-timers.md](threads-timers.md).
