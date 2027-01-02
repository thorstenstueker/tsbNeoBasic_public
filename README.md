<p align="center"><img src="assets/brand/tsbNeoBasic_logo.svg" alt="tsbNeoBasic – Modern BASIC for a Modern World" width="640"></p>

# tsbNeoBasic – public documentation

**tsbNeoBasic** is a compiler and IDE for an object-oriented BASIC language, made by
**tsbSoftware**. It is a **new implementation of the language at the 2019 language level**,
with numerous additions, a **new compiler** and a **runtime written in Rust**. Language,
compiler and IDE are built on Rust crates.

tsbNeoBasic is **compatible with API 1 and Web 1**: it reads API 1 / Web 1 **text projects**
and compiles them directly into native programs – console, desktop and web applications – for
Linux, Windows and macOS. With **mobile projects** the same language builds **apps for Android
and iOS**.

> **Not affiliated.** tsbNeoBasic is a product of tsbSoftware and has no connection whatsoever
> to Xojo, Inc. No source code of Xojo, Inc. was used to create this compiler and IDE, and no
> libraries or other software components of Xojo, Inc. are used. tsbNeoBasic has its own build
> system, is built on Rust and contains no code of that vendor.

## What this repository is

This repository is for **customers of tsbSoftware** whose products we develop with
tsbNeoBasic. It shows how the tool works and how we deal with errors and anomalies:

| Path | Contents |
|---|---|
| [docs/](docs/README.md) | user documentation: language, framework, command line, targets, IDE, compatibility |
| [docs/adds/](docs/adds/README.md) | documentation of the **NeoBasic Adds**: databases, AES, ZIP, codes, charts, MQTT, invoices and more (English and German) |
| [docs/validation/](docs/validation/README.md) | validation documents for medical device software (tool description, **list of anomalies** and how each was fixed and verified, memory safety, cybersecurity, SBOM, vulnerability scan, verification evidence) |
| [CHANGELOG.md](CHANGELOG.md) and [releases](../../releases) | what changed in every version (notes only) |
| [roadmap.md](roadmap.md) | what is planned, and findings with their state |
| [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) | the open-source libraries in the runtime |

It contains **no source code and no binaries** of tsbNeoBasic, and there are **no downloads**. Where a
document names files below `crates/`, `runtime/`, `tools/` or `tests/`, it means the source code and the
test programs, which are not part of this repository.

© tsbSoftware. All rights reserved. The contents of this repository may be read; they may not be
copied or used for other purposes without permission.

## How tsbNeoBasic is offered

- **Products developed by tsbSoftware**: we build and maintain your software with tsbNeoBasic.
- **Maintaining the software yourself**: you can buy the compiler and the IDE – in the version
  your software was developed with, so that every build of it uses the validated tool.

Contact tsbSoftware for either.

## Versions and support

**27.1.0 is the first version with long-term support (LTS):** updates until December 2031, after that
security updates until December 2036. New features come in new yearly versions, which get updates for
one year and after that only security updates, where required, until the next LTS version appears.
Functions added through NeoBasic Adds, such as SQLite, get security updates of their own where required.
See [Versions and support](docs/support.md) (English and German).

## Why things may differ

tsbNeoBasic was developed out of our own work: the compiler was built and tested against about
40 to 50 of our own Web 1.0 and API 1.0 projects, and it was set up with a completely new
structure. Programs that run with the original product therefore usually compile unchanged,
but you will find differences:

- **Different libraries.** Everything the runtime needs is integrated from open-source
  libraries (see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)), not from proprietary
  components we have no access to.
- **Databases** have no built-in driver: the database interface is part of the framework, the
  drivers are source files added to the project – `SQLiteDatabase` from tsbDBsqlite (also
  encrypted), `PostgreSQLDatabase` from tsbPostgres, `MySQLCommunityServer` from tsbMySQL,
  `MSSQLServerDatabase` from tsbMSSQL. Oracle is not supported (undocumented protocol). See
  [compatibility notes](docs/compatibility.md#databases).
- **No plugins** of the original product. Where projects need such features, they are
  implemented as parts of tsbNeoBasic itself.
- Some details are approximated – for example `Text` is handled as `String`. The [compatibility notes](docs/compatibility.md) list what we know.

## Features

- **Compiler** `tsbneobasic`: checks and builds projects; Cranelift backend, plus a C backend
  (used automatically for 32-bit ARM). The runtime is linked statically – a built program needs
  nothing else installed.
- **Targets**: Linux x64, Linux ARM64, Linux ARM 32-bit (Raspberry Pi 2+), Windows x64,
  macOS Intel and macOS Apple Silicon – from any of these hosts (cross compiling with the
  bundled zig toolchain).
- **Desktop** programs use native toolkits: GTK 3 on Linux, Win32 on Windows, AppKit on macOS –
  with menus, tray items (notification area), printing, light and dark appearance, styled text
  (RTF), drag & drop and the clipboard, `HTMLViewer` (the system's web view), `MoviePlayer`,
  `NotePlayer`, game controllers and, on Windows, OLE automation and `OLEContainer`.
- **Web** programs contain their own HTTP/HTTPS server with sessions, pages, dialogs and the
  web controls (standard look or a see-through glass theme, light and dark), request limits,
  Content Security Policy, client certificates (mutual TLS), certificate reload, a health check,
  systemd service operation with watchdog and a hash-chained security log.
- **Mobile apps** for **Android** (phones, tablets, emulator; one APK) and **iOS** (iPhone, iPad,
  simulator): compiled to native code, no Java, Kotlin, Swift or Objective-C needed. Screens,
  navigation, tab bar, tables, popup menus, multi-line text, a canvas to draw on, dialogs and the
  usual controls with an own GPU-drawn look that is the same on both systems (light and dark,
  standard or a see-through glass theme), and the hardware as classes: permissions, sensors,
  location, camera and photos, Bluetooth LE (both) and classic Bluetooth (Android). Android apps
  build on Linux, Windows and macOS; iOS apps need a Mac with Xcode. See [mobile apps](docs/mobile/README.md).
- **Embedded programs** for **ESP32** (ESP-IDF, displays and touch, Wi-Fi, MQTT, Bluetooth LE)
  and the 8-bit chips **AVR** and **PIC**, with simulators and QEMU, and for **SAM** chips (ARM
  Cortex-M0+ and M4F, no operating system; not yet tried on a board). See
  [embedded](docs/embedded/README.md), [AVR](docs/avr/README.md), [PIC](docs/pic/README.md),
  [SAM](docs/sam/README.md).
- **IDE** `tsbneobasic-ide`: project tree (rename, delete, undo/redo of project changes), code
  editor with live error checking and completion while you type, errors with method and line
  (copyable, click to jump), layout designer for windows, web pages and mobile screens (palette
  with previews, drag & drop, zoom, edge anchors, all properties in the inspector), style editor
  for web styles, menu editor, mobile device sizes and preview, build settings per project
  (targets, debug/release, output folder; app settings, icon and launch screen for mobile
  apps), find and replace across the project, go to definition (F12), running the unit tests
  (Shift+F5), running on Android devices and emulators, German and English user interface,
  light and dark theme.
- **Framework**: strings and text encodings, dates with time zones and locales, files, streams,
  `MemoryBlock`, JSON, XML/XPath, SOAP, regular expressions, threads and timers,
  TCP/UDP/SSL/HTTP/SMTP/POP3 sockets, `URLConnection`, serial ports, the database
  interface (`Database`, `RowSet`, prepared statements; drivers for SQLite and PostgreSQL as
  separate source projects),
  pictures and graphics (with transformations, clipping and masks), OpenGL surfaces,
  introspection, scripts compiled and run at run time (`XojoScript`), the system keychain,
  declares into native libraries; PDF files laid out with Typst (reports, PDF/A, digital
  signatures), Excel and Word files (also filling Word templates), ZIP archives.
- **Language additions**: units of measure checked by the compiler (`Double In mg`),
  obfuscated `@Secret` constants, unit tests (`@Test`, `Assert`, `tsbneobasic test`).
- **For regulated software**: a traceability matrix requirement → code → test → risk
  (`tsbneobasic trace`), a bill of materials (CycloneDX) next to every built program,
  reproducible builds and [validation documents](docs/validation/README.md) (tool description,
  anomalies, SBOM, vulnerability scan, CRA risk management).

## Quick start

```sh
tsbneobasic new Hello --kind console          # or desktop / web / mobile
tsbneobasic run Hello/Hello.tsbnbproj
tsbneobasic build Hello/Hello.tsbnbproj --target windows-x64 --release
tsbneobasic build MyApp/MyApp.tsbnbproj --target android   # mobile: an APK for phones and the emulator
```

```basic
Class App Inherits ConsoleApplication
  Handles Function Run(args() As String) As Integer
    Dim names() As String = Array("Ada", "Grace", "Linus")
    For Each n As String In names
      Print "Hello, " + n + "!"
    Next
  End Function
End Class
```

An API 1 / Web 1 text project is built the same way:

```sh
tsbneobasic check MyProject.xojo_project
tsbneobasic build MyProject.xojo_project --release
tsbneobasic import MyProject.xojo_project NewFolder --verify   # convert to the own format
```

## Project formats

- **API 1 / Web 1 text projects** (`.xojo_project` with `.xojo_code`, `.xojo_window`, … – these
  file extensions are part of that format). The compiler builds them directly; the IDE converts
  them into a new project in the own format when you open them (the original stays as it is).
  Binary project files are supported as far as the items exist as text files next to them.
- **tsbNeoBasic projects**: a folder with `Name.tsbnbproj` (settings, pictures, sounds) and one
  readable text file per item (`.tsbnb`):

```basic
Class Customer
  Property Name As String
  Private Property mAge As Integer
  Const kMaxAge As Integer = 130
  Sub Greet(other As String)
    Print "Hello " + other + ", I am " + Name
  End Sub
End Class
```

Details: [docs/project-format.md](docs/project-format.md).

## Documentation

The documentation is in [docs/](docs/README.md):

- [Getting started](docs/getting-started.md)
- [Language reference](docs/language/README.md)
- [Framework reference](docs/framework/README.md)
- [Mobile apps (Android and iOS)](docs/mobile/README.md) – user interface, hardware, building and running
- [Embedded programs (ESP32)](docs/embedded/README.md) · [AVR](docs/avr/README.md) · [PIC](docs/pic/README.md) · [SAM](docs/sam/README.md)
- [Shared libraries](docs/libraries.md)
- [Command line compiler](docs/cli.md) · [Build targets](docs/targets.md) ·
  [Project format](docs/project-format.md) · [IDE](docs/ide.md)
- [Compatibility with API 1 and Web 1](docs/compatibility.md)
- [NeoBasic Adds](docs/adds/README.md) – features as source code for a project: databases, AES, ZIP, codes, charts, MQTT, invoices … (English and German)
- [Validation documents](docs/validation/README.md) (tool and SOUP validation, CRA)

## License notes

Everything that is not explicitly placed under a different license is subject to the commercial EULA
of tsbSoftware; its text will follow. See [LICENSE.md](LICENSE.md).

Programs built with tsbNeoBasic statically link the runtime and with it the libraries listed in
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) – all permissive licenses (no copyleft), so
closed-source programs are fine; ship the copyright notices with your program.

“API 1” and “Web 1” are used only to describe compatibility with the respective language
level and project format.
