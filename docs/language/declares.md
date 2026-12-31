# Calling native libraries: Declare

A `Declare` statement makes a function of a native (C) library callable like an ordinary method.

## Syntax

```
[Soft] Declare Sub Name Lib "library" [Alias "symbol"] ( [parameters] )
[Soft] Declare Function Name Lib "library" [Alias "symbol"] ( [parameters] ) As Type
```

* *Name* is the name used in your code. Without `Alias` it is also the symbol looked up in the
  library; `Alias "symbol"` gives the real symbol name when it differs.
* The library may be written as a string or as a plain name (`Lib libc`). `Selector "…"` is
  accepted in place of `Alias`.
* Parameters use the normal syntax, including `ByRef`.

A `Declare` can be written

* **inside a method**, where it is a statement and the function is visible from there to the end
  of the method, or
* as a **member of a module or class** (in the `.tsbnb` format: a `Declare …` line), where it is
  visible like a method of that item, with the usual module visibility rules. `Protected Declare`
  (reached as `Module.Name`) and `Private Declare` keep the names of a binding module out of the
  rest of the program.

```basic
Function CurrentProcessId() As Integer
  #If TargetWindows Then
    Declare Function GetCurrentProcessId Lib "Kernel32" () As UInt32
    Return GetCurrentProcessId
  #Else
    Declare Function getpid Lib "libc" () As Int32
    Return getpid
  #EndIf
End Function
```

```basic
Module NativeMath
  Declare Function c_hypot Lib "libm" Alias "hypot" (x As Double, y As Double) As Double
  Declare Function c_abs Lib "libc" Alias "abs" (v As Int32) As Int32
End Module

Print Str(NativeMath.c_hypot(3, 4))     ' 5
Print Str(c_abs(-9))                    ' 9
```

## Binding at run time

Every declared function – with or without `Soft` – is bound when it is **first called**: the
library is opened and the symbol looked up then. If either cannot be found, the call raises
`FunctionNotFoundException` (message: `Could not find name in library.`) and does nothing.
Programs therefore start even when an optional library is missing, and you can protect calls
with `Try`:

```basic
Soft Declare Function notify_init Lib "libnotify" (appName As CString) As Boolean
Try
  Call notify_init("demo")
Catch e As FunctionNotFoundException
  Print "desktop notifications are not available"
End Try
```

`System.IsFunctionAvailable(name, library)` tests in advance:

```basic
If System.IsFunctionAvailable("hypot", "libm") Then Print "hypot found"
```

`Soft` is accepted for compatibility; since all declares are bound lazily it changes nothing.

### Library names

Library names are resolved the way existing projects write them:

* Linux: `"libc"`, `"libm"`, `"c"`, `"m"`, `"libdl"`, `"libpthread"` refer to the process itself;
  other names are tried as given and as `lib<name>.so`, `lib<name>.so.0` … `.so.9` (so
  `"libgtk-3"` finds `libgtk-3.so.0`).
* Windows: `"Kernel32"` becomes `Kernel32.dll`. A function declared without the `A`/`W` suffix is
  also looked up with an `A` suffix.
* macOS: `"Cocoa"`, `"Foundation"`, … find the system framework; other names are tried with
  `.dylib` and `lib` prefixes.
* A path is used as is. Libraries next to the executable and in its `Libs` folder are found too.

## Parameter and result types

| Declared type | Passed as |
|---------------|-----------|
| `Int8` … `Int64`, `UInt8` … `UInt64` | the C integer of that width |
| `Integer`, `UInteger` | a **64-bit** integer on every target |
| `Single`, `Double` | `float`, `double` |
| `Boolean` | one byte, 0 or 1 |
| `Color` | a 32-bit value (`RRGGBBAA`) |
| `Ptr` | a pointer (also accepts a `MemoryBlock` or `Nil`) |
| `String`, `CString` | pointer to a NUL-terminated **UTF-8** copy of the string |
| `WString` | pointer to a NUL-terminated `wchar_t` copy of the string (UTF-16 on Windows, UTF-32 on Linux and macOS) |
| `CFStringRef` | on macOS and iOS a Core Foundation string (`CFStringRef`); on other targets a UTF-8 C string |
| a structure | pointer to the structure's memory |
| `ByRef` numeric / `Ptr` parameter | pointer to the variable |
| a delegate | a C function pointer (see [Callbacks](#callbacks)) |

Other types (objects, arrays, `Variant`) are rejected: "parameter type … is not supported in
external `Declare`s".

A function declared `As String` (or `CString`) is expected to return a `char*`; the text is
copied into a new string (a NULL result gives `""`). A function declared `As WString` returns a
`wchar_t*`, one declared `As CFStringRef` a Core Foundation string (on macOS and iOS); both are
copied the same way. The memory returned by the library is not freed.

> **Note:** C's `int` and `long` are usually 32 bits. Declare them as `Int32`, not as `Integer`,
> which is always 64 bits in tsbNeoBasic. Use `Integer`/`UInteger` only for 64-bit values; for
> pointer-sized values (`size_t`, `intptr_t`) use `Ptr` or `Int64` and test `Target32Bit` if you
> also build for 32-bit targets.

> **Note:** on Windows a `WString` parameter is UTF-16, so the `…W` variant of an API can be
> called with it. Name that variant with its `W` suffix (for example through `Alias`): a name
> without suffix is looked up as the `…A` variant (see above). On Linux and macOS `wchar_t` is 32 bits wide. A `CFStringRef` parameter is
> released by the runtime later; a library that keeps it must retain it (`CFRetain`).

The temporary C copy of a string argument (also the `wchar_t` copy and the Core Foundation
string) stays valid only for a short time after the call (the runtime recycles it after a
number of further conversions). A library that keeps the
pointer must receive a `MemoryBlock` instead.

## Working with memory: MemoryBlock and Ptr

For output buffers and binary data use a `MemoryBlock` and pass it where the C function expects a
pointer:

```basic
Declare Function gethostname Lib "libc" (buf As Ptr, size As Int64) As Int32
Dim buf As New MemoryBlock(256)
If gethostname(buf, buf.Size) = 0 Then
  Print buf.CString(0)
End If
```

A `Ptr` returned by a library can be read and written with the typed accessors
(`p.Int32(offset)`, `p.Int32(offset) = v`, `p.CString(offset)`, …; see [types.md](types.md#ptr)),
or wrapped in a `MemoryBlock` for reading
and writing: `Dim view As MemoryBlock = p` (such a block has an unknown size, `Size = -1`, and
is not bounds-checked).

## Structures

Structures ([enums-structures.md](enums-structures.md#structures)) are laid out like C structs
and are passed as a pointer to their memory, whether or not the parameter is `ByRef`. The
function can fill them in:

```basic
Module Clock
  Structure TimeSpec
    Seconds As Int64
    Nanos As Int64
  End Structure
End Module

Declare Function clock_gettime Lib "libc" (clockId As Int32, ByRef ts As TimeSpec) As Int32
Dim ts As TimeSpec
If clock_gettime(0, ts) = 0 Then
  Print "seconds since 1970: " + Str(ts.Seconds)
End If
```

## Callbacks

Many C libraries call back: they take the address of a function. Declare that parameter with a
**delegate** type ([delegates-events.md](delegates-events.md)) and pass `AddressOf` a method, or a
delegate:

```basic
Module Sorting
  Delegate Function Comparer(a As Ptr, b As Ptr) As Int32

  Function Upwards(a As Ptr, b As Ptr) As Int32
    Return a.Int32 - b.Int32
  End Function
End Module

Declare Sub qsort Lib "libc" (base As Ptr, count As Int64, size As Int64, compare As Sorting.Comparer)
Dim numbers As New MemoryBlock(12)
numbers.Int32Value(0) = 30
numbers.Int32Value(4) = 10
numbers.Int32Value(8) = 20
qsort(numbers, 3, 4, AddressOf Sorting.Upwards)
```

The method can belong to a module, a class or an object; the object needs no `user` pointer (pass
`Nil` for the library's *user data*). `Nil` as the delegate is `NULL`.

**Types.** The delegate has the parameters of the C function type: numbers, `Boolean` (C's `bool`),
`Color`, `Ptr`, and `String` or `CString` for `const char *` (UTF-8, copied; `NULL` gives `""`). The
result is a number, `Boolean`, `Color` or `Ptr`. For everything else (structures, output parameters)
use `Ptr`. As in every `Declare`, C's `int` is `Int32`.

**How long.** The library may keep the function pointer. The program therefore keeps the delegate and
its object until you call

```basic
System.ReleaseCallback(myDelegate)
```

when the library does not use it any more; a call that comes later does nothing. Each delegate type
has 32 such places at a time; the same method of the same object takes one, however often you pass
it. When all are taken, the call raises an `UnsupportedOperationException`. Callbacks to methods of
modules and of objects that live as long as the program need no release. With `WeakAddressOf` the
object is not kept; when it is gone, the callback does nothing (the place still has to be released).

**Threads.** On a thread of the program (the main thread or a `Thread`) the method runs at once,
inside the C function. On a **thread of the library** it does not: the arguments are copied and the
method runs a moment later on the main thread, like the event of a timer or a socket. The library
gets 0, `False` or `Nil` at once. So:

- a console program has to call `App.DoEvents` for that, as for timers;
- a `Ptr` argument may point to memory the library has freed or changed by then. Such a library
  needs a way to call on your thread (`…_iterate`, `…_dispatch`), or the data as `CString`;
- a callback whose result matters does not work from a thread of the library.

In a [shared library](../libraries.md) there is no event loop: a call from another thread waits until
the library is free, and then runs on that thread.

**Exceptions** never go through the C function: `App.UnhandledException` gets them, and the library
gets 0.

**Not possible:** signal handlers (`signal`, `sigaction`) – they interrupt the program anywhere, also
inside the runtime; the compiler refuses them. After the program has begun to end (`atexit`),
callbacks do nothing. Callbacks do not exist on microcontrollers.

A larger example is in the folder `examples/pulse_devices` of the source code: a small binding of
libpulse (Linux) that lists the sound outputs and inputs. It shows one callback for a single answer,
one that is called for each entry of a list, a loop of the library that runs on the program's thread,
and pointers inside a C structure (`info.Ptr(16).CString(0)`: the text a `char *` at offset 16 points
to; `info.CString(16)` would read the text at that place itself).

> The library decides what it passes. Treat numbers, texts and above all pointers from it as data
> from outside: check lengths before you read through a `Ptr`.

Converting a delegate to `Ptr` ([delegates-events.md](delegates-events.md#delegates-and-pointers))
gives the address of the method's own code, which C must not call.

## Warning: Declare is direct access to native code

> **A declared function is native machine code. It runs without the checks of the language – no
> bounds checks, no type checks, no exceptions – with all rights of the program. Never pass data
> of users or other foreign sources to it directly.**

What the compiler and the runtime normally prevent can happen here: a length taken from input,
a text longer than the buffer the C function expects, a pointer or offset computed from foreign
data writes or reads past the end of a `MemoryBlock` and corrupts the memory of the program.
That is the classic entry point for attacks (buffer overflow), and the program may crash at any
later point.

`Declare` itself is not restricted: any library and any function can be called. The rules below
are about one thing only – data that does not come from the program itself:

- Library names are **fixed in the code** (the `Lib` text), never taken from input, files or
  settings. Load libraries from the system or from the program's own folder (`Libs`), never from
  a folder users can write to (downloads, the current folder, temporary folders).
- Before a value from outside reaches a declared function, **check it in BASIC**: lengths and
  indices against the real size of the `MemoryBlock`, numbers against their allowed range, text
  against its maximum length and allowed characters.
- Allocate buffers with the size the C function documents and pass that size as well; never let
  foreign data decide how much is written.
- Prefer the classes of the framework where they exist; use a `Declare` only for what they do
  not offer, and keep it in one small module that checks its arguments.

## Notes

* The compiler does not know the real C signature; a wrong declaration (wrong types, wrong
  number of parameters) compiles and crashes or misbehaves at run time.
* Declares run on the calling thread. A blocking native call blocks all cooperative threads of
  the program ([threads-timers.md](threads-timers.md)).

## The other direction: libraries

A project of type `Library` makes a shared library whose functions other programs call; its
methods are marked with `@Export`. See [Shared libraries](../libraries.md).
