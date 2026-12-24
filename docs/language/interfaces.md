# Interfaces

An **interface** is a named set of method signatures without implementation. A class that
*implements* the interface promises to provide all of those methods. Code can then work with
any object that implements the interface, regardless of its class hierarchy.

## Declaring an interface

In the `.tsbnb` format:

```basic
Interface Exportable
  Function FileExtension() As String
  Function ExportText() As String
  Sub MarkExported(when As Date)
End Interface
```

Each line is one method signature. (A signature may also be followed by an empty
`End Sub` / `End Function`.) Interfaces contain **methods only**: properties, computed
properties, constants and events are not allowed ("interfaces cannot have properties"). Use a
getter method, and if needed a setter method with an `Assigns` parameter, instead of a
property.

## Implementing an interface

```basic
Class Invoice Implements Exportable
  Property Number As Integer
  Property Total As Double
  Property ExportedAt As Date

  Function FileExtension() As String
    Return "csv"
  End Function

  Function ExportText() As String
    Return Str(Number) + ";" + Format(Total, "0.00")
  End Function

  Sub MarkExported(when As Date)
    ExportedAt = when
  End Sub
End Class
```

* A class lists the interfaces after `Implements`, separated by commas; `Inherits` may come
  before it.
* Every method of the interface must exist in the class (or be inherited from a superclass)
  with the same name and the same parameter types. A missing method is a compile-time error:
  "class `Invoice` does not implement `Exportable.MarkExported`".
* A subclass of an implementing class implements the interface too, and may override the
  methods.

## Using interface types

An interface name can be used as the type of a variable, a property, a parameter, a function
result or an array element. Any object of an implementing class converts to it implicitly, and
an interface value converts to `Object` (`New WeakRef(item)`, `Dim o As Object = item`).

```basic
Sub ExportAll(items() As Exportable)
  For Each item As Exportable In items
    Print item.FileExtension + ": " + item.ExportText
    item.MarkExported(New Date)
  Next
End Sub

Dim batch() As Exportable
batch.Append New Invoice
batch.Append New CustomerList      ' another class implementing Exportable
ExportAll(batch)
```

A call through an interface reference runs the method of the object's actual class.

To get back from an interface reference to the class, test with `IsA` and cast:

```basic
Dim e As Exportable = batch(0)
If e IsA Invoice Then
  Dim inv As Invoice = Invoice(e)
  Print Str(inv.Total)
End If
```

`IsA` also works with interface names: `If obj IsA Exportable Then …`.

## Interfaces extending interfaces

An interface can include the methods of other interfaces. In the `.tsbnb` format list them after
`Implements` in the interface header:

```basic
Interface Named
  Function Name() As String
End Interface

Interface Shape Implements Named
  Function Area() As Double
End Interface
```

A class that implements `Shape` must provide `Area` **and** `Name`, and its objects can be used as
`Shape` and as `Named`.

## Iteration: Iterable and Iterator

The framework defines two interfaces that make a class usable in `For Each`:

```basic
Interface Iterable
  Function GetIterator() As Iterator
End Interface

Interface Iterator
  Function MoveNext() As Boolean      ' advance; False when there are no more elements
  Function Value() As Variant         ' the current element
End Interface
```

`For Each x In collection` calls `GetIterator` once, then `MoveNext` before each iteration, and
assigns `Value` (converted to the loop variable's type) to the loop variable.

```basic
Class Countdown Implements Iterable
  Property From As Integer
  Sub Constructor(start As Integer)
    From = start
  End Sub
  Function GetIterator() As Iterator
    Return New CountdownIterator(From)
  End Function
End Class

Class CountdownIterator Implements Iterator
  Private Property mCurrent As Integer
  Sub Constructor(start As Integer)
    mCurrent = start + 1
  End Sub
  Function MoveNext() As Boolean
    mCurrent = mCurrent - 1
    Return mCurrent > 0
  End Function
  Function Value() As Variant
    Return mCurrent
  End Function
End Class
```

```basic
For Each n As Integer In New Countdown(3)
  Print Str(n)          ' 3, 2, 1
Next
```

## Notes

* Interfaces cannot be instantiated with `New`.
* An interface cannot be used as a superclass (`Inherits SomeInterface` is an error).
* Comparing interface references with `=`, `<>` or `Is` compares object identity.
