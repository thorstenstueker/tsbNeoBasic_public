# Threads and timers (language aspects)

Threads, timers, semaphores and critical sections are framework classes; their members are
described in the [framework reference](../framework/threads-timers.md). This page only explains
how they interact with the language.

## A thread is a subclass with a Run event

```basic
Class Counter Inherits Thread
  Property Limit As Integer
  Property Total As Integer

  Handles Sub Run()
    For i As Integer = 1 To Limit
      Total = Total + i
    Next
  End Sub
End Class
```

```basic
Dim c As New Counter
c.Limit = 1000000
c.Start                         ' runs Run on a new thread
While c.State <> Thread.NotRunning
  App.DoEvents(10)              ' let the thread work
Wend
Print Str(c.Total)
```

## Cooperative scheduling

Every thread of a tsbNeoBasic program is an operating-system thread, but only **one thread runs
program code at any time**. Control passes to another thread only at well-defined *yield
points*:

* at the end of every iteration of a `For`, `For Each`, `While` or `Do` loop,
* in `App.DoEvents`, `App.SleepCurrentThread` and `Thread.Sleep`,
* while the runtime waits (event loops, sockets and other blocking framework calls).

Consequences:

* Code between two yield points runs without interruption. A sequence of statements without
  loops is never interleaved with another thread, so simple updates of shared properties do not
  need locks. Use `CriticalSection`, `Mutex` or `Semaphore` when an invariant must hold across a
  loop or a call that may yield.
* A long computation without loops, or a long blocking call into a native library
  ([declares.md](declares.md)), stops all other threads until it finishes.
* `#Pragma DisableBackgroundTasks` is ignored; the yield points at loop ends always exist.
* Threads do not run faster on several processor cores; use them to keep the program responsive,
  not for parallel computation.

## Timers and handlers

Timers, sockets and similar objects deliver their events on the main thread, between other
events. A handler for an object created in code is attached with `AddHandler`
([delegates-events.md](delegates-events.md#attaching-handlers-at-run-time-addhandler)):

```basic
Class App Inherits ConsoleApplication
  Property Ticker As Timer
  Property Ticks As Integer

  Handles Function Run(args() As String) As Integer
    Ticker = New Timer
    AddHandler Ticker.Action, AddressOf OnTick
    Ticker.Period = 100
    Ticker.Mode = Timer.ModeMultiple
    While Ticks < 5
      App.DoEvents(20)
    Wend
    Return 0
  End Function

  Sub OnTick(sender As Timer)
    Ticks = Ticks + 1
    Print "tick " + Str(Ticks)
  End Sub
End Class
```

Keep a reference to the timer (here the `Ticker` property) for as long as it should run: an
object without references is destroyed ([classes.md](classes.md#object-lifetime)).
