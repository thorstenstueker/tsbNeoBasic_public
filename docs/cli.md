# The command line compiler `tsbneobasic`

`tsbneobasic` (`tsbneobasic.exe` on Windows) loads, checks, builds and runs projects.
It also creates and converts them. The IDE uses the same compiler, so a project that
builds in the IDE builds here too, and the other way round.

```sh
tsbneobasic <command> [options] <project> …
tsbneobasic --help
tsbneobasic <command> --help
tsbneobasic --version
```

`--version` prints the version, the build date and the manufacturer with the address for
security incidents and vulnerabilities (`-V`: the version only). The build date is the date of
the last commit of the sources, or `SOURCE_DATE_EPOCH` when set, so the same sources always give
the same program.

## The project argument

Wherever a command takes a project, you can pass:

- a tsbNeoBasic project file (`*.tsbnbproj`; older `*.tsbkproj` files are read too)
- an API 1 / Web 1 text project (`*.xojo_project`)
- a binary project file (`*.xojo_binary_project`). It is only read in part, see
  [compatibility](compatibility.md#project-files).
- a **folder** that contains exactly one of these files

If the folder contains several project files, name the file. XML projects
(`.xojo_xml_project`) are rejected. Save them as text projects in the original
environment first.

## Error messages

Errors are printed to standard error in the usual compiler form:

```text
path/to/Item.tsbnb:12:5: error: unknown method `Foo`
    what to do [E203]: Check the spelling. A method of a module may need its module: `Module.Method`; …
```

The second line says what to do. The code in brackets stays the same between versions, also when
the wording changes. The IDE shows the advice under each error.

The line number refers to the item file. For API 1 text projects it is the line in the
original `.xojo_code`/`.xojo_window` file. A command that finds errors ends with exit
code 1. Informational messages start with `note:`.

### Errors as JSON

For editors, build scripts and AI tools, `check --json` and `build --json` write one document to
the standard output:

```json
{
  "version": 1,
  "ok": false,
  "messages": [
    {"severity": "error", "file": "path/to/App.tsbnb", "line": 4, "column": 11, "message": "unknown identifier `cuont`", "code": "E202", "advice": "Check the spelling. …"}
  ]
}
```

`severity` is `error`, `warning` or `note`; a message without a place has no `file`, `line` and
`column`; `code` and `advice` belong to errors of the compiler. `column` is 0 when it is not known. A
successful `build` adds `built`, the path of the program. The exit code is the same as without `--json`.

## Commands

### `check`: check without building

```sh
tsbneobasic check <project> [--parse-only] [--report-usage | --json]
```

Loads the project and lists its items with their member and control counts. Then it
checks the syntax of every method, property, event definition, delegate and declare.
If there are no syntax errors, it type-checks the whole project, the same way as for a
debug build on this computer. Prints `ok` and exits with 0 if there are no errors.

`check` and `build` warn when a name of the program hides a module – a control, a global
member of a module, or a member of a class with the name of a module of the project or the
framework. Where that name is seen, `Name.Member` means the control or member, not the module;
without the warning the mistake would show only at the use (“has no member …”), or not at all
when the control happens to have such a member:

```text
Shop.tsbnb:4:1: warning: the control `Prices` on `Shop` hides the module `Prices` (Prices.tsbnb) in the code of `Shop`: there `Prices.…` means the control – rename one of them
```

A parameter or local variable that hides a property, method or constant of its own class or
module is reported as well, as names ignore case: in a method with a parameter `member`, `Member`
means the parameter. Nothing is reported where the code also names the hidden one
(`Self.Member = member`). A value compared with itself (`Member = member`) is reported too:

```text
Rule.tsbnb:6:41: warning: the parameter `member` hides the property `Rule.Member` here: `Member` means the parameter – write `Self.Member` for the property, or rename the parameter
Rule.tsbnb:7:12: warning: `Member = member` compares a value with itself – `Self.Member` is the property
```

They also warn about texts that look like secrets, because anyone can read them in the program
with `strings`: a String constant, variable or property named like `password`, `apikey`,
`secret`, `token` (also `passwort`, `kennwort`, `pwd`, `privatekey`, `accesskey`) that gets a
text of 4 or more characters, a PEM private key, or a long random-looking text (24 to 200
characters without spaces, upper and lower case and digits; not names made of words such as
`org.freedesktop.DBus.Properties2`). A text joined with more
(`"psk=" + password`) is not reported by its name, and constants marked `@Secret`
([language/variables.md](language/variables.md#secret-constants-secret)) are not reported:

```text
App.tsbnb:12:18: warning: a text given to `Password` in `App` looks like a secret; it can be read in the program with `strings`: mark it `@Secret` (obfuscated) or keep it outside the program
```

[Adds](adds/README.md) that do not fit are reported as well: one that `add.toml` says is needed and that
is missing, two that exclude each other, one for another kind of project, a manifest without a version.

Warnings do not stop the build.

| Option | Meaning |
|---|---|
| `--parse-only` | Check the syntax only and skip the type check. |
| `--json` | Errors, warnings and notes as one JSON document on the standard output, see [JSON](#errors-as-json). |
| `--report-usage` | Also print which framework classes, controls, superclasses, functions and members the project uses, and how often. This is useful to see which parts of the framework a project depends on. |

### `build`: compile into an executable

```sh
tsbneobasic build <project> [--target <target>] [--release] [-o <dir>] [--backend cranelift|c] [--emit-obj] [--debugger] [--sbom-format cyclonedx|spdx] [--json]
                  [--sign-key <key> [--sign-alias <alias>] [--provisioning-profile <file>]]
```

| Option | Meaning |
|---|---|
| `--target <t>` | `linux-x64`, `linux-arm64`, `linux-armhf`, `windows-x64`, `macos-x64` or `macos-arm64`. The Rust target triple (e.g. `x86_64-pc-windows-gnu`) is accepted too. Default: the computer you are on. See [targets.md](targets.md). Mobile projects: `android`, `android-arm64`, `android-x64`, `ios`, `ios-sim`, `ios-arm64`, `ios-sim-arm64` or `ios-sim-x64`; default `android`. They do not run on the desktop (see [mobile/building-and-running.md](mobile/building-and-running.md)). |
| `--release` | Optimized build. Without it you get a debug build: the code generator does not optimize, and the compile-time constant `DebugBuild` is `True`. |
| `-o`, `--out <dir>` | Output folder. Default: `<project folder>/build/<target>/`. |
| `--backend <b>` | Code generator: `cranelift` (default) or `c`. `linux-armhf` always uses `c`. Asking for `cranelift` there is an error. |
| `--emit-obj` | Keep the intermediate object file `<name>.o` (and `<name>.c` with the C backend) in the output folder. |
| `--debugger` | Build for the [debugger of the IDE](ide.md#debugger): the methods of the project report their lines and variables. Larger and slower; not together with `--release`, not for passing on. Has no effect on microcontrollers. |
| `--json` | Errors, warnings, notes and the built file as one [JSON document](#errors-as-json). |
| `--sbom-format <f>` | The bill of materials next to the program: `cyclonedx` (CycloneDX 1.6, `<name>.cdx.json`, the default) or `spdx` (SPDX 2.3, `<name>.spdx.json`). |
| `--sign-key <key>` | Sign the result with your own key: an Android keystore (`.jks`, `.keystore`, `.p12`; the APK is signed again with apksigner instead of the debug key), a Windows code signing certificate with its key (`.pfx`/`.p12`; osslsigncode on Linux and macOS, signtool on Windows), an Apple developer certificate (`.p12`, signed with rcodesign on every system; on a Mac also the name of a keychain certificate, signed with codesign; macOS programs get the hardened runtime). The password comes from `TSBNB_SIGN_PASSWORD`. Linux programs have no signature format; sign the package instead. Without the option nothing changes (debug key, ad hoc or unsigned). |
| `--sign-alias <alias>` | Android: the key in the keystore. |
| `--provisioning-profile <file>` | iOS devices: the `.mobileprovision` to embed; its entitlements are used for the signature. |

On success, the command prints `built <path of the executable>`. For mobile projects this
is the APK or the `.app` bundle.

Next to the program it writes its bill of materials (SBOM), `<name>.cdx.json`: the program with
its manufacturer, version, licence and hash, the Adds, the runtime packages whose code is in this
program, and the native libraries it opens with `Declare`. Manufacturer and licence come from the
[project settings](project-format.md#the-project-file). For the same document from every build set
`SOURCE_DATE_EPOCH` (its time stamp). See
[validation/en/05-sbom.md](validation/en/05-sbom.md#bill-of-materials-of-each-program).

The executable is named after the project. The first of the project settings
`LinuxX86AppName`, `WindowsAppName`, `MacOSXAppName` and `AppName` that is not empty
gives the name, without `.exe`/`.app`. If none is set, the name of the project file is
used. On Windows the name gets `.exe`.

A `Library` project gives a shared library instead (`lib<Name>.so`, `<Name>.dll` +
`<Name>.lib`, `lib<Name>.dylib`), its header `<Name>.h` and the module `<Name>Library.tsbnb`
for tsbNeoBasic programs; for iOS a static library `lib<Name>.a` and the header. See
[libraries.md](libraries.md).

If the project has syntax or type errors, nothing is built.

### `run`: build for this computer and start

```sh
tsbneobasic run <project> [--release] [--backend cranelift|c] [-- <program arguments>…]
```

Builds for the host into the default output folder and starts the program. Arguments
after `--` are passed to the program. `tsbneobasic run` ends with the exit code of the
program. Mobile apps are run from the IDE instead (see
[mobile/building-and-running.md](mobile/building-and-running.md#running-from-the-ide)); they do
not run on the desktop.

```sh
tsbneobasic run Tools/Converter -- input.csv output.csv
```

### `test`: run the project's tests

```sh
tsbneobasic test <project> [--filter <text>] [--release] [--backend cranelift|c]
```

Runs the methods marked `@Test`: a `Sub` (or `Function`) without parameters in a module, or a
`Shared` one in a class. The project is built for this computer into a folder of its own
(removed afterwards) as a program that does not start the application – the `App` object is
created, but `Run`, `Open` and the event loop do not happen; a desktop program runs without
windows on the screen (headless), a web program starts no server. Then every test runs; a test
fails when an exception escapes it, with the exception's message. Console, desktop and web
projects.

The checks of the module `Assert` raise an `AssertionFailedException` that names what was
expected ([system.md](framework/system.md#assert)):

```basic
Module PriceTests
  @Test
  Sub AddsTax()
    Assert.AreEqual(11.9, Prices.Gross(10), 0.001)
  End Sub

  @Test
  Sub RoundsDown()
    Assert.AreEqual(0.01, Prices.Gross(0.01), "Gross(0.01)")
  End Sub
End Module
```

```text
$ tsbneobasic test Shop
ok    PriceTests.AddsTax
FAIL  PriceTests.RoundsDown: Gross(0.01): expected 0.01, got 0.02
1 passed, 1 failed
```

The exit code is 1 when a test failed (or `--filter` matched none), 0 otherwise – for scripts.
`--filter` runs only the tests whose name (`Module.Method`) contains the text (upper and lower
case alike). A method marked `@Test` that cannot be one (with parameters, `Private`, not
`Shared` in a class) is reported and nothing is built.

### `trace`: traceability matrix

```sh
tsbneobasic trace <project> [--format md|csv|json] [-o <file>] [--run-tests] [--backend cranelift|c]
                            [--requirements <file>] [--risks <file>] [--strict]
```

Writes the matrix requirement → code → test → risk that IEC 62304 and the CRA ask for, from
two attributes in the code:

* `@Requirement SRS-12, SRS-13` on a method, property, constant or on a whole class or module:
  this code implements the requirements; on a method marked `@Test`: this test checks them.
* `@Risk R-7`: this code is a risk control measure for the risk (on a test: the test checks the
  control).

`@Requirement("SRS-12")` is read the same way. Ids are any words without spaces or commas;
they are compared exactly.

```basic
Module Dosing
  @Requirement SRS-2, SRS-3
  @Risk R-1
  Function DoseFor(weight As Double In kg) As Double In mg
    …
  End Function
End Module

Module Tests
  @Test
  @Requirement SRS-3
  @Risk R-1
  Sub DoseIsCapped()
    …
  End Sub
End Module
```

```text
$ tsbneobasic trace Dosing --run-tests --requirements requirements.csv
| Requirement | Code | Tests | Risks |
|---|---|---|---|
| SRS-2 | `Dosing.DoseFor` (Dosing.tsbnb:9) | `Tests.DoseIsWeightTimesFactor` passed | R-1 |
| SRS-3 | `Dosing.DoseFor` (Dosing.tsbnb:9) | `Tests.DoseIsCapped` passed | R-1 |
| SRS-5 | — | — | — |
…
## Findings
* requirement SRS-5: no code marked with it
```

* `--run-tests` runs the tests as `test` does and writes each test's result (passed, FAILED,
  not run) into the matrix.
* `--requirements` and `--risks` name files with the ids that must be covered: the first column
  of each line (`;`, `,` or a tab separate columns, so a CSV export of the requirements list
  works; `#` starts a comment, a first column `ID` is skipped). Ids in the list without code or
  test, and ids in the code that are not in the list, become findings.
* Findings: a requirement without code or without a test, a failed test, a risk without a
  control or with an untested control, ids not in the lists. They are part of the matrix and are
  also printed as warnings; `--strict` makes the exit code 1 when there are any (for a release
  script).
* `--format csv` writes one line per requirement or risk and place (`kind;id;place;file;line;
  test;result;linked`), `--format json` the same as a document for other tools (a CRA or QMS
  tool, a document generator). `-o` writes to a file instead of the standard output.

### `flash`: put an embedded program on a board, or run it in QEMU

```sh
tsbneobasic flash <project> [--target esp32|esp32s3|esp32c3|esp32c6] [--port <serial port>] [--monitor <serial port>] [--qemu] [--seconds <n>] [--release]
                          [--programmer <name>] [--baud <n>] [--fuse <field>=<setting>] [--power <volts>]
```

For an AVR chip the command writes the program through `--port` with the Arduino bootloader, an
Arduino as ISP programmer or a UPDI adapter, reads it back and compares. `--baud` and
`--fuse` are for AVR only ([avr/building-and-running.md](avr/building-and-running.md#flashing)).

For a PIC chip `--programmer` names the programmer (`pickit5`, `pickit4`, `snap` …); the `ipecmd` of an installed
MPLAB X writes the chip, `--power` has the programmer supply it
([pic/building-and-running.md](pic/building-and-running.md#flashing)).

For a SAM chip the command builds the firmware and copies it to the drive of the board's UF2
bootloader; `--port` names the drive when there are several
([sam/building-and-running.md](sam/building-and-running.md#flashing)). `--monitor` then shows what the
board sends on that serial port, for `--seconds` or until Ctrl+C.

For an ESP32 it builds the firmware and flashes it through `--port` (for example
`/dev/ttyUSB0` or `COM3`), then shows the board's serial output until Ctrl+C. With `--qemu` it
runs the firmware in Espressif's QEMU instead (ESP32, ESP32-S3, ESP32-C3). `--seconds` stops
after that time. The firmware is built in an empty folder every time
([deterministic builds](targets.md#deterministic-builds)). See [embedded/README.md](embedded/README.md).

### `api`: what the framework has

```sh
tsbneobasic api <project> [<name>] [--find <text>] [--own] [--source]
tsbneobasic api <project> --add <Add>
```

Shows what really exists for the kind of the project (desktop, web, console or mobile): the
classes and modules of the framework and of the project, with the declarations of their events,
methods, properties, constants and enumerations as they are written in the framework's source.
It is meant for looking something up quickly, and for AI assistants (see
[The Claude assistant](ide.md#the-claude-assistant)), which use it instead of guessing.

| Call | Prints |
|---|---|
| `api <project>` | All classes and modules |
| `api <project> ListBox` | The class with its own and its inherited members (`--own`: only its own) |
| `api <project> ListBox.AddRow` | One member, with all overloads, also when inherited |
| `api <project> ListBox.AddRow --source` | The same with each member's source as the framework writes it (members implemented in the runtime show their runtime call) |
| `api <project> --add tsbzip` | What an [Add](adds/README.md) of the project offers: version, licence, and its classes and modules with their public members |
| `api <project> --find Cell` | Every class, module, member and global function (`EncodeBase64`, `Microseconds` …) whose name contains the text |

A name that does not exist is reported as such, with similar names, and with a note for names of
later versions of the language (`DesktopListBox` …), of Web 2.0 (`WebDataSource`) or of the
original iOS framework (`iOSTable` …), and for classes that exist only in another kind of
project. Methods of the
built-in types (`String`, `Integer` …) are part of the compiler and are described in the
[language reference](language/README.md). The built-in global functions (`Mid`, `NthField` …) are
part of the compiler too; `api` shows their declarations (not for AVR, PIC and SAM chips, which have a
smaller set). Exits with 1
when the name was not found.

```sh
$ tsbneobasic api MyMobileApp iOSTable
`iOSTable` does not exist in tsbNeoBasic's mobile framework (nor in the project).
Note: `iOS…` classes belong to the original product's iOS framework. tsbNeoBasic mobile projects use their own mobile framework (Mobile… classes) – only the language is the same.
Similar names: MobileTable, MutableMemoryBlock
```

### `coverage`: which framework entries the tests use

```sh
tsbneobasic coverage [<folder> …] [--system android|ios] [-o <report.md>] [--baseline <file>] [--write-baseline <file>]
```

Analyses every project below the folders (default `tests`) and writes down which entries of
the framework – the list of `api`: events, methods, properties, constants, enumerations – the
project's own code uses: calls, reads or writes, handles (events), names (constants). An entry
counts as covered when a test project whose framework contains it uses it; a member used
through a subclass counts for the class that declares it. The report (Markdown) gives the
share per framework part, the entries not covered per class, and the projects that could not
be analysed (with their first error). It shows the gaps; whether a test checks what it uses is
up to the test.

`--system` counts for one mobile system: only console programs and mobile apps below the folders, without the
tests that do not run there (a file `only.txt` names the systems of a test, `android.txt` or `ios.txt` says why it
cannot run on that one). `tsbneobasic coverage tests/lang tests/mobile --system android` is
[docs/validation/generated/coverage-android.md](validation/generated/coverage-android.md).

`--write-baseline` writes the entries not covered into a file (one per line,
`<part> Class.Member (Kind)`); `--baseline` exits with 1 and names every entry that is not
covered and not in that file; it also exits with 1 when a project could not be analysed,
because what that project uses would be missing from the count. A program next to a library
project (`tests/lib/<case>/app`) is analysed with the module `<Name>Library.tsbnb` that
`build` writes for the library, as the library test does. The repository keeps its known gaps in
`tests/coverage-baseline.txt`, and `tools/build-release.sh` refuses to build a release when a
new framework entry has no test or a test project cannot be analysed. After adding tests, write the baseline again (it only
shrinks). The current report: [docs/validation/generated/coverage.md](validation/generated/coverage.md).

### `new`: create a project

```sh
tsbneobasic new <folder> [--kind desktop|web|console|mobile|embedded|embedded-display|mcu|avr|pic|sam|library]
```

Creates a tsbNeoBasic project in a new or empty folder. The project is named after the
folder. Only letters, digits and `_` are kept. The default kind is `desktop`.

| Kind | Files created |
|---|---|
| `console` | `App.tsbnb` (`Inherits ConsoleApplication`, a `Run` handler that prints a greeting) |
| `desktop` | `App.tsbnb` (`Inherits Application`), `Window1.tsbnb` with one button; `DefaultWindow = Window1` |
| `web` | `App.tsbnb` (`Inherits WebApplication`), `Session.tsbnb` (`Inherits WebSession`), `WebPage1.tsbnb` with one button; `DefaultWindow = WebPage1` |
| `mobile` | `App.tsbnb` (`Inherits MobileApplication`), `Screen1.tsbnb` with a label and a button; `DefaultWindow = Screen1` (see [mobile/README.md](mobile/README.md)) |
| `embedded` | an ESP32 program without a display: `App.tsbnb` (`Inherits EmbeddedApplication`) that prints the chip and the uptime every second; `EspChip = esp32s3` (see [embedded/README.md](embedded/README.md)) |
| `mcu`, `avr`, `pic`, `sam` | a program for a chip without an operating system: `App.tsbnb` that prints the chip and blinks a pin ten times; `MCU = ATmega328P` (`mcu`, `avr`), `MCU = PIC16F1847` (`pic`) or `MCU = ATSAMD21G18A` (`sam`) (see [avr/README.md](avr/README.md), [pic/README.md](pic/README.md), [sam/README.md](sam/README.md)) |
| `library` | a shared library: `Exports.tsbnb`, a module with two `@Export` functions (see [libraries.md](libraries.md)) |
| `embedded-display` | an ESP32 program with a display: `App.tsbnb`, `Screen1.tsbnb` (`EmbeddedScreen`) with a label and a button; `EspBoard = qemu` to start with, `DefaultWindow = Screen1` |

The command refuses to write into a folder that is not empty.

### `add`: add an item

```sh
tsbneobasic add <project> <kind> <name> [--super <superclass>] [--folder <folder>]
```

Adds a new item file to a project. This works for tsbNeoBasic projects and for API 1 /
Web 1 text projects. For API 1 text projects, the new item is also added to the
manifest. The name must start with a letter or `_` and may contain letters, digits and
`_`. It must not be in use already.

`--folder` puts the item file into a folder below the project folder (made if needed, for
example `--folder Pages/Admin`); tsbNeoBasic projects only. The folder must be one the
compiler reads items from: at most four levels deep, no part starting with `.` and none named
`build` (see [Folder layout](project-format.md#folder-layout)).

| Kind | Creates |
|---|---|
| `class` | an empty class |
| `subclass` | a class with `Inherits <superclass>`. `--super` is required. |
| `thread` | `Inherits Thread`, with an empty `Run` event handler |
| `timer` | `Inherits Timer`, with an empty `Action` event handler |
| `module` | an empty module |
| `interface` | an empty interface |
| `window` | a desktop window, 600 × 400 |
| `container` | a container control, 300 × 200 |
| `menubar` | a menu bar with File (Quit) and Edit (Undo, Cut, Copy, Paste, Delete, Select All) |
| `webpage` | a web page, 600 × 400 |
| `webdialog` | a web dialog, 400 × 300 |
| `webcontainer` | a web container, 300 × 200 |
| `webstyle` | `Inherits WebStyle`, with the two CSS functions a style needs |
| `screen` | a mobile screen, 360 × 640; in an embedded project an `EmbeddedScreen` as large as the display |

```sh
tsbneobasic add MyApp subclass ClientSocket --super TCPSocket
tsbneobasic add MyApp thread Importer
tsbneobasic add MyApp webpage LoginPage --folder Pages
```

### `adds`: source code that extends a project

An [Add](adds/README.md) is a folder with tsbNeoBasic source code that is copied into the project
folder and compiled into the program. In the IDE: **Insert → Insert Add …**.

```sh
tsbneobasic adds list <project or folder with Adds>
tsbneobasic adds insert <project> --from <folder with Adds> <name>…
tsbneobasic adds outdated <project> --from <folder with Adds>
tsbneobasic adds update <project> <name> --from <folder with Adds> [--force] [--no-test]
tsbneobasic adds new <folder>
```

| Command | What it does |
|---|---|
| `list` | The Adds of a project, or those in a folder, with version, project types and the Adds they need. |
| `insert` | Copies the named Adds and the Adds they need. Nothing is copied when one of them does not fit: another project type, a name the project uses already, an Add it cannot be combined with, a file that does not match `SHA256SUMS`. |
| `outdated` | Lists the Adds of the project that have a newer version in the folder; exit code 1 when there are any. |
| `update` | Replaces the folder of an Add, then checks the project and runs its tests; when they fail the old version comes back (`--no-test`: without this). When you changed files in it, or added some, the command names them and stops; `--force` replaces it anyway. |
| `new` | Starts an Add of your own: `add.toml`, `README.md`, a module and a test. |

`--from` is the folder that contains the Adds, for example the unpacked `addInstall.zip`, or a git
repository: `https://host/adds.git`, `ssh://…` or `git@host:…`, with `#v1.2` for a tag or branch (the
program `git` must be installed; it uses the access you have set up for it).

**What describes an Add.** Its folder has a description, `LIESMICH.md` or `README.md`, that is read
like this:

```text
# tsbzip – ZIP archives                                  title
Version 1.0.1 · Project types: console, desktop, web     version and project types
- **Needs tsbaes** (class `TsbAes`).                     Adds it needs
- **Not together with otherzip** …                       Adds it cannot be combined with
```

(German: `Projektarten:`, `Braucht`, `Nicht zusammen mit`.) A file `add.toml` can say the same and
wins over the description:

```toml
version = "1.0.1"
title = "ZIP archives"
kinds = ["console", "desktop", "web"]
needs = ["tsbaes"]
conflicts = []
licence = "MIT"
```

Test programs in the Add's folder (folders with a project file of their own) and hidden files are
not copied.

### `import`: convert an API 1 / Web 1 project

```sh
tsbneobasic import <project> <output folder> [--verify]
```

Writes a new tsbNeoBasic project into the output folder:

- one `.tsbnb` file per item
- pictures and sounds copied to `Resources/` and listed in the project file
- every project setting copied to the `.tsbnbproj` file, except those only the original
  IDE used (`RBProjectVersion` and the like)

The original project is not changed. With `--verify`, the new project is loaded again
and every item is compared with the original: members, attributes, layouts and code.
Differences are printed as `verify: …` lines, and the exit code is then 1. If there are
none, the command prints `verified: every item is identical after the conversion`.

### `migrate`: bring a project to the current format

```sh
tsbneobasic migrate <project>
```

Converts a tsbNeoBasic project of format version 1 (layouts as `Begin … End` blocks) to
the current format, in place. Only the layout blocks and the project file's first line
change; the code stays as it is. Every converted item is loaded again and compared with
the original, and nothing is written if one differs. The original files are kept in
`.tsbnb-v1` in the project folder. The IDE does the same when it opens such a project.
See [the project format](project-format.md#projects-of-format-version-1).

### Diagnostic commands

These print internal data. They are meant for finding problems in the compiler or in a
project, and their output format can change.

| Command | Prints |
|---|---|
| `dump-source <project> [--item <name>]` | Every item as the compiler sees it after loading: layout objects with their properties, and each member with its kind, attributes and source lines (with the line numbers used in error messages). |
| `dump-ast <project> [--item <name>]` | The syntax tree of every method and event handler. |
| `dump-ir <project>` | The typed intermediate representation after the type check, function by function. |
| `dump-binary <file> [--all]` | The raw block structure of a binary project file. `--all` also shows the inspector metadata. |

## Environment variables

Each variable has a `TSBNB_` name. The older `TSBK_` names (e.g. `TSBK_LINKER`) are
still accepted.

### Used by the compiler

| Variable | Meaning |
|---|---|
| `TSBNB_LINKER` | Linker command used instead of the automatic choice, for example `TSBNB_LINKER="zig cc -target x86_64-linux-gnu"`. It is split at spaces: the first word is the program, the rest are arguments. |
| `TSBNB_CC` | C compiler for the C backend, given the same way. |
| `TSBNB_RT_DIR` | Folder with the runtime libraries. The compiler searches `$TSBNB_RT_DIR/<triple>/libtsbnb_rt.a`, then `$TSBNB_RT_DIR/libtsbnb_rt.a`, then `runtime/<triple>/` next to the compiler. The library must belong to the compiler (same sources, [targets.md](targets.md#where-the-runtime-is-found)), else the build stops. |
| `TSBNB_IDF_PATH` | ESP-IDF folder for embedded projects (otherwise `IDF_PATH`, then `~/esp/esp-idf*`). |
| `TSBNB_QEMU_HEADLESS=1` | `flash --qemu`: no QEMU window for a program with a display. |
| `TSBNB_SIGN_PASSWORD` | Password of the key given with `--sign-key` (keystore and key on Android). It is handed to the signing tools through the environment or a file only you can read. |
| `TSBNB_SIGN_TIMESTAMP` | Optional time stamp server for `--sign-key` (Windows, Apple), e.g. `http://timestamp.digicert.com`. |
| `TSBNEOBASIC_BINARY=1` | For a binary project file that has text item files next to it: read the binary file itself instead of the text files. |

How the linker is chosen when `TSBNB_LINKER` is not set is described in
[targets.md](targets.md#linker-and-c-compiler).

### Used by the compiled programs

| Variable | Meaning |
|---|---|
| `TSBNB_NO_GUI=1` | Desktop programs run without a window system: windows and controls exist only inside the program, and no native window is opened. The same happens when there is no display. Used for automated tests. |
| `TSBNB_DEBUG` | Set by the IDE for programs built with `--debugger`: port and key of the debugger on this computer. Any other program ignores it. |
| `TSBNB_WEB_PORT` | HTTP port of a web program if `--port` is not given (default 8080). |
| `TSBNB_WEB_CERT` | Certificate file for HTTPS if `--certificate` is not given. |
| `TSBNB_WEB_SESSION_LIMIT` | Seconds without any request from a browser after which a web session is closed (default 60). |
| `TSBNB_WEB_BIND` | Address a web program listens on if `--bind` is not given (default all, `0.0.0.0`). |
| `TSBNB_WEB_READ_TIMEOUT` | Seconds a client has to send a complete request to a web program (default 30). |
| `TSBNB_WEB_RESOURCE_KEEP` | Seconds a web program keeps a picture or file that no control shows any more (default 300). |
| `TSBNB_WEB_WORKERS` | Web programs in the max performance mode: how many actions run at the same time (default: four per core, 16 to 256) |
| `TSBNB_WEB_MAX_CONNECTIONS`, `TSBNB_WEB_MAX_PER_IP`, `TSBNB_WEB_MAX_SESSIONS` | Limits of open connections, connections from one address and sessions of a web program (default 512, 64, 4096; `0`: none; above: `503`). |
| `TSBNB_WEB_MAX_WAITING`, `TSBNB_WEB_MAX_WAITING_PER_IP` | Limits of open pages that wait for changes, all and from one address (default 4096, 1024; `0`: none). |
| `TSBNB_WEB_CSP` | Strict script part of a web program's Content-Security-Policy: `report` (default), `enforce`, `off`. |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success (`run`: the program's own exit code) |
| 1 | Errors in the project, a failed build or link, or `import --verify` found differences |
