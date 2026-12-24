# Shared libraries (.so / .dll / .dylib, static .a for iOS)

A project of type **Library** builds a shared library with a C interface instead of a
program: `lib<Name>.so` on Linux and Android, `<Name>.dll` (with the import library
`<Name>.lib`) on Windows, `lib<Name>.dylib` on macOS. Programs in C, C++, C#, Python, Rust,
Go – and tsbNeoBasic programs – call into it. This is an addition of tsbNeoBasic; API 1 has
no library projects.

```text
tsbNeoBasic project 2
Type = Library
```

The name of the project file is the name of the library (`Calc.tsbnbproj` → `libCalc.so`).

## What is exported

`@Export` before a method of a module exports it as a C function. Its C name is
`<Module>_<Method>`, or the name written after `@Export`:

```vb
Module Calc
  @Export
  Function Add(a As Integer, b As Integer) As Integer   ' → Calc_Add
    Return a + b
  End Function

  @Export Calc_Greet
  Function Greet(name As String) As String               ' → Calc_Greet
    Return "Hello, " + name
  End Function
End Module
```

`@Export` before a class exports the class: its objects cross the boundary as handles, and
its public members become C functions.

```vb
@Export
Class Customer
  Property Name As String
  Event Changed(total As Currency, note As String)
  Sub Constructor(name As String) …
  Sub Buy(price As Currency) …
  Function Summary() As String …
  Shared Function Count() As Integer …
End Class
```

| Member | C function |
|---|---|
| `Constructor(…)` (none: the default one) | `Customer_New(…)`, more constructors `Customer_New2(…)` … |
| method | `Customer_Buy(CustomerRef self, …)`; overloads get `2`, `3` … |
| `Shared` method | `Customer_Count(…)` (no handle) |
| property, computed property | `Customer_GetName(self)`, `Customer_SetName(self, value)` (no setter for read-only computed properties) |
| event | `Customer_OnChanged(self, fn, user)` – see [Events](#events) |
| always | `Customer_Retain(obj)`, `Customer_Release(obj)` |

Private and Protected members are not exported. A member whose types cannot cross the
boundary (see below) is reported as an error – make it Private if the host does not need it.

## What the compiler writes

`tsbneobasic build` writes into the build folder:

| File | |
|---|---|
| `libCalc.so` / `Calc.dll` + `Calc.lib` / `libCalc.dylib` | the library; only the C interface is visible |
| `Calc.h` | the header for C and C++ (and the reference for other languages) |
| `CalcLibrary.tsbnb` | a module for tsbNeoBasic programs: `Declare`s and wrappers, so a program uses the library like code of its own |

The library contains its own copy of the runtime. It starts on the first call (exception
classes, global variables, module defaults). There is no event loop of its own: timers,
sockets and threads of the library run while the host calls into it, or when the host
calls `<Lib>_Poll(ms)` regularly.

## Types at the boundary

| BASIC | C | |
|---|---|---|
| `Int8` … `Int64`, `UInt8` … `UInt64` | `int8_t` … `uint64_t` | `Integer` is always `int64_t` |
| `Single`, `Double` | `float`, `double` | |
| `Boolean` | `uint8_t` | 0 / 1 |
| `Currency` | `int64_t` | value × 10,000 (12.5 = 125000) |
| `Color` | `uint32_t` | `0xRRGGBBAA` as `&cRRGGBBAA`, AA = transparency (0 = opaque) |
| `Ptr` | `void *` | |
| `String` in | `const char *` | UTF-8, copied; `NULL` = "" |
| `String` result | `char *` | UTF-8; free it with `<Lib>_FreeString` |
| `WString` in | `const wchar_t *` | UTF-16 on Windows, UTF-32 elsewhere; copied; `NULL` = "" |
| `WString` result | `wchar_t *` | free it with `<Lib>_FreeString` |
| text result into your buffer | `int64_t <Name>Buf(…, char *buf, int64_t size)` | every function returning text (`String`, `WString`: `wchar_t *buf`, JSON) also has this variant: it writes at most `size - 1` characters and a NUL, never half a character, and returns the full length without the NUL (`NULL`, 0 asks for it); -1 if the call failed (`<Lib>_LastError`). Nothing to free |
| `ByRef` String | `char **` | the library replaces `*s` with a new string you free; the old one stays yours |
| `ByRef` array of numbers, Booleans, Currency, strings, structures | `T **values, int64_t *values_count` | your array goes in; after a successful call `*values` and `*values_count` are a new array of the library (it may have changed, grown or replaced it) that you free with `…_FreeArray` (strings: `…_FreeStringArray`); the old one stays yours. In tsbNeoBasic programs it is an ordinary `ByRef a() As T` |
| `Date`, `DateTime` | `double` | seconds since 1970-01-01 UTC; `NaN` = Nil. With `LibraryDates = Text` in the project: ISO 8601 text instead (see below) |
| `MemoryBlock` in | `const void *data, int64_t data_size` | copied |
| `MemoryBlock` result | `void *` + `int64_t *size` | free with `<Lib>_FreeArray` |
| `Dictionary`, `JSONItem`, `Variant` | `const char *` / `char *` | JSON text; "" = Nil; a Variant is any JSON value (`42`, `"text"`, `true`, `{…}`, `[…]`) |
| structure | `const Point *p` | a C `struct` with the same layout (declared in the header, packed, with its size checked) |
| structure result | extra last parameter `Point *result` | |
| `ByRef` number, Boolean, date, structure | pointer | read and written |
| array of numbers, Booleans, Currency, Color, structures | `const T *items, int64_t items_count` | copied in |
| array of strings | `const char *const *items, int64_t items_count` | |
| array result | `T *` + `int64_t *count` | free with `<Lib>_FreeArray`; strings: `<Lib>_FreeStringArray(p, count)` |
| object of an exported class | `CustomerRef` (opaque handle) | see [Handles](#handles) |
| delegate | function pointer + `void *user` | see [Callbacks](#callbacks) |

Not possible at the boundary: objects of other classes, arrays of objects or Variants,
`ByRef` handles or JSON values, multi-dimensional arrays, `ByRef` `WString` and arrays of
`WString` (use `String`). Properties declared `As WString` are `wchar_t` like parameters;
in callbacks (delegates) a `WString` stays UTF-8 like `String`.

### Dates as text

With `LibraryDates = Text` in the library's project file every `Date` and `DateTime` of the
interface is ISO 8601 text instead of a `double`: parameters `const char *`, results and `ByRef`
dates `char *` / `char **` (freed with `<Lib>_FreeString`; results also have the `…Buf`
variant), callbacks and events `const char *` both ways.

- The library writes UTC, with milliseconds only when there are any: `2026-11-29T14:05:00Z`,
  `2026-11-29T14:05:00.250Z`.
- It reads `YYYY-MM-DD`, optionally followed by `T` (or a space) and `hh:mm`, `:ss`, fractions
  of a second and a zone: `Z`, `+01:00`, `+0100` or `+01`. Without a zone the time is UTC.
- `""` and `NULL` are Nil. A parameter that is not such a date fails the call before the BASIC
  code runs (`<Lib>_LastError`: `InvalidArgumentException: not an ISO 8601 date: "…"`); a
  callback that returns such text returns Nil.

The generated module for tsbNeoBasic programs converts by itself: programs keep using
`Date` and `DateTime`.

## Errors

Exceptions never cross the boundary. A function whose BASIC code raises returns 0, NULL,
false or NaN. Then `<Lib>_LastError()` gives "Class: message" and `<Lib>_LastErrorNumber()`
the error number. Both refer to the calling thread and are reset by every call ("" = the
last call succeeded).

```c
int64_t q = Calc_Divide(1, 0);
if (*Calc_LastError()) printf("%s (%lld)\n", Calc_LastError(), (long long)Calc_LastErrorNumber());
```

In a tsbNeoBasic program, the generated module raises a `RuntimeException` with that text
and number.

## Threads

The host may call from any thread. Calls are serialised: every call holds the library's
runtime lock while it runs. While a callback (a host function the library calls) runs, the
lock is released: a callback may call the library again on the same thread, and it may also
wait for another thread that calls the library.

## Handles

`Customer_New(…)` returns a handle that belongs to the caller. So does every handle a
function returns (`Shop_Richer(a, b)` returns a new reference, even to an object you already
have). Free each one with `Customer_Release`. `Customer_Retain` adds a reference. A handle
you pass as an argument stays yours.

In a tsbNeoBasic program, the generated module has a class `Customer` with the same
constructors, methods, properties and events; its destructor releases the handle.

## Callbacks

A parameter whose type is a delegate becomes a C function pointer, a `void *user` that is
handed back to the function, and a `release` function for `user` (may be `NULL`):

```vb
Delegate Function Progress(percent As Int32, label As String) As Boolean

@Export
Function Run(steps As Int32, cb As Progress) As Int32
```

```c
typedef uint8_t (*Work_ProgressFn)(void *user, int32_t percent, const char *label);
typedef void (*Work_ReleaseFn)(void *user);
int32_t Work_Run(int32_t steps, Work_ProgressFn cb, void *cb_user, Work_ReleaseFn cb_release);
```

The library may keep the delegate beyond the call (in a property, a list) and call it later.
It always calls it on the thread of a call into the library: the call it was passed to, a
later call, or `<Lib>_Poll` (timers). `release(user)` tells you when the library no longer
holds the function, so `user` can be freed: right after the call if the library did not keep
it, otherwise when it drops it (replaces it, sets it to Nil). It is called exactly once for
every non-NULL function, also when the call fails. A string argument is valid during the
callback; a string the callback returns is copied.
Callbacks take and return numbers, Booleans, strings, pointers and dates.

In a tsbNeoBasic program, pass `AddressOf` a method, as for any delegate. The generated
module keeps it until the library releases it.

## Events

For each event of an exported class there is `<Class>_On<Event>(obj, fn, user, release)`. The
function receives the sender's handle (borrowed – retain it to keep it) and the event's
parameters; an event with a result returns it. Calling it again replaces the function; `NULL`
removes it. `release(user)` (may be `NULL`) runs once the function is no longer registered:
when it is replaced or removed, or when the object is destroyed.

```c
static void changed(void *user, CustomerRef sender, int64_t total, const char *note) { … }
Customer_OnChanged(a, changed, NULL, NULL);
```

In a tsbNeoBasic program, the wrapper class has the event: `AddHandler a.Changed, AddressOf …`.
Each library object has one wrapper object in the program: when the library returns an object the
program already has (or passes it to a callback or event), the program gets that same wrapper
(`Is` is True) with its event handlers.

## Using a library from tsbNeoBasic

1. Add the generated `<Lib>Library.tsbnb` to the program's project.
2. Put the library next to the program or into the `Libs` folder next to it.

```vb
Print CalcLibrary.Add(2, 40)
Dim c As New ShopLibrary.Customer("Ada")
AddHandler c.Changed, AddressOf OnChanged
c.Buy(10)
```

## Targets

`--target` works as for programs: `linux-x64`, `linux-arm64`, `linux-armhf`, `windows-x64`,
`macos-x64`, `macos-arm64`, `android-arm64`, `android-x64` (for Android name the processor;
the library goes into the app's `jniLibs/<abi>` folder), and for iOS (see below). Libraries
cannot be built for the ESP32.

Only the C interface is visible, on every target. On macOS the bundled linker ignores export
lists, so the compiler first marks every symbol of the program code and of the runtime as
private to the library (as `visibility("hidden")` in C does) and links those copies; the
`.dylib` then exports exactly the functions of the header.

## iOS: a static library

iOS allows no own dynamic libraries outside frameworks, so for `--target ios` (device),
`ios-sim` (simulator of this Mac) or `ios-arm64`, `ios-sim-arm64`, `ios-sim-x64` the compiler
writes a static library `lib<Name>.a` and the same header `<Name>.h` (no tsbNeoBasic module:
tsbNeoBasic programs load libraries at run time, which iOS does not allow). As iOS apps, it
is built on a Mac with Xcode.

```sh
tsbneobasic build Calc --target ios       # build/ios-arm64/libCalc.a + Calc.h
tsbneobasic build Calc --target ios-sim   # build/ios-sim-arm64/libCalc.a + Calc.h
```

The archive holds the program code, the C interface and the whole runtime. In Xcode add it
to the target ("Link Binary With Libraries"), put the header into the bridging header (Swift)
or include it (Objective-C, C), and add what the runtime uses (`tsbneobasic` prints the list
after the build): `-lobjc -lc++` and the frameworks Foundation, UIKit, QuartzCore, OpenGLES,
CoreGraphics, CoreText, CoreFoundation, CoreLocation, CoreBluetooth, CoreMotion,
AVFoundation, Photos, PhotosUI, AudioToolbox, SystemConfiguration and Security.

Unlike a dynamic library, a static library keeps no symbols private: the runtime's
functions are global in the app. The runtime's own entry point `main` is renamed in the
archive, so it does not clash with the app's. Two tsbNeoBasic libraries in one iOS app do
clash (each brings the runtime); build them as one library instead. Device and simulator
need a library each; an `.xcframework` that holds both can be made with
`xcodebuild -create-xcframework -library … -headers … -library … -headers …`.

## Tests

`tests/lib/<case>` holds a library, a C program (`c/main.c`) and a tsbNeoBasic program
(`app`), each with its expected output. The test builds the library with both code
generators, the C program against the header (also with LeakSanitizer), and the program
with the generated module. The static library for iOS is checked by a unit test of
`tsbnb_link` (a program with its own `main` links it); loading on an iPhone is still to be
tried.
