# tsbNeoBasic framework reference

This part of the documentation describes the **class library** that tsbNeoBasic programs can use:
the classes, modules and global functions that come with the compiler. The language itself
(statements, types, classes, interfaces, error handling, …) is described in the language
documentation.

tsbNeoBasic implements the object-oriented BASIC language compatible with API 1 and Web 1. The
framework follows the "API 1" class library, including the names that were added to it in the
2019r2/2019r3 releases (for example `RowSet` next to `RecordSet`, `AddRow` next to `Append`,
`Opening` next to `Open`). Where two names exist for the same member, both are listed; they
behave identically.

## Contents

| File | Topic |
|------|-------|
| [core.md](core.md) | Object, exceptions, the application base class, Dictionary, Pair, Collection, Variant helpers, WeakRef, iterators, MemoryBlock, Bitwise, Crypto, Random, math functions, JSON, Date/DateTime/DateInterval/TimeZone/Locale, numeric helpers, introspection |
| [strings-text.md](strings-text.md) | String functions and string methods, line endings, text encodings, Base64/hex/URL encoding, regular expressions |
| [files.md](files.md) | FolderItem, SpecialFolder, volumes, TextInputStream, TextOutputStream, BinaryStream, FileType |
| [database.md](database.md) | the database interface: Database, RowSet/RecordSet, DatabaseRow/DatabaseRecord, prepared statements, transactions; drivers (tsbDBsqlite, tsbPostgres); writing a driver |
| [networking.md](networking.md) | TCPSocket, SSLSocket, ServerSocket, UDPSocket, IPCSocket, URLConnection, HTTPSocket, the new-style HTTP socket, SMTP and POP3, e-mail messages, EasyTCP/EasyUDP, AutoDiscovery |
| [threads-timers.md](threads-timers.md) | Thread, Timer, Semaphore, CriticalSection, Mutex |
| [system.md](system.md) | System object, Shell, App/Application members, command line and environment, Sound, serial ports, LoginThrottle (brute-force protection), SecurityLog (tamper-evident log), Assert (unit tests), keychain, OLE automation, game controllers, scripts, and the compatibility-only classes (reports) |
| [xml-soap.md](xml-soap.md) | XmlDocument and the node classes, XQL/XPath subset, XmlReader, SOAPMethod/SOAPResult |
| [pdf.md](pdf.md) | PDFDocument: PDF files laid out with Typst, data from values, Dictionary, JSONItem, arrays and RowSets, PDF/A, pages as pictures, PDFSignature (digital signatures) |
| [office.md](office.md) | Office files without Office: XLSXWorkbook (Excel .xlsx with formats, formulas, charts, pictures), SpreadsheetReader (.xlsx/.xls/.xlsb/.ods), DOCXDocument (Word .docx with styles, lists, tables, pictures, header/footer), DOCXTemplate (fill Word documents made in Word), ZIPArchive (.zip read, change, write, extract) |
| [graphics.md](graphics.md) | Color, Picture, Graphics, RGBSurface, vector shapes (Object2D), MouseEvent, the OpenGL module |
| [console.md](console.md) | ConsoleApplication, ServiceApplication, Print, Input, StdIn/StdOut/StdErr |
| [appearance.md](appearance.md) | Light and dark look for all platforms: the project setting `Appearance`, `App.Appearance` (switch while running), `App.IsDarkMode`, `AppearanceChanged` |
| [desktop.md](desktop.md) | Desktop Application, Window, all desktop controls, menus, dialogs, Clipboard, Keyboard, Screen, Toolbar, printing |
| [web.md](web.md) | WebApplication, WebSession, WebPage, WebDialog, WebContainer, all web controls, WebStyle, WebTimer, WebFile, WebPicture, cookies, WebRequest; server options, request limits, client certificates (mutual TLS), health check, service operation, security log |
| [declares.md](declares.md) | Calling native libraries (short overview) |

## Conventions used in this reference

* **Signatures** are written as they would be declared in tsbNeoBasic code, e.g.
  `Function Lookup(key As Variant, defaultValue As Variant) As Variant`.
* **Computed** properties are listed with the properties. Unless noted otherwise, they can be
  read and assigned.
* A method pair `Function X(…) As T` / `Sub X(…, Assigns v As T)` is listed once as
  "get/assign"; you use it as `value = obj.X(…)` and `obj.X(…) = value`.
* **Shared** members are called on the class: `DateTime.Now`, `Picture.Open(f)`.
* Modules such as `Crypto`, `SpecialFolder` or `Encodings` contain *protected* members: they
  must be called with the module name (`Crypto.SHA256(s)`, `SpecialFolder.Temporary`).
* Indexes are 0-based unless a member is marked as 1-based (classic string functions such as
  `Mid`, `InStr`, and the classic `Collection`).

### Namespaced names

Source code written for the newer 2019 namespaces is accepted. The namespace prefixes
`Xojo`, `Xojo.Core`, `Xojo.IO`, `Xojo.Data`, `Xojo.Net`, `Xojo.Math`, `Xojo.Crypto`,
`Xojo.Introspection`, `REALbasic` and `Reports` are mapped onto the flat framework described here,
so `Xojo.Core.Timer`, `Xojo.IO.FolderItem` or `REALbasic.Rect` refer to `Timer`, `FolderItem` and
`Rect`. The one exception is `Xojo.Net.HTTPSocket`, which is a separate class (see
[networking.md](networking.md)).

### Classes that compile but do nothing

Some classes exist only so that existing projects compile. Calling them either does nothing,
returns an empty result, or raises `UnsupportedOperationException` /
`PlatformNotSupportedException`. They are marked **compatibility only** in this reference. The
most important ones are the report classes.

### Internal names

Members whose names begin with `xj` or `xrt_` are internal to the runtime and are not part of the
framework. Do not call them; they can change in any release.

### Platforms

* Console and web programs run on every supported target (Linux x86-64/arm64/armhf, Windows,
  macOS).
* Desktop programs use **GTK 3** on Linux (loaded at run time, so it is only needed on the
  machine that runs the program), **Win32** with common controls on Windows and **AppKit** on
  macOS. Without a display (or with the environment variable `TSBNB_NO_GUI=1`) a desktop
  program runs headless: windows exist only in memory, while timers and sockets keep working.
