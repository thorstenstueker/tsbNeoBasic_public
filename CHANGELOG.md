# Changelog

What changed in each version of tsbNeoBasic (the release notes; the packages are not public).

## tsbNeoBasic 27.2.0 (LTS) (2027-01-01)

Web programs for many users at the same time, faster TLS connections, and corrections.

### Known problems and how to protect your program (added 2027-01-02)

Found after the release, not corrected yet. Details: `docs/validation/en/02-anomalies.md`, B-36 to B-40.

| Problem | What to do until it is corrected |
|---|---|
| **Pictures from foreign sources** (B-36): a manipulated GIF or BMP can end the program when it is opened, on the web with all sessions. `Try … Catch` does not help. | Use the new Add **tsbimagecheck**: it checks uploaded pictures before they are opened and throws bad ones away. Or accept only PNG and JPEG, decided by the first bytes. |
| **`Session` in `App.HandleURL`, `HandleSpecialURL` and timers of `App`** (B-37) can be the session of another user. | Do not use it there. Find the session with a random ticket; complete example in `docs/framework/web.md`. |
| **`Finally`** (B-38) does not run when the `Catch` arm itself raises an exception, for example with `Raise e`. | Put `Finally` into an outer `Try` without a `Catch`; example in `docs/language/exceptions.md`. |
| **Web uploads** (B-39): requests made for this purpose can use up the memory, above all on 32-bit systems. Normal use is not affected. | Start with a small `--maxupload`, for example `--maxupload=8`, also when the program has no uploader. |
| **JPEG in shades of grey** (B-40) is not opened, `Picture.FromData` returns `Nil`. | Save in color or as PNG. |

### Bekannte Probleme und wie Sie Ihr Programm schützen (ergänzt am 02.01.2027)

Nach dem Release gefunden, noch nicht behoben. Einzelheiten: `docs/validation/de/02-anomalien.md`, B-36 bis B-40.

| Problem | Was bis zur Korrektur hilft |
|---|---|
| **Bilder aus fremder Quelle** (B-36): Ein manipuliertes GIF oder BMP kann das Programm beim Öffnen beenden, im Web mit allen Sitzungen. `Try … Catch` hilft nicht. | Das neue Add **tsbimagecheck** verwenden: Es prüft hochgeladene Bilder vor dem Öffnen und verwirft schlechte. Oder nur PNG und JPEG annehmen, erkannt an den ersten Bytes. |
| **`Session` in `App.HandleURL`, `HandleSpecialURL` und Timern von `App`** (B-37) kann die Sitzung eines anderen Benutzers sein. | Dort nicht verwenden. Die Sitzung über ein zufälliges Ticket suchen; vollständiges Beispiel in `docs/framework/web.md`. |
| **`Finally`** (B-38) läuft nicht, wenn der `Catch`-Zweig selbst eine Ausnahme auslöst, zum Beispiel mit `Raise e`. | `Finally` in ein äußeres `Try` ohne `Catch` setzen; Beispiel in `docs/language/exceptions.md`. |
| **Uploads im Web** (B-39): Absichtlich gebaute Anfragen können den Speicher erschöpfen, vor allem auf 32-Bit-Systemen. Der normale Betrieb ist nicht betroffen. | Mit kleinem `--maxupload` starten, zum Beispiel `--maxupload=8`, auch wenn das Programm keinen Uploader hat. |
| **JPEG in Graustufen** (B-40) wird nicht geöffnet, `Picture.FromData` liefert `Nil`. | In Farbe oder als PNG speichern. |

### New

- **Max performance mode for web programs** (IDE: App properties → Mode; project setting `WebMode = MaxPerformance`). Actions of different sessions run at the same time on several cores. The default stays the compatibility mode: programs without the setting behave as before. In the new mode `App` belongs to all sessions, everything else (modules, `Shared`, `Static`, pages) to the session, and database connections are opened, used and closed within one action. Please read "Max performance mode" in `docs/framework/web.md` before you switch it on.
  Measured on one computer (Ryzen 7 5825U, PostgreSQL 18, one action per user every 10 s): 4000 users, median 9.7 ms; in the compatibility mode the limit was between 1000 and 2000 users.
- **Search while typing**: `LiveUpdate` of `WebTextField` and `WebTextArea` raises `TextChanged` while the user types, the given number of milliseconds after the last key. Default: off.
- **Web controls**: `Resized` with `ActualWidth` and `ActualHeight` (the size on the screen), `MouseWheel`, `JavaScriptMessage` (a text from your own JavaScript through `XJ.message`), and `Session.ScaleFactor`.
- **Web server limits** `TSBNB_WEB_MAX_WAITING` and `TSBNB_WEB_MAX_WAITING_PER_IP` for open pages.

### Fixed

- Web server: with about 512 open pages no action of any user got through (A-249). Many logins at once were slow or refused (A-257).
- Web: lists were sent completely for every `AddRow` and every cell (A-250). Size and style of an open `WebDialog` acted on the background (A-251).
- `SSLSocket`: every `Write` waited up to 10 ms (A-256). Two small `Write` calls in a row cost about 40 ms on all TCP sockets (A-254).
- Desktop: controls locked to the edges of a `ContainerControl` that is placed in another size than designed (A-252). Setting a position or size to the value it already has no longer draws again (A-253).
- False warnings about keys in JavaScript texts and about Adds in conflict with themselves (A-255).

### Please check when you update

- Build your programs again to get the corrections.
- Containers placed in another size than designed: locked controls now follow. If your program corrected this itself by adding the difference, remove that code; setting fixed values does no harm.
- SQLite allows one writer at a time. For several users at the same time use PostgreSQL (tsbPostgres) or MySQL/MariaDB (tsbmysql).

### Tested

- All automatic tests passed on Linux x64, among them the language tests with both code generators, 32 desktop cases (GTK) and 32 runs in Chrome in each of the two web modes.
- **Not tested:** real Windows and Mac computers, phones and microcontroller boards. For these systems the packages were only built.

Known limit of the max performance mode: the compiler does not notice objects of `App` that reach a session through the result of a function (C-43); return copies there.

### NeoBasic Adds

The current collection (2027.01.02, 29 Adds with source code and documentation in German and English) is attached as `addInstall.zip`. The Adds have their own versions. New in it:

- **tsbimagecheck 27.0.0**: checks uploaded pictures before the program opens them, for web pages with `TsbImageUploader`. Documentation: `docs/adds/tsbimagecheck/`.
- **Agenda for medical practices and clinics** (`tsbagenda`, `tsbagenda_desktop`, `tsbagenda_web`): appointments, waiting room, patients, beds, shifts, tasks and online booking. It needs a database Add; for several users at the same time use tsbpostgres or tsbmysql.
- **tsbmysql 27.0.1**: a command took about 41 ms, now 0.1 ms on the same computer. Replace the folder of the Add and build your program again.

`tsbimagecheck` was tested with tsbNeoBasic 27.2.0, the other Adds with 27.1.2, not again with 27.2.0.

**Deutsch:** Die aktuelle Sammlung (2027.01.02, 29 Adds) enthält neu **tsbimagecheck 27.0.0**: prüft hochgeladene Bilder, bevor das Programm sie öffnet, auf Webseiten mit `TsbImageUploader`. `tsbimagecheck` wurde mit 27.2.0 geprüft, die übrigen Adds mit 27.1.2.

Risk ratings: `docs/validation/en/02-anomalies.md`, A-249 to A-257.

## tsbNeoBasic 27.1.2 (LTS) (2026-12-31)

**Maintenance release of the LTS version 27.1.** Corrections in the compiler, the runtime and the framework, and new functions, mostly in the IDE and for microcontrollers.

### Build these programs again

- **Programs with pictures or sounds of the project (A-238).** The program held only the path of the file on the computer it was built on: on every other computer the pictures were empty, without a message. Now their content is in the program. AVR, SAM and PIC firmware is not affected.
- **Programs for PIC chips (A-237).** The result of a method handed directly to another method (`Show(Total(x))`) could arrive as a wrong number, without a message. Until you build again: store the result in a variable first.
- **PIC programs that print on a PIC18 J94/J99 (A-235)**, or that use `Print`/`Serial` together with `I2CBus` or `SPIDevice` on chips with 8, 14 or 20 pins (A-236): the serial output did not work there. In the second case a bus line can be on **another pin** now; the build names it, please compare it with your wiring.

### New

- **Debugger in the IDE**: breakpoints, stepping and variables; also on another Linux computer over SSH and on Android.
- **Insert Adds from the IDE**: choose the folder with the Adds, pick from the list with descriptions.
- **Flashing**: AVR and PIC chips from the IDE and the command line, SAM D21 through the bootloader of the Arduino boards.
- **PIC chips**: `Single`/`Double`, mathematical functions and `Input`.
- **Callbacks from C** for `Declare` (example `examples/pulse_devices`).
- **PDF signatures**: visible signature and time stamp.
- Error messages say what to do; errors as JSON (`--json`); SBOM also as SPDX (`--sbom-format spdx`).

### Fixed

- `AddHandler` and delegates with `WeakAddressOf`: objects were kept alive (A-232), or used after they were freed (A-234).
- Windows: window events caused by the program itself (A-241), `MouseEnter`/`MouseExit` of windows (A-242), clicks after a drag (A-243), formatting a `TextArea` by code (A-244), `SelectFolderDialog` (A-247), `MouseDrag` in lists (A-248).
- Linux: mouse events and contextual menu of `ContainerControl` (A-246).
- All systems: `ContainerControl.BackColor` changed at run time was not drawn (A-245); `Sound` in the project file was ignored (A-239); fonts and network interfaces were missing on some systems (A-240).
- Linux: builds that need the C compiler failed with a colon in the path of the home folder (A-233).
- Security: `quick-xml` updated (RUSTSEC-2026-0194, RUSTSEC-2026-0195). The dependency check reports no known vulnerability.

### Please check when you update

- Events that did not come before now run your code: `Activate`, `Deactivate`, `Resized` and `MouseEnter` on Windows, mouse events of `ContainerControl` on Linux.

### Tested

- 317 automatic tests passed (Linux x64). Afterwards two tests were extended and unused code was removed from the ESP32 runtime; these were checked on their own.
- Desktop: 31 cases on Linux (GTK); 33 on Windows under Wine, 3 left out (HTML viewer, video).
- Android emulator (Android 15, x86_64): language tests and the mobile framework.
- **Not tested:** real Windows and Mac computers, phones and microcontroller boards. The PIC corrections were checked in the simulator.

The NeoBasic Adds have their own versions; the current collection (2027.01.02; new: `tsbimagecheck` checks uploaded pictures, tested with 27.2.0 only) is attached as `addInstall.zip`.

Risk ratings: `docs/validation/en/02-anomalies.md`, A-232 to A-248.

## tsbNeoBasic 27.1.1 (LTS) (2026-12-26)

**Correction release of the LTS version 27.1.** It contains corrections only, no new features.

### Fixed

- **Mobile apps can save data in the folders of `SpecialFolder` (A-231).** On Android `ApplicationData`, `ApplicationSupport`, `Preferences`, `Documents` and `InternetCache` led to folders an app may not write to, on iOS `ApplicationData`. Settings and databases (also with tsbDBsqlite) could not be created there. Now they are the app's own folders and are created when missing. Table: `docs/framework/files.md`.

### Please check when you update

- Only mobile apps are affected. Build them again with 27.1.1; an app already delivered keeps the error until then.
- In mobile apps `Desktop`, `Downloads`, `Music`, `Movies`, `Pictures`, `Templates` and `Trash` are `Nil` now: a phone has no such folders for an app.
- Desktop, web and console programs and firmware: no change in behaviour.

### Tested

- 278 automatic tests passed (Linux x64).
- Android emulator (Android 15, x86_64): folders and an SQLite database, also after a restart of the app.
- **Not tested:** on a real device.

The NeoBasic Adds are unchanged: `addInstall.zip` is in the release v27.1.0.

Risk rating: `docs/validation/en/02-anomalies.md`, A-231.

## tsbNeoBasic 27.1.0 (LTS) (2026-12-24)

**This is the first version with long-term support (LTS):** updates until December 2031, after that security updates until December 2036. New features come in new yearly versions, which get updates for one year and after that only security updates, where required, until the next LTS version appears. Functions added through NeoBasic Adds, such as SQLite, get security updates of their own where required. Details: `docs/support.md`. Important: Features delivered by tsbneoBasic Adds are not new Features of the compiler and the IDE. We will fold the compiler and IDE as clean as possible.

### Changes since v27.0.0

### Please check when you update

- **`TabIndex` and `TabStop` take effect now.** Values set in existing projects were ignored before. On Windows the Tab order also changes without them (it ran backwards).
- `obj = Nil` and `obj <> Nil` no longer call `Operator_Compare`; they only check whether there is an object.
- **Tab in a `TextArea`** moves to the next control on all systems unless `AcceptTabs = True`. Linux and macOS typed a tab before.

### New

- `LastIndexOf` and `InStrRev`; warnings for hidden names and for a value compared with itself
- **SAM chips (Cortex-M0+ and M4F, 154 chips)** without an operating system, with a serial monitor in the IDE. *Not yet run on a real board.*
- **AVR:** chips with 4 KB of flash and less, smaller firmware, events of pins and timers, mathematical functions, `Input` on chips without a serial port, pins of 76 older chips
- **PIC:** strings at run time with comparisons and string functions (setting `StringBytes`), index checks on arrays
- Barcodes and QR codes; pictures and conditions in reports, also in Word and Excel
- `Crypto`: AES-256-GCM; `PDFSignature.Normalize` prepares PDFs of other programs for signing
- Bluetooth LE: pairing and encryption on ESP32 and in mobile apps. *Not yet tried on real hardware.*

### Fixed

- `BevelButton` shows its icon; `PopupMenu` keeps its width on Linux; a hidden `Default` button is not pressed on Windows
- `Super.Name` in an overriding computed property no longer calls itself without end
- Whole numbers of 16 digits and more are read from text and JSON and formatted exactly
- Damaged XML no longer ends the program
- `Mid` character by character is quick on long texts
- `Thread.Stop` ends a sleeping or suspended thread at once
- `UInt64` above 2^63 in constants, `Variant` and `JSONItem`
- **Changed:** `SQLDate`/`SQLDateTime` raise an `UnsupportedFormatException` for text that is no date; `DateValue` of a column and `Picture.FromData` give `Nil`
- Linux: `DrawInto` straight after a page change draws all controls
- `Add` on an array that is `Nil` raises its exception at that statement
- `Protected Declare` in modules, comments in computed properties, interface values as `Object`
- Linux: no extra Tab stop on containers; Return and Escape press the `Default` and `Cancel` button
- Sockets keep received data when the other side closes the connection
- Asynchronous `Shell` waits for the last output; Windows: quoted arguments in `Shell`, `ShellPath`, arguments in UTF-8
- Drawing: text after `Rotate`/`Scale`, smooth `FigureShape`, `Bold` with variable fonts
- AVR: firmware with more than 4 KB of constants starts, exact `Val` and `Str`, clock of ATtiny261/461/861

### Known limits

- `TabIndex` and `TabStop` were tested on Linux and on Windows under Wine, not yet on a Mac.

All changes with their risk rating: `docs/validation/en/02-anomalies.md`.


## tsbNeoBasic 27.0.0 (2026-12-12)

### Changes since v0.43.0

The version number jumps from 0.43.0 to 27.0.0. **This release has breaking changes** (marked below).

- **Breaking: no built-in database drivers.** SQLite, PostgreSQL, MySQL, SQL Server, Oracle and ODBC are no longer part of the runtime (C-41). The generic classes stay (`Database`, `RowSet`/`RecordSet`, `DatabaseRow`, `DatabaseColumn`, `DatabaseRecord`, `PreparedSQLStatement` …). A program gets a database by putting a driver's source files into its project:
  - **tsbDBsqlite 1.1.0**: `SQLiteDatabase`, an SQLite engine written in tsbNeoBasic, compatible with the SQLite 3 file format, with encryption, `BackUp`, `CreateBlob`/`OpenBlob`.
  - **tsbPostgres 1.1.0**: `PostgreSQLDatabase`, the PostgreSQL protocol without libpq, now with TLS (`SSLMode`, `SSLAuthority`).
  - Code written for `SQLiteDatabase` / `PostgreSQLDatabase` compiles unchanged with the driver in the project.
  - Downloads: [tsbDBsqlite 1.1.0](https://github.com/thorstenstueker/tsbsqlite/releases/tag/v1.1.0), [tsbPostgres 1.1.0](https://github.com/thorstenstueker/tsbpostgrescon/releases/tag/v1.1.0). Databases encrypted by the old built-in class must be decrypted once with the old program and encrypted again with tsbDBsqlite. MySQL, SQL Server, Oracle and ODBC are not available.
- **Breaking: mobile apps no longer run in a desktop window** (Linux, Windows, macOS). Test them on the Android emulator, the iOS simulator or a device. Building a mobile project for a desktop target gives a clear error (A-191).
- `RowSet`: `For Each`, report data, `XLSXSheet.WriteRowSet`, `DOCXDocument.AddTable` and `DOCXTemplate.AddRows` read the rows of any driver's `RowSet` (A-188).
- `SSLSocket`: `Secure = True` on a connected socket now switches it to TLS (STARTTLS); new `ALPNProtocols`; `SSLConnected` and `SSLConnecting` report the real TLS state (A-189).
- `PDFSignature`: a damaged or malformed PDF raises a `PDFException` instead of ending the program (A-190, fuzz-tested).
- `serde_json` 1.0.157 and `serde` 1.0.230 (RustSec advisories of `serde_json` 1.0.154 fixed; they were not exploitable in tsbNeoBasic).
- IDE assistant: knows the drivers tsbDBsqlite and tsbPostgres.
- Validation documents (de/en) updated: anomalies A-188 … A-191, evidence, CRA risk management.

## tsbNeoBasic 0.43.0 (2026-12-08)

### Changes since v0.42.0

- IDE: Replace all, Go to definition (F12), Run tests (Shift+F5) with clickable results
- `tsbneobasic test` and `Assert` for unit tests
- Mobile apps run on the desktop (Linux, Windows, macOS) with a control panel for simulated hardware
- PDFSignature, units of measure, ZIPArchive, DOCXTemplate, trace
- Web: hardening (mTLS, certificate reload, health check, watchdog, login throttle, security log, upload size setting, session max age), `Session.ClientTime`

## .Version mit Neuerungen (2026-12-07)

### Änderungen seit v0.38.0

- tests implementiert
- fixes, features and liquidGlassTheme

## Bugfixes und Tests (2026-12-06)

### Änderungen seit v0.37.0

- HrdwareTests
- Prebuild Changes
- build changes
- changes nach macos Test und eigene Testergebnisse fixes
- mac bugfixes
- mactest
- macOS package: ifnotsigned.sh removes the quarantine mark
- webkit viewer bugfix
- Test suite, A-81..A-172, deterministic builds, version 0.38.0
- Report groups and totals (work of 2026-11-29, not yet merged)
- Roadmap: splash screen, malloc error in web apps, folders in the project tree, ending started programs
- Cybersec Session
- Web tests: remove tests/web/13_menu_clicks (covered by tests/web/e2e/menu), anomalies A-71..A-74, e2e README

## tsbNeoBasic 0.37.0 (2026-12-05)

Covers everything since 0.33.0 (0.34.0 to 0.36.0 were not released).

### Excel and Word files – without Office
New classes, pure Rust, on desktop, console, web and mobile (not ESP32):
- `XLSXWorkbook` (+ `XLSXSheet`, `XLSXFormat`, `XLSXChart`) writes .xlsx: formats, number formats, dates, formulas, links, merged cells, column widths, frozen panes, filters, page setup, header/footer, pictures, charts, `WriteRowSet`.
- `SpreadsheetReader` reads .xlsx, .xlsm, .xlsb, .xls and .ods (values, types, dates, formulas).
- `DOCXDocument` (+ `DOCXParagraph`, `DOCXTable`, `DOCXFormat`) writes .docx: styles, headings, bullet and numbered lists, tables with merged cells, RowSet tables, pictures, page breaks, header and footer with page numbers.
- Documentation: `docs/framework/office.md`.

### Reports as Word and Excel files
A report drawn in the report designer can now be written as Word or Excel as well as PDF, with the same data: `New DOCXDocument(New Invoice)`, `New XLSXWorkbook(New Invoice)` and `Data(name) = …`. Numbers and dates stay numbers and dates in Excel; page header and footer become header and footer. In the report designer, the buttons **Word** and **Excel** next to **Preview** open the report with sample data.

### Web 1 fixes (anomalies A-67, A-68)
- `WebPage.Shown` and `Open` no longer fire endlessly when `Shown` embeds a container: `EmbedWithin`, `WebContainer.Close` and `WebDialog.Show` now update the page incrementally instead of rebuilding it.
- `EmbedWithin` keeps the scroll position, focus and caret of the other controls.
- Debug builds warn when one event repeats very often or one browser starts many sessions.
- Cross-checked on the desktop (GTK and Win32): the loop does not occur there.

### Web 1: clicks arrive at once (anomalies A-69 to A-74)
- A container or page that handles `MouseDown`, `MouseEnter`, `MouseExit`, `MouseMove` … itself now reports these events (menus built from containers did not send clicks at all).
- Events that queue up in the browser go to the server in one request; waiting hover events are merged. Clicks no longer arrive minutes late on a slow connection.
- Many tabs or windows of one application no longer block each other (browsers allow only about six connections per server).
- Every event carries the values of its own moment (quick choices in a popup menu reported the later value twice).
- `WebListBox.SelectionChanged` only when the selection changes; `WebTimer` ticks no longer pile up and stop with `ModeOff`.
- New browser test section `tests/web/e2e` (headless Chrome, real mouse and keyboard, with and without network latency).

### IDE
- Project tree sorted alphabetically (sections and items nested in modules too); every kind of item has its own pastel background (app, session, pages, containers, classes …).
- The path to the `claude` executable of the assistant is configurable (⚙: search, file picker); it is also searched in the usual install folders and the login shell.

### Security
`docx-rs` is used as a copy with `zip` 9 (`third_party/docx-rs`), so the zip 8 advisories are not part of any program. Validation documents, SBOM and vulnerability scan updated.

### Checksums
SHA256SUMS lists the checksums of the three packages.

## tsbNeoBasic 0.33.0 (2026-12-03)

### AVR fixes from the first firmware port
- `Interrupt Sub ADC` no longer hides the register `ADC`. Interrupt routines are private to their module; calling one gives a clear message.
- 2-byte registers now have `L`/`H` byte aliases (`ADCL`, `ADCH`, `TCNT1L` …), plus `ADCW` on AVR.
- A comment after an enum value no longer drops the value.
- Writing a bit of a write-one register (`PINx`, `TIFRn`, `EIFR`, `*INTFLAGS` …) touches only that bit, so other pins are not toggled.
- An unknown register field (for example `SPCR0.SPE`) now names the register and lists its fields, instead of "invalid assignment target".

### Simulator
- AVR: the classic ADC now runs with real conversion time, sets ADIF, raises its interrupt, supports auto trigger (ADTS) and ADLAR. AVR8X: RESRDY interrupt.
- New CLI option `--adc channel=value`.
- IDE: pressing Start for an AVR or PIC project opens a simulator window with the chip package (DIP/QFP), live pin levels (click a pin to drive it), ports, ADC sliders and a serial terminal.

### IDE: chip and clock in App properties
Embedded projects choose the AVR or PIC chip from a searchable list of all chips, and the clock from presets that fit the chip (crystal / internal oscillator), plus the baud rate.

### Release build
SHA256SUMS lists the checksums of the three packages.

## tsbNeoBasic 0.32.0 (2026-12-03)

### Fix: one menu bar shared by several windows (desktop)
Windows without their own MenuBar use App.MenuBar, so one MenuBar can sit in several windows at once.
- Each window's menu bar now keeps its own widgets. Enabling, checking or renaming menu items affects the right window.
- Closing a window no longer leaves freed menu widgets behind. A later menu refresh could crash before.

Everything else is as in 0.31.0 (8-bit AVR and PIC microcontrollers, the macOS build fix and more). See the notes of 0.31.0.

### Release build
SHA256SUMS lists the checksums of the three packages.

## tsbNeoBasic 0.31.0 (2026-12-03)

### Important fix: building for macOS
Since 0.29.0, programs could not be built for macOS (`undefined symbol: _kCTFontURLAttribute`). The IDE and compiler themselves were not affected. Fixed: please use 0.31.0 instead of 0.29.0.

### New: 8-bit microcontrollers (AVR and PIC), programmed bare metal
`Embedded` projects with the setting `MCU` become Intel HEX firmware. Everything needed is included and no GPL tool is used.

- **Registers by their data sheet names:** every special function register and every field is a name of the language: `TCCR2A.WGM2 = 3`, `OCR1A = 40000`, `T2CON.CKPS = 4`, `PIR4.TMR2IF = False`.
  - Single-bit fields are Booleans; fields of several bits are written read-change-write and range-checked.
  - 16-bit registers are accessed in the byte order the chip needs.
  - Banks on the PIC are selected by the compiler.
  - The IDE completes registers and their fields for the project's chip.
- **Interrupt routines:** `Interrupt Sub TIMER2_COMPA()` on any vector of an AVR, by its data sheet name. On the PIC there is one `Interrupt Sub`, with context saving on midrange, enhanced midrange and PIC18. The build refuses what a routine must not use (strings, `New`, exceptions …), also in the methods it calls.
- **The runtime takes hardware only when the program uses it:** Timer0 (or TCB0) for `Milliseconds`/`Delay`, the serial port for `Print`, the receive interrupt for `Input`. Everything else stays in its reset state, free for your own setup. A conflict is a build error that says what to leave out.
- **Hardware classes as optional helpers:** GPIOPin (with pull-ups), AnalogInput, PWMOutput, I2CBus, SPIDevice, EEPROM, Serial and EmbeddedSystem (time, delay, free memory, restart, interrupts on/off).
- **AVR:** ATmega, ATtiny, tinyAVR 0/1/2, megaAVR 0, AVR Dx/Ex. Compiled with the bundled zig (LLVM AVR back end) and linked with lld; startup code, vectors, helpers and the HEX writer are tsbNeoBasic's own.
- **PIC:** PIC10, PIC12, PIC16 (baseline, midrange, enhanced midrange) and PIC18 including the K42/K83 and Q series. Code generator, assembler and simulator are tsbNeoBasic's own. All 517 PIC18 chips and 566 of 590 PIC10/12/16 chips are covered.
- **Chip definitions:** 285 AVR and 1107 PIC definition files, generated from Microchip's device family packs (Apache 2.0).
- **Simulator:** `tsbneobasic simulate` runs the firmware with models of ports, serial port, ADC, EEPROM, I2C and SPI, and of the timers:
  - AVR: all waveform modes of the classic timers, TCA and TCB;
  - PIC: Timer0, Timer1/3/5 and Timer2/4/6;

  all with their interrupt flags.
- **IDE:** *New project → 8-bit chip (AVR, PIC)*, a chip picker in the build settings, Build makes the HEX file, Run runs it in the simulator, completion and error checks use the chip's own classes and registers.
- **Flashing:** for now outside the IDE, with avrdude (AVR) or MPLAB IPE / a PIC programmer. Flashing from the IDE and the 16-bit PIC chips (PIC24, dsPIC) are on the roadmap.

### Documentation
New sections **docs/avr/** and **docs/pic/**, each complete in itself:
- **registers.md:** registers and fields, interrupt routines, which hardware the runtime uses and when, and the differences from C (avr-gcc, XC8).
- **Tested examples:** 40 kHz PWM with Timer2 on the ATmega328PB, a 1 ms clock and a servo signal on Timer4 of the ATmega2560, TCA0 on the ATmega4809, CCP1 PWM with pin select on the PIC16F18857, 10-bit PWM and a Timer1 tick on the PIC18F45K22.
- Quick start, hardware classes, building/simulating/flashing, and the language on 8-bit chips.

They are also in the IDE's help menu under *Microcontrollers: ESP32 / AVR / PIC*.

### Release build
- The C parts of the x86_64 Linux runtime are built for glibc 2.28, so database projects link and run on older Linux systems too.
- SHA256SUMS lists the checksums of the three packages.

## tsbNeoBasic 0.29.0 (2026-12-03)

### Framework (limitations D-01…D-19 implemented)
- **Timer.CallLater**, **SQLiteBlob**, digit separators in numbers, MsgBox in console programs, socket send queue, special folders.
- **Introspection** for your own and framework classes, including ByRef/ParamArray/array/structure parameters and attributes.
- **StyledText/RTF** with style sheets, tables and pictures (PNG/JPEG/EMF/WMF/DIB), read and written; pictures are shown in TextArea on Linux, Windows and macOS.
- Picture masks and depth, **OpenVector reads EMF**, XPath, keychain, script engine.
- **Databases:** MSSQL, Oracle (ODPI-C), ODBC.
- **Networking:** NTLMv2 authentication.

### Desktop
- **ListBox:** cell formatting, drag and drop (DragRow/DragReorderRows, drag pictures on Windows), clipboard, and program-drawn cells in the toolkit font.
- **HTMLViewer:** script bridge on Windows pages; StatusChanged on macOS.
- **MoviePlayer:** AutoAdjustToMovieSize, step controls, Palindrome, PlaySelection, volume; own controller bar on Windows.
- **Other controls and devices:** NotePlayer, game controllers, OLE automation and OLEContainer (Windows).
- **Windows look:** dark menu bar, combo lists and tooltips.

### Web
- **Security:**
  - The server checks where events come from (Origin) and takes `--allowedhosts` against DNS rebinding.
  - Session cookies are sent HttpOnly with SameSite=Lax.
  - HTMLViewer is sandboxed, and `javascript:` URLs are ignored.
- **Project ports:** WebLivePort, WebSecurePort and WebProtocol; Run in the IDE uses WebDebugPort.
- **Map control:** MapURL, GeocoderURL and AddressLookup, or the environment variables `TSBNB_WEB_MAP_URL`/`TSBNB_WEB_GEOCODER_URL`. The default stays OpenStreetMap.
- **Appearance:** changes reach every open page at once.

### Build and signing
- **`build --sign-key / --sign-alias / --provisioning-profile`** signs with your own certificate:
  - Android: apksigner
  - Windows: osslsigncode or signtool
  - Apple: rcodesign or codesign

  The password is read only from `TSBNB_SIGN_PASSWORD`. Without these options builds are signed as before.
- iOS runtimes build correctly inside the full release build.

### Runtime and compiler
- **`Runtime.CollectCycles`:** an opt-in collector for reference cycles. Programs that don't call it behave exactly as before.
- **ByRef array elements:** they now stay correct when the array is resized during the call. `arr.Ubound(n)` is supported.
- **Dates and currency:** `Date.ShortDate` and the related date properties use the system format; `Locale.Raw` handles currency.
- **Windows:** `Declare` now uses a safe DLL search order.
- **HTTP client:** it never follows an HTTPS→HTTP redirect, and it drops credentials when the host changes.
- **Other fixes:**
  - IPCSocket files are created with mode 0600.
  - Helper threads run with a stack guard.
  - `Ptr.WString` is read as `wchar_t`.
  - Library callbacks run without the lock.
  - MobileLocation reports its errors.
- **Constructors:** a new object is released when its constructor raises an exception.
- **ESP32 and armhf:** builds fixed.

### Validation
- **Anomalies:** all open items B-01…B-28 are resolved. Fixes are listed as A-43…A-60, and defined behaviour as C-28…C-37.
- **Limitations:** section D lists only the remaining limitations.
- **Tests:** 139 passed.

## tsbNeoBasic 0.28.0 (2026-12-02)

### Serial ports (Linux, macOS, Windows)
- **`Serial`, `SerialConnection`, `SerialPort`/`SerialDevice`**: open a port, set baud rate (custom rates too), data bits, parity, stop bits and flow control; read and write like a socket, `DataAvailable` event from a background reader.
- Modem lines (DTR, RTS, CTS, DSR, CD, RI), break, list of available ports.
- Docs: `docs/framework/system.md` (line protocol example, port choice, Raspberry Pi UART, RS-485). Validation D-09.

### Desktop layout
- **Controls on TabPanel/PagePanel pages:** controls nested in the `.tsbnb` layout now belong to their enclosing control. From the moment a window opens, only the controls of the selected page are shown; group box children follow their group box. (A-40)
- **Anchors on Linux (GTK):** `LockRight`/`LockBottom` controls now follow the window correctly when it is enlarged, reduced or maximized; the window no longer grows by itself past the screen. (A-41)
- Docs: `docs/project-format.md` (nesting, `Panel = <n>` is 0-based), `docs/framework/desktop.md`.

### Build
- Release build without warnings (ESP32 runtimes, Windows linker).

## tsbNeoBasic 0.26.0 (2026-12-01)

### Light and dark appearance (all platforms)
- **Project setting `Appearance`** = `System` (default), `Light` or `Dark`: the look when the program starts, applied before `App.Opening`. In the IDE: click `App` in the project tree, the panel **App properties** opens on the right (`App` needs at least one entry, e.g. the event handler `Opening`).
- **Switch while running:** `App.Appearance = AppearanceModes.Dark` / `.Light` / `.System` changes the whole user interface at once.
- `App.IsDarkMode` (the look in effect), `App.SystemIsDarkMode` (the system's own setting), event **`AppearanceChanged(darkMode)`** on every real change.
- Desktop: `IsDarkMode` is no longer always `False`; the system colors (`TextColor`, `FillColor` …) follow the look; windows and canvases repaint after a switch. (A-39)
- Linux (GTK): follows the desktop's color scheme through the XDG portal (KDE, GNOME, Xfce …) and picks the matching light/dark GTK theme for the program only. Windows: dark title bars and controls. macOS: NSAppearance. Android/iOS: app controls, system bars, iOS keyboard. Web: themeable style sheet, `System` follows each browser. Embedded: LVGL theme at run time (`Appearance` replaces `EspTheme`, which still works).
- Docs: `docs/framework/appearance.md`. Known limitations: anomaly D-19.

### Web
- **Project setting `WebPort`** (IDE: App properties): the HTTP port; `--port` and `TSBNB_WEB_PORT` still take precedence. `App.Port` returns the port served.

## tsbNeoBasic 0.25.0 (2026-11-30)

### Web 1 programs
- **One session per page load**, as in Web 1.0: a second browser tab or a reload starts a session of its own (at the default page) instead of showing and operating the same session. A session is reached only with its page's token together with the browser cookie; closing a tab ends its session at once. (A-32)
- **Server timers run as the session that created them** (`Session` and pages in the handler belong to that session, not to the last browser request); timers created without a session (e.g. in `App.Open`) behave as before, and a timer keeps running when its session ends. (A-38)
- **`WebHTMLHeader`** of the project is placed in every page's `<head>` (scripts, meta tags; its own viewport replaces the default one). (A-34)
- **`Session.HashTag`**: the browser reports the part after `#` on load and on every change and raises `HashTagChanged`; setting `HashTag` changes the address. (A-35)

### Framework
- **Folder paths end with a separator**: `NativePath`, `AbsolutePath`, `ShellPath` and `URLPath` of a folder end with `/`, so code that appends names (`f.NativePath + "data/file"`, `"sh " + f.ShellPath + "script.sh"`) works. `URLPath` is percent-encoded; `PathTypeShell` and `PathTypeURL` paths are converted back. (A-33)
- **`DateTime`**: `New DateTime(<integer>)` is seconds since 1970 (the year form needs year, month and day); `DateTime.Timezone` is never Nil. (A-36)
- **Sockets**: `DataAvailable` is not raised on an empty buffer (a handler that read everything with `ReadAll` no longer gets a second, empty event). (A-37)

### Build
- `tools/build-release.sh` checks all prerequisites (macOS SDK, zig, tools, Rust targets) before building and finds the macOS SDK in `~/.cache/macos-sdk` as well.

Every fix has a test; the anomaly list (`docs/validation/*/02-anomal*.md`) and the verification evidence list them as A-32 to A-38.

## tsbNeoBasic 0.24.0 (2026-11-29)

### PDF documents and reports (new)
- **`PDFDocument`** lays out documents with Typst (built in, no installation): `PDFDocument.FromTypst(text)`, data from the program (values, `Date`, `Dictionary`, `JSONItem`, arrays, `RowSet`) via `Data("name")`, additional files, metadata, language, **PDF/A-2b**, `SaveAs`, `ToMemoryBlock`, pages as `Picture` (`PageImage`). Errors raise `PDFException` with the line.
- Built-in fonts: Libertinus Serif, DejaVu Sans Mono, New Computer Modern Math (all permissive licenses, included in `licenses/`); system fonts are found as well.
- **Report designer** in the IDE: *Insert → New project item → Report (PDF)*. Pages at real size (A4, A5, A3, Letter, Legal; portrait or landscape), bands from the palette (page header/footer on every page, report header/footer once, detail band per record of a data source, flowing over pages), texts with fields (`[Customer.Name]`, `[Price:#,##0.00]`, `[page]`, `[pages]`, `[date]`), lines and rectangles, drag and drop, **preview** laid out with sample data.
- In the program: `Dim doc As New PDFDocument(New Invoice)`, `doc.Data("Items") = rs`, `doc.SaveAs(f)`.
- Documentation: `docs/framework/pdf.md`, `docs/ide.md` (Reports).

### Smaller programs
- The compiler generates only the functions a program can reach; one section per function, unused code is removed when linking. Hello world on Linux: 29 MB of code → 1.2 MB. The PDF engine is linked only into programs that use it.

### Shared libraries (project type Library)
- `@Export` of module methods and classes with a C interface (header and a module for tsbNeoBasic programs): all boundary types, handles, callbacks (also kept beyond the call), events, `ByRef` arrays, `WString`, one wrapper per library object. Documentation: `docs/libraries.md`.

### Own project format
- Projects are saved in tsbNeoBasic's own text format (version 2). The IDE converts API 1 projects on opening (the originals are kept in `.tsbnb-v1`); on the command line: `tsbneobasic migrate`.

### Further changes
- Crypto: `rsa` 0.10 – advisory RUSTSEC-2023-0071 is fixed; RustCrypto crates updated.
- Arrays of structures: every element is created (`Dim`, `Redim`, properties, `Static`); `Append`/`Insert` store a copy.
- Assigning a Variant holding a `String()` to a `Variant()` raised no error and crashed; now `TypeMismatchException`.
- New tsbNeoBasic logo and icons (window, start screen, Windows .exe, macOS app).
- Fixes: `MemoryBlock.Ptr`, `IsA` on Variants, `GenerateJSON` with arrays, `Currency` in structures, dates before 1970 on Windows.

The packages are larger than before: the PDF engine is part of the desktop and mobile runtimes (programs contain it only when they use PDF).

Known: Typst brings quick-xml 0.38 (RUSTSEC-2026-0194/0195), used only when a document loads a CSL bibliography style; the update follows upstream.

## tsbNeoBasic 0.23.0 (2026-11-28)

### ESP32 (new)
- New project kind **Embedded**: programs for ESP32, ESP32-S3, ESP32-C3 and ESP32-C6, built into one firmware image with the user's ESP-IDF 5.5 (the runtimes for all four chips are included in the packages).
- Programs **with or without a display**. Displays and touch are configured per project or chosen from board presets: ST7789, ILI9341, ILI9488, ST7796, GC9A01, RGB; XPT2046, FT5x06/FT6x36, GT911, CST816S. LVGL draws underneath, and Noto Sans fonts are generated at build time.
- `Embedded…` controls (label, button, switch, slider, text fields with on-screen keyboard, dropdown, list, chart, tab view, message box …) and screens with navigation. Display pages can be edited in the **designer**.
- Hardware classes: GPIO, PWM, ADC, I2C, SPI, UART, settings in flash, file system, sleep, system information.
- Network: **Wi-Fi**, TCP/UDP, HTTP(S) (mbedTLS with root certificates), SMTP, **MQTT**, SNTP, **Bluetooth LE** (serial service for phone apps).
- IDE: ESP32 projects, choice between QEMU and a serial port, F5 builds, flashes and shows the serial output; crashes are decoded. CLI: `tsbneobasic flash <project> --port … | --qemu`.
- Tested in Espressif's QEMU. Tests on real boards (radio, displays, touch, pins) follow.
- Documentation: `docs/embedded/`.

### Since 0.22.1, besides ESP32
- `SQLiteDatabase` now runs on Turso (pure Rust, AEGIS-256 encryption); `Currency` is exact.
- `PostgreSQLDatabase` and `MySQLCommunityServer` use pure-Rust drivers.
- OpenSSL has been replaced by rustls + ring and RustCrypto.
- `ThreadAccessingUIException` is raised when a thread touches the user interface.
- The Claude assistant in the IDE can continue the previous conversation.
- macOS programs link again from all packages without the macOS SDK.
- The version now goes up by 0.1 with every package build.
- Roadmap: shared libraries with a C interface, PDF with Typst and a report designer, AVR (ATmega328PB, ATmega2560, ATtiny).

Known: `rsa` (Crypto RSA functions) has advisory RUSTSEC-2023-0071, with no fixed version yet.

## tsbNeoBasic 0.22.1 (2026-11-27)

### Fixes
- **Image items in text projects:** `MultiImage=…` entries of the project file were skipped, so images used in code (`p = batt100rest`) gave "unknown identifier". Images are found by file name in the project folder, independent of the path saved on another computer.
- **Web framework:** new `App.SessionAtIndex(index)`, `WebSession.Identifier` (random ID of its own, not the session cookie) and `WebControl.ControlID`.
- **`WebSession.CurrentPage`** now returns the page of the session it is asked on; before, it always returned the page of the current session (wrong for sessions from `SessionAtIndex`).

### Documentation and validation
- Anomalies A-18 and A-19 (fixed), B-26 (open: the port settings stored in the project file are not evaluated; set port, protocol and address with `--port`, `--secureport`, `--maxsockets=0`, `--bind`).
- New test `tests/web/08_session_api`; validation evidence regenerated.

### Packages
`tsbNeoBasic-linux-x64.tar.gz`, `tsbNeoBasic-windows-x64.zip`, `tsbNeoBasic-macos-arm64.zip` (with the iOS runtimes). Check them with `sha256sum -c SHA256SUMS`.

## tsbNeoBasic 0.22.0 (2026-11-27)

### Validation documents for medical device software
- New collection in `docs/validation/` (German and English): tool description, anomaly list, memory safety analysis, cybersecurity analysis, SBOM (CycloneDX), vulnerability scan (RustSec), verification evidence, user validation (IQ/OQ/PQ).
- Generated evidence (`tools/validation-facts.py`): SBOM, `unsafe` inventory, vulnerability scan, test results, package checksums. `SHA256SUMS` is attached to this release.

### Memory safety
- `Minimum \ -1` and `Minimum Mod -1` no longer crash; both code generators give the same result.
- Array sizes that overflow raise `OutOfMemoryException`; the array stays unchanged.
- A destructor that passes `Me` on no longer leaves an invalid reference.
- MemoryBlock: overflow-safe bounds check, allocation failures are reported.
- `Crypto.GenerateRandomBytes` reports errors instead of returning zero bytes.

### Web server
- `--maxsockets` / `--maxsecuresockets` as in Web 1: `0` switches the port off (`--secureport=8081 --maxsocket=0` = HTTPS only), `N` limits the connections. Option names are case-insensitive.
- Session IDs and resource IDs from a cryptographic random source; resources are bound to their session.
- Request limits (header line, header count, body size), read timeout, security headers, HSTS over HTTPS.
- Events for disabled or invisible controls are ignored on the server.
- New `--bind` / `TSBNB_WEB_BIND`; optional limits `TSBNB_WEB_MAX_CONNECTIONS`, `TSBNB_WEB_MAX_SESSIONS`, `TSBNB_WEB_READ_TIMEOUT`.

### Other fixes
- `TCPSocket.Read(count)` returns exactly `count` bytes.
- The macOS package now contains the iOS runtimes (device and both simulators).
- IDE: "Open in browser" on Windows without the command shell.
- Corrected language and framework documentation.

### Packages
`tsbNeoBasic-linux-x64.tar.gz`, `tsbNeoBasic-windows-x64.zip`, `tsbNeoBasic-macos-arm64.zip`: IDE, compiler, zig as linker and runtimes for every target. Check them with `sha256sum -c SHA256SUMS`.

## tsbNeoBasic 0.21.0 (2026-11-27)

tsbNeoBasic 0.21.0 – mobile apps, a much better IDE, and the open framework gaps closed.

Unpack the package for your system and start `tsbneobasic-ide` (macOS: `tsbNeoBasic.app`). Each package contains the compiler, the IDE, zig as linker and the runtimes for all targets – now including Android.

### Mobile apps (new)
- Mobile projects with screens, a native toolkit (no Java code; only tiny generated stubs) and the usual controls: buttons, labels, text fields, switches, sliders, segmented buttons, tables, tab bar, navigation, dialogs, action sheets, toasts.
- Hardware: permissions, sensors, location, device info, pictures/camera, Bluetooth LE (Android and iOS), classic Bluetooth (Android).
- Android: builds one APK for phones and the emulator; the IDE runs it on a device or emulator and shows its output.
- iOS: prepared on Linux (UIKit host, app bundles, simulator runs) – **not yet tested on a Mac**; building needs Xcode.
- App name, identifier, version, icon, launch screen and permission texts in the IDE's build settings.
- IDE: mobile designer with device sizes, portrait/landscape and a preview with edge anchors.

### IDE
- Copying works: the system clipboard was not compiled in before. Errors and output have *Copy all*, right-click copy, selectable lines.
- Errors name their place: item, method, line in the method and file:line – also in the build output; a click jumps there.
- Project tree: rename items (declaration, file, project file and, optionally, all references) and members; delete items.
- Edit menu: undo/redo of project changes (insert, delete, rename, add item, save).
- Style editor for web styles: colors, font, size, bold/italic/underline, alignment, opacity, border, radius, padding, normal and mouse-over look, preview, resulting CSS. Also for API1 styles.
- Menu editor: the menu bar as it appears, entries and submenus, separators, shortcuts (Ctrl/Cmd, Shift), check marks, kinds (Quit, Preferences …), move, delete, undo.
- Inspector shows all properties of a control (unset ones greyed with their default) – no more "Add property".
- Segment table for segmented controls (caption, selected, enabled, width) instead of a raw text value.
- Run with a red arrow, Stop as a black square on light green.
- Edge anchors (lock edges) for controls, also on web pages.

### Language and framework
- Private/Protected enforced, nested modules, GoTo/labels, Shared properties, delegate signature checks and WeakAddressOf, clear report on stack overflow, Declare WString/CFStringRef and Ptr writes.
- Text encodings, Shell events in asynchronous mode, Graphics Translate/Rotate/Scale/Clip/SaveState, App.CurrentThread, System.Version/CommandLine.
- Time zones with daylight saving rules (DateTime.Timezone) and locales (separators, currency, localized dates, number formatting and parsing).
- TrayItem (Linux StatusNotifierItem incl. context menu via the panel, Windows, macOS) and printing (OpenPrinterDialog/OpenPrinter, NextPage, PrinterSetup, page setup dialog).
- Menu shortcuts with Shift.

### Fixes
- **TCPSocket.Write on a socket that is not connected raised an exception**; the data is now lost silently as in API1. Before, an event handler that writes and then waits in `While Not socket.IsConnected` was ended early and the program went on as if connected.
- macOS programs failed to link after the time zone work (CoreFoundation); fixed.
- A delegate call kept its target object alive (memory leak); fixed.

### Tested
Linux: the full test suite with both code generators, the IDE, tray item and printing (as PDF). Android: emulator. Windows and macOS: packages and programs are built and linked for all targets, but tray item, printing and the new IDE features were not run on those systems yet.

## tsbNeoBasic 0.20.0 (2026-11-26)

tsbNeoBasic 0.20.0 – the first release under the new name.

tsbNeoBasic (by tsbSoftware) is a new implementation of an object-oriented BASIC language at the 2019 language level, with a new compiler and a runtime written in Rust. It reads and compiles API 1 / Web 1 text projects and has a readable project format of its own. Documentation: see `docs/` in the repository.

### New name

The product was called tsbKompbasc before. Everything is renamed: compiler `tsbneobasic`, IDE `tsbneobasic-ide`, project files `.tsbnbproj` / `.tsbnb`, environment variables `TSBNB_*`. Projects in the old format (`.tsbkproj` / `.tsbk`), the old `TSBK_*` variables and the settings of the old IDE keep working.

### IDE

- Panels for project items, properties and output fold away (arrow, Ctrl+1/2/3); menu bar with File, Insert, Project, View and Help
- **Build settings per project**: targets (Linux x64/ARM64/ARM 32-bit, Windows x64, macOS Intel/Apple Silicon), debug or release, output folder – Build makes every chosen target
- Code completion opens while typing and after “.”; built-in types, keywords, functions and objects such as `System.`, `Integer.`, `Color.`; only types after `As` / `New`; enum values
- Insert: subclass, thread, timer, menu bar, web style; shared methods and properties, computed properties, delegates, enumerations, structures, external methods, menu handlers
- Designer: zoom (Ctrl+wheel, fit), palette with live previews, search and drag & drop, complete desktop and web palettes (including server-side Timer, Thread, sockets, Shell), radio group editor
- Line numbers count from the start of each method, in the editor and the error list

### Compiler and runtime

- Web: `WebSlider`, password fields (`WebTextField.Password`), vertical scroll bars and sliders, radio group selection; `ValueChanged` no longer fires while a page is being built (crash fix)
- A bare project file name (`tsbneobasic check App.tsbnbproj`) works

### Packages

Unpack and start `tsbneobasic-ide` – everything is included (compiler, IDE, zig as linker, runtimes for all targets). Every package builds programs for Linux (x64, ARM64, ARM 32-bit), Windows x64 and macOS (Intel, Apple Silicon).

- `tsbNeoBasic-linux-x64.tar.gz` – Linux x64 (glibc ≥ 2.28)
- `tsbNeoBasic-windows-x64.zip` – Windows x64
- `tsbNeoBasic-macos-arm64.zip` – macOS Apple Silicon (macOS 11 or later); start `tsbNeoBasic.app`. The package is not notarized: right-click → Open (macOS 15: System Settings → Privacy & Security → Open Anyway), or `xattr -dr com.apple.quarantine tsbNeoBasic-macos-arm64`.

tsbNeoBasic is a product of tsbSoftware and has no connection to Xojo, Inc.; no source code, libraries or software components of Xojo, Inc. were used.

## tsbKompbasc 0.1.1 (2026-11-25)

tsbKompbasc 0.1.1

**Neu**
- IDE: „Item hinzufügen“ kennt jetzt auch **Thread** (Klasse mit `Inherits Thread` und `Run`-Event).
- IDE: breitere Dialoge, **Größe einstellbar** (Einstellungen → Größe 100–250 %, auch Strg + / Strg −), wird gespeichert.
- Interne Bestandteile umbenannt (`tsbk_*`). Umgebungsvariablen heißen jetzt `TSBK_*` (z. B. `TSBK_LINKER`, `TSBK_NO_GUI`, `TSBK_RT_DIR`).

**Pakete** – entpacken, `tsbkide` starten; alles Nötige ist enthalten (Compiler, IDE, zig als Linker, Runtimes für alle Ziele).
- `tsbKompbasc-linux-x64.tar.gz` – Linux x64 (glibc ≥ 2.28)
- `tsbKompbasc-windows-x64.zip` – Windows x64
- `tsbKompbasc-macos-arm64.zip` – macOS Apple Silicon (ab macOS 11): Ordner mit IDE, Compiler, Runtimes und zig; Start mit `tsbKompbasc.app`. Erster Start: Rechtsklick → „Öffnen“ (macOS 15: Systemeinstellungen → Datenschutz & Sicherheit → „Dennoch öffnen“), oder `xattr -dr com.apple.quarantine tsbKompbasc-macos-arm64`. **Paket am 26.11. ersetzt** (das erste war unvollständig).

Jedes Paket baut Programme für Linux (x64, arm64, armhf), Windows x64 und macOS (Intel, Apple Silicon).

## tsbKompbasc 0.1.0 (2026-11-25)

Erste Version von tsbKompbasc: Compiler und IDE.

**Pakete** – entpacken, `tsbkide` starten. Alles Nötige ist enthalten (Compiler, IDE, zig als Linker, Runtimes für alle Ziele), nichts nachinstallieren.

- `tsbKompbasc-linux-x64.tar.gz` – Linux x64 (glibc ≥ 2.28)
- `tsbKompbasc-windows-x64.zip` – Windows x64
- `tsbKompbasc-macos-arm64.zip` – macOS Apple Silicon (ab macOS 11; beim ersten Start Rechtsklick → „Öffnen“, da nicht mit Developer-ID signiert)

Jedes Paket baut Programme für Linux (x64, arm64, armhf), Windows x64 und macOS (Intel, Apple Silicon).

