# Delegates and events

## Delegates

A **delegate** is a type whose values are references to methods. A delegate value can be stored
in a variable or property, passed to another method and called later.

### Declaring a delegate type

Delegate types are members of a class or a module:

```basic
Module Pipeline
  Delegate Function Step(value As Double) As Double
  Delegate Sub Reporter(message As String)
End Module
```

The parameter list and the return type form the delegate's signature. Outside the owner the
type is written `Pipeline.Step`.

### Creating delegate values: AddressOf

`AddressOf method` makes a delegate value from a method:

```basic
Module Pipeline
  Delegate Function Step(value As Double) As Double

  Function Double_(v As Double) As Double
    Return v * 2
  End Function

  Function AddTax(v As Double) As Double
    Return v * 1.19
  End Function

  Function Apply(v As Double, steps() As Step) As Double
    For Each s As Step In steps
      v = s.Invoke(v)
    Next
    Return v
  End Function
End Module
```

```basic
Dim chain() As Pipeline.Step
chain.Append AddressOf Pipeline.Double_
chain.Append AddressOf Pipeline.AddTax
Print Format(Pipeline.Apply(10, chain), "0.00")    ' 23.80
```

* For a module method or a shared method, the delegate stores just the method.
* For an instance method, the delegate also stores the object it belongs to
  (`AddressOf Me.Refresh`, `AddressOf counter.Add`, or simply `AddressOf Refresh` inside the
  class). The delegate keeps that object alive.
* `WeakAddressOf method` makes a delegate that does **not** keep the object alive. When the
  object has been destroyed, `Invoke` raises a `NilObjectException`.

The compiler checks that the method fits the delegate: the same number of parameters, the same
parameter types, the same `ByRef`/`ByVal` passing and the same return type. Otherwise it
reports "`method` (…) does not match the delegate `Name` (…)".

### Calling a delegate

Call the stored method with `Invoke`:

```basic
Dim report As Pipeline.Reporter = AddressOf ShowMessage
report.Invoke("done")
```

The call can also be written directly: `report("done")` is the same as
`report.Invoke("done")`.

A delegate variable that was never assigned is `Nil`. Test it before calling; invoking a `Nil`
delegate raises `NilObjectException`.

```basic
If OnProgress <> Nil Then OnProgress.Invoke(percent)
```

### Delegates and pointers

A delegate converts to `Ptr` (the address of the method's code) and can be rebuilt from a `Ptr`
with `New`:

```basic
Dim p As Ptr = report
Dim again As New Pipeline.Reporter(p)
```

C code must not call this address: to give a native library a callback, declare the parameter
with the delegate type ([declares.md](declares.md#callbacks)). A
delegate rebuilt from a pointer has no bound object, so this round trip is only meaningful for
module and shared methods.

## Events

An **event** is a hook that a class offers to its subclasses, to the window it is placed on, or
to handlers attached at run time. The class *raises* the event; someone else decides what
happens.

### Defining and raising events

```basic
Class Downloader
  Event Progress(percent As Integer)
  Event Finished(bytes As Integer) As Boolean

  Sub Run(total As Integer)
    For done As Integer = 0 To total Step total \ 4
      RaiseEvent Progress(done * 100 \ total)
    Next
    If Not RaiseEvent Finished(total) Then
      Print "nobody processed the result"
    End If
  End Sub
End Class
```

* `Event Name(parameters) [As Type]` defines an event. Events with a result type are typically
  used to ask "did you handle it?".
* `RaiseEvent Name(arguments)` calls the implementation. It can be a statement or, for events
  with a result, an expression.
* If nobody implements the event, raising it does nothing and returns the default value of its
  result type (`False`, `0`, `""`, `Nil`).
* A plain call `Name(arguments)` inside the class calls a *method* of that name if one exists;
  use `RaiseEvent` to be explicit.

### Implementing events in a subclass

A subclass implements an inherited event with an event handler. In the `.tsbnb` format the
handler is written with `Handles`:

```basic
Class ConsoleDownloader Inherits Downloader
  Handles Sub Progress(percent As Integer)
    Print Str(percent) + "%"
  End Sub

  Handles Function Finished(bytes As Integer) As Boolean
    Print "received " + Str(bytes) + " bytes"
    Return True
  End Function
End Class
```

(In API 1 text projects these are the `#tag Event` blocks of a class.)

* The handler's parameters and result type must match the event definition; otherwise the
  compiler reports "event … does not match its definition".
* Implementing an event that no superclass defines is an error.
* Once a class implements an event, the event is no longer available to *its* subclasses. To
  pass it on, the implementing class defines an event of the same name again and raises it from
  its handler:

```basic
Class LoggingDownloader Inherits Downloader
  Event Progress(percent As Integer)      ' re-declared for subclasses

  Handles Sub Progress(percent As Integer)
    System.DebugLog("progress " + Str(percent))
    RaiseEvent Progress(percent)          ' forward to the subclass
  End Sub
End Class
```

Event handlers of controls on a window are members of the window and name the control:
`Handles Sub SaveButton.Action()`. See the [desktop framework](../framework/desktop.md).

### Attaching handlers at run time: AddHandler

```
AddHandler object.EventName, AddressOf method
RemoveHandler object.EventName, AddressOf method
```

`AddHandler` connects an event of an existing object to a method of your choice. The handler
receives the **object that raised the event as its first parameter**, followed by the event's
parameters; its result type must equal the event's.

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    Dim d As New Downloader
    AddHandler d.Progress, AddressOf ShowProgress
    AddHandler d.Finished, AddressOf Done
    d.Run(400)
    RemoveHandler d.Progress, AddressOf ShowProgress
  End Function

  Sub ShowProgress(sender As Downloader, percent As Integer)
    Print "at " + Str(percent) + "%"
  End Sub

  Function Done(sender As Downloader, bytes As Integer) As Boolean
    Return True
  End Function
End Class
```

* One handler can be attached per event and object; a second `AddHandler` for the same event
  replaces the first.
* `RemoveHandler` detaches it again. Raising the event afterwards behaves as if no handler were
  attached.
* If the object's class (or a superclass) already implements the event with a `Handles`
  handler, that implementation runs and a handler attached with `AddHandler` is not called.
  Use `AddHandler` for events that the class leaves unimplemented.
* The handler method may be an instance method, a shared method, or a module method.
* The event keeps the object of an instance method alive as long as the object that raises it
  exists. With `AddHandler object.EventName, WeakAddressOf method` it does not: when that object is
  gone, the event no longer has this handler. Use it when the object with the method owns the one
  that raises the event (its own `Timer` or socket); otherwise the two keep each other alive.

This is the usual way to handle events of objects that are created in code, such as timers,
sockets and threads.
