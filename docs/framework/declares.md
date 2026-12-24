# Calling native libraries

The `Declare` statement itself (syntax, parameter types, `Soft Declare`, `Ptr`) is described
in the language documentation, [declares.md](../language/declares.md). This page lists the
framework pieces that are useful together with Declares.

## How libraries are found

Declares are bound **at run time**: the library is opened on the first call and the function is
looked up by name. Library names can be written the way existing projects write them:

| Written as | Opens |
|------------|-------|
| `"libc"`, `"libc.so"`, `"libm"` | The C library / math library of the system. |
| `"libgtk-3"` | `libgtk-3.so.0`. |
| `"Kernel32"`, `"user32"` | `Kernel32.dll`, `user32.dll` on Windows. |
| `"Cocoa"`, `"Foundation"` | The macOS framework. |
| A path, or a file name | Also searched next to the executable and in its `Libs` folder. |

On Windows libraries are searched only in the safe places: the program's folder, the system
folder and folders the program added; a relative path is taken from the program's folder; the
current folder is never searched, the folders of `PATH` only as a last resort and with full
paths. A DLL planted in the working folder is therefore not loaded.

If the library or the function does not exist, the call raises
`FunctionNotFoundException` (and does nothing). Check beforehand with
`System.IsFunctionAvailable(functionName, libraryName)`:

```basic
Declare Function getpid Lib "libc" () As Int32

If System.IsFunctionAvailable("getpid", "libc") Then
  Print "process id: " + Str(getpid)
End If

Soft Declare Sub SetupHook Lib "libvendor" (level As Int32)
Try
  SetupHook(2)
Catch e As FunctionNotFoundException
  System.DebugLog("vendor library not installed: " + e.Message)
End Try
```

## Framework helpers for native code

| Helper | Use |
|--------|-----|
| [`MemoryBlock`](core.md#memoryblock) | Buffers for native functions. A MemoryBlock converts to `Ptr`; `New MemoryBlock(p, size)` wraps memory returned by a library. |
| `Ptr` methods | A `Ptr` value can be read directly: `p.Int32(offset)`, `p.UInt8(offset)`, `p.Double(offset)`, `p.Ptr(offset)`, `p.CString(offset)`, `p.WString(offset)` (`wchar_t` text as a `Declare` hands it over: UTF-16 on Windows, UTF-32 elsewhere; `MemoryBlock.WString` is always UTF-16) …; the numeric accessors can also be assigned (`p.Int32(4) = v`). |
| [Structures](core.md#structures) | Fixed layouts passed by pointer. |
| `CString`, `WString`, `CFStringRef` parameter types | Strings for C (UTF-8), `wchar_t` APIs (UTF-16 on Windows, UTF-32 elsewhere) and Core Foundation APIs on macOS/iOS (see the language documentation). |
| `Text.FromCString(p, enc)` | String from a zero-terminated buffer. |
| `Integer` / `Int32` / `UInt32` … | Use the exact C sizes in declarations. |

```basic
// read the system load averages (Linux/macOS: getloadavg in libc)
Declare Function getloadavg Lib "libc" (loads As Ptr, count As Int32) As Int32
Var buf As New MemoryBlock(3 * 8)
If getloadavg(buf, 3) = 3 Then
  Print Format(buf.DoubleValue(0), "0.00") + " " + Format(buf.DoubleValue(8), "0.00") + " " + Format(buf.DoubleValue(16), "0.00")
End If
```

The [`OpenGL` module](graphics.md#opengl) is itself a large set of Declares into the system's
OpenGL library and can serve as an example.
