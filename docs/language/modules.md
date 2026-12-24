# Modules

A **module** groups methods, global variables, constants and types that do not belong to a
particular object. There is exactly one copy of a module's data for the whole program; modules
are never instantiated.

## Declaring a module

```basic
Module Geo
  Const kEarthRadiusKm As Double = 6371.0

  Property LastDistance As Double
  Protected Property Calls As Integer
  Private Property mCache As New Dictionary

  Function Distance(fromKm As Double, toKm As Double) As Double
    Calls = Calls + 1
    LastDistance = Abs(toKm - fromKm)
    Return LastDistance
  End Function

  Protected Function Version() As String
    Return "1.0"
  End Function

  Enum Unit
    Kilometres
    Miles
  End Enum

  Class Point
    Property Lat As Double
    Property Lon As Double
  End Class
End Module
```

A module can contain:

* properties (global variables), see [below](#module-properties);
* methods (`Sub`, `Function`), including [extension methods](procedures.md#extends);
* constants, enumerations, structures and delegate declarations;
* external method declarations (`Declare`), see [declares.md](declares.md);
* nested classes and interfaces.

Modules have no `Me`/`Self`, no constructors and no events.

## Visibility of module members

The access modifier of a module member decides **how** it is reached:

| Modifier (`.tsbnb`) | Reached from other items as | Reached inside the module as |
|---------------------|-----------------------------|------------------------------|
| none, `Public` or `Global` | `Name` **or** `Module.Name` | `Name` |
| `Protected` | `Module.Name` only | `Name` |
| `Private` | not reachable (compile error) | `Name` |

With the module above:

```basic
Dim d As Double = Distance(10, 25)      ' global member: no prefix needed
Print Str(LastDistance)                 ' 15
Print Str(Geo.kEarthRadiusKm)           ' qualification is always allowed
Print Geo.Version                       ' Protected: must be qualified
' Print Version                         ' error: unknown identifier `Version`
```

Use `Protected` members to avoid name clashes: two modules can each have a protected
`Version` function, used as `Geo.Version` and `Billing.Version`. Global members with the same
name in different modules are merged into one overload set.

In API 1 text projects the same three levels appear as the scopes *Global*, *Public* and
*Private* of the member (flags `&h0`, `&h1`, `&h21`); a member with *Public* scope corresponds to
`Protected` above.

`Private` is enforced: using `Geo.mCache` from another item is an error ("`mcache` is private
in `Geo`"). Code inside the module, including classes and modules nested in it, can use its
private members.

## Module properties

Module properties are global variables. They exist for the whole run of the program and are
initialised once at program start, before the application's first event. Do not rely on a
particular order between the initialisers of different properties.

```basic
Module AppState
  Property LoggedIn As Boolean
  Property UserName As String = "guest"
  Property Recent() As String
  Property Settings As New Dictionary
End Module
```

The initial value must be a simple expression (a literal, a constant, `New ClassName`, a
simple call). Complicated initialisations belong in a method called from
the application's start event; otherwise the compiler reports "property initializer is too
complex".

Computed properties in modules work like their class counterparts and are used like global
variables.

## Nested classes

A class declared inside a module is named `Module.Class` from outside. Inside the module the
short name works.

```basic
Dim p As New Geo.Point
p.Lat = 52.5
```

Classes nested in a module can use the module's members without a prefix.

Modules can be nested in modules as well. From outside, a member of the inner module is
written `Outer.Inner.Member`; inside the outer module `Inner.Member` is enough.

## Enumerations and structures in modules

An enumeration or structure declared in a module is referred to as `Module.Name`; a global one
(no modifier) also by its short name:

```basic
Dim u As Geo.Unit = Geo.Unit.Miles
If u = Unit.Miles Then Print "imperial"
```

See [enums-structures.md](enums-structures.md).

## Modules versus shared class members

Both give you functionality without an object. Prefer a module for general helpers and global
state; prefer `Shared` members when the functionality belongs to a class (for example a factory
method `Shared Function FromFile(path As String) As Document`).
