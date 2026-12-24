# Conditional compilation and pragmas

## #If … #EndIf

```
#If condition [Then]
  statements
[#ElseIf condition [Then]
  statements]…
[#Else
  statements]
#EndIf
```

`#End If` may be written instead of `#EndIf`, and `Then` is optional.

The conditions are evaluated **at compile time**. Only the statements of the first arm whose
condition is `True` (or of `#Else`) become part of the program; the other arms are dropped.

```basic
#If TargetWindows Then
  Dim configDir As String = System.EnvironmentVariable("APPDATA")
#ElseIf TargetMacOS Then
  Dim configDir As String = System.EnvironmentVariable("HOME") + "/Library/Preferences"
#Else
  Dim configDir As String = System.EnvironmentVariable("HOME") + "/.config"
#EndIf
Print configDir
```

Rules:

* `#If` blocks are statements: they appear inside method bodies and can be nested.
* The condition must be a compile-time Boolean constant expression. It can combine the
  constants below, your own Boolean or numeric constants, literals, `Not`, `And`, `Or`, `=`,
  `<>` and the ordering comparisons (also on numeric and string constants). Anything that is not
  constant is an error: "`#If` condition must be a compile-time Boolean constant".
* The dropped arms must still be **syntactically** valid, but they are not type-checked. They
  may therefore call platform-specific functions that do not exist on the current target.
* An `#If` block does not open a new scope: variables declared inside an arm are visible after
  `#EndIf` (as `configDir` above).

## Target constants

| Constant | `True` when |
|----------|-------------|
| `TargetWindows` (also `TargetWin32`) | building for Windows |
| `TargetMacOS` (also `TargetCocoa`, `TargetMacOSClassic`) | building for macOS |
| `TargetLinux` | building for Linux |
| `Target64Bit` / `Target32Bit` | building for a 64-bit / 32-bit processor |
| `TargetX86` / `TargetARM` | building for an x86 / ARM processor |
| `TargetDesktop` (also `TargetHasGUI`) | the project is a desktop application |
| `TargetConsole` | the project is a console application |
| `TargetWeb` | the project is a web application |
| `DebugBuild` | the program is built without the release option |
| `TargetAndroid` / `TargetIOS` | building a mobile project for Android / iOS |
| `TargetMobile` | the project is a mobile app (any platform) |
| `TargetCarbon`, `TargetRemoteDebugger`, `TargetXojoCloud` | never (these targets do not exist in tsbNeoBasic) |

The constants are `Boolean` values and can also be used in ordinary code:

```basic
If DebugBuild Then Print "starting in debug mode"
Dim bits As Integer = If(Target64Bit, 64, 32)
```

```basic
#If DebugBuild
  System.DebugLog("cache size: " + Str(cache.Count))
#EndIf

#If TargetLinux And TargetARM Then
  Print "running on an ARM board"
#EndIf
```

`Integer` is 64 bits wide on every target, including 32-bit ones; `Target32Bit` mostly matters
for pointer-sized values in [declares](declares.md) and [structures](enums-structures.md).

## Version constants

`XojoVersion` and `RBVersion` are `Double` constants with the value `2019.032`;
`XojoVersionString` and `RBVersionString` are `"2019r3.2"`. They describe the language level the
compiler implements, so existing code that tests them keeps choosing the code path for that
level:

```basic
#If RBVersion >= 2019.02 Then
  Dim name As String = s.Uppercase
#Else
  Dim name As String = Uppercase(s)
#EndIf
```

## #Pragma

```
#Pragma anything
```

`#Pragma` lines are accepted and ignored. Typical pragmas from existing projects
(`DisableBackgroundTasks`, `DisableBoundsChecking`, `BreakOnExceptions`, `Warning "…"`,
`Unused name`, `StackOverflowChecking`) therefore have no effect: bounds checks always happen and
threads still switch at the end of loop iterations (see [threads-timers.md](threads-timers.md)).

Lines starting with `#tag` inside code are ignored as well.
