# 01 Tool description

## 1 Purpose

tsbNeoBasic translates programs written in an object-oriented BASIC language (language level
2019, compatible with API 1 / Web 1) into native, standalone programs: console, desktop and
web applications, and apps for Android and iOS. For a manufacturer of medical device software,
tsbNeoBasic has **two roles** that must be assessed separately:

| Role | Components | Assessment |
|---|---|---|
| **Software tool** | compiler `tsbneobasic`, IDE `tsbneobasic-ide`, zig as linker and C compiler | validation of the software for use in development and production: ISO 13485 4.1.6 and 7.5.6; FDA off-the-shelf software |
| **SOUP in the product** | runtime library `tsbnb_rt` and framework classes (prelude) with all libraries contained in them (rustls, ring, …) | is statically linked into every generated program and is therefore part of the medical device software: IEC 62304 5.3.3, 5.3.4, 7.1.2, 8.1.2 |

Defects of the tool can affect the product in two ways: through incorrectly translated code
(compiler) and through defects in supplied functionality (runtime, framework). Both ways are
covered in documents [02](02-anomalies.md), [03](03-memory-safety.md) and
[07](07-verification-evidence.md).

## 2 Components

| Component | Task | Language, scope |
|---|---|---|
| `tsbnb_syntax` | lexer and parser | Rust, without `unsafe` |
| `tsbnb_project` | reading and writing project files (API 1 / Web 1 text and binary projects, own format) | Rust, without `unsafe` |
| `tsbnb_sema` | type checking, name resolution, translation into a typed intermediate representation; framework classes in BASIC (`prelude/*.bas`) | Rust, without `unsafe` |
| `tsbnb_codegen` | code generation: Cranelift (default) and C (for ARM 32-bit and iOS) | Rust, without `unsafe` |
| `tsbnb_link` | targets, selection of the runtime, linking, Android APK, iOS bundle | Rust, without `unsafe` |
| `tsbnb_mcu`, `tsbnb_mcusim`, `tsbnb_pic` | microcontrollers (AVR, PIC, SAM): chip definitions, code generation (PIC), simulator (AVR, PIC) | Rust, without `unsafe` |
| `tsbneobasic` | compiler (command line and library) | Rust, `unsafe` only in `guard.rs`: ending a program started from the IDE together with everything it started (Unix process group, Windows job object) |
| `tsbneobasic-ide` | development environment (egui) | Rust, one `unsafe` location (query of the Windows language) |
| `tsbnb_rt` | runtime library: objects, strings, arrays, files, network, database, graphics, GUI, web server, mobile | Rust, `unsafe` for the interfaces to the generated code and to operating system APIs (see [03](03-memory-safety.md)) |
| `tsbnb_str`, `tsbnb_office`, `tsbnb_pdf`, `tsbnb_pdfnorm`, `tsbnb_barcode` | runtime parts: string memory layout; `XLSXWorkbook`, `SpreadsheetReader`, `DOCXDocument`, `DOCXTemplate`, `ZIPArchive`; `PDFDocument` (Typst); `tsbnb_pdfnorm`: `PDFSignature.Normalize` (`lopdf`); `Barcode` (no dependencies, no `unsafe`) | Rust, `unsafe` only at the interface to the runtime's strings and objects (see [generated/unsafe-inventory.md](../generated/unsafe-inventory.md)) |
| zig 0.16.0 | linker and C compiler in every package | supplied, unmodified |

The exact versions of all components are listed in the
[configuration identification](../generated/facts.md) and the [SBOM](../generated/sbom.md).

What this means for the safety of the product: only what is linked into the program reaches
the product – the runtime library with `tsbnb_str` and, only when the program uses those
classes, `tsbnb_office` and `tsbnb_pdf`; their `unsafe` places are in the inventory of 03. The
`unsafe` code of `tsbneobasic` (`guard.rs`) and of the IDE runs only on the development machine
and is never part of a built program. `guard.rs` decides only when a program started from the
IDE is ended (when the IDE closes or *Stop* is pressed); a program started any other way (as a
service, from a terminal, on the device) is not affected. These crates produce only AVR, PIC
and SAM firmware. The earlier entry "`tsbneobasic` without `unsafe`" was wrong; the code of `guard.rs`
has not changed by this, so earlier assessments of built programs remain valid.

## 3 Operation

1. The compiler reads the project, checks syntax and types and reports errors with file, line
   and column. A project with errors is not translated.
2. The program is translated together with the framework classes into a typed intermediate
   representation. From this, machine code is generated (Cranelift), or C code that zig
   translates.
3. The machine code is statically linked with the prebuilt runtime library of the target into
   one program. At run time the program needs no components of tsbNeoBasic. It uses only
   system libraries of the target; the GUI libraries are loaded at run time.

Deterministic builds (important for the validation): the same sources with the same package
give the same program, bit for bit. No build uses results of earlier builds: the compiler
translates the whole program every time; the runtime library is taken only from fixed places
and must carry the identity of the compiler's sources (A-170); folder names are kept out of the
program (C code is compiled with its folder written as `.`); ESP32 firmware is built in an empty
folder with fixed component versions and ESP-IDF's reproducible build setting; the packages are
built from empty build folders. Only zig's cache of the C libraries it compiles stays: its entries are named by a hash of all their inputs, so the same inputs always give the same library. Reason: a build cache can make the same sources give different
programs depending on leftover files (an old runtime, old code), unnoticed. Evidence:
`crates/tsbneobasic/tests/reproducible.rs` (console, desktop and web program built twice into
different folders, both backends, debug and release: identical files; Linux programs) and
`crates/tsbneobasic/tests/runtime_id.rs`. For the other targets the same measures apply; their
bit-for-bit comparison is recorded in 07 when it has been run.

## 4 Platforms and prerequisites (IEC 62304 5.3.4)

| Target | Prerequisite in operation | Test status (see [02, section E](02-anomalies.md#e-test-status-of-the-platforms)) |
|---|---|---|
| Linux x64 | glibc ≥ 2.28; for desktop programs GTK 3 | fully tested |
| Linux ARM64 | glibc ≥ 2.28 | ARM64 architecture executed and tested on Apple Silicon, Android and iOS; Linux ARM64 run on a Raspberry Pi (Raspberry Pi OS 64-bit), without findings |
| Linux ARM 32-bit (Raspberry Pi 2 and newer, ARMv7) | glibc ≥ 2.28 | executed and extensively tested (Raspberry Pi 3B+ and Pi 5, see [02, section E](02-anomalies.md#e-test-status-of-the-platforms)) |
| Windows x64 | Windows 10 or newer | tested under Wine; run on Windows 11 x64 and on Windows 11 ARM64 (the x64 program in the emulation of Windows) |
| macOS Intel / Apple Silicon | macOS 11 or newer | run on Macs with Apple Silicon (arm64: MacBook Air 15", Mac mini M4) |
| Android | Android 8.0 (API 26) or newer, ARM64 or x86_64 | tested in the emulator; run on a device (Poco X8 Pro) |
| iOS | iOS 15 or newer; linking only on a Mac with Xcode | linked on a Mac with Xcode and run on devices (iPhone 11 Pro Max, iPad Pro 12.9", iPad Air 13") |
| Shared libraries (`Library` projects): `.so`, `.dll`, `.dylib`; static `.a` for iOS | as the platform of the library | Linux x64 tested (from C and from tsbNeoBasic), Windows under Wine (from C); macOS and Android built and linked (macOS: its exports checked, exactly the header's functions); iOS: archive checked by a unit test (program with its own `main` links it), not yet in an app |
| ESP32, ESP32-S3, ESP32-C3, ESP32-C6 (`Embedded` projects) | ESP-IDF 5.5 installed by the user (build); on the device nothing | ESP32/S3/C3 tested in Espressif's QEMU; run on a board with ESP32-S3 N8 |
| AVR 8-bit chips: ATmega, ATtiny, tinyAVR 0/1/2, megaAVR 0, AVR Dx/Ex (`Embedded` projects) | nothing (zig with LLVM's AVR back end is bundled); on the chip nothing | tested in tsbNeoBasic's own AVR simulator on 18 chips of all families, `hello` built and run on 235 chips; two firmwares flashed onto an ATmega328PB and run |
| PIC 8-bit chips: PIC10, PIC12, PIC16, PIC18 (baseline, midrange, enhanced midrange, PIC18 and PIC18 Q; `Embedded` projects) | nothing (code generator, assembler and simulator are tsbNeoBasic's own); on the chip nothing | tested in tsbNeoBasic's own PIC simulator on 29 chips of all cores, a small program built and run on 566 of 590 PIC10/12/16 chips (the others have too little RAM or flash) and on all 517 PIC18 chips; flashed onto a PIC chip and run (model not recorded) |
| SAM chips, bare metal: SAM D20/D21/D10/D11, L21/L22, C20/C21 (Cortex-M0+), D51/E51/E53/E54 (Cortex-M4F) (`Embedded` projects; new in 27.1.0) | nothing (zig with LLVM's ARM back end is bundled); on the chip nothing | **not yet run on a chip** (C-42): built for all 154 chips; register addresses and bits of the runtime compared with the manufacturer's data; the language tests run in QEMU on a Cortex-M0 and a Cortex-M4 |

Development computer: Linux x64, Windows x64 or macOS Apple Silicon (packages from
`tools/package.sh`). For Android the Android SDK with NDK, for iOS a Mac with Xcode.

## 5 Functional requirements for the SOUP (IEC 62304 5.3.3)

The runtime library provides the language and framework functions described in the
[language reference](../../language/README.md) and the
[framework reference](../../framework/README.md). Deviations, limitations and unimplemented
functions are listed completely in the [anomalies](02-anomalies.md); what is stated there
takes precedence over the description in the reference.

For safety-relevant properties the following applies:

- All array accesses are range-checked, accesses to Nil objects raise a
  `NilObjectException`, type conversions are checked (details in
  [03](03-memory-safety.md)).
- Integer arithmetic wraps around silently on overflow, and integer division by 0 gives 0.
  This is intentional (compatible with the reference behavior) and must be caught by the
  application code in safety-relevant calculations ([02, C-01/C-02](02-anomalies.md#c-intentional-deviations-and-defined-behavior)).
- Unhandled exceptions terminate the program with a report and exit code 1; a stack overflow
  is terminated with a report and exit code 1.

## 6 Limits of use

- tsbNeoBasic was not developed or certified for a specific medical device. It is a
  general-purpose development tool.
- The runtime library is SOUP in the sense of IEC 62304. It was not developed according to
  IEC 62304; the manufacturer must assess its suitability on the basis of these documents and
  its own tests.
- The interfaces `Ptr`, `MemoryBlock` from foreign memory and `Declare` bypass the memory
  safety of the language; they are the responsibility of the application code.
- Platforms that are not listed as tested must be verified by the manufacturer on the target
  hardware.

## 7 Configuration identification

Each version is uniquely identified by the version number (`tsbneobasic --version`), the Git
commit and the SHA-256 checksums of the packages (`SHA256SUMS` next to the packages). The
versions of the Rust toolchain, zig, Cranelift, rustls and ring are listed in the
[configuration identification](../generated/facts.md), all other components in the
[SBOM](../generated/sbom.md).
