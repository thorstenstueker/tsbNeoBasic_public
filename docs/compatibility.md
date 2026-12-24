# Compatibility with API 1 and Web 1

tsbNeoBasic is a **new, independent implementation** of an object-oriented BASIC
language, compatible with API 1 and Web 1. It reads projects written for "API 1" (the
classic desktop/console framework) and "Web 1" (the classic web framework) and compiles
them. This page explains what "compatible" means here, and where tsbNeoBasic behaves
differently.

## What is the same

- **The language** of API 1 and Web 1: classes, inheritance, interfaces, modules,
  events and `RaiseEvent`, delegates and `AddHandler`, computed properties, shared
  members, `Extends`, `Assigns`, overloading, operator methods, exceptions
  (`Try … Catch … Finally`), `Variant`, enumerations, structures, multi-dimensional
  arrays, `Declare`, `#If` with the usual target constants, and so on.
- **The projects**: API 1 and Web 1 projects in the text format (`.xojo_project`
  with `.xojo_code`, `.xojo_window`, `.xojo_menu`, … files) are read and compiled as
  they are. Error messages point to lines in those files. The IDE can edit these
  projects in place, so they stay usable with the original tools.
- **The framework names**: the classes, controls, functions and events of API 1 and
  Web 1 keep their names, signatures and, as far as implemented, their behavior. This
  includes the parts of the 2019 framework that projects of that time used next to the
  classic API (for example `URLConnection`).
- **The program model**: one main thread runs the program code. `Thread` objects are
  cooperative and switch at the same kind of points (loop ends, `Sleep`, `DoEvents`,
  blocking calls). Objects are reference counted and are freed when the last reference
  goes away. Web 1 programs keep one server process with one `Session` per browser and
  implicit page instances.

## What is new

- **Own compiler**: lexer, parser, type checker and two code generators (Cranelift
  and C) were written from scratch. It produces native executables directly. There is
  no interpreter and no bytecode.
- **Own runtime, written in Rust**: strings, arrays, objects, exceptions, the web
  server, databases, networking and the desktop backends. Most of the framework's
  classes are written in BASIC on top of this runtime and are compiled into every
  program.
- **Native desktop backends**: GTK 3 on Linux, Win32 on Windows and AppKit on
  macOS. The controls are the toolkit's own widgets, so programs look like other
  programs on that system. Exact sizes, fonts and drawing details can differ from the
  original.
- **Own web client**: the browser side of Web 1 programs (the HTML, CSS and JavaScript
  that draw the page and send events) is a new implementation. Pages are built from
  the same layouts and events, but they do not look exactly like the original.
- **Own project format** (`.tsbnbproj` + `.tsbnb`), see
  [project-format.md](project-format.md). Converting is optional.
- **Cross compiling** from every host to Linux (x64, ARM64, 32-bit ARM), Windows x64
  and macOS (Intel, Apple Silicon), see [targets.md](targets.md).
- **Own additions to the framework**, with their own API: `PDFDocument` (PDF laid out
  with Typst, reports as PDF, `PDFSignature`; [framework/pdf.md](framework/pdf.md)), `XLSXWorkbook`,
  `SpreadsheetReader`, `DOCXDocument`, `DOCXTemplate` and `ZIPArchive`
  ([framework/office.md](framework/office.md)), `LoginThrottle`, `SecurityLog` and `Assert`
  ([framework/system.md](framework/system.md)),
  shared libraries ([libraries.md](libraries.md)), mobile apps for Android and iOS
  ([mobile/README.md](mobile/README.md)) and embedded programs for ESP32, AVR, PIC and SAM
  ([embedded/README.md](embedded/README.md), [avr/README.md](avr/README.md),
  [pic/README.md](pic/README.md), [sam/README.md](sam/README.md)). Some of these names also exist in later versions of
  the original with a different API; in tsbNeoBasic only the API described here applies.
- **Own additions to the language**: units of measure (`Double In mg`,
  [language/units.md](language/units.md)), `@Secret` constants
  ([language/variables.md](language/variables.md#secret-constants-secret)), unit tests with
  `@Test` and the traceability attributes `@Requirement` / `@Risk`
  ([cli.md](cli.md#test-run-the-projects-tests), [cli.md](cli.md#trace-traceability-matrix)).

## Why there are differences

The compiler and framework were developed and tested against about 40 to 50 of our own
Web 1.0 and API 1.0 projects, together with our own test programs, and were built with
a completely new internal structure. Whatever these projects use is implemented and
checked against their expected behavior. Parts of the framework they do not use may be
missing, simplified, or behave a little differently. If your project uses something
that is missing, the compiler reports it, for example:

```text
Window1.xojo_window:42:1: error: control type `Foo` is not supported yet
Module1.xojo_code:17:9: error: `obj.Member` is not supported yet
```

`tsbneobasic check --report-usage` lists the framework classes, controls and
functions a project uses, which helps to find such places early.

## Different libraries

The integrated libraries are not the ones of the original product. This matters
mainly in these places.

### Databases

tsbNeoBasic has no built-in database driver. The database interface (`Database`, `RowSet`,
`DatabaseRow`, prepared statements) is part of the framework; the drivers are tsbNeoBasic
source files added to the project: `SQLiteDatabase` from **tsbDBsqlite** (SQLite, also
encrypted), `PostgreSQLDatabase` from **tsbPostgres**, `MySQLCommunityServer` from **tsbMySQL**
(MySQL/MariaDB) and `MSSQLServerDatabase` from **tsbMSSQL** (Microsoft SQL Server).
The BASIC code stays the same. ODBC is not available. Oracle is not supported, by decision: its network protocol is not publicly documented, and for security reasons we do not implement a driver for an undocumented interface. See
[framework/database.md](framework/database.md).

- tsbDBsqlite reads and writes normal SQLite files. Its encryption has a file format of its
  own: databases encrypted by the original product, with SQLCipher or by tsbNeoBasic up to
  0.43.0 (built-in driver) must be decrypted first, then encrypted again with tsbDBsqlite.

### TLS / HTTPS

TLS uses **rustls** (written in Rust, with the *ring* crypto library), built into the
runtime; the `Crypto` module uses the RustCrypto libraries. Only **TLS 1.2 and 1.3** exist.

- `SSLSocket` negotiates TLS 1.2 or 1.3 by default; `TLSv12` / `TLSv13` choose exactly that
  version. `TLSv1` and `TLSv11` are refused (connection error: insecure versions), SSLv2/SSLv3
  with an `UnsupportedOperationException`.
- Root certificates: the system's (Linux certificate bundle, `SSL_CERT_FILE` / `SSL_CERT_DIR`,
  macOS keychain, Windows certificate store); on Android and iOS the Mozilla list built into
  the program.
- A certificate in `CertificateFile` that is the server's own certificate (a self-signed
  certificate) is trusted directly; the host name is still checked.
- Encrypted private keys must be PKCS#8 (`-----BEGIN ENCRYPTED PRIVATE KEY-----`); the older
  OpenSSL format with `Proc-Type: 4,ENCRYPTED` is not read. Convert it once with
  `openssl pkcs8 -topk8 -in old.key -out new.key`.
- The HTTPS server of web programs offers TLS 1.2 and 1.3 (see
  [targets.md](targets.md#https)).
- Unlike the old behavior, **server certificates are verified by default**, including
  the host name, against the system's root certificates. Use `CertificateFile` to trust
  your own CA or a self-signed certificate. `AcceptUntrustedCertificates = True` turns
  the check off.

### XML

`XmlDocument` and its classes, the XQL/XPath queries and `XmlReader` are implemented.
Queries are full XPath 1.0 (all axes, operators and functions; namespace prefixes through
the prefix map). **XSLT is not supported.** A transformation raises an `UnsupportedOperationException`.

## No plugins

tsbNeoBasic does **not** load plugins of the original product, and it has no plugin
interface for them. Where a plugin feature is needed, it is re-implemented as a
component of tsbNeoBasic itself.

The classes of the plugins that came with the original product are present, so that
projects referring to them still compile. They do not work yet:

- The class for running scripts at run time: `IsSupported` and `Precompile` return
  `False`, and `Run` reports a compiler error through its `CompilerError` event.

`SQLiteDatabase` and `PostgreSQLDatabase` come from the driver projects (see [Databases](#databases)).

## Known approximations

These are approximated on purpose. The compiler accepts them, but they are mapped onto
other types:

| In the source | In tsbNeoBasic |
|---|---|
| `Text` (the newer framework's text type) | `String` |
| `CString`, `WString`, `CFStringRef` | `String` |
| `CGFloat` | `Double` |
| `Auto` | `Variant` |

Other things to know:

- **Serial ports**: `LastErrorCode` uses tsbNeoBasic's own codes (`PortNotFound` = 100 …
  `PortNotOpen` = 104, see [Serial ports](framework/system.md#serial-ports));
  `LastErrorMessage` gives the system's text. On Linux the DTR/DSR handshake is done by the
  program (in pieces of 64 bytes) rather than by the driver.
- **Compile-time constants** for platforms that tsbNeoBasic does not build for
  (`TargetCarbon`, the cloud and remote debugger targets) are always `False`;
  `TargetAndroid` and `TargetIOS` are `True` in mobile builds for the platform.
- **`Declare`** statements are bound when the program runs, on the first call.
  Library names are looked up the way projects usually write them: `"libc"`,
  `"Kernel32"`, a framework name on macOS, a path, or a file next to the executable or
  in its `Libs` folder. A missing library or function raises
  `FunctionNotFoundException`.

## Project files

- **Text projects** (`.xojo_project`): fully supported. This is the recommended form.
- **Binary projects** (`.xojo_binary_project`): only partly supported. If the items
  also exist as text files next to the binary file (a text export in the same folder),
  those files are used, and the IDE shows them read-only. Otherwise the compiler reads
  what it can from the binary file and skips the rest with a note. Saving the project
  as text in the original environment is the reliable way.
- **XML projects** (`.xojo_xml_project`): not supported. Save them as text first.
- **Converting**: `tsbneobasic import` (or **File → Import API1/Web1 project …** in
  the IDE) turns a text project into a tsbNeoBasic project. With `--verify`, every item
  is compared with the original afterwards.
