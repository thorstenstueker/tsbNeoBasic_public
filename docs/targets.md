# Build targets

tsbNeoBasic builds native executables. With the bundled zig, every target can be built
from every host. Linux, Windows and macOS programs can all be built on the same
computer, and nothing else has to be installed.

## Targets

| Name | Target triple | Processor / system | Backend |
|---|---|---|---|
| `linux-x64` | `x86_64-unknown-linux-gnu` | 64-bit Intel/AMD Linux | Cranelift |
| `linux-arm64` | `aarch64-unknown-linux-gnu` | 64-bit ARM Linux (e.g. Raspberry Pi 3/4/5 with a 64-bit OS) | Cranelift |
| `linux-armhf` | `armv7-unknown-linux-gnueabihf` | 32-bit ARM Linux, hard float (Raspberry Pi 2 and newer with a 32-bit OS) | C (always) |
| `windows-x64` | `x86_64-pc-windows-gnullvm` | 64-bit Windows | Cranelift |
| `macos-x64` | `x86_64-apple-darwin` | Macs with Intel processors | Cranelift |
| `macos-arm64` | `aarch64-apple-darwin` | Macs with Apple Silicon | Cranelift |

```sh
tsbneobasic build MyApp --target windows-x64 --release
tsbneobasic build MyApp --target linux-armhf
```

### Mobile targets

Mobile projects are built for phones and tablets instead:

| Name | Builds | Needs |
|---|---|---|
| `android` | one APK for arm64 phones/tablets and the x86_64 emulator (the default for mobile projects) | Android SDK and NDK (Android Studio) |
| `android-arm64`, `android-x64` | an APK for phones/tablets only, or for the emulator only | Android SDK and NDK |
| `ios`, `ios-arm64` | an `.app` bundle for iPhone and iPad (signed with `--sign-key`/`--provisioning-profile`, see Signing) | a Mac with Xcode |
| `ios-sim` | an `.app` bundle for the iOS simulator of this Mac | a Mac with Xcode |
| `ios-sim-arm64`, `ios-sim-x64` | the simulator app for Apple silicon or Intel Macs | a Mac with Xcode |

Unlike the targets above, these use the platform tools: the Android NDK and SDK for
Android, Xcode for iOS. Android apps can be built on Linux, Windows and macOS. iOS code
always goes through the C backend. Mobile projects cannot be built for the desktop
targets. The details (output, devices and
emulators, app settings, icons, signing) are in
[mobile/building-and-running.md](mobile/building-and-running.md).

### ESP32 targets

`Embedded` projects are built for ESP32 microcontrollers: `esp32`, `esp32s3` (the default),
`esp32c3` and `esp32c6`. The code goes through the C backend into an ESP-IDF project, which the
user's ESP-IDF 5.5 compiles into one firmware image (`build/<chip>/<name>.bin`). Embedded
projects cannot be built for the other targets. See [embedded/README.md](embedded/README.md).

### AVR targets (8-bit microcontrollers)

`Embedded` projects are also built for 8-bit AVR chips (ATmega, ATtiny, tinyAVR, megaAVR 0, AVR
Dx/Ex): the target is the chip's name (`--target ATmega328P`) or the project setting `MCU`. The
result is an Intel HEX file (`build/<chip>/<name>.hex`); all tools are bundled. `simulate` runs
it in the built-in simulator. See [avr/README.md](avr/README.md).

### PIC targets (8-bit microcontrollers)

`Embedded` projects are also built for 8-bit PIC chips of the PIC10, PIC12 and PIC16 families
(baseline, midrange and enhanced midrange cores): the target is the chip's name
(`--target PIC16F1847`) or the project setting `MCU`. The result is an Intel HEX file with the
configuration words (`build/<chip>/<name>.hex`); the code generator is tsbNeoBasic's own.
`simulate` runs it in the built-in simulator. See [pic/README.md](pic/README.md).

### SAM targets (ARM Cortex-M without an operating system)

`Embedded` projects are also built for Microchip's SAM D, L, C, D51 and E5x chips: the target is the
chip's name (`--target ATSAMD21G18A`) or the project setting `MCU`. The result is an Intel HEX file,
a binary image and, behind a bootloader, a UF2 file; all tools are bundled. There is no simulator.
See [sam/README.md](sam/README.md), also for what has not been tested on a chip yet.

Without `--target`, the compiler builds for the computer it runs on. Each target is
written to its own folder, `<project>/build/<target name>/`, unless `-o` names another
folder. In the IDE, you can tick several targets in **Project → Build settings**. One
**Build** then makes all of them, each in its own subfolder.

The compiler also knows the target when it compiles your code. The compile-time
constants `TargetWindows`, `TargetMacOS`, `TargetLinux`, `TargetAndroid`, `TargetIOS`, `TargetMobile`, `Target32Bit`,
`Target64Bit`, `TargetARM`, `TargetX86`, `TargetDesktop`, `TargetConsole`, `TargetWeb`, `TargetESP32`, `TargetEmbedded`, `TargetMCU`, `TargetAVR`, `TargetPIC`, `TargetSAM`, `Target8Bit` and
`DebugBuild` can be used in `#If … #EndIf` and in ordinary expressions.

```basic
#If TargetWindows Then
  Print "Windows"
#ElseIf TargetMacOS Then
  Print "macOS"
#Else
  Print "Linux"
#EndIf
If DebugBuild Then Print "debug build"
```

### Linux programs

When linked with zig, Linux programs are built against glibc 2.28, so they also run on
older distributions. The runtime library is linked statically. The program needs
nothing at run time except the C library of the system. Desktop programs also need
GTK 3 at run time. GTK 3 is loaded when the program starts, so it is not needed for
building, not even for cross builds.

`linux-armhf` code is compiled for the Cortex-A7 (the processor of the Raspberry Pi 2)
and runs on the later models too.

### Windows programs

Windows programs are statically linked `.exe` files that need no extra DLLs. Desktop
programs are linked as GUI programs, so no console window opens. Console and web
programs are console programs.

As on Linux and macOS, a program contains only the parts of the runtime it uses: the Windows
runtime is built for `x86_64-pc-windows-gnullvm` (a section per function, which `-gnu` does not
have), and the program is linked without debug information (`-s`; with it, the linker would
keep everything). A console "Hello" is about 3 MB.

### macOS programs

The compiler writes a single executable file and does not create an `.app` bundle.

## Debug and release

| | Debug (default) | Release (`--release`) |
|---|---|---|
| Code generation | not optimized (Cranelift `opt_level = none`, C `-O0`) | optimized (Cranelift `opt_level = speed`, C `-O2`) |
| `DebugBuild` | `True` | `False` |
| Build time | shorter | longer |

`tsbneobasic check` always checks as for a debug build on the current computer.

## Deterministic builds

**Important.** tsbNeoBasic is made for software whose builds must be repeatable, such as
medical device software: the same project with the same tsbNeoBasic package must always give the
same program, bit for bit. Therefore a build never uses what earlier builds left behind:

- The compiler translates the whole program every time. It keeps no intermediate results
  between builds.
- The runtime library is taken only from fixed places, and it must carry the identity of the
  compiler's sources ([Where the runtime is found](#where-the-runtime-is-found)). A runtime
  from another build stops the build.
- No folder names get into the program: C code is compiled with its folder written as `.` in
  the debug information. Building into another folder, or starting the compiler from another
  folder, gives the same file.
- ESP32 firmware is built in an empty folder every time, with fixed versions of the ESP-IDF
  components (LVGL, display and touch drivers) and ESP-IDF's reproducible build setting (no
  build date and time in the firmware).
- The tsbNeoBasic packages themselves are built from empty build folders
  (`tools/build-release.sh`).
- One cache stays: zig keeps the C libraries it compiles for a target (parts of the C library,
  compiler_rt) in its own folder, named by a hash of all their inputs. The same inputs always
  give the same library, and changed inputs get a new entry, so nothing left over can be used.

Why: a build cache reuses results of earlier builds. Then the same sources can give different
programs depending on which files happen to be left over, and a program can contain an old
runtime or old code without anyone noticing. For validated software that is dangerous. The
price is time: every build compiles everything, and every `flash` of an ESP32 program runs the
complete ESP-IDF build (several minutes).

Tested: `crates/tsbneobasic/tests/reproducible.rs` builds a console, a desktop and a web
program twice, into different folders, with both backends, debug and release, and requires
identical files (Linux programs); `crates/tsbneobasic/tests/runtime_id.rs` requires that a
foreign runtime is refused.

## Backends

tsbNeoBasic has two code generators. Both start from the same typed intermediate
representation:

- **Cranelift** (default): produces an object file for the target directly. It does
  not generate code for 32-bit ARM.
- **C**: produces portable C source, which the C compiler (normally the bundled zig)
  compiles for the target. It is used automatically for `linux-armhf`. It can be chosen
  for any other target with `--backend c`, for example to compare results. `--emit-obj`
  keeps the generated `.c` file.

In both cases, the object file is then linked with the runtime library `libtsbnb_rt.a`
of the target. The runtime is written in Rust and contains the framework's native
parts: strings, arrays, objects, exceptions, the web server, the desktop backends,
TLS and so on.

## Linker and C compiler

The linker is chosen in this order:

1. `TSBNB_LINKER`, if set
2. the bundled zig (`zig/zig` next to the compiler; in a macOS app bundle also
   `../Resources/zig`), called as `zig cc -target <target>`
3. for the host's own target (not Windows): `cc` from the `PATH`
4. `zig` from the `PATH`
5. for `windows-x64`: `x86_64-w64-mingw32-gcc` from the `PATH`

The C compiler of the C backend is chosen the same way: `TSBNB_CC`, the bundled zig,
`cc` for the host target, or `zig` from the `PATH`.

The packages always contain zig, so steps 3 to 5 only matter for a compiler you built
yourself from source.

### Where the runtime is found

For target `<triple>` (the triple of the table above), the compiler looks for `libtsbnb_rt.a`
in this order:

1. `$TSBNB_RT_DIR/<triple>/` and `$TSBNB_RT_DIR/`
2. `runtime/<triple>/` next to the compiler (this is where the packages keep it)
3. for the computer's own target only: the compiler's own folder (a compiler built from
   source finds the runtime cargo built beside it in the same build)

No other places are searched: which runtime is linked never depends on what earlier builds left
somewhere. A compiler built from source needs `TSBNB_RT_DIR` for other targets.

If it is not found, the error message lists every place that was searched.

The first library found must have been built from the same sources as the compiler: the
runtime carries an identity (a hash over its source files, `runtime/runtime_id.rs`) and the
compiler knows the identity it belongs to. A runtime from other sources, for example an older
build left in one of these folders, stops the build with a message naming the file; it is never
linked. This works the same on Linux, Windows and macOS and for every target.

## Web applications

A web project compiles into one executable that contains its own HTTP server. No
separate web server is needed. Start it on the server and open the address in a
browser:

```sh
./MyWebApp                      # http://localhost:8080/
./MyWebApp --port=9000          # another port; also: --port 9000, -port=9000
TSBNB_WEB_PORT=9000 ./MyWebApp  # the same through the environment
```

The server listens on all network interfaces (`0.0.0.0`). At startup it prints
`Web application listening on http://localhost:<port>/`. The IDE uses this line for
**Open in browser**.

### HTTPS

```sh
./MyWebApp --port=8080 --secureport=8443
```

`--secureport` also serves HTTPS on the given port, next to plain HTTP on `--port`.
The certificate is a PEM file named like the executable with the extension `.crt`
(e.g. `MyWebApp.crt`, or for `MyWebApp.exe` also `MyWebApp.crt`), placed next to the
executable. It holds:

- the server certificate
- any intermediate certificates
- the private key (PKCS#8, PKCS#1/RSA or EC, not encrypted). The key can also be in a file
  with the same name and the extension `.key`.

| Option / variable | Meaning |
|---|---|
| `--certificate=<file>` or `TSBNB_WEB_CERT` | Use another certificate file. |
| `--tls13only` | Accept only TLS 1.3. By default TLS 1.2 and 1.3 are offered, with modern ciphers. |

Further options of the web server (all programs, HTTP and HTTPS):

| Option / variable | Meaning |
|---|---|
| `--maxsockets=N` | At most N plain HTTP connections; `0` switches HTTP off (`--secureport=8443 --maxsockets=0`: HTTPS only). `--maxsocket` works as well. |
| `--maxsecuresockets=N` | At most N HTTPS connections; `0` switches HTTPS off. |
| `--bind=<address>` or `TSBNB_WEB_BIND` | Listen only on this address (default: all addresses, `0.0.0.0`). |
| `TSBNB_WEB_READ_TIMEOUT` | Seconds a client has to send a complete request (default 30). Slower connections are closed. |
| `TSBNB_WEB_RESOURCE_KEEP` | Seconds a picture or file that no control shows any more is kept (default 300). |
| `TSBNB_WEB_WORKERS` | Max performance mode: how many actions run at the same time. Default: four per core, 16 to 256; `1`: one after the other. |
| `TSBNB_WEB_MAX_CONNECTIONS` | At most this many open connections; more get `503`. Default 512, not counting waiting pages; a value you set counts every connection. `0`: no limit. |
| `TSBNB_WEB_MAX_WAITING`, `TSBNB_WEB_MAX_WAITING_PER_IP` | At most this many open pages that wait for changes, all and from one address. Default 4096 and 1024; `0`: no limit. |
| `TSBNB_WEB_MAX_PER_IP` | At most this many open connections from one address; more get `503`. Default 64, not counting waiting pages; a value you set counts every connection. `0`: no limit. Connections from the computer itself (a reverse proxy) are not counted. |
| `TSBNB_WEB_MAX_SESSIONS` | At most this many sessions; new browsers get `503`. Default 4096; `0`: no limit. |
| `TSBNB_WEB_CSP` | The strict script part of the Content-Security-Policy: `report` (default: violations are printed, nothing is blocked), `enforce`, `off`. See [web.md](framework/web.md#request-limits-and-security). |

Requests with a header line over 8 KiB or more than 100 header lines are answered with `431`,
bodies over 16 MiB with `413`. See [web.md](framework/web.md) for the security headers and
the other protections.

If the certificate cannot be read, or the key does not match it, the program prints
`HTTPS disabled: …` and serves plain HTTP only. Session cookies that are set over
HTTPS are marked `Secure` and named `__Host-xjsession`.

### Sessions

Each browser tab is a session with its own `Session` object and its own page instances.
`App` exists once per server. While a page is open, the browser contacts the server
every 15 seconds. After 60 seconds without any contact, the session is closed and
freed. `TSBNB_WEB_SESSION_LIMIT` changes this limit (in seconds). `Session.Timeout`
works separately: it raises the session's `TimedOut` event after that many seconds
without user activity.

All program code runs on one thread, one event at a time, so you do not need locks
between sessions. `Thread` objects are cooperative: only one runs program code at any
moment, and they switch at loop ends, `Sleep`, `DoEvents` and similar points.
