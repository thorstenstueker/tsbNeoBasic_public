# tsbNeoBasic roadmap

This page lists the planned work and the decisions that have been made for it. Completed items
move to the documentation; the [compatibility notes](docs/compatibility.md) describe what works
today.

## Done recently

- **Built-in database drivers removed** (decision tsbSoftware 2026-12-11): Turso
  (`SQLiteDatabase`), PostgreSQL, MySQL/MariaDB, SQL Server, Oracle and ODBC are gone from the
  runtime, with their dependencies (about 100 packages fewer) and `third_party/tiberius`. The
  framework keeps the database interface; the drivers are tsbNeoBasic source projects:
  `SQLiteDatabase` from tsbDBsqlite, `PostgreSQLDatabase` from tsbPostgres (anomaly C-41).
  With it fixed: A-188 (`For Each`, reports, XLSX/DOCX read a `RowSet` subclass). See
  [Databases](docs/framework/database.md).
- **No Oracle support** (decision tsbSoftware 2026-12-12): Oracle's network protocol is not
  publicly documented; for security reasons no driver is implemented for an undocumented
  interface.
- **Libraries for iOS**: a `Library` project built for iOS (`--target ios`, `ios-sim`, …)
  becomes a static library `lib<Name>.a` (program code, C interface, runtime; the runtime's
  `main` renamed so it does not clash with the app's) plus the header; `tsbneobasic` prints
  the frameworks the app has to link. Checked by a unit test with zig-built Mach-O objects and
  once with the real iOS runtime (2281 members, `_main` renamed); building needs a Mac with
  Xcode, loading in an app is still to be tried.
- **Libraries on macOS** export only their C interface: the bundled zig linker ignores export
  lists, so the program code and the runtime are linked from copies whose symbols are marked
  private (`N_PEXT`, as `visibility("hidden")`). `libCalc.dylib`: 37,720 exported symbols
  before, now the 16 functions of the header (and the linker's `__mh_dylib_header`,
  `___dso_handle`). Loading on a Mac is still to be tried.
- IDE: the code that edited API 1 text projects in place (`#tag` blocks in the code editors
  and the designer, `#tag WebStyle` in the style editor, item ids and entries in the API 1
  manifest, checking unsaved API 1 text) is removed with its tests; the IDE edits only
  tsbNeoBasic item files (API 1 projects are converted first, as before).
- **Folders in the project tree of the IDE**: the tree shows the project's folders (folded,
  with their number of items); new folder, subfolder, rename, delete (empty ones), new item in
  a folder, **Move to folder ▸** for items (pictures and sounds: their entry in the project
  file follows); all of it can be undone. `tsbneobasic add --folder`. See
  [The IDE](docs/ide.md#folders).
- **Compiler tests** (found 2026-12-05): the unit tests of `cargo test -p tsbneobasic` build
  and pass again; the import test takes only folders with a project file (also one level down,
  `tests/web/e2e/app`).
- **Splash screen of the IDE**: at start for three seconds (a click or a key closes it) and
  under Help → About tsbNeoBasic: the logo, the version and the copyright notice.
- **The IDE ends the programs it started**: "Stop" and closing the IDE (also a crash or
  `kill -9`) end the program and everything it started; a web program no longer keeps its
  port after the IDE is gone (process group + watcher on Linux/macOS, `PR_SET_PDEATHSIG` on
  Linux, a job object on Windows). See [The IDE](docs/ide.md) and validation A-78.
- **Serial ports**: `Serial` (API 1) and `SerialConnection`/`SerialDevice` work on Linux
  (also Raspberry Pi), Windows and macOS: all settings incl. any baud rate, handshakes, modem
  lines, break, port list, `DataAvailable`/`Error`/line events. See
  [Serial ports](docs/framework/system.md#serial-ports).
- **Groups and totals in reports** (PDF, section 3, step 2): group header and footer bands
  around a detail band (`GroupBy`, nested groups, without `GroupBy` a table header/footer),
  `RepeatOnEveryPage` repeats a header on every page; totals `[sum(…)]`, `[avg(…)]`,
  `[min(…)]`, `[max(…)]`, `[count()]` per group or over all records, per page
  (`[pagesum(…)]`) and running (`[runsum(…)]`, in the page header the amount carried over);
  the space drawn between bands is kept. See
  [Groups and totals](docs/framework/pdf.md#groups-and-totals).
- **Report designer** (PDF, section 3): reports drawn in the IDE with bands (page and report
  header/footer, detail bands per record) and texts with fields, lines and rectangles; the
  compiler turns them into Typst, `New PDFDocument(New Invoice)` fills them with data;
  preview in the designer. See [Reports](docs/framework/pdf.md#reports).
- **PDF documents** (section 3, step 1): `PDFDocument` lays out Typst text with the program's
  data and writes PDF and PDF/A-2b files and page pictures. See
  [PDF documents](docs/framework/pdf.md).
- **Smaller programs**: the compiler generates only the framework functions a program can
  reach (from the entry point through calls, `New`, vtables and interfaces; a function left out
  by mistake stops the program with its name instead of misbehaving), every function and data
  object gets its own section and the linker drops the rest (`--gc-sections`, macOS
  `-dead_strip`). "Hello world": Linux 29 MB of code → 1.2 MB, Windows 46 MB (the Windows
  runtime is compiled without function sections, the Rust default for `windows-gnu`, so the
  linker keeps whole object files there).
- GUI test harnesses (`tests/gtk`, `tests/win32`) find the window title of format 2 again; all
  cases pass (GTK on a private display, Win32 under Wine).
- **Arrays in Variants** keep their element type: `Dim a() As Variant = v` with a `String()` in
  `v` raises `TypeMismatchException` (it read the strings as Variants and crashed);
  `GenerateJSON` takes arrays of every element type; a failed conversion of a Variant into an
  array or object is caught by the `Try` around it.
- **`rsa` 0.10**: the RSA functions of `Crypto` use constant-time arithmetic, decryption and
  signing are blinded – the advisory RUSTSEC-2023-0071 ("Marvin attack") is fixed. The other
  RustCrypto crates moved to the same generation (`sha2` 0.11, `hmac` 0.13, `pbkdf2` 0.13,
  `pkcs8` 0.11, `getrandom` 0.4); keys and results are the same as before.
- **Own file format (version 2)**: layouts are `Layout As Window … End Layout` blocks with
  `Control Name As Type` objects, `Frame = l, t, w, h` / `Position` / `Size`, `Anchor = Left,
  Right`, colors as `#RRGGBB`, control arrays as `Name(i)`, menu entries as `Item`; no
  "not in an array" index, no settings of the original IDE. The model and the compiler are
  unchanged (one module maps file ↔ model for reader, writer, designers and menu editor).
  Version-1 projects are converted by `tsbneobasic migrate` and when the IDE opens them
  (checked item by item, originals kept in `.tsbnb-v1`); API 1 projects are only imported
  (the IDE converts them into a new project). All test projects use version 2. See
  [The project format](docs/project-format.md#layouts).
- **ESP32 (embedded)**: projects of type `Embedded` become ESP32 firmware (ESP32, -S3, -C3,
  -C6) – programs with and without a display, hardware classes, displays and touch from board
  presets or own settings with LVGL and own controls, the designer for display pages, Wi-Fi,
  sockets, HTTPS, MQTT, SNTP, Bluetooth LE; in the IDE F5 builds, flashes and shows the serial
  output (or runs QEMU), crashes decoded. Tested in QEMU; tests on real boards (radio,
  displays, touch, pins) follow. See [Embedded programs](docs/embedded/README.md).
- **`SQLiteDatabase` on Turso** (removed again 2026-12-11, see above): a SQLite-compatible engine written in Rust replaces the SQLite C
  library with SQLCipher. The BASIC code stays the same; `SelectSQL` / `ExecuteSQL` wait until
  the database has finished, and nothing else runs in between. Encryption with AEGIS-256 (pure
  Rust, the same on every platform), prepared statements are cached. See
  [Databases](docs/compatibility.md#databases).
- **`Currency` is exact**: fixed point with four decimals in an Int64, 128-bit intermediate
  values, commercial rounding, overflow raises `OutOfBoundsException`, literals exact from
  their text, in both code generators. See [Currency](docs/language/types.md#currency).
- **PostgreSQL and MySQL/MariaDB** (removed again 2026-12-11, see above): `PostgreSQLDatabase` and `MySQLCommunityServer` connect
  through pure-Rust drivers, with TLS, prepared statements, transactions and `LISTEN` /
  `NOTIFY`; other threads keep running while the server answers. See
  [Databases](docs/framework/database.md).
- **No OpenSSL any more**: TLS (sockets, HTTP, SMTP, the HTTPS web server, database servers)
  uses rustls with ring, the `Crypto` module the RustCrypto libraries – the build needs no Perl.
  Only TLS 1.2 and 1.3. See [TLS / HTTPS](docs/compatibility.md#tls--https).
- **`ThreadAccessingUIException`**: code in a `Thread` that uses a window or control of a
  desktop program gets this exception, as in the original. See
  [Threads and the user interface](docs/framework/threads-timers.md#threads-and-the-user-interface).
- **Claude assistant in the IDE** (Ctrl+4), now with **Continue previous** to resume the last
  conversation of a project. See [The IDE](docs/ide.md#the-claude-assistant).
- **`tsbneobasic api`**: prints the classes, events, methods and properties that really exist
  for a project's kind. See [Command line compiler](docs/cli.md).

## 1. Shared libraries with a C interface (.dll / .so / .dylib)

**Status (2026-12-05): done.** `@Export` on module methods and classes; every type of the
table below, handles, callbacks, events, `<Lib>_Poll`; header and module for tsbNeoBasic
programs; tests `tests/lib/*` (C with LeakSanitizer, tsbNeoBasic, both code generators);
Windows checked under Wine, macOS and Android built and linked; the macOS `.dylib` exports
only the C interface; iOS gets a static library. Docs: `docs/libraries.md`. To try on
hardware: the `.dylib` on a Mac, the static library in an iOS app.

A new project type **Library** builds a shared library: `.dll` (with import library) on
Windows, `.so` on Linux and Android, `.dylib` on macOS; for iOS a static library (`.a`),
because iOS allows no own dynamic libraries outside frameworks. Marked methods of modules
and marked classes are exported as C functions. This is an addition of tsbNeoBasic (API 1 has
no library projects); the syntax for marking exports is still to be decided.

Each library contains its own copy of the runtime. Across the boundary go only the values
below – no BASIC objects, strings or arrays directly (that would need a shared runtime; not
planned for now).

**Runtime inside the library**

- initialised on the first call (exception classes, global variables, module initialisers);
- every exported function is wrapped: it takes the runtime lock (calls may come from any
  thread of the host program) and catches exceptions, which never cross the boundary;
- no event loop: library code is like console code (no windows, no web server); timers and
  sockets only where the host calls in regularly (an exported `…_Poll` function).

**Data types**

| BASIC | C | Rule |
|---|---|---|
| `Int8` … `Int64`, `UInt8` … `UInt64` | `int8_t` … `uint64_t` | direct |
| `Integer`, `UInteger` | `int64_t`, `uint64_t` | always 64 bits |
| `Single`, `Double` | `float`, `double` | direct |
| `Boolean` | `uint8_t` (0/1) | direct |
| `Color` | `uint32_t` (RRGGBBAA) | direct |
| `Currency` | `int64_t` (value × 10,000) | exact, the same form as in `MemoryBlock` |
| `Ptr`, `MemoryBlock` | `void*` (+ `int64_t` length) | binary data |
| `Structure` | pointer to a C `struct` | same layout as C, also nested and with fixed-size arrays |
| `ByRef` number / structure | pointer to the value | output parameters |
| `String` in | `const char*` (UTF-8) | copied in; `WString` gives `const wchar_t*` |
| `String` out | `char*` (UTF-8) | allocated by the library, freed with the exported `…_FreeString`; alternatively a buffer of the caller with its length (returns the needed length) |
| arrays of numbers, Booleans, Currency, structures | pointer + `int64_t` count | in: copied; out / `ByRef` (`T **` + `int64_t *`): allocated by the library, freed with `…_FreeArray` |
| arrays of strings | `const char**` + count | as above |
| `Date` / `DateTime` | `double` (seconds since 1970, UTC) | also ISO 8601 text with an option |
| class (marked for export) | opaque handle `typedef struct Kunde* KundeRef` | `Kunde_New`, methods and properties as `Kunde_<Name>(h, …)`, `Kunde_Retain` / `Kunde_Release`; a handle keeps the object alive |
| `Dictionary`, `Variant`, `JSONItem`, nested data | `char*` with JSON | converted on both sides |
| exception | return code + `<lib>_LastError()` | text and error number of the last exception of the calling thread |
| delegate (callback) | C function pointer + `void* user` | the library calls back into the host: C-compatible trampolines for delegates whose parameters are types of this table; the callback runs under the runtime lock |
| event of an exported class | callback registered per handle (`Kunde_OnChanged(h, fn, user)`) | built on the callbacks above |

**What the compiler generates besides the library**

- a C header (`<lib>.h`) with all functions, structures, handles and callback types – for C,
  C++, C#, Python (ctypes/cffi), Rust and others;
- a BASIC module with the `Declare`s and wrapper classes for the handles, so tsbNeoBasic
  programs use the library (from the `Libs` folder next to the program) like classes of their
  own project;
- `tsbneobasic build --target …` for every desktop and mobile target, both code generators.

**Tests**

Golden tests that build a library and a program using it (through the generated module), for
every type of the table, callbacks from another thread, exceptions turned into error codes,
memory freed by the `…_Free…` functions (checked for leaks); a C program built with zig
against the header.

## 2. ESP32 (embedded) with its own user interface and designer

Programs for ESP32 microcontrollers, built as one firmware image, flashed from the IDE with a
serial monitor. **Both kinds of programs:** without a user interface (like a console program:
sensors, control, network services, MQTT – `Print` goes to the serial port), and with a display,
touch, own controls and a designer. A project without display settings is a program without a
user interface. Decisions (28.11.2026):

- **Base: ESP-IDF** (v5.5, Apache-2.0) with FreeRTOS: drivers, Wi-Fi, BLE, file systems for
  every ESP32 variant. The user installs ESP-IDF (like the Android SDK); the IDE finds it.
- **Code:** BASIC → C (the C back end, 32-bit layouts as for armhf) → compiled with Espressif's
  GCC as a component of an ESP-IDF project. Cranelift does not support Xtensa / RISC-V 32.
- **Runtime:** the same Rust runtime with an "embedded" feature profile (Rust std on ESP-IDF:
  targets `xtensa-esp32-espidf`, `xtensa-esp32s3-espidf`, `riscv32imc-esp-espidf`,
  `riscv32imac-esp-espidf`), so strings, `Format`, Currency, exceptions and collections behave
  exactly as on the desktop. Built by us with Espressif's Rust toolchain (`espup`) and shipped
  in the packages; users need no Rust. Runtime functions that do not exist on the device
  (windows, web server, databases …) are linked as stubs that raise
  `UnsupportedOperationException`.
- **User interface:** own controls (`Embedded…` classes) and own designer; underneath **LVGL**
  (MIT) as drawing engine, with partial redraws for little RAM. Fonts are baked into the
  firmware at build time.
- **Displays and touch are configurable per project** (no fixed board): controller, resolution,
  rotation/mirroring, color order, interface (SPI, I80, RGB parallel on the S3, MIPI-DSI on
  the P4), pins, clock, backlight pin and level; touch controller (none, XPT2046, FT5x06/FT6x36,
  GT911, CST816S …) with its pins. Board presets fill these in (e.g. ESP32-2432S028,
  LilyGO T-Display S3, Waveshare S3 boards, M5Stack). Drivers: ESP-IDF `esp_lcd` and the
  Espressif `esp_lcd_*` / `esp_lcd_touch_*` components (Apache-2.0).
- **Licenses:** only permissive components (Apache-2.0, MIT, BSD, Espressif's redistributable
  binary license for the radio drivers); nothing GPL-like, nothing to buy. Every component is
  checked and listed in `THIRD_PARTY_LICENSES.md`.
- **Chips:** ESP32-S3 (recommended for user interfaces, with PSRAM) and ESP32 first; ESP32-C3,
  C6 (RISC-V) next; P4 later.
- **Testing without hardware:** Espressif's QEMU (ESP32, ESP32-S3, ESP32-C3) incl. its virtual
  RGB display; real boards by the user.

**Status (28.11.2026): steps 1–7 done**, tested in QEMU; tests on real boards are still open.

**Open**

1. Tests on real boards by the user: radio (Wi-Fi, BLE), displays and touch of the board
   presets, pins and the hardware classes.
2. Later: ESP32-P4 (MIPI-DSI displays), as decided above.

Steps:

1. Toolchain: find ESP-IDF, project type `Embedded`, target `esp32` / `esp32s3` …, the C back
   end into an ESP-IDF project, build, flash, serial monitor; "Hello World" in QEMU.
2. The runtime in the embedded profile on the device: the whole language (strings, objects,
   exceptions, Variant, Dictionary, JSON, Currency, threads as FreeRTOS tasks), memory limits,
   unhandled exceptions reported on the serial port.
3. Hardware classes: GPIO, I2C, SPI, UART, PWM, ADC, timers, settings in flash (NVS), file
   system (LittleFS), sleep modes.
4. Display + touch drivers from the project settings, LVGL underneath, the controls (label,
   button, switch, slider, progress bar, image, list, text field with on-screen keyboard,
   chart, tab view, message box), screens and navigation, edge anchors.
5. Designer: `Embedded` project type with display presets and orientation, control palette,
   preview at real size.
6. Network: Wi-Fi (station / access point), TCP/UDP, HTTP(S) client, MQTT, time via SNTP, BLE.
7. IDE: board and port selection, build + flash + monitor (F5), decoded crash reports,
   documentation and tests.

## 3. PDF documents with Typst and a visual report designer

Programs create PDF files; the layout is drawn in the IDE with drag and drop. Underneath is
**Typst** (Rust, Apache-2.0), built into the runtime as a library – no external program, no
license to buy, nothing GPL-like. Desktop, web (the PDF goes to the browser as a download or
inline), Android and iOS; not on ESP32.

**In the program** (an addition of tsbNeoBasic; API 1 has no PDF class):

- `PDFDocument`: made from a **report** of the project (below) or from Typst text
  (`PDFDocument.FromTypst(source)`); data is passed in as values, `Dictionary`, `JSONItem`,
  arrays, objects (their properties) or a `RowSet` (one table row per record).
- Output: `SaveAs(FolderItem)`, `ToMemoryBlock`/`ToString` (e.g. for HTTP, e-mail, a web
  download), `PageCount`; pages as `Picture` for a preview in the program; printing through the
  system's PDF printing where available.
- Options: paper size and orientation, margins, metadata (title, author, subject, keywords),
  **PDF/A-2b** for archiving, language, embedded fonts.
- Errors in the layout or the data raise a `PDFException` with line and message.

**Report designer in the IDE** (new item kind "Report"):

- A page view at real size with rulers, grid and snapping, zoom; drag and drop from a palette:
  text, data field, image (project images or a field), line, rectangle/frame, table (repeated
  rows from a `RowSet` or array, column widths, header row repeated on every page, totals),
  page number / page count, date, barcode and QR code, page break.
- Bands like report tools: report header, page header, detail (repeats per record, flows over
  pages), group header/footer (with group fields), page footer, report footer.
- Inspector: position, size, font, size, style, color, alignment, borders, padding, number and
  date formats (the same patterns as `Format`), conditions (show only if …), anchoring.
- Data fields are named in the report (`Customer.Name`, `Order.Total`); the program passes the
  data under these names. Sample data in the designer for the preview.
- Live preview rendered by Typst in the IDE; "Export PDF" from the designer; the generated
  Typst code can be viewed, and a report can also be written as Typst text by hand.
- Fonts: a set of free fonts shipped with tsbNeoBasic (SIL OFL), project fonts, and the system's
  fonts; all used fonts are embedded in the PDF.

**Status (29.11.2026): steps 1, 2 and 3 done** – reports as project items
(`Report` / `Layout As PDFReport`) with page header/footer, report header/footer and detail
bands over a data source, texts with fields and number formats, lines, rectangles; the
compiler turns them into Typst (`tsbnb_project::report`); the report designer in the IDE
(drag and drop, paper sizes, inspector, text in the PDF's font, preview with Typst and sample
data); groups with header/footer bands, tables with a header repeated on every page, totals
per group, over all records, per page and running (carried over); see
[Reports](docs/framework/pdf.md#reports). Step 4
done 2026-12-20: barcodes and QR codes (`ReportBarcode`), pictures (`ReportImage`), conditions
(`Condition` of elements and bands); Word and Excel files of a report have groups, totals,
pictures and barcodes too (looked at in LibreOffice, not yet in Microsoft Word/Excel). Step 1: `PDFDocument` with Typst text and data (values, Date,
Dictionary, JSONItem, arrays, RowSet), metadata, language, PDF/A-2b, pages as `Picture`,
`PDFException` with the line; see [PDF documents](docs/framework/pdf.md). Objects as data need
property metadata the runtime does not have yet.

**Steps**

1. Runtime: Typst as a library (compiler, layout, PDF and PNG output), fonts, `PDFDocument`
   with Typst text and data, PDF/A; tests with known documents (text extraction, page count,
   fonts embedded, PDF/A check).
2. Report items in the project format, the generator report → Typst, data binding (values,
   Dictionary, JSONItem, objects, RowSet, arrays), bands, groups, tables over several pages.
3. Designer: page view, palette, drag and drop, inspector, preview, export, sample data.
4. Barcodes and QR codes (built-in, no network packages), images, conditions, totals.
5. Web: PDF as a download / inline in the browser; mobile: share/print sheet; documentation and
   validation entries.

## 4. AVR (ATmega, ATtiny, tinyAVR, megaAVR 0, AVR Dx/Ex)

Firmware for 8-bit AVR chips, built from the IDE and the command line: the program becomes one
`.hex` file. Request 28.11.2026, extended 03.12.2026 (all current ATmega and ATtiny chips).
Decisions (03.12.2026):

- **All current chips, described by definition files** (`devices/avr/<chip>.mcu`, one text
  file per chip), **generated** from Microchip's device family packs (ATDF; Apache License 2.0,
  so the generated files are allowed with the notice) by `tools/mcu-gen`: new chips need no
  compiler change, only the generator run again.
- **No GPL tools, neither in the package nor as a requirement:** the bundled zig (MIT) with
  LLVM's AVR back end (Apache 2.0 with LLVM exception) compiles the generated C and links with
  lld. Startup code, interrupt vectors and the helper routines libgcc would bring
  (`__mulsi3`, `__udivmodsi4`, …) come from tsbNeoBasic's own runtime, generated from the
  definition files; no avr-gcc, avr-libc or binutils. The Intel HEX file is written by
  tsbNeoBasic. Simulator: tsbNeoBasic's own (`tsbnb_mcusim`).
- **Own small runtime in C** (`runtime/tsbnb_mcu`) and a **language subset** the compiler
  checks (errors at compile time naming the chip and the feature, see validation C-38): the
  Rust runtime does not fit into 2 KB of RAM.
- **Registers first:** registers and their fields by their data-sheet names are names of the
  language, `Interrupt Sub` on a vector; the hardware classes (`GPIOPin`, `PWMOutput`,
  `AnalogInput`, `UART`, `I2CBus`, `SPIDevice`, `EmbeddedSettings`, `EmbeddedSystem`, `Timer`,
  `Delay`/`DelayMicroseconds`) are optional helpers. The runtime takes Timer0 and the UART only
  when the program uses them.

**Status (05.12.2026): usable** (since 0.30.0, corrections in 0.33.0): 285 definition files,
a small program runs on 270 chips (235 in released versions) in the simulator; hardware classes, registers and interrupt
routines; IDE: chip picker in the build settings, build and run in the simulator, flash/RAM
use. Docs: [docs/avr](docs/avr/README.md). Tests: `cargo test -p tsbneobasic --test mcu`
(`tests/mcu`).

**Open**

1. **Flashing from the IDE and the command line** with own implementations of the documented
   protocols: Arduino bootloader (STK500v1/v2, AVR109), UPDI over a USB serial adapter, ISP
   through a programmer (USBasp, AVRISP mkII, Arduino as ISP); clock and fuses from the IDE.
   Until then avrdude (installed by the user, not shipped).
2. Chips with 4 KB of flash or less: **done 2026-12-20, released in 27.1.0** (a small program runs on 270 of
   285 chips; programs of every AVR and SAM chip got smaller, a blinking LED 4 instead of 7.5 KB).
   Still refused: the reduced core (ATtiny4/5/9/10/20/40/102/104) and ATtiny11/12/15.
3. Events of the hardware classes: **done 2026-12-20 for pins (`GPIOPin.Edge`, `Changed`) and `Timer`,
   released in 27.1.0**, also on SAM (not yet on a board). Open: an event for serial receive (`Serial` has no
   instance to handle it in; `Serial.Available` in a `Timer` does the job).
4. `Input` on chips without a UART: **done 2026-12-20, released in 27.1.0** (setting `SerialRxPin`). Still
   open: `Print` ends lines with LF only.
5. Tests on real boards (ATmega328P/2560, ATtiny85, tinyAVR 1-series, AVR DA) by the user.

## 5. PIC (PIC10/12/16/18)

Firmware for 8-bit PIC chips, built from the IDE and the command line: the program becomes one
`.hex` file. Request 03.12.2026: all current 8-bit PIC chips, including the baseline
PIC10/PIC12/PIC16F5x. Decisions (03.12.2026):

- **All current chips, described by definition files** (`devices/pic/<chip>.mcu`), generated
  by `tools/mcu-gen` from Microchip's device family packs (EDC `.PIC` files; Apache License
  2.0).
- **No GPL tools:** no LLVM back end exists for PIC, and SDCC/gputils are GPL, so tsbNeoBasic
  generates PIC machine code itself: own code generator, assembler and HEX writer for the
  baseline (12-bit), midrange/enhanced midrange (14-bit) and PIC18 (16-bit) instruction sets
  (`tsbnb_pic`), own simulator (`tsbnb_mcusim`).
- **Static memory model:** no heap and no data stack – every `New` gets fixed memory, frames
  are overlaid, no recursion; the call depth is limited by the hardware stack (on baseline
  chips methods are copied into their callers). `Integer` is 16 bits (32 with
  `IntegerBits = 32`). The compiler names every feature that is not available (validation
  C-39).
- **Registers first** as on AVR: registers and fields by data-sheet name, one `Interrupt Sub`
  (PIC18: high priority); hardware classes as optional helpers.

**Status (05.12.2026): usable** (since 0.30.0): a small program runs on 566 of 590 PIC10/12/16
chips (the rest have 16–36 bytes of RAM or 256 words of flash) and on all 517 PIC18 chips in
the simulator; hardware classes complete on 426 PIC16/18 chips; fixed-size arrays; IDE: chip
picker, build and run in the simulator. Docs: [docs/pic](docs/pic/README.md). Tests:
`cargo test -p tsbneobasic --test pic` (`tests/pic`).

**Open**

1. **Flashing from the IDE and the command line** (ICSP through a programmer, protocol and
   hardware to be chosen). Until then MPLAB IPE / `ipecmd` (free from Microchip, not shipped).
2. Not available yet: `Single`/`Double`, exceptions, `Input`, `Split`/`Join`/`Format`, arrays that grow,
   destructors. Index checks on arrays: **done 2026-12-21, released in 27.1.0** (an index outside ends the program
   with the report of an OutOfBoundsException). Strings at run time, comparisons and string functions:
   **done 2026-12-23, released in 27.1.0** (fixed buffers, setting `StringBytes`; not on baseline chips; see
   [the language on PIC chips](docs/pic/language.md#strings-and-print)).
3. Hardware gaps: EEPROM on the PIC18 Q10 (NVM with SECRD/SECWR); pin select data missing in
   the packs for PIC16F1614–1619, PIC16F1764–1779 and PIC18 J94/J99 (I2C/SPI do nothing there);
   `GPIOPin.ModeOpenDrain` leaves the pin an input; `PWMOutput` below about clock/16384
   (50 Hz servos) and silently nothing on a pin without PWM; low-priority interrupts on PIC18.
4. Events of the hardware classes raised from interrupts.
5. Tests on real chips by the user (the register sequences of the newer PIC18 modules are
   checked only in the simulator).
6. Later: **16-bit PIC24 / dsPIC** (note of 03.12.2026: first the 8-bit chips).

## 6. Debugger in the IDE and in the language

A debug mode as good IDEs have it: run a program from the IDE, stop it at breakpoints, step
through the code and watch the variables. Request (30.11.2026). The language gets the matching
parts, so debugging works the same in the IDE and from code.

In the IDE:

- **Debug run** (F5) next to the normal run; the program is built as a debug build and started
  under the IDE's control. Toolbar and menu: *Continue*, *Pause*, *Stop*, *Step over*,
  *Step into*, *Step out*, *Run to cursor*.
- **Breakpoints** in the code editor gutter (click or F9), kept with the project; enabled and
  disabled; **conditional breakpoints** (an expression, e.g. `count > 100`) and hit counts;
  a list of all breakpoints.
- **Stop on exceptions**: on every exception, or only on unhandled ones (default); the editor
  shows the line and the exception with its message and stack.
- When stopped: the current line is marked, the **call stack** is shown (methods with file and
  line, click to go there), and the **variables** of the selected frame: parameters, locals,
  `Self` with its properties, module and `App` properties. Objects, arrays, `Dictionary`,
  `Variant`, `JSONItem`, `MemoryBlock` and structures can be opened level by level; strings
  show their encoding; Nil is shown as Nil.
- **Watch expressions**: any expression, evaluated in the selected frame whenever the program
  stops; values that changed since the last stop are highlighted. Tooltips show the value of
  the variable under the mouse.
- Changing a variable's value while stopped (simple types and strings).
- Program output (`Print`, `System.DebugLog`) in a pane of the IDE.
- Debugging **web programs** (the server, all sessions; `Session` shows which session the
  stopped code runs in), **desktop** and **console** programs; later **remote debugging** of a
  program running on another computer (e.g. a Raspberry Pi) or on an Android device, over the
  network.

In the language:

- `Break` stops the program in the debugger (today it is accepted and does nothing); in a
  release build and outside the debugger it does nothing.
- `#If DebugBuild` and `System.DebugLog` as today; `DebugLog` output goes to the IDE while
  debugging.
- Exception handling stays unchanged by the debugger: stopping on an exception does not
  change whether and where it is caught.

Approach (to be decided in detail):

- **Instrumentation by the compiler** rather than an external debugger (gdb/lldb): in a debug
  build every statement calls a small hook in the runtime (one check of a flag when no
  debugger is attached), and every method describes its variables (name, type, location) to
  the runtime. This works the same on all targets and both code generators (Cranelift and C,
  so also 32-bit ARM), needs nothing installed, and lets the runtime show framework values
  (strings, objects, arrays) correctly. Release builds contain none of it.
- The program and the IDE talk over a local socket (later the network for remote debugging);
  a stopped program keeps its other threads stopped as well; timers and sockets do not fire
  while it is stopped.
- Expressions for watches and conditions are evaluated by the runtime with the compiler's
  type information (no recompile while stopped).

Order:

1. Debug hook and variable descriptions in both code generators; stop/continue/step; the
   connection between program and IDE; breakpoints and the current line in the editor.
2. Call stack and variables (all framework types, level by level), stop on exceptions,
   `Break`.
3. Watch expressions, conditional breakpoints, changing values, tooltips.
4. Web programs with sessions; remote debugging (Raspberry Pi, Android).
5. Documentation (`docs/ide.md`, language reference for `Break`) and validation entries.

## 7. Collected 2026-12-07/08: improvements for IDE, language, runtime, web server

Collected in the evening of 2026-12-07 and the night to 2026-12-08. **Nothing of it is started
yet**; the order below is a proposal (urgency first), to be confirmed before work begins.
Estimates are in sessions.

### Proposed order

| # | Item | Why now | Estimate |
|---|------|---------|----------|
| 1 | Client time for web sessions (7.5) — **done 2026-12-08** (`Session.ClientTime`) | iOS 28 may reload on hash change | 1 session |
| 2 | Web server hardening, quick part (7.5 step 1) — **done 2026-12-08** (A-182, A-183, C-15, C-35) | cheap, closes real gaps | ~1 |
| 3 | IDE project-wide full-text search (7.1) — **done 2026-12-08** (Edit › Find in project, Ctrl+Shift+F; Replace all with project undo; F12 Go to definition) | MUST | 1–2 |
| 4 | Help > About with manufacturer data (7.1) — **done 2026-12-08** (also `--version`, SECURITY.md; G7 closed) | CRA | <1 |
| 5 | Per-program SBOM from what is really linked (7.4) — **done 2026-12-08** (`<program>.cdx.json`; found A-184: Windows programs held the whole runtime, A-185: libraries without gc) | no more "ballast" vulnerability warnings | 1–2 |
| 6 | `tsbneobasic test`, name-hiding warning, `api --source` (7.6) — **done 2026-12-08** (`test`, `hiding.rs`, `api --source`) | quick wins for daily work | 1–2 together |
| 7 | Secrets in code: obfuscated constants (level 1 only) and compiler warning (7.2) — **done 2026-12-08** (`@Secret`, `secrets.rs`) | "keys in the Bild-Zeitung" | 2–3 |
| 8 | Desktop host for mobile apps, Linux first (7.4) — **done 2026-12-08** (Linux, Windows, macOS, control panel; `host_desktop.rs`; run on a Mac by the user) | porting web programs to mobile | 3–5 |
| 9 | PDF signature (PAdES) (7.6) — **done 2026-12-08** (`PDFSignature`, `pdfsign.rs`) | CRA product: signed declarations | 2–3 |
| 10 | Units of measure as types (7.3) — **done 2026-12-08** (`Double In mg`, `units.rs`, docs/language/units.md) | dosing errors at build time | 3–5 |
| 11 | ZIP class; later DOCX templates (7.6) — **ZIP done 2026-12-08** (`ZIPArchive`, `tsbnb_office/src/ziparc.rs`); **DOCX templates done 2026-12-08** (`DOCXTemplate`, `tsbnb_office/src/docxtpl.rs`, test `tests/lang/89_docxtpl`) | | 1 (+ separately) |
| 12 | Traceability attributes (7.3), optional — **done 2026-12-08** (`@Requirement`, `@Risk`, `tsbneobasic trace`) | IEC 62304 / CRA matrix | 2 |
| 13 | Web server hardening for access systems / KRITIS (7.5 steps 2–4) — **done 2026-12-08 except the parts named in 7.5** (mTLS, cert reload, health/watchdog, `--user`, `--securitylog`, `LoginThrottle`, `SecurityLog`, fuzzer; A-186, A-187) | platform customers | 2–3 + pentest |

### 7.1 IDE

1. **Project-wide full-text search — MUST. Done 2026-12-08:** tab **Find** in the bottom panel
   (`crates/tsbneobasic-ide/src/search.rs`): all lines of all items (code, declarations, notes,
   layouts), unsaved editors instead of the disk, case/whole-word options, the place as
   "Item.Method, line n" / "Item, layout", the hits marked, click jumps (layout → designer),
   at most 2000 listed; tested on a private display. Still open from the list below: find/replace
   in the editor (Ctrl+F), go to definition / references, project-wide replace. Original text: Today the IDE searches only in the help, the
   control palette and the device list. Wanted: search across all items (code, methods,
   properties, events, possibly layouts), result list with item / method / line, a click jumps
   there. To discuss alongside: find/replace in the editor (Ctrl+F), go to definition / find
   references, replace across the project with preview and undo.
2. **Help > About with manufacturer data. Done 2026-12-08:** one text (`tsbnb_project::manufacturer_de!/en!`), build date from `SOURCE_DATE_EPOCH` or the last commit (build.rs of compiler and IDE), shown in Help → About, `tsbneobasic --version`, SECURITY.md, docs/cli.md and docs/ide.md; CRA doc 09 G7 closed. Original text: Today the splash (`main.rs` `splash_screen`) shows
   name, version and notice only. Must show version, **build date** and:
   - Hersteller: tsb Software Thorsten Stüker Büro für Technologieentwicklung
   - Hamelner Straße 1, 32683 Barntrup
   - Telefon +49 5263 938 11 50, E-Mail tsbneo@stueker.org
   - Meldeadresse für Incidents: security@stueker.org
   - Internet: stueker.org, Notfallrufnummer +49 15750 490 585

   CRA-relevant (manufacturer, contact, single point of contact for vulnerabilities). Same data
   in `tsbneobasic --version`, SECURITY.md and docs. The build date must be reproducible
   (`SOURCE_DATE_EPOCH` / commit date, not the wall clock — deterministic builds).
3. ~~Claude path in the settings~~ — dropped: covered by the quick guide (the setting exists
   behind ⚙ in the Claude panel).

### 7.2 Compiler / framework: secrets in code

Decided 2026-12-08: the compiler does **only level 1** – an attribute on constants that stores
them encrypted with a per-build key, decrypts only on use and wipes the buffer afterwards; not
findable with `strings`. In security terms obfuscation (the key is in the binary; a debugger gets
it) – documented honestly as such. Plus a **compiler warning** for string literals that look like
secrets (names like password/apikey/secret/token, high entropy, PEM headers). Docs point to the
proper ways for higher requirements: `Keychain` (exists), configuration outside the binary.

Not compiler work: device binding (on linux-armhf the Pi's serial number), provisioning and
special key chips – done in the application's own code or in own shared libraries.

### 7.3 Language

1. **Units of measure as types — wanted.** `Dim dose As Double In mg`; the compiler rejects
   mg + ml and converts compatible units (mg ↔ g, mg/ml). Removes a whole class of dosing errors
   at build time. **Done 2026-12-08:** `Ty::Qty` in sema (a Double at run time), units in
   `crates/tsbnb_sema/src/units.rs` (SI dimensions + IU, case-sensitive names), `expr In unit`
   to give/read a unit, conversions on assignment/arguments/returns, errors for mixed
   dimensions and for plain numbers meeting quantities; tests `tests/lang/85_units`,
   `crates/tsbneobasic/tests/units.rs`.
2. **Traceability in code — optional.** Attributes like `@Requirement("SRS-12")`,
   `@Risk("R-7")`; the compiler writes a requirement → code → test → risk matrix
   (IEC 62304 / CRA) that feeds the CRA tool. Fits `@Test` (7.6). **Done 2026-12-08:**
   `tsbneobasic trace` (`crates/tsbneobasic/src/trace.rs`): Markdown/CSV/JSON, `--run-tests`
   adds results, `--requirements`/`--risks` lists give coverage findings, `--strict` for release
   scripts; docs/cli.md, test `tests/trace/01_dosing`.

### 7.4 Runtime and mobile

1. **Per-program SBOM — link only what the program uses.** Measured 2026-12-08 (0.24.0,
   linux-x64, `--release`): the linker's `--gc-sections` already works — `tests/lang/01_hello`
   has no Turso/tokio/DB code (11 MB file, 3.4 MB stripped); `tests/web/01_greeter` adds
   rustls/ring (~700 KB), still no DB. The real gap is the SBOM: it lists the whole runtime, so
   customers get warnings about libraries carried as ballast. Plan: CycloneDX SBOM per program
   from what is really linked (linker map file → kept sections per crate object, plus symbols;
   conservative for generics/inlining), written next to the program; ld.lld/zig, ld64
   (`dead_strip` map format) and lld-link need handling. Tests: hello without Turso, DB program
   with Turso; validation docs. Until then VEX statements ("not affected") are possible.
   Splitting the runtime into feature-gated parts is probably unnecessary. Side finding: release
   programs keep symbols/debug info → optional strip or separate debug file.
   **Done 2026-12-08:** `tsbnb_link::sbom` writes `<program>.cdx.json` from the symbol table of
   the linked program (v0 symbols demangled; the instantiating crate of generic code does not
   count), and where there is none (Windows) from the linker inputs with the linker's own rules
   (sections reached from the entry points; COFF keeps non-COMDAT sections) — checked equal to
   the symbol table on Linux. Measured: hello 22 packages, greeter 78, Office/DB 214. Found on the
   way: A-184 (Windows: runtime `-gnu` without function sections + zig `-DEBUG` → lld kept
   everything; now `-gnullvm` + `-s`: hello.exe 51 MB → 3.2 MB) and A-185 (shared libraries
   without `--gc-sections`/`-dead_strip`).
2. **Desktop host for mobile apps** (a "simulator" that is desktop software), to port web programs to
   mobile without the slow Android/iOS simulators; sockets stay the transport until BLE exists.
   `runtime/tsbnb_rt/src/mobile` `ui.rs`/`gfx.rs` are platform-independent; new are
   `host_desktop.rs` (window + GL context, mouse as touch, wheel as scroll, device frame/size
   from the IDE's device list, rotation, light/dark) and `hal_desktop.rs` (simulated sensors,
   location, permissions from a small control panel; camera/photos → file picker). Compiler: run
   mode "mobile project on this desktop"; IDE: Run → desktop. Risk: GL ES on the desktop — Linux
   fine via EGL/Mesa; macOS has no GLES (ANGLE or desktop GL with shader adaptation). Order:
   **Linux, then macOS, Windows last**; where unsupported the IDE does not show the option.
   Final tests on real devices remain necessary.
   **Linux done 2026-12-08:** `host_linux.rs` (X11 window – also under XWayland –, EGL/GLES
   from Mesa, mouse as finger, wheel scrolls, Escape = back, Ctrl+R rotate, Ctrl+D dark;
   `TSBNB_MOBILE_DEVICE` size), `hal_desktop.rs` (permissions granted, no sensors/location/
   camera, clipboard in the app); `tsbneobasic run` on a mobile project, `--target linux-x64`;
   libX11/libEGL/libGLESv2 linked only for these programs. Test scripts
   (`TSBNB_MOBILE_SCRIPT`: tap by caption/hint/message-box button, type, back, shot) make
   automatic mobile UI tests possible on Linux: `tests/mobile/07_desktop`,
   `tests/mobile_desktop.rs`; IDE device list: "Desktop window" phone/tablet. 
   **Windows, macOS, control panel done 2026-12-08:** shared part `host_desktop.rs` (device,
   input, drawing, scripts); `host_windows.rs` (Win32, WGL OpenGL 3.3 core, GL functions loaded
   by `gl::load`), `host_macos.rs` (AppKit + NSOpenGLContext 3.2 core/Retina, libobjc/AppKit/
   OpenGL.framework by dlopen); shaders `#version 300 es` → `330 core` on the desktop (gfx.rs).
   Control panel (Ctrl+P, script `panel`) in `hal_desktop.rs`: location (places, walk),
   position → accelerometer/gravity/gyro/rotation, light, proximity, steps, permissions,
   sensors, battery, charging, network; test `tests/mobile/08_simulated`. Windows checked under
   Wine (07 and 08 equal to expected, pictures looked at); macOS built and linked for x64 and
   arm64 and run on a Mac by the user (2026-12-08). Open: device frame (decoration only), camera/photos via a
   file picker.

### 7.5 Web server hardening (`runtime/tsbnb_rt/src/web`)

Goal: fit for platforms (access systems, critical infrastructure). Hard requirement: **existing
programs must keep running** (backward compatible).

**The browser's clock first.** For devices without a clock of their own:
1. **Done 2026-12-08:** `client.js` sends the browser's clock (`Date.now()`) and IANA time zone
   with every event, and once more when the page is shown again; the framework exposes
   `Session.ClientTime As DateTime` (carried on by the server's monotonic clock; `Nil` until
   reported — not yet in `Session.Open`), `Session.ClientTimeZone` and the event
   `ClientTimeChanged` (first report, before the page's first event such as `Shown`; again when
   the browser's clock is more than 30 s off). Not with pings: they must not raise events, and
   the event on becoming visible covers a device that slept. The address is never touched.
   Test `tests/web/e2e/clienttime.mjs`, docs `docs/framework/web.md#the-browsers-clock`,
   evidence row in validation 07. `client.js` is served by the program, so the browsers need no update.

**Step 1 — directly fixable (~1 session). Done 2026-12-08:** strict request reading (A-182),
default limits 512 connections / 64 per address (loopback not counted: reverse proxy) / 4096
sessions, admission before a thread is started; CSP with a per-page nonce and `'strict-dynamic'`
— the always part (`object-src 'none'; base-uri 'self'; frame-ancestors 'self'`) enforced, the
script part reported by default and enforced with `TSBNB_WEB_CSP=enforce`; `'unsafe-eval'`
stays because the framework itself runs `Title`, `ShowURL`, `HashTag`, `WebAnimator` … as `js`
ops (a later step could turn those into ops of their own and drop it when the program does
not use `ExecuteJavaScript`); the page reports violations, the server prints them and every
browser test fails on one; pictures `private`; constant-time key comparison; `__Host-` cookie
over HTTPS; COOP, CORP, Permissions-Policy (a program's own `HandleURL` answer may set them).
Session fixation does not apply: every page load gets a new random token and the browser key
alone gives no access. Not done: a maximum session lifetime (idle timeout exists). Original
list:
- reject request smuggling in `read_request` (Transfer-Encoding, duplicate/conflicting
  Content-Length, whitespace before the colon); whitelist the request line (method, path,
  HTTP version);
- safe default limits for connections and sessions plus a per-IP limit (must allow Safari's
  parallel connections, the `/xjapi/wait` long-poll and pings);
- Content-Security-Policy with a per-response nonce (inline script in `page_shell`);
  `'unsafe-eval'` only when the program uses `ExecuteJavaScript` (compiler decides statically);
  `client.js` needs `style-src 'unsafe-inline'`; the map control needs connect-src/img-src from
  configuration; consider report-only first;
- session images cached `max-age=86400` (`mod.rs` ~1488) → `private` / `no-store`; upload key
  compared with `==` (~1454) → constant time; `__Host-` cookie prefix under HTTPS;
- new session ID after login (fixation), idle/max lifetime;
- headers: Permissions-Policy, Cross-Origin-Opener-Policy, Cross-Origin-Resource-Policy; error
  pages without internals, no secrets in logs.

**Step 2 — access systems / KRITIS (~2–3 sessions):** server-side mTLS (client side exists in
`tlsutil.rs`), optional session binding to the client certificate; private key in
TPM/HSM/PKCS#11/keychain instead of a plain file; tamper-evident security log (hash chain);
brute-force lockout helper; certificate reload without restart, own CA / ACME; watchdog and
health check; secure time (NTS where online); signed updates with rollback protection; zeroize
secrets.

**Step 3 — OS level:** drop privileges after bind, Landlock/seccomp, sample hardened systemd
unit.

**Step 4 — evidence and supply chain:** cargo-fuzz for the HTTP parser and events; external
pentest after steps 1 and 2; security.txt and a coordinated disclosure policy (SECURITY.md
exists); cargo-deny / cargo-vet in addition to RustSec.

**Steps 2–4 done 2026-12-08:**
- mTLS on the server (`--clientca`, `--clientcrl`, `--clientauth=optional`; plain HTTP refused
  when required), certificate fields for the program (`Session.ClientCertificate…`,
  `WebRequest`), browser key bound to its certificate (403 otherwise); test `web_mtls`
  (`tests/web/16_mtls`, PKI made by `pki.sh` at test time).
- Certificate, key, client CA and CRL reloaded when changed (`TSBNB_WEB_CERT_CHECK`, 10 s); test
  `web_cert_reload`.
- `/xjapi/health` from the main loop; systemd `Type=notify` and watchdog; hardened unit sample
  in `docs/framework/web.md`; `--user` drops root after bind (setgroups/setgid/setuid); tests
  `web_health_and_systemd`, `web_drop_privileges`.
- `--securitylog` (hash-chained server log, rate-limited per event and address), `SecurityLog`
  and `LoginThrottle` in the framework (`docs/framework/system.md`); tests `87_throttle`,
  `88_seclog`, `web_security`, `web_mtls`. Closes CRA gap G5.
- `fuzz/` (cargo-fuzz target `http_request`) plus the deterministic `mutated_requests` test,
  which found A-187 (one request ended the server). A-186 (`RemoteAddress` in `HandleURL`)
  found on the way.
- security.txt: a program serves it with `HandleURL` (`/.well-known/security.txt`), see web.md.
- Maximum session lifetime `--sessionmaxage` / `TSBNB_WEB_SESSION_MAX_AGE` (default off: kiosk
  iPads stay logged in); test `web_session_max_age`.
- Upload size as app setting `WebMaxUpload` (IDE App properties, `--maxupload`); test
  `web_max_upload`.

**Not done, with the reason:**
- Private key in TPM/HSM/PKCS#11, provisioning, key sources: the user's code (decision
  2026-12-08, see secrets).
- ACME: devices in closed networks have no reachable CA; a program can renew the file, the reload
  picks it up.
- NTS / secure time: a program can take the time from the browser (7.5); NTS needs a
  network that closed installations do not have.
- Signed updates with rollback protection: the update channel belongs to the program's
  manufacturer, not to the runtime.
- Zeroizing secrets in memory: the strings are shared and immutable in the runtime; wiping them
  in place would be undefined behaviour. Open as a design question (a `SecretString` type).
- Landlock/seccomp: Linux-only; the systemd unit's sandboxing covers it on systemd devices.
  Revisit if a customer runs without systemd.
- cargo-deny / cargo-vet: not installed here; RustSec audit stays in `validation-facts.py`.
- External pentest: to be ordered.

### 7.6 Tools and libraries (wishes from a long AI-assisted project, checked against the code)

1. **`tsbneobasic test`** — methods marked `@Test` are built without GUI (`TSBNB_NO_GUI=1`
   exists), run, pass/fail printed, exit code for scripts. 1–2 sessions.
   **Done 2026-12-08:** the glue's `xjMain` runs the tests instead of the app (`Target.tests`);
   console, desktop (headless), web (no server); `tests/unittest`, `tests/unittest.rs`.
   **`Assert` done 2026-12-08:** module `Assert` (`AreEqual`, `AreNotEqual`, `IsTrue`, `IsFalse`,
   `IsNil`, `IsNotNil`, `Fail`; `AssertionFailedException`); a project item named `Assert`
   replaces it (sema `REPLACEABLE`), so ported projects with their own keep working; tests
   `tests/unittest/04_assert`, `05_own_assert`. **IDE done 2026-12-08:** Project › Run tests,
   button **Tests**, Shift+F5; `ok`/`FAIL` lines open the test (`worker::run_tests`).
2. **Warning when a name hides another** (module member hides a module, control hides a module
   …). Today the error appears only at the follow-up site; sema tracks only
   `shadowed_builtins` internally. ≤1 session.
   **Done 2026-12-08** (`hiding.rs`, in `check` and `build`): controls, global module members and
   class members named like a module of the project or the framework; 0 warnings on
   all test projects.
3. **`api --source Class.Method`** — print the body of framework methods
   (`crates/tsbnb_sema/prelude/*.bas`); Rust-backed members show their declare. <1 session.
   **Done 2026-12-08** (`api::report_source`, test `api::tests::source`).
4. **ZIP class** (the `zip` crate is already a dependency). 1 session. **Done 2026-12-08:**
   `ZIPArchive` (read lazily, add/replace/remove, unchanged entries copied raw, `ExtractAll`
   refuses zip-slip names), docs/framework/office.md, test `tests/lang/86_zip`. Reading/replacing in
   `DOCXDocument` (Word templates) separately.
5. **PDF signature Adobe Reader shows (PAdES)** — CMS/PKCS#7 over a byte range, incremental
   update, fits PDF/A. Adobe shows "valid" only for trusted certificates; no AATL certificate
   needed — it is enough that the signature is shown and the reader can be told to trust the
   certificate. 2–3 sessions.
   **Done 2026-12-08:** `PDFSignature` (system.bas) / `runtime/tsbnb_rt/src/pdfsign.rs`: PAdES
   B-B (ETSI.CAdES.detached, SHA-256, signing-certificate-v2), incremental update (original
   bytes kept, PDF/A kept, signing twice works), invisible field; RSA and ECDSA P-256 through
   rustls/ring (no `rsa` crate), keys PKCS#8 (also encrypted)/PKCS#1/SEC1. Checked by Poppler
   `pdfsig` and `openssl cms -verify` (`tests/pdf_sign.rs`). Open: visible signature with an
   appearance, time stamp (B-T), PDFs with xref streams.

**Keep these strengths** (they make AI-assisted work productive): `tsbneobasic api` (real
signatures for the project's kind), `tsbneobasic check` (fast, correct lines), the readable
`.tsbnb` text format incl. layouts, one `###` heading per class in the docs.

### Rejected (do not propose again)

- Flight recorder in the runtime.
- Test mode via cable.
- Loading framework (prelude) classes from a folder in a dev mode: the full compiler rebuild
  stays, it is safer.
- Self-drawn desktop GUI backend: the desktop stays native (effort, accessibility).

## 8. SAM (Microchip ARM Cortex-M) – bare metal

Request 2026-12-09 (tsbSoftware). **Status 2026-12-20: Cortex-M0+ and M4F implemented, released in 27.1.0,
not yet run on a board** (validation C-42). Done: definition files of 154 chips, compiler, runtime
(clock, pins, serial port, ADC, PWM, I2C, SPI, EEPROM in the flash, interrupts by `Interrupt Sub`),
UF2 file and transfer to the UF2 drive, IDE (chip, clock, pins, new project), `docs/sam`,
`tests/sam`, validation 01/02/07.

Open:

- **Board tests (user):** `tests/sam` on the evaluation boards, see `tests/sam/README.md`; the results go
  into validation 07. Until then every hardware function counts as unproven.
- **Flashing with SAM-BA** and SWD/CMSIS-DAP: not started. It writes the flash by commands that can only
  be tried on a board.
- **Cortex-M7** (SAM E70, S70, V70, V71): not started.
- Serial monitor for SAM boards in the IDE and on the command line (`monitor`, `flash --monitor`):
  **done 2026-12-20**, released in 27.1.0; tried with a pseudo terminal, not with a board yet.
- Mathematical functions (`Sqrt`, `Sin`, `Abs`, `Round`, `^`, `Rnd` …): **done 2026-12-20** for AVR and SAM
  (own code, `runtime/mcu/xmcu_math.c`, test `tests/mcu/16_maths`), released in 27.1.0.

**Why:** class C functions run only bare metal
(the Linux GUI unit is never the functional unit); besides ATmega/ATtiny the SAM chips are
wanted as a bare-metal target. Same model as AVR (section 4): one `.hex`/`.bin`/`.uf2` per
program, registers first, hardware classes as optional helpers, no GPL tools.

**Planned approach:**

- **Chips:**
  - First Cortex-M0+: SAM D21/D20/D10/D11, SAM L21/L22 (low power), SAM C20/C21.
  - Then Cortex-M4F: SAM D51, SAM E51/E53/E54.
  - Later Cortex-M7: SAM E70/S70/V70/V71.
  - Definition files generated by `tools/mcu_gen.py` from Microchip's SAM device family
    packs (ATDF, Apache 2.0), as for AVR and PIC.
- **Compiler:**
  - The generated C is compiled by the bundled zig/LLVM (thumbv6m, thumbv7em with/without
    FPU) and linked with lld.
  - The startup code, vector table and linker script are generated per chip.
  - Soft-float helpers come from the own runtime: no newlib, no arm-none-eabi-gcc.
- **Runtime:** a port of `runtime/mcu` (`xmcu_*`) to SAM:
  - clocks (GCLK/OSCCTRL/MCLK, different between D21, D5x/E5x and L2x);
  - SysTick instead of Timer0 for `Delay`/`Timer`;
  - GPIO over PORT;
  - UART/I2C/SPI over SERCOM, PWM over TC/TCC, ADC, NVM/SmartEEPROM for
    `EmbeddedSettings`.
  - More RAM than AVR (32–384 KB), so the language subset can be wider: check C-38 again for
    SAM, a new C- row in validation 02.
- **No simulator** (decision tsbSoftware 2026-12-09: a simulator gives little meaning, as
  already seen with the ATmega). SAM is evaluated correctly on Microchip evaluation boards
  instead. Test projects `tests/sam/*` are built here (build and size checks). They are run
  on the boards with a fixed list of expected outputs (serial log), and the board results
  are recorded as evidence in validation 07.
- **Flashing:** UF2 (copy to the bootloader drive, as for Arduino Zero/MKR and Adafruit boards)
  and SAM-BA over USB serial first. SWD through a CMSIS-DAP probe later (own implementation).
- **IDE, docs and validation:**
  - IDE: the chip picker gets the SAM families (build, flash, serial monitor, flash/RAM
    use).
  - Docs: `docs/sam/` self-contained like `docs/avr`.
  - Validation: 01/02/07 (de+en), SBOM unchanged (no new third-party code).

**Effort (estimate, working days):**

| Part | Days |
|---|---|
| Definition files from the SAM packs (generator) | 1–2 |
| Compiler/linker: thumb targets, startup, vectors, linker script, float | 1–2 |
| Runtime core: clocks, SysTick, GPIO, UART | 2–3 |
| Hardware classes: PWM, ADC, I2C, SPI, settings in NVM | 3–4 |
| Evaluation on the boards: test projects with expected outputs, test plan per board | 2–3 |
| IDE, docs, tests, validation | 2–3 |
| Flashing UF2 + SAM-BA | 1 |
| **Total** | **12–18** |

M0+ alone (D21/L21/C21) without M4F/M7 is about 8–11 days. Evaluation boards (e.g. SAM D21
Xplained Pro, SAM L21 Xplained Pro, SAM C21 Xplained Pro, SAM E54 Xplained Pro, SAM V71
Xplained Ultra): the user runs the tests on them; I prepare the test projects and the test
plan, without waiting for the board results.

## 9. Guiding goal: fast with AI, readable for people, easy to learn (2026-12-19)

**Goal.** tsbNeoBasic is a language that works fast together with AI. The code it produces is
readable and reviewable by people, and the language is easy to learn. It is meant also for
people with little access to programming, for whom Java, Rust, C or C# are much harder. In
those languages much of the thinking goes into the language itself (ownership, async runtimes,
build systems); here it goes into the problem.

**Evidence (2026-12-19).** `phoneAndroid`/`tsbAndroidPhone` was built in one night with Claude:
audio, D-Bus, Bluetooth telephony and a desktop app, 120 tests, rpm/deb packages and a CRA
SBOM. The same app had been tried in Rust (not finished after a day) and with Xojo 2026 plus
Claude (failed). What made it fast:
- a CLI compiler with fast build/run/check cycles;
- text projects;
- precise docs that also say what does *not* work;
- `Declare` straight into C libraries;
- tests without a GUI.

The time saved is meant to go into security updates and maintenance.

**Principles for every change:**
1. Code a reviewer can read without knowing the toolchain: no hidden magic, no clever syntax.
2. The compiler finds mistakes early and says *what to do* (a fix suggestion in the message).
3. Everything can be driven from the command line: build, run, check, test, api, SBOM.
4. The docs state limits plainly, so neither people nor AI guess.
5. A slim prelude; features come as **Adds**.

### 9.1 Adds: versioned source libraries instead of a growing prelude

An *Add* is a folder of `.tsbnb` source that is placed in (or linked into) a project:
`tsbMultimedia`, `tsbDBus` and `tsbTelephony` in `phoneAndroid/lib` are the first examples. The
prelude stays small; each Add can be maintained, tested and updated on its own.

1. **Manifest per Add** (`add.toml` or a section in a `.tsbnbadd` file):
   - name and version;
   - licence, supplier and repository;
   - the Adds it needs, with versions;
   - the system libraries its `Declare`s load;
   - its test project.

   `tsbneobasic check` reports a missing or inconsistent manifest.
2. **`tsbneobasic adds`**:
   - `list` shows the Adds of a project with their versions;
   - `outdated` compares them with a source (folder or git);
   - `update <name>` replaces an Add and runs its tests;
   - `new <name>` creates the folder, manifest and test project.
3. **Tests travel with the Add** (`tests/` in the Add, run by `tsbneobasic test`, done in 7.6). A change
   to an Add must pass its tests. This is also what lets an AI change it safely.
4. **Slimming the prelude.** Go through the prelude for parts that only some programs need
   (e.g. office formats, special network protocols) and move them out as Adds, with the same
   API. Criteria: used by few project kinds, large, or with an own update rhythm (security).
   Each move needs a migration note and a compiler hint (`X is now the Add Y`).
5. **Security updates per Add.** A vulnerability in an Add names the Add and version. The SBOM
   (9.2) shows which programs contain it. Updating it means: `adds update`, tests, rebuild, and
   a new SBOM.

### 9.2 SBOM for the Cyber Resilience Act straight from the compiler

Today the compiler writes CycloneDX **1.5** without serial number, timestamp, supplier, the
program's version and licence, or SHA-512 hashes. `phoneAndroid/packaging/make-sbom.py` adds all
of that, and its result is valid CycloneDX 1.6 after BSI TR-03183-2; it shows the target
format. The compiler should write it directly (the per-program SBOM of 7.4 item 1 exists since
2026-12-08; this completes its fields; see also the Open entry "Generated SBOM without dependency
graph and manufacturer" for the framework's own SBOM):

- CycloneDX **1.6**, `serialNumber`, `timestamp`, manufacturer/supplier (project settings),
  the program's version, licence (SPDX) and SHA-512 of the executable;
- every Add from its manifest (9.1), with version, licence and SHA-512 over its sources;
- crates with SHA-512 of their `.crate` archives, authors and repository; the runtime's own
  crates (`tsbnb_*`) and patched copies (`third_party/docx-rs`, with `pedigree`) marked as such;
- the system libraries named in `Declare ... Lib "…"` as `scope: required` components (not
  shipped), so dynamic dependencies are visible;
- `--sbom-format spdx` (SPDX 2.3) as an alternative, since both formats are accepted;
- a validation test against the official CycloneDX schema.

Also needed: a **licence file for tsbNeoBasic and its runtime**. Every program contains the
runtime, and its SBOM must name the licence; today `tsbAndroidPhone` carries a placeholder.

### 9.3 Diagnostics that teach

1. **Name hiding, the remaining cases** – **done 2026-12-23** (`hiding.rs`): a parameter or local that hides
   a member of its class or module.
2. **A comparison of an expression with itself** – **done 2026-12-23** (`x <> x`, the usual test for
   "not a number", is not reported).
3. **Every error message gets one line "what to do"**, written for beginners. For example:
   - "`val` is a local variable here and hides `Val`: rename it";
   - "comments are not allowed between `Computed` and `Get`: move it above".
4. **`--json` diagnostics** (file, line, column, code, message, fix suggestion) for the IDE
   and for AI tools.

### 9.4 Easy to learn

1. A **beginner path** in the docs: from "Hello" to a small desktop app in short steps, each
   with a runnable example project in `examples/learn/`. It must not need any knowledge of
   other languages.
2. **One way to do a thing** in examples and docs: where API 1 compatibility gives several
   spellings, the docs teach one.
3. **Readable by non-programmers:** an Add's public API (`api --add <name>`) prints as a short
   reference that a reviewer can check against the code.
4. Measure it: let someone without programming experience build a small app with the beginner
   path (and once with an AI), and note where they get stuck. That list becomes the next
   doc and diagnostic tasks.

## Open

- **Outdated statements in the validation documents (open; found 2026-12-25 while writing
  docs/iso62304).** *What:* `docs/validation/de/README.md` names version 0.22.1; `docs/validation/de/07` names 38 golden
  programs / 76 runs (now 95, each with both code generators), says there is no coverage measurement (it exists:
  `generated/coverage.md`) and cites `tests/lang/72_database_api1` for A-97, which no longer exists. *Proof:* read and
  compared with the files of 27.1.0; the English validation pages were not compared. *When:* on reading. *Why:* the
  texts were not updated with later versions. *Who:* customers and auditors who use the validation documents; the
  evidence for A-97 cannot be followed. *Risk:* low (L 3 × I 1 = 3): no effect on programs. *Release:* not needed.
  *Proposal:* correct de and en together, name the current test for A-97 or mark it as gone.

- **`AddHandler object.Event, WeakAddressOf Method` keeps the target object alive (B-34, open; found 2026-12-24 while
  writing the Add tsbMQTT).** *What:* the object whose method is attached is never freed as long as the object that
  raises the event exists, although `WeakAddressOf` promises not to keep it alive (`docs/language/delegates-events.md`);
  if the target owns the other object (its own `Timer` or socket), neither is freed and the destructor never runs.
  *When:* every `AddHandler` with `WeakAddressOf`. *Proof:* small program, 27.1.0, Linux x64: a class with a `Timer` or
  an `SSLSocket` attached this way is not destroyed after `x = Nil`, also not with the timer switched off, and
  `Runtime.CollectCycles` returns 0; without a handler, with a plain `WeakAddressOf` delegate, or after `RemoveHandler`
  it is destroyed. Other platforms not checked. *Why:* not examined; suspected: `AddHandler` stores the target as a
  strong reference. *Who:* programs that create and drop such objects repeatedly (long-running servers most): memory
  grows, timers and connections go on. *Risk:* low (L 2 × I 2 = 4): no wrong data, no memory error. *Release:* not
  needed at once (decision of the user). *Way round:* `RemoveHandler`, or a small subclass with a `WeakRef` to the
  owner (as `TsbMqttSocket` and `TsbMqttTimer` do). *Proposal:* let `AddHandler` keep the weak reference of the
  delegate; test: the program above.

- **C compiler of the package fails when the path of the home folder contains a colon (B-33, open; found 2026-12-24 in
  the package test of 27.1.0).** *What:* builds that need the C compiler (`--backend c`, ARM 32-bit, programs with an
  icon) end with `error: FileNotFound`. *When:* Linux, the folder of zig's cache (`$HOME/.cache/zig`) has a `:` in its
  path. *Proof:* the bundled zig 0.16.0 alone, the same file: home folder `fresh1` works, `fresh:2` fails. *Why:*
  suspected, not proven: zig reads the list of the files it depends on, where `:` separates. *Who:* only computers with
  such a home folder (unusual on Linux; a normal or an empty new home folder works); output and project folders may
  contain a colon. *Risk:* low (L 1 × I 2 = 2): the build stops with an error, no wrong program. *Release:* not needed.
  *Proposal:* place zig's cache in a folder without a colon, or say so in the error message.

- **Findings of 2026-12-22 from the invoicing program tsFaxTura – fixed 2026-12-23, released in 27.1.0:** `<> Nil` with an empty `Date` raised a NilObjectException (A-211); Tab stop on
  the surface of a ContainerControl, Linux (A-212); Return/Escape did not press the `Default`/`Cancel`
  button, Linux (A-213). Windows and macOS were not checked for A-212 and A-213.

- **`TabIndex` and `TabStop` had no effect – fixed 2026-12-23 (A-214), released in 27.1.0** (decision of the user: before
  the release). Tested on Linux and on Windows (Wine). **Still to do: Tab, Shift+Tab, `TabIndex` and `TabStop` on
  a Mac** (compiled only). For the release notes: values that are set now take effect, and on Windows the order
  changes also without them (it ran backwards). The suspected Tab stop on the empty surface of a window was
  tried and does not exist.

- **Return pressed a hidden `Default` button on Windows (A-218) and `AcceptTabs` had no effect (A-219) – fixed
  2026-12-23, released in 27.1.0** (order of the user). For the release notes: without `AcceptTabs = True`, Tab in a `TextArea`
  now moves on under Linux and macOS too.

- **`Super.Name` in a computed property that overrides one of the superclass called itself without end (A-223,
  formerly B-25), and `DrawInto` straight after a page change left out controls on Linux (A-224, formerly B-26) –
  fixed 2026-12-24, released in 27.1.0** (decision of the user: before the release).

- **Findings of the error search in the night to 2026-12-24 (B-27 to B-32) – fixed 2026-12-24, released in 27.1.0** (decision of
  the user: before the release): damaged XML no longer ends the program (A-225), long whole numbers are read and formatted
  exactly (A-226), `Mid` over long texts is quick (A-227), `Thread.Stop` ends a sleeping thread (A-228), unsigned types
  (A-229), text that is no date is refused and bytes that are no picture give `Nil` (A-230). Changed behaviour: a program
  that assigns unreadable text to `SQLDate`/`SQLDateTime` gets an `UnsupportedFormatException`, `DateValue` of such a
  column is `Nil`. *Documentation:* the properties of `MoviePlayer` are described once.

- **`Str` of a `Single`/`Double` on AVR and SAM showed a wrong last digit – fixed 2026-12-20 (A-202),
  released in 27.1.0** (decision of the user).

- **Asynchronous `Shell` raised `Completed` before all output had arrived – fixed 2026-12-20 (A-201),
  released in 27.1.0** (decision of the user).

- **Finding of 2026-12-25 (while checking tsbDBsqlite for mobile apps): `SpecialFolder` gave mobile apps the
  folders of Linux – fixed 2026-12-26 (A-231), released in 27.1.1** (decision of the user). On Android `ApplicationData`,
  `Preferences`, `Documents` and `InternetCache` could not be written (shown in the emulator with 27.1.0), on iOS
  `ApplicationData`. Now the app's own folders, see [Files](docs/framework/files.md#specialfolder).
  Still to be checked: `tests/mobile/07_folders` on real devices.
- **Tests on mobile systems, found with A-231 – open:** the mobile test programs covered the user interface and hardware only;
  there is no record of the language tests (`tests/lang`) on mobile systems, and `tsbneobasic coverage` does not say on which
  system an entry was tested. *Risk:* errors that exist only on a phone stay unseen. *Proposal:* an app that runs the
  suitable language tests on phones and compares with `expected.txt`; coverage per platform.

- **Test of the PDF signatures failed now and then – fixed 2026-12-26 (test only, the product was right).** `pdf_sign.rs` removed
  all zeros at the end of the signature as filling, also a zero byte that belongs to it. *Proof:* 4000 signatures, all valid
  with their true length; 4 ended with a zero byte and failed only after the test's cut. The length now comes from the DER header.

- **Finding of 2026-12-20 (while making AVR programs smaller): AVR firmware with more than 4 KB of text
  constants does not start – fixed 2026-12-20 (A-205), released in 27.1.0.**
  *What:* the chip jumps to a wrong address right after the reset. *Proof:* a program with 60 `Print`
  lines of 93 characters on the ATmega328P in the simulator: "jump outside the flash" after the start.
  *When:* chips with more than 8 KB of flash, constants (texts, class data) of together more than about
  4 KB. *Why:* the start code jumps with `rjmp xmcu_start` (`startup`, `crates/tsbnb_link/src/mcu.rs`)
  over the constants, which lie between (`linker_script`); `rjmp` reaches 4 KB, the linker cuts the
  distance off without a message. *Who:* AVR firmware with many texts, since the start code exists
  (2026-12-03, released versions affected); not SAM, PIC, ESP32. *Workaround:* shorter texts. *Risk
  (09 method):* L 2 × I 3 = 6 **medium** (firmware dead, seen at the first run). *Release:* needed.
  *Proposal:* `jmp` on these chips.

- **Finding of 2026-12-20 (while testing A-207): the simulator counts the clock of the newer AVR chips twice –
  fixed 2026-12-21 (A-208), released in 27.1.0.** A request whose flag the routine has cleared is dropped (TCB0, TCA).

- **Finding of 2026-12-20: 74 older AVR chips have no analog inputs and no PWM by pin – fixed 2026-12-21
  (A-209), released in 27.1.0.** `devices/avr-pins.txt` (hand-written, from the data sheets) gives the pins of 76
  chips, also for pin interrupts. Left: ATmega16HVB/32HVB (the data sheet summaries contradict each other on
  port B; the full data sheet could not be fetched), PWM on ATtiny26, 828 (special timers) and ATmega406.

- **Finding of 2026-12-21 (while testing PIC index checks): arrays on the PIC16F59 give wrong values in the
  simulator – fixed 2026-12-22 (A-210), released in 27.1.0.**
  *What:* on the PIC16F59 `Dim a() As Integer = Array(1, 2, 3, 4)`, passed to a function that adds the
  elements, gave -32742 instead of 16, `a(k + 1)` with k = -1 gave -1 instead of 1.
  *Why:* the PIC simulator (`crates/tsbnb_mcusim/src/pic.rs`) took only FSR bits 6:5 as the bank and cut
  indirect addresses to 7 bits; the PIC16F59 has eight banks (bits 7:5), so banks 4 to 7 lay on banks 0 to 3.
  Found with a write trace: the generated code is right, the firmware on a real chip is not affected.
  *Who:* simulator runs of programs for the PIC16F59 whose variables reach bank 4. Since 0.30.0.
  *Risk (09 method):* L 2 × I 3 = 6 **medium**. *Release:* with the next one.
  *Test:* `tests/pic/18_index` also on PIC16F59.

- **Finding of 2026-12-20: the clock of ATtiny261/461/861 (also A) is coarse – fixed 2026-12-20
  (A-207), released in 27.1.0.**
  *What:* `MicrosecondsCount` and `Delay` move in steps of one Timer0 overflow (about 2 ms at 8 MHz,
  16 ms at 1 MHz); in the simulator `Delay` never ends on the ATtiny861. *Proof:* simulator; the coarse
  steps are read from the code. *Why:* the counter is called `TCNT0L` there, the build looks for
  `TCNT0` (`mcu.rs`). *Risk:* L 2 × I 2 = 4 **medium**. *Release:* with the next one. *Proposal:* take
  `TCNT0L` too, in the build and in the simulator.

- **Finding of 2026-12-20 (while testing A-202): `Val` on AVR (and SAM) is often off by the last bit –
  fixed 2026-12-20 (A-206), released in 27.1.0.**
  *What:* `Str(Val("0.94"))` gives "0.9400001", `Str(Val("8.11"))` "8.110001". *Proof:* the same C code
  on the computer: of the 100,000 hundredths up to 999.99, 23 % give a neighbour of the right value,
  2.4 % also another text. *When:* `Val` of text with decimals (also long or with an exponent), no
  precondition; whole numbers up to 16777216 are right. *Why:* `xmcu_parse_float`
  (`runtime/mcu/xmcu_num.c`) adds digit times 0.1, 0.01 …, each rounded to 24 bits. *Who:* AVR
  firmware since 0.30.0 that reads numbers with decimals from text; SAM; not PIC, ESP32
  or the other platforms. *Workaround:* send whole numbers (hundredths). *Risk (09 method):*
  L 3 × I 1 = 3 **low** (relative deviation about 10⁻⁷, far below any sensor). *Release:* with the next
  one. *Proposal:* collect the digits as a whole number and scale once, exactly.

- **Windows `Shell` broke quoted arguments – fixed 2026-12-20 (A-199), released in 27.1.0**, decision of
  the user. `cmd /S /C` gets the command as it is. Checked under Wine (`tests/lang/95_unicode_args`),
  **not yet on real Windows**.

- **Finding of 2026-12-20 (while checking A-199): `FolderItem.ShellPath` on Windows was not
  usable for paths with spaces – fixed 2026-12-20 (A-200), released in 27.1.0** (decision of the user);
  checked under Wine, **not yet on real Windows**.
  *What:* `sh.Execute(f.ShellPath + " x")` fails for `C:\Program Files\a.exe` ("command not
  found"); docs/framework/files.md promises escaped special characters without naming Windows.
  *Proof:* seen under Wine. *Why:* `xrt_fs_shellpath` (`runtime/tsbnb_rt/src/sys.rs`) returns the
  native path unchanged on Windows (`cmd` has no escape character for spaces). *Who:* Windows
  programs that pass `ShellPath` to `Shell`; workaround: `"""" + f.NativePath + """"` (works since
  A-199). *Risk (09 method):* L 3 × I 2 = 6 **medium**. *Release:* needed. *Solution:*
  quotes around paths with special characters, and the opposite in `PathTypeShell`.

- **Finding of 2026-12-11 (review of `tsbDBsqlite` 1.0.0 and `tsbPostgres` 1.0.0): framework
  functions read a `RowSet` through internals that a subclass does not have** (`For Each`,
  `WriteRowSet`, `AddTable`, `AddRows`, report data; the program ended without a message).
  **Fixed 2026-12-11** (decision tsbSoftware: "alles durch"): read through `RowCount`,
  `ColumnCount`, `ColumnAt`, `MoveToFirstRow`/`MoveToNextRow`. Anomaly A-188 (high), evidence
  in 07; tests `tests/lang/06_db_net`, `42`, `44`, `63`, `64`, `65`, `89`. *Release:* needed.

- **Findings of 2026-12-11 (PostgreSQL connector `tsbPostgres`, 0.43.0, Linux x64) – to be
  fixed** (decision tsbSoftware 2026-12-11: "these errors must go"; to be done in a separate
  session). Details, proof and reproduction in `frameworkfehler.md` no. 4–11. Rating per 09
  section 2:
  - no. 4 `PostgreSQLDatabase` stores a `MemoryBlock` parameter as the text "MemoryBlock"
    (silent wrong data): L 3 × I 3 = 9 **high** – **gone 2026-12-11** with the built-in driver
    (C-41); tsbPostgres stores the bytes.
  - no. 5 `SSLSocket.SSLConnected` is True after `Secure = True` on a connected socket although
    no TLS handshake ran (plaintext): L 2 × I 3 = 6 medium.
  - no. 6 `SSLSocket` without ALPN (no direct TLS to PostgreSQL 17+): L 2 × I 2 = 4 medium.
  - no. 7–9 `PostgreSQLDatabase.AddRow`/`InsertRecord`, `SaveRow`, `TableSchema`/`FieldSchema`
    fail or return Nil: each L 3 × I 2 = 6 medium – **gone 2026-12-11** with the built-in
    driver (C-41).
  - no. 10 `tsbneobasic api` does not list global functions: L 2 × I 1 = 2 low. **Fixed
    2026-12-20** (A-197).
  - no. 11 Windows: command-line arguments arrive in the ANSI code page, not as UTF-8 (`ä€` →
    bytes `E4 80`; proven under Wine, real Windows not yet checked): L 3 × I 2 = 6 medium. **Fixed
    2026-12-20** (A-196), checked under Wine; real Windows still to be checked.
  No. 5 and 6 **fixed 2026-12-11** (A-189, `SSLSocket` STARTTLS + `ALPNProtocols`, test
  `tests/lang/90_starttls`). *Release:* needed (no. 5). Each fix with a test, an anomaly in 02
  and a row in 07.

- **Finding of 2026-12-12 (chart library `tsbDesktopChart`, 27.0.0, Linux x64) – fixed
  2026-12-20** (A-193, test `tests/lang/94_rotated_text`; *release:* needed to use it) (entered at the request of tsbSoftware 2026-12-12; fix and release not yet decided).
  Details, proof and reproduction in `frameworkfehler.md` no. 13:
  - no. 13 `Graphics.DrawText` after `Rotate` (or a mirrored/uneven `Scale`, or clipping) loses
    every part of the text that lies outside the picture in the untransformed coordinates:
    `draw_text()` in `raster.rs` renders the text untransformed into a layer of the picture's
    size and transforms the layer afterwards. Rotated text around a point is cut or missing,
    silently. L 3 × I 2 = 6 **medium**. *Release:* recommended (decision tsbSoftware).
    Workaround in tsbDesktopChart (`TsbChart.DrawVerticalText`, picture turned through
    `RGBSurface`).

- **How to (2026-12-12, decision tsbSoftware: the validated framework stays unchanged):
  mouse/key events of an own WebControl subclass when the page also handles its events.** A
  subclass that handles `MouseMove`, `MouseDown`, `MouseExit` (or another optional web event:
  mouseup, mouseenter, doubleclick, cellclick, keypressed, gotfocus, lostfocus, headerpressed)
  registers these events with the browser itself in its `Open` handler:

  ```basic
  Handles Sub Open()
    xjListen("mousemove")
    xjListen("mousedown")
    xjListen("mouseexit")
    ' … own code, then RaiseEvent Open if the subclass declares Event Open()
  End Sub
  ```

  Then the events arrive whether or not the page handles events of the control (e.g.
  `Handles Sub Chart1.PointClicked`). `xjListen` stays unchanged; registering an event twice
  does no harm. Used in `tsbWebChart` (`TsbWebChartView`). Size of anchored controls and
  `WebGraphics` text widths: draw server-side into a `Picture` of fixed size (see `tsbWebChart`).

- **Finding of 2026-12-12 (MySQL connector `tsbmysql`, 27.0.0, Linux x64) – fixed 2026-12-20**
  (A-192, test `tests/lang/92_last_data`; *release:* needed to use it)
  (entered at the request of tsbSoftware 2026-12-12; fix and release not yet decided). Details,
  proof and reproduction in `frameworkfehler.md` no. 12:
  - no. 12 `TCPSocket`/`SSLSocket` drop received, unread data when the peer closes: `pump()` in
    `net.rs` removes the socket with its receive buffer on `EV_ERROR`; a program that reads
    after `Poll` (not in `DataAvailable`) loses the last data the peer sent before closing
    (proven: MariaDB's "Access denied" packet). Probably also `tsbPostgres` (unchecked).
    L 2 × I 3 = 6 medium. *Release:* recommended. Worked around in `tsbmysql`.

- **Wish of 2026-12-13 (TOTP module `tsbGoogleAuth`, 27.0.0): AES-256-GCM in `Crypto`** –
  **done 2026-12-20** as proposed; errors are a `RuntimeException` (test
  `tests/lang/93_aes_gcm`, 04, 07; *release:* needed to use it) (entered at the request of tsbSoftware 2026-12-13: "trag AES-256-GCM in die
  RCompiler-Roadmap ein"; implementation in a separate session here; tsbGoogleAuth switches only
  after it is built into the compiler). Missing function, not a fault: `Crypto` has no symmetric
  encryption (stated in docs/validation 04: "Symmetrische Verschlüsselung (AES) für eigene Daten
  gibt es nicht als eigene Funktion"); `api --find AES/Cipher/GCM` finds nothing in console,
  desktop and web. Programs that must keep data encrypted (TOTP secrets, tokens, keys in a
  database) build their own constructions instead – tsbGoogleAuth's `TsbSecretVault` uses
  HMAC-SHA256 in counter mode with encrypt-then-MAC (format `tsv1`; sound, but not a standard
  and without foreign test vectors; tsbGoogleAuth ROADMAP point 3).
  - *Proposal, both directions, for all project kinds (console, desktop, web, library):*
    `Crypto.AESGCMEncrypt(key As String, data As String, associatedData As String = "") As String`
    – key exactly 32 bytes (AES-256), a new 12-byte nonce from the OS random generator per call,
    result `nonce ‖ ciphertext ‖ 16-byte tag`; and `Crypto.AESGCMDecrypt(key, sealed,
    associatedData = "") As String` – checks the tag before anything is returned; a wrong key,
    a changed text, a wrong associated data or a wrong length raise a `CryptoException`/
    `RuntimeException`, never return wrong or empty data. Wrong key length: exception, no
    padding or cutting.
  - *Where:* `runtime/tsbnb_rt/src/crypto.rs` (two `xrt_aes_gcm_*` functions like
    `xrt_rsa_op`/`xrt_rsa_verify`), `runtime/tsbnb_rt/Cargo.toml` (`aes-gcm` as a direct
    dependency – already in the runtime through `pkcs5` (Cargo.lock: `aes` 0.9.4, `aes-gcm`
    0.11.1), so no new crate in the supply chain), `crates/tsbnb_sema/prelude/core.bas` (module
    `Crypto`: two `Declare` lines and two functions, like `RSASign`/`RSAVerifySignature`).
  - *Tests and evidence:* Rust unit tests with NIST CAVP GCM vectors (AES-256, 96-bit IV) and
    tamper cases; a `tests/lang` program; docs/validation 04 (crypto table), 06/09, SBOM note;
    an entry in 02/07 as usual.
  - *Rating:* missing function; risk of not having it L 2 × I 2 = 4 medium (programs invent
    their own ciphers). *Release:* needed to use it (tsbGoogleAuth would then require that
    version for its `tsv2` vault; existing `tsv1` stays readable).

- **Next release: collected items** (decision tsbSoftware 2026-12-09): items for the next
  version are collected here first; the release is built when one of the problems actually
  affects us (a report from use, an exploitable finding), not on a date. So far: F1–F3 below
  and the PDF intake (F4).
- **Findings of 2026-12-09 (docs/CRA review of 0.43.0) – corrections with the next release**
  (decision tsbSoftware 2026-12-09: no extra release; rating method of 09 section 2, L × I;
  documented in 02 B-23/B-24, 06 and 09).
  - **F1 `serde_json` 1.0.154: RUSTSEC-2026-0649, -0650, -0659** – *done 2026-12-12 for 27.0.0:* `serde_json` 1.0.157, `serde` 1.0.230 (06, 09). (published 2026-12-06; no CVE
    ids). Not reachable in any product: 0649/0650 need the feature `raw_value`, which no
    product enables; 0659 needs maps with `bool` keys, none in our code or the dependencies.
    Risk: none (evaluation in 06). *Next release:* raise `serde_json` to ≥ 1.0.157 and `serde`
    from the yanked 1.0.229 to 1.0.230 (`cargo update -p serde_json -p serde`).
  - **F2 `PDFSignature`: a damaged or crafted PDF ends the program** (B-23; new in 0.43.0) – *done 2026-12-12 for 27.0.0:* bounds-checked parser, `catch_unwind` at `xrt_pdf_sign`, unit tests `damaged_pdfs_never_panic`/`valid_pdf_gets_a_signature_field`, fuzz target `pdf_sign` (4.67 million inputs, no finding); closed as A-190 (02, 07, 03, 09 R-L22 lowered to 3).
    *When:* `Sign`/`SignFile` gets a PDF whose cross-reference table or trailer is cut off or
    malformed (e.g. a foreign upload). *What:* the PDF parser indexes past the end of the data
    (`pdfsign.rs`: `entries`, `let rest = &dict[v_end..end]`, and `data[i..]` in the xref loop
    of `Pdf::open`) → Rust panic → abort of the process; a web program ends with all sessions.
    No memory outside the data is read or written. PDFs made by `PDFDocument` are not
    affected. *Risk:* L 2 × I 3 = 6 medium (09 R-L22).
    *Decision tsbSoftware 2026-12-09:* accepted for now; intended use is signing PDFs the
    program made itself with `PDFDocument` (stated in pdf.md); foreign PDFs (uploads, other
    programs) are not an intended input. Importing foreign office/PDF files is a known weak
    spot in general: observe it and test further (damaged and foreign PDFs, Word files for
    `DOCXTemplate`/`SpreadsheetReader`), not only for this parser.
    *Next release:* bounds-checked access (`dict.get(v_end..end)`, `data.get(i..)`) and a unit
    test with damaged PDFs (every prefix of a valid file, broken trailers) that must give
    errors, never a panic; then a fuzz target for the parser in `fuzz/`; close B-23 as an
    A- anomaly with a row in 07.
  - **F3 / removal: the desktop window for mobile apps is taken out again** (B-24) – *done 2026-12-12 for 27.0.0:* host files, desktop GL paths, `mobile_on_desktop`, IDE devices, tests 07/08 and `mobile_desktop.rs` removed; clear build error; docs updated; closed as A-191. The 0.43.0
    package cannot build a mobile app for `linux-x64` (link error: the bundled zig does not
    find libX11/libEGL/libGLESv2; the test `mobile_desktop` did not notice it because it links
    with the system `cc`). *Decision tsbSoftware 2026-12-09:* the feature is removed in the
    next release instead of repaired. Reason: a test in the desktop window does not run under
    live conditions (no real touch, sensors, camera, Bluetooth, GPU, performance or OS
    behavior of a phone) – it would only test the desktop, which makes no sense for a mobile
    app; tests belong on the emulator/simulator and real devices. *Next release:* remove
    `mobile/host_linux.rs`, `host_windows.rs`, `host_macos.rs`, `host_desktop.rs`,
    `hal_desktop.rs`, the desktop paths of `gl.rs`, `mobile_on_desktop` in `tsbnb_link`, the
    IDE's *Desktop window* devices, `tests/mobile/07_desktop`, `08_simulated`,
    `crates/tsbneobasic/tests/mobile_desktop.rs`; building a mobile project for a desktop
    target gives a clear error. Docs: `mobile/building-and-running.md` (desktop section,
    `TSBNB_MOBILE_DEVICE`/`_DARK`/`_SCRIPT`/`_SNAPSHOT`), `ide.md`, `targets.md`, validation
    03 and 07 (rows of the desktop host), close B-24. No safety or security risk in 0.43.0
    (fails at build time; the host code is not in web, desktop or console programs).
  - **F4 signing foreign PDFs: read and rewrite them first** – **implemented 2026-12-20**,
    released in 27.1.0: `PDFSignature.Normalize` (crate `tsbnb_pdfnorm`, `lopdf` 0.48, MIT, no `unsafe`,
    strict mode; fuzzed, evidence in 07). Encrypted and already signed files are refused. (Decision
    tsbSoftware 2026-12-09, option 2 of the review.) Until then `PDFSignature` is limited to PDFs
    made by the program (pdf.md, B-23). Plan: a foreign PDF is read completely by `lopdf`
    (MIT, pure Rust) and written again in a clean form with a classic cross-reference table;
    only that rewritten file is signed. Gains: damaged files are refused with a
    `PDFException` before signing; PDFs with compressed cross-reference streams (PDF 1.5
    object streams) become signable. To do before use: evaluate `lopdf` (maintenance,
    advisories, licence, behavior on damaged input – fuzz it with the corpus of the F2
    tests; a panic must become an error), decide the API (e.g. `PDFSignature.Normalize` or
    an option of `Sign`), size and time limits for large files, SBOM/THIRD_PARTY entry, 09
    (3.4 inventory, R-L22) and pdf.md. Note for users: the signature then covers the
    rewritten file, not the original bytes (content and pages stay the same; document this).

- **27.0.0: projects with `SQLiteDatabase` need the driver's files** (2026-12-12, user's web
  project with the 27.0.0 package: "unknown type `SQLiteDatabase`" and follow-up errors).
  *Decision tsbSoftware 2026-12-12:* adding the folder `tsbDBsqlite/` of the tsbDBsqlite code
  release to the project is enough. No compatibility with the old encryption of the built-in
  class (up to 0.43.0) is wanted or built: new databases are created with the new encryption,
  old databases are converted once by the user, then done (tsbDBsqlite
  docs/verschluesselung.md, "Übernahme vorhandener Daten").

- **`cra-review.md` names the oldest review as the last one** – **fixed 2026-12-20** in
  `tools/validation-facts.py`; the generated files are renewed with the next release (found 2026-12-12 while
  regenerating the facts for 27.0.0; reported, not changed). *What:* `generated/cra-review.md`
  says "Last review in the log: 2026-12-05, version 0.37.0" although 09 section 8 has the
  reviews of 0.43.0 (2026-12-09) and 27.0.0 (2026-12-12). *Why:* `tools/validation-facts.py`
  line 451 takes `log[-1]`, the last row, but the table in 09 lists the newest review first.
  *When:* every run since the second review (also in the facts of 0.43.0). *Who:* readers of
  the generated CRA review (auditor, tsbSoftware); the age warning of the review is computed
  from the wrong date too. *Risk:* L 3 × I 1 = 3 low (documentation, no product effect).
  *Release:* not needed; fix = take the newest date (`max` by date) and regenerate.

- **Validation 07 §3 contradicts 07 §2 on fuzzing** – **corrected 2026-12-20** (found 2026-12-09 during the CRA
  conformity assessment, `Konformitöätsbewertung/` K8; reported, not changed).
  *What:* the gap table in 07 §3 (de and en, line 178) still says "No fuzzing of the parser and
  the web server", while 07 §2 (line 148) documents the cargo-fuzz target `http_request` for the
  web server's request reader (A-187, 9.8 million inputs without a finding). *When/why:* the
  fuzzer was added with 0.43.0 (2026-12-08), the gap row was not updated. *Who:* readers of the
  technical documentation (manufacturers, market surveillance); no effect on the product.
  *Risk (09 method):* L 2 × I 1 = 2, low – documentation only. *Release:* not needed; correct
  the row (web server request reader fuzzed; compiler parser and other inputs still not) with
  the next documentation update.
- **Generated SBOM without dependency graph and manufacturer** – **done 2026-12-20** in
  `tools/validation-facts.py` (graph, manufacturer, serial number, checksums, Rust standard
  library); trial run 688 components, not yet validated against the CycloneDX schema; the file is
  renewed with the next release (found 2026-12-09 while making
  the machine-readable SBOM for `Konformitöätsbewertung/`, K9; reported, generator not changed).
  *What:* `docs/validation/generated/sbom.cdx.json` from `tools/validation-facts.py` (`sbom()`)
  lists the components (valid CycloneDX 1.5) but has no `dependencies`, no `serialNumber`, no
  manufacturer/supplier, no package checksums and leaves out the Rust standard library that is
  linked into every program. *When:* every version. *Why:* the generator only writes
  `components`. *Who:* readers of the SBOM – market surveillance (CRA Annex VII no. 8),
  manufacturers who take it into their own SBOM; CRA Annex I Part II no. 1 asks for at least
  the top-level dependencies. *Risk (09 method):* L 2 × I 2 = 4, medium – documentation
  completeness, no effect on the programs. *Release:* not needed. For 0.43.0 a complete file
  was made once: `Konformitöätsbewertung/sbom-tsbNeoBasic-0.43.0.cdx.json` (838 components, full
  graph from `cargo metadata --locked`, validated against the CycloneDX 1.5 schema).
  *Proposal:* move that into `sbom()` so every version gets it.
- **BLE pairing and encryption for `EmbeddedBLE` (ESP32) and `MobileBluetoothLE`** –
  **implemented 2026-12-20** (option A; A-198, 04 T20, 09 R-L26, docs network.md and
  mobile/hardware.md). The default stays without security, so existing programs keep working: the
  program chooses the method. **Open: pairing on real hardware** by the user (ESP32 with an iOS
  and an Android device; steps in `tests/esp/README.md`, `08_ble_security`), then the decision on
  R-L26. Until then do not use it in a product (found
  2026-12-09 while checking the security of a planned program; put on the roadmap by
  tsbSoftware 2026-12-09, not started).
  *What:* `EmbeddedBLE` has no BLE security at all (checked in `crates/tsbnb_link/esp/ble.c`).
  The NimBLE security manager is never configured (`ble_hs_cfg.sm_*` unset). No bonds are
  stored (`ble_store_config_init` is never called). The NUS characteristics have only
  `WRITE`/`NOTIFY`, without `_ENC`/`_AUTHEN`. *When:* always, while a program uses
  `EmbeddedBLE`: any phone or tablet in radio range can connect, send data and read
  notifications. *Why:* the class was built as a plain serial text service (nRF Connect, BLE
  terminals), and security was never part of it. *Who:* every ESP32 program that uses
  `EmbeddedBLE`; first of all programs that control a device over BLE. No product is known to use it in the field today. The mobile side
  (`MobileBluetoothLE`) works with an encrypted peripheral already: iOS and Android open
  their own pairing dialog. It only lacks clear errors and a pairing status.
  *Risk (09 method):* for a program that controls a device over `EmbeddedBLE`: L 3 (reachable
  in radio range without preconditions) × I 4 (foreign control of a device, danger
  for persons) = 12 **critical**; to be added to the register of 09 (new R-L row) and to 04
  (threat model). *Release:* no extra release needed now, because no product uses it.
  Before a product uses `EmbeddedBLE` for anything relevant to safety or security, this item
  or a documented usage limit is needed (09 acceptance: critical is not released). This is
  for tsbSoftware to decide.
  *Planned solution (option A, effort about 2 days):*
  - ESP32 (`ble.c`, about 1 day):
    - LE Secure Connections with bonding and MITM protection (`sm_sc`, `sm_bonding`,
      `sm_mitm`, `sm_io_cap` selectable).
    - Bonds kept in NVS (`ble_store_config_init`, `CONFIG_BT_NIMBLE_NVS_PERSIST`).
    - NUS characteristics with `_ENC`/`_AUTHEN`.
    - Handle `PASSKEY_ACTION`, `ENC_CHANGE` and `REPEAT_PAIRING`.
    - An extra lock in the firmware: data is taken and sent only when `sec_state` says
      encrypted and authenticated. Check how NimBLE secures the CCCD subscription.
    - Only one bonded central: new pairing only in a pairing window the program opens.
  - Language (`embedded.bas`):
    - `Security` (Just Works / fixed passkey / passkey shown on the device / numeric
      comparison), `AllowPairing(seconds)`, `ClearBonds`, `IsPaired`.
    - Events `PasskeyDisplay(passkey)`, `Paired`, `PairingFailed(reason)`.
  - `esp.rs`: the sdkconfig lines.
  - Mobile (about ½ day):
    - Android: optional `createBond`; GATT status 5/15 reported as error `"pairing"`;
      `IsPaired`.
    - iOS: `insufficientAuthentication`/`insufficientEncryption` reported as `"pairing"`.
    - Document that iOS bonds can only be removed in the system settings.
  - Docs and validation (about ½ day): framework docs, 02/04/07/09 de+en.
  - Tests: build and the event flow here (QEMU has no Bluetooth); pairing on real hardware
    (ESP32 + iOS/Android tablet) by the user.
  - Rejected for now, option B (encryption in the telegram protocol: ECDH + AES-GCM + replay
    protection, own key handling): 4–6 days, more error-prone, no advantage over A for this
    use.
  - The pairing method (display/button on the device) is a product decision of the
    manufacturer, so the tool offers all four.
- **The findings of 2026-12-19 from tsbPhone – fixed 2026-12-23, released in 27.1.0** (order of the user):
  `BevelButton` icon (A-216), `Add` on a Nil array (A-215), warnings for a parameter or local that
  hides a member and for a value compared with itself, a clearer error where a local hides a
  function (`docs/cli.md`), `Protected Declare` and comments in computed properties (A-221),
  interface values as `Object` (A-220), `LastIndexOf`/`InStrRev`, false alarms of the secret
  warning (A-222), width of `PopupMenu` on GTK (A-217). Not tried: macOS (compiled only), real
  Windows, a 2× display for the icon.

- **Declares: callbacks from C** (request 2026-12-19, planned; the security aspects are still
  to be evaluated before it is built). Today a method cannot be handed to a C library through
  a `Declare`: `Ptr(AddressOf M)` gives the address of code with tsbNeoBasic's own calling
  convention, which C must not call ([declares.md](docs/language/declares.md#callbacks)).
  Libraries with callback APIs (libpulse, libdbus, GStreamer, libusb hotplug, …) can
  therefore only be polled from a `Timer` (see `phoneAndroid/lib/tsbMultimedia`, `tsbDBus`):
  it works with about 10 ms latency, but the bindings are longer and some libraries
  cannot be used this way.
  **Plan:** a `Declare` parameter whose type is a `Delegate` becomes a C function pointer. The
  compiler generates a C-callable thunk per delegate type, as it already does in the other
  direction for exported libraries ([libraries.md](docs/libraries.md#callbacks)): C calling
  convention in, convert the arguments (numbers, Booleans, `Ptr`, C strings), call the
  method, convert the result back. The bound object travels in a `user` pointer (a handle
  into a table of the runtime, not a raw object address). Thunks per declared signature, so
  that `user` can sit at any position in the C signature (attribute names the parameter, e.g.
  `@CallbackUser(2)`).
  **Threads:** a callback that arrives on the main thread (e.g. from `pa_mainloop_iterate` or
  `dbus_connection_dispatch`) runs at once. One that arrives on a foreign thread must not run
  tsbNeoBasic code there: it is queued to the main thread (or to the cooperative scheduler),
  and the C side gets the default result. A callback whose result C needs at once (e.g.
  `qsort` compare) is allowed only synchronously on the main thread; from a foreign thread it is
  a clear runtime error, not undefined behaviour. Attribute per delegate: `@Callback(Queued)` /
  `@Callback(Synchronous)`.
  **Lifetime:** the runtime keeps the object alive while C holds the pointer. Release explicitly
  with `CallbackHandle.Release` or automatically through a C release function where the API
  has one. A call through a released handle is ignored and logged, never a jump into freed
  memory.
  **Security aspects to evaluate first:** (1) a C library can call the thunk with any
  arguments: strings and pointers from C are foreign data. Define what is checked (NULL,
  UTF-8, lengths), and make `Ptr` arguments raw `Ptr` only, never objects. (2) `user` handles
  must not be guessable or forgeable (table index plus generation counter, checked on
  every call). (3) Exceptions must not unwind through C frames: catch them in the thunk, pass
  them to `UnhandledException`, and return the default. (4) Reentrancy: C calls back while
  tsbNeoBasic is inside the `Declare` (the cooperative scheduler, locks of the runtime).
  (5) Calls after the program has started to end (`atexit`, library threads). (6) Signal
  handlers (`signal`, `sigaction`): refuse them, because no tsbNeoBasic code may run there.
  (7) Effect on the secret and safety checks of the compiler and on the documentation
  (validation 04/09: native code may now call into the program).
  **Tests:** a small C test library with synchronous, stored, foreign-thread, released and
  exception-throwing callbacks, for both code generators and Linux/Windows/macOS. Then a
  libpulse binding with `pa_stream_set_write_callback` as an example in the docs.
- **Web app crashes when idle: `malloc(): unaligned tcache chunk`** (request 2026-12-05, high
  priority; further details announced for 2026-12-06): a web program stopped with this error
  from `malloc` while no client was using it. It means corrupted heap memory (double free,
  write past the end of a block, use after free, possibly in the runtime or the generated
  code), so the cause must be found, not only the symptom: reproduce it, run the web program
  under AddressSanitizer/Valgrind, look at the runtime's memory handling for sessions and
  requests (also under parallel requests). First suspect: what runs while the server is idle –
  removing expired sessions (`sweep_sessions`, `TimedOut`/`Close` events) and timers
  (`fire_due`) – freeing a session or page that is still referenced. Then add a regression
  test.
  **Status (2026-12-05):** more detail from the report: one session only, the server ended
  after some time *without any message*. Not reproduced yet with the real application. Found
  and fixed (both can end a server that way, neither is confirmed as the cause): A-75 a `Print`
  into a pipe whose reader had ended killed the program silently (SIGPIPE, exit status 141);
  A-76 every picture shown stayed in memory until the session ended (unbounded growth in one
  long session); also A-77. No memory corruption found: under AddressSanitizer every web test
  project with random events (about 1.6 million requests) and one long session per area
  stayed clean. Still open: check on the affected server how it was started (IDE, terminal,
  pipe, service) and its exit status / `dmesg` (OOM killer).
- **Web server must not stop when no client connects** (request 2026-12-05, high priority): a
  web program stops after some time without any client, and it must not – a server runs until
  it is stopped. Find out what ends it (an exit of the serving loop, an unhandled exception in
  an idle event, or the crash above) and fix it; test: start a web program, leave it without a
  client for longer than the session timeout, it must still answer.
  **Status (2026-12-20):** tested on Linux with `tests/web/05_sessions`: sessions opened, then no
  client for a minute at a time with a session limit of 3 s, 12 rounds (12 minutes); the server
  answered afterwards, memory stable (7.3 MB). Not reproduced; a longer run and the details of
  the affected server (how it was started, exit status, `dmesg`) are still missing.
  **Long run 2026-12-23, 22:08 to 2026-12-24, 14:01** (planned for more than 24 hours, ended by the user for the
  release after 15 h 53 min, looked at every 110 minutes): the test app of `tests/web/e2e` without any client, with
  one browser session that stayed open, and with a runtime built with AddressSanitizer. No server ended, no memory
  error; memory stable with the normal runtime, slowly rising with AddressSanitizer (27 to 33 MB in ten hours, cause not
  examined); the server without a client answered its first request at the end. Not reproduced. The run
  used the state before A-225 to A-230. Still missing: the details of the affected server.
- **macOS HTMLViewer: narrow the file access of local pages (A-173)** (request 2026-12-06): a
  page shown with `LoadPage(html, file)` could load no local files at all – no pictures next to
  its file, links to files did nothing (WebKit did not even ask the program). The fix of
  2026-12-06 (`_setAllowUniversalAccessFromFileURLs`) lets such pages load files, but it also
  lets their scripts read every file of the user and other addresses; 04 (T8, rule 6) and 09
  (R-L07) carry a note about it. To clarify: what a page of `LoadPage(html, file)` must be able
  to load (files beside and below its base file, links to files, pages from the net) and how
  WebKit grants exactly that – to check: `loadFileURL:allowingReadAccessToURL:` with the base
  file's folder, an own URL scheme (`WKURLSchemeHandler`) that serves the files, the narrower
  `allowFileAccessFromFileURLs` preference; compare with what such a page may load under GTK and
  Win32. Then fix it, test it on the Mac (pictures and file links work; what the page must not
  read, it cannot) and remove the note from 04 and 09.
- **Barcodes and QR codes** – **done 2026-12-20** (27.1.0): class `Barcode` (picture,
  drawing), `barcode` in Typst text, report element `ReportBarcode` with designer; own crate
  `runtime/tsbnb_barcode` without dependencies (docs: graphics.md, pdf.md; evidence in 07). Left
  out: Word/Excel files made from reports, GS1 (FNC1), ESP32. (Request 2026-12-05): programs must be able to create barcodes
  (at least EAN-13/8, UPC-A, Code 128, Code 39, ITF, DataMatrix) and QR codes – as a `Picture`
  and in PDF documents and reports (step 4 of section 3), built in without network packages.
- **A test suite for all functions** (request 2026-11-29): every class, method, property,
  event and global function of the framework – the list `tsbneobasic api` prints per project
  kind – gets automated tests that check its behavior, not only that it compiles: normal
  values, edge cases (Nil, empty, limits, errors and the exception they raise), both code
  generators, and every target where it exists (Linux, Windows under Wine, macOS, Android,
  ESP32 in QEMU; GUI controls on a private display). A generated report shows which entries
  of the list are covered and which are not, so gaps are visible; missing tests are a release
  blocker for new functions. Fold the existing tests (`tests/lang`, `tests/lib`, golden,
  web, GUI) into it instead of starting over.
  **Status (2026-12-05): the report and the release check exist.** `tsbneobasic coverage tests`
  analyses every test project and notes which framework entries its code uses (calls,
  property reads/writes, handled events, constants); the report is
  `docs/validation/generated/coverage.md`. First run: 1,332 of 5,209 entries covered (26 %;
  core 60 %, system 36 %, desktop 20 %, web 24 %, OpenGL 1 %, AVR 80 %). The 3,877 gaps are
  listed in `tests/coverage-baseline.txt`; `tools/build-release.sh` refuses a release when a
  new entry has no test.
  **Gap tests (2026-12-05):** `tests/lang/67`–`77` (value types and dates, threads/shell/
  system, XML DOM/SAX, graphics shapes, XLSX/DOCX formatting, API 1 database names, type
  information and e-mail, network classes, RegEx options, SQLite backup, program globals named
  like framework members), extended `53`, `tests/gtk/19`–`28` (ListBox, standard controls,
  window API, panels and drawn controls, window states with a window manager, two windows and
  dialogs, list/bevel/container/menu events, system dialogs and application events, drag items,
  documents from the command line and toolbar menus), extended `tests/gtk/02` (menu item
  events), `tests/lang/78` and the browser cases `tests/web/e2e/lists`, `designer`, `graphics`,
  `session`, `upload` and `media` bring the coverage to 3,154 of 5,206 entries (61 %; core
  100 %, system 71 %, XML 85 %, graphics 82 %, desktop 96 %, web 86 %); they found and fixed
  A-81 to A-164 (dates with a fixed offset, week numbers, shell timeout, XML namespaces,
  anti-aliasing, arcs and curves, shape hit tests, constants beside methods, database column
  setters, visibility of overloads and constructors, enum/structure type information, MIME
  parsing of received e-mail, locale parsing, SQLite backup over a used file, ListBox cell
  editing, scroll positions, mouse events of standard controls, `TextChange` by code, 2019r2
  property names that were separate properties, `RaiseEvent` beside a property of the same
  name, panel pages, window mouse/key/context/state events, closing controls, window name and
  position, `Moved` by code, canvas activation, list mouse positions and hit tests,
  `ColumnResized`, `EditCell` of any cell, shapes redrawn on change, container menu events,
  framework code seeing program globals, the chosen colour, standard cursors, a cancelled page
  setup, application activation, file dialog texts, drag events between drop targets, private
  drag data, drop destinations, `EnableMenuItems` from popup menus). Desktop gaps left:
  `TrayItem.Action` (needs a tray on the test display), `HandleAppleEvent` (macOS), the report
  classes (to be replaced by the PDF generator). Web so far: layout properties the designer
  writes that were dropped (password `Type`, alignment, one-line labels, list headings, rows,
  row height and colours, …), the toolbar, scroll bar steps, values a changed browser could
  set (A-153), `Hidden` never raised, outlines drawn half outside, `WebFile` names and
  `ForceDownload`, `JavaScriptError`, `BrowserVersion`, `Quit` starting a new session, uploads
  over 16 MiB refused and `UploadComplete` overtaking the files (the reference's update dialog
  then reported an update it had not installed, A-160/A-161), upload names with folders. Map
  events stay unraised (the embedded map does not report). Then `tests/lang/79`–`82` (serial
  ports on a pseudo terminal plus unit tests of the termios flags, POP3, graphics and
  application, UDP/AutoDiscovery), extended `09_tls`, `15_smtp`, `21_soap`, `69`, and the ESP32
  tests `03_hardware`, `04_ui` (QEMU) and `07_peripherals` (ADC, SPI, PWM frequency,
  temperature: QEMU stops in them, built only until a board is attached) bring it to 3,448 of
  5,206 (66 %; without OpenGL's 1,161 GL bindings about 85 %; system 81 %, XML 99 %, ESP32
  85 %); found and fixed A-165 to A-169 (`Graphics.Transparency`, UDP port sharing and lost
  errors with `RouterHops`/`SendToSelf` without effect, `HTTPSecureSocket.CertificateFile`/
  `ConnectionType` and the SMTP/POP3 TLS version not passed on, ESP32 control geometry after
  `Align` and a `TextChanged` for the constructor's text). Left: mobile and its hardware
  classes (built only: the Android emulator crashes on this machine), PIC, the server
  databases' SSL settings (need private servers, `tests/db_server`), OpenGL.
- `quick-xml` 0.38 (RUSTSEC-2026-0194/0195, denial of service with foreign CSL citation
  styles) comes with Typst through `hayagriva`/`citationberg`: update when they use
  `quick-xml` ≥ 0.41 (see docs/validation 06). Checked 2026-12-05: `citationberg` 0.7.0 (the
  newest) still needs `quick-xml` 0.38.
- Built-in drivers removed 2026-12-11. MySQL/MariaDB and Microsoft SQL Server have source drivers
  (tsbMySQL, tsbMSSQL). ODBC: no driver. Oracle: not supported, by
  decision (undocumented network protocol, see Done recently).
