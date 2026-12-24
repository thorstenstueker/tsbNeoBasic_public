# Threads and timers

* [Timer](#timer)
* [Thread](#thread)
* [Semaphore](#semaphore)
* [CriticalSection and Mutex](#criticalsection-and-mutex)

---

## Timer

A `Timer` calls its `Action` event after a period, once or repeatedly. Timer events run on the
main thread, between other events, so a timer handler can safely change windows, pages and
other objects.

Timers work in every project type. In a console program they fire while the program waits in
`App.DoEvents`; in desktop and web programs the event loop runs by itself. In a web program a
`Timer` runs **on the server**; to run code periodically in the browser of one user, use a
`WebTimer` (see [web.md](web.md#webtimer)).

`Xojo.Core.Timer` is accepted as another name for the same class.

### Members

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor()` | A new timer: mode Multiple, period 1000 ms, enabled. |
| Period | `Computed Period As Integer` | Interval in milliseconds. |
| Mode | `Computed Mode As Integer` | `Timer.ModeOff` (0), `ModeSingle` (1, fire once, then switch off) or `ModeMultiple` (2, repeat). |
| RunMode | `Computed RunMode As Timer.RunModes` | Same as `Mode` with the enumeration `RunModes.Off`, `Single`, `Multiple` (2019r2). The enumeration `Timer.Modes` has the same values. |
| Enabled | `Computed Enabled As Boolean` | `False` pauses the timer without changing its mode. |
| Reset | `Sub Reset()` | Restarts the period from now. |
| Action | `Event Action()` | The period has elapsed. |
| Run | `Event Run()` | Raised together with `Action` (2019r2 name). |
| CallLater | `Shared Sub CallLater(afterMS As Integer, method As CallNoParameterProc)` | Calls `method` once after `afterMS` milliseconds, on the main thread (from the event loop, like a timer's `Action`). |
| CallLater | `Shared Sub CallLater(afterMS As Integer, method As CallWithParameterProc, parameter As Variant)` | The same, passing `parameter` to the method. |
| CancelCallLater | `Shared Sub CancelCallLater(method)` | Cancels every pending `CallLater` of this method (same method on the same object). `CancelCall` is the same. |
| CallNoParameterProc | `Delegate Sub CallNoParameterProc()` | The method type for `CallLater` without parameter. |
| CallWithParameterProc | `Delegate Sub CallWithParameterProc(parameter As Variant)` | The method type for `CallLater` with parameter. |

### Example: a heartbeat in a console program

```basic
Class Heartbeat Inherits Timer
  Property Beats As Integer
  Handles Sub Action()
    Beats = Beats + 1
    Print "still alive (" + Str(Beats) + ")"
  End Sub
End Class

// in App.Run
Var hb As New Heartbeat
hb.Period = 500
hb.Mode = Timer.ModeMultiple
While hb.Beats < 5
  App.DoEvents(50)
Wend
hb.Mode = Timer.ModeOff
```

A timer must be referenced by something (a property, a window, a variable that is still in
scope) to keep firing; when the last reference goes away, the timer is released and stops.

In desktop windows and web pages, a timer can also be placed in the layout; its `Action` handler
is then written like any control event.

---

## Thread

A `Thread` runs its `Run` event concurrently with the main program. Threads are
**cooperative**: only one thread executes framework code at a time, and the runtime switches
between threads at the end of loop iterations, in `Sleep`, and in `App.DoEvents`. This makes
threads safe for long computations and blocking work without manual locking of most data, but
it does not use several processor cores at once.

### Members

| Member | Signature | Description |
|--------|-----------|-------------|
| Run | `Event Run()` | The code of the thread. The thread ends when the event returns. |
| UserInterfaceUpdate | `Event UserInterfaceUpdate(data() As Dictionary)` | Runs on the **main thread** with the dictionaries that the thread passed to `AddUserInterfaceUpdate`. Use it to update windows or pages. |
| Start | `Sub Start()` | Starts the thread (2019r2 name). |
| Run | `Sub Run()` | Starts the thread (classic name). Starting a running thread raises `RuntimeException`. |
| Sleep | `Sub Sleep(milliseconds As Integer, wakeEarly As Boolean = False)` | Pauses this thread; others keep running. |
| Suspend, Pause | `Sub Suspend()` | Suspends the thread until `Resume`. |
| Resume | `Sub Resume()` | Continues a suspended thread. |
| Kill, Stop | `Sub Kill()` | Ends the thread: at once if it sleeps or is suspended, otherwise at the next end of a loop. `Finally` blocks still run. |
| AddUserInterfaceUpdate | `Sub AddUserInterfaceUpdate(data As Dictionary)` | Queues data for `UserInterfaceUpdate`. |
| AddUserInterfaceUpdate | `Sub AddUserInterfaceUpdate(ParamArray pairs As Pair)` | Same with `key : value` pairs. |
| State, ThreadState | `Computed State As Integer` (read-only) | `Thread.Running` (0), `Waiting` (1), `Suspended` (2), `Sleeping` (3), `NotRunning` (4). Also as enumeration `Thread.ThreadStates`. |
| ThreadID | `Computed ThreadID As Integer` (read-only) | Identifier of the running thread. |
| Priority | `Property Priority As Integer = 5` | `LowestPriority` (1), `LowPriority` (3), `NormalPriority` (5), `HighPriority` (10); accepted for compatibility. |
| StackSize | `Property StackSize As Integer` | Stack size in bytes (0 = default). |

An exception that escapes `Run` is passed to `App.UnhandledException`.

### Threads and the user interface

Windows and controls of a desktop program belong to the **main thread**. When code in a
`Thread` reads or changes them – `Label1.Text = …`, opening a window, showing a message box –
the runtime raises a **`ThreadAccessingUIException`** and leaves the user interface unchanged.
If the exception is not caught, the thread ends and the exception goes to
`App.UnhandledException`.

To show results of a thread, hand them to the main thread:

* `AddUserInterfaceUpdate` in the thread, and the `UserInterfaceUpdate` event (it runs on the
  main thread) changes the window – see the example below;
* or store the data in properties and let a `Timer` on the window read them.

```basic
Handles Sub Run()
  Try
    Window1.Label1.Text = "done"            ' not allowed in a thread
  Catch e As ThreadAccessingUIException
    Me.AddUserInterfaceUpdate("text" : "done") ' this way instead
  End Try
End Sub

Handles Sub UserInterfaceUpdate(data() As Dictionary)
  Window1.Label1.Text = data(0).Value("text")
End Sub
```

Without a display (`TSBNB_NO_GUI=1`) windows exist only as objects in the program and no
toolkit is involved, so no exception is raised there. Web pages are not affected: web controls
are changed through the session, not through a toolkit.

`App.CurrentThread` returns the `Thread` whose code is running, or `Nil` on the main thread
(all application types). Desktop applications additionally have `App.YieldToNextThread` (lets
other threads and events run).

### Example: background work with progress

```basic
Class Indexer Inherits Thread
  Property Files() As FolderItem

  Handles Sub Run()
    For i As Integer = 0 To Files.LastIndex
      Var t As TextInputStream = TextInputStream.Open(Files(i))
      Var words As Integer = t.ReadAll.Split(" ").Count
      t.Close
      Me.AddUserInterfaceUpdate("file" : Files(i).Name, "words" : words, "done" : i + 1)
    Next
  End Sub

  Handles Sub UserInterfaceUpdate(data() As Dictionary)
    For Each d As Dictionary In data
      Print d.Value("file").StringValue + ": " + d.Value("words").StringValue + " words"
    Next
  End Sub
End Class

Var job As New Indexer
job.Files = SpecialFolder.Documents.Children
job.Start
While job.State <> Thread.NotRunning
  App.DoEvents(10)
Wend
```

---

## Semaphore

A counting semaphore. A thread that waits lets the other threads run.

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor(count As Integer = 1)` | Number of available slots. |
| Signal | `Sub Signal()` | Takes a slot; waits until one is free. |
| TrySignal | `Function TrySignal() As Boolean` | Takes a slot if one is free, otherwise returns `False` at once. |
| Release | `Sub Release()` | Gives a slot back. |

```basic
// at most two downloads at the same time
Var slots As New Semaphore(2)

// in each download thread:
slots.Signal
Try
  Var http As New URLConnection
  http.SendSync("GET", fileURL, targetFile, 120)
Finally
  slots.Release
End Try
```

---

## CriticalSection and Mutex

`CriticalSection` is a re-entrant lock: one thread at a time can own it, and the owner can
enter it again (it must leave as often as it entered).

| Member | Signature | Description |
|--------|-----------|-------------|
| Enter | `Sub Enter()` | Acquires the lock, waiting if another thread owns it. |
| TryEnter | `Function TryEnter() As Boolean` | Acquires the lock only if it is free. |
| Leave | `Sub Leave()` | Releases one level of ownership. |

`Mutex` is a `CriticalSection` with a name (`Sub Constructor(name As String)`). It locks
between the threads of one program; it is not a lock between different processes.

```basic
// logLock is a module property: Property logLock As New CriticalSection
Sub LogLine(s As String)
  logLock.Enter
  Try
    Var o As TextOutputStream = TextOutputStream.Append(logFile)
    o.WriteLine(s)
    o.Close
  Finally
    logLock.Leave
  End Try
End Sub
```
