# Classes and objects

A **class** describes a kind of object: its data (properties) and its behaviour (methods and
events). Objects are created with `New` and handled through references. Every class inherits,
directly or indirectly, from `Object`.

## Declaring a class

In the `.tsbnb` format a class is one file:

```basic
Class Thermostat
  Property Room As String
  Property Target As Double = 21.0
  Private Property mReadings() As Double

  Sub Constructor(room As String)
    Self.Room = room
  End Sub

  Sub Record(value As Double)
    mReadings.Append value
  End Sub

  Function Average() As Double
    If mReadings.Ubound < 0 Then Return 0
    Dim sum As Double
    For Each r As Double In mReadings
      sum = sum + r
    Next
    Return sum / (mReadings.Ubound + 1)
  End Function

  Function NeedsHeating() As Boolean
    Return Average < Target
  End Function
End Class
```

```basic
Dim t As New Thermostat("kitchen")
t.Record(19.5)
t.Record(20.1)
If t.NeedsHeating Then Print t.Room + ": heating on"
```

Header forms:

```
Class Name
Class Name Inherits SuperClass
Class Name Implements Interface1, Interface2
Class Name Inherits SuperClass Implements Interface1
```

In API 1 text projects the same class is a `.xojo_code` file whose members are wrapped in tag
lines; see [program-structure.md](program-structure.md#the-two-source-formats).

## Creating objects

```
New ClassName [ ( arguments ) ]
Dim variable As New ClassName [ ( arguments ) ]
```

`New` allocates the object, sets every property to its declared default value (or the type's
default), and then runs the constructor that matches the arguments.

```basic
Dim a As New Thermostat("hall")
Dim b As Thermostat = New Thermostat("attic")
Dim list() As Thermostat
list.Append New Thermostat("cellar")
```

An object variable that was never assigned is `Nil`. Using a member of `Nil` raises a
`NilObjectException`:

```basic
Dim nobody As Thermostat
Try
  nobody.Record(1)
Catch e As NilObjectException
  Print "no thermostat"
End Try
If nobody Is Nil Then Print "still nothing"
```

Interfaces cannot be instantiated.

## Properties

```
Property Name As Type [= default]
Property Name As New ClassName
Property Name(bounds) As Type
Property Shared Name As Type [= default]
```

(In the `.tsbnb` format the access modifier comes first: `Private Property mCount As Integer`.
A shared property may also be written `Shared Property Name As Type`.)

* The default value is assigned when the object is created; without one, the property starts
  with the default value of its type.
* `As New ClassName` creates an object for the property when the containing object is created.
* Array properties may have a declared upper bound (`Property Slots(7) As Integer`).

Inside the class, properties are used by their bare name (or as `Me.Name` / `Self.Name`);
from outside through an object reference: `t.Target = 22`.

## Computed properties

A computed property looks like a property to its users but runs code on every read
(`Get`) and/or write (`Set`). In the `Set` block the assigned value is available as `value`.

```basic
Class Temperature
  Private Property mCelsius As Double

  Computed Celsius As Double
    Get
      Return mCelsius
    End Get
    Set
      If value < -273.15 Then value = -273.15
      mCelsius = value
    End Set
  End Computed

  Computed Fahrenheit As Double
    Get
      Return mCelsius * 9 / 5 + 32
    End Get
    Set
      Celsius = (value - 32) * 5 / 9
    End Set
  End Computed

  Computed IsFreezing As Boolean
    Get
      Return mCelsius <= 0
    End Get
  End Computed
End Class
```

```basic
Dim t As New Temperature
t.Fahrenheit = 212
Print Str(t.Celsius)          ' 100
Print Str(t.IsFreezing)       ' False
```

A computed property with only a `Get` block is read-only (assigning to it is a compile-time
error); one with only a `Set` block is write-only. Comment lines may stand between the first
line, the blocks and `End Computed`. Computed properties can be `Shared`.

For a "property" that takes arguments, use a pair of methods with an `Assigns` parameter
([procedures.md](procedures.md#assigns)).

## Methods, Me and Self

Methods are described in [procedures.md](procedures.md). Inside an instance method:

* `Me` is the object the method was called on.
* `Self` is the same object, except in event handlers of controls placed on a window or web
  page: there `Me` is the control and `Self` is the window or page.
* Unqualified names refer to members of `Me`; use `Me.` or `Self.` to reach a property that is
  hidden by a parameter or local variable of the same name.

```basic
Sub Constructor(room As String)
  Self.Room = room        ' property Room = parameter room
End Sub
```

## Constructors

A constructor is a method named `Constructor`. It runs after the properties have their default
values. A class may have several constructors with different parameters (overloading):

```basic
Class Rect
  Property Width As Double
  Property Height As Double

  Sub Constructor()
    Constructor(1, 1)             ' call another constructor of the same object
  End Sub

  Sub Constructor(size As Double)
    Constructor(size, size)
  End Sub

  Sub Constructor(w As Double, h As Double)
    Width = w
    Height = h
  End Sub
End Class
```

Rules:

* If a class declares no constructor, it uses the constructors of its nearest superclass that
  has some; if no class in the chain has one, `New` takes no arguments.
* `New` with arguments that no constructor accepts is a compile-time error.
* A subclass constructor does **not** run a superclass constructor automatically. Call it
  explicitly, usually as the first statement:

  ```basic
  Class Square Inherits Rect
    Sub Constructor(size As Double)
      Super.Constructor(size, size)
    End Sub
  End Class
  ```

  The property defaults of all superclasses are still applied before any constructor runs.
* The older form `Super.ParentClassName(arguments)` is accepted as a synonym of
  `Super.Constructor(arguments)`.

## Destructors

A method named `Destructor` (no parameters) runs when the object is destroyed, that is when the
last reference to it goes away. Destructors of the whole class chain run, the most derived class
first. After them, all properties of the object are released.

```basic
Class TempFile
  Property Path As String
  Sub Destructor()
    Print "removing " + Path
  End Sub
End Class

Sub Work()
  Dim f As New TempFile
  f.Path = "/tmp/job.dat"
  Print "working"
End Sub                     ' prints "working", then "removing /tmp/job.dat"
```

A destructor that stores `Me` somewhere (for example appends it to an array) keeps the object
alive, but its properties are still released after the destructor: the stored object has
default values (`0`, `""`, `Nil`) in all its properties. Do not keep objects alive this way.

## Inheritance

`Inherits` makes a class a subclass of another class. The subclass has all properties, methods
and events of its superclass and can add new ones.

```basic
Class Vehicle
  Property Wheels As Integer
  Function Describe() As String
    Return "vehicle with " + Str(Wheels) + " wheels"
  End Function
End Class

Class Bicycle Inherits Vehicle
  Sub Constructor()
    Wheels = 2
  End Sub
  Function Describe() As String
    Return "bicycle (" + Super.Describe + ")"
  End Function
End Class
```

A subclass object can be used wherever its superclass is expected:

```basic
Dim v As Vehicle = New Bicycle
Print v.Describe             ' bicycle (vehicle with 2 wheels)
```

A class cannot inherit from an interface or from itself, and there is exactly one superclass
(multiple behaviours are combined with interfaces).

### Overriding methods

All instance methods are virtual. A method in a subclass with the same name and the same
parameter types **overrides** the inherited one; calls through a superclass-typed reference run
the subclass version. Methods with the same name but other parameter types are additional
overloads.

`Super.Method(arguments)` calls the superclass's version from inside the subclass;
`Super.Name` reads or sets the superclass's version of an overridden computed property.

Events are a second, complementary way to let subclasses customise behaviour; see
[delegates-events.md](delegates-events.md#events).

## Casting and type tests

```basic
Dim v As Vehicle = New Bicycle
If v IsA Bicycle Then
  Dim b As Bicycle = Bicycle(v)      ' checked downcast
  Print Str(b.Wheels)
End If
```

`ClassName(expression)` converts an object reference to a subclass type. If the object is not
an instance of that class, `IllegalCastException` is raised ("cannot cast Vehicle to
Bicycle"). `Nil` casts to `Nil`. `CType(expression, ClassName)` does the same.

## Shared members

Shared properties and methods belong to the class itself, not to an instance. Use them through
the class name; inside the class they can also be used unqualified.

```basic
Class Ticket
  Property Shared Issued As Integer
  Property Number As Integer

  Sub Constructor()
    Issued = Issued + 1
    Number = Issued
  End Sub

  Shared Function Report() As String
    Return Str(Issued) + " tickets issued"
  End Function
End Class
```

```basic
Dim t1 As New Ticket
Dim t2 As New Ticket
Print Ticket.Report          ' 2 tickets issued
Print Str(t2.Number)         ' 2
```

A shared method has no `Me`; using an instance property or method inside it is a compile-time
error ("used without an instance" / "needs an instance"). Shared members can also be reached
through an instance (`t2.Issued`), which reads the same single value.

## Class constants and enumerations

Constants and enumerations declared in a class are used qualified with the class name from
outside (`Ticket.kMaxPerDay`, `Shape.Kind.Circle`) and unqualified inside the class. See
[variables.md](variables.md#class-and-module-constants) and
[enums-structures.md](enums-structures.md).

## Visibility

Members may be marked `Public` (the default), `Protected` (usable in the class and its
subclasses) or `Private` (usable in the class itself).

The compiler enforces these modifiers: using a `Private` member outside its class, or a
`Protected` member outside the class and its subclasses, is an error ("`name` is private in
`Class`"). Code nested in the class counts as inside it, and the event handlers of the controls
on a window or web page belong to that window or page. (For module members see
[modules.md](modules.md#visibility-of-module-members).)

Each overload of a method has its own visibility: with a public `Sub Grow()` and a `Protected
Sub Grow(by As Double)`, outside code can call `Grow()`, and only the class and its subclasses
`Grow(2)`. The same holds for constructors: a class with only a `Private Sub Constructor()`
cannot be created with `New` outside the class (a shared factory method in the class can), and
a `Protected` constructor is called by subclasses through `Super.Constructor`.

A common convention is to keep data in a private property with an `m` prefix and expose it
through a computed property.

## Object identity and equality

`=` and `Is` on two object references test whether they refer to the **same** object, unless the
class overloads `Operator_Compare` (then `=` calls it and `Is` still tests identity). See
[operator-overloading.md](operator-overloading.md).

## Object lifetime

Objects are **reference counted**. Every variable, property, array element or `Variant` that
refers to an object holds a reference; when the last reference disappears – a local variable
goes out of scope, a property is overwritten, an array element is removed – the object is
destroyed immediately and its destructor runs. There is no garbage-collection pause and the
moment of destruction is predictable.

```basic
Dim f As New TempFile
f.Path = "a"
f = Nil                       ' "removing a" is printed here
```

**Reference counting does not free cycles.** If two objects refer to each other (a parent that
holds its children and children that hold their parent), they keep each other alive even after
the program has dropped all other references. `Runtime.CollectCycles` finds such groups and
frees them (their destructors run; it returns how many objects it freed) – call it at a quiet
point, e.g. after closing a document. Only programs that call it keep a list of their objects,
so others pay nothing. Objects the runtime itself holds (handlers of `AddHandler`, timers, open
sockets) count as referred to and stay. Without it, break such cycles:

* set one of the references to `Nil` when the structure is no longer needed, or
* hold the back reference through a `WeakRef`, which does not keep its target alive:

```basic
Class TreeNode
  Property Children() As TreeNode
  Private Property mParent As WeakRef

  Computed Parent As TreeNode
    Get
      If mParent = Nil Then Return Nil
      Return TreeNode(mParent.Value)
    End Get
    Set
      mParent = New WeakRef(value)
    End Set
  End Computed
End Class
```

`WeakRef.Value` returns `Nil` once the target has been destroyed. `Runtime.ObjectCount` reports
the number of live objects, which helps to find leaks.

## Members with the same name

A property and a method may share a name. Used with arguments, the method is called; used
without, the property is read. A method and an event definition may share a name too; a plain
call prefers the method, `RaiseEvent` selects the event.
