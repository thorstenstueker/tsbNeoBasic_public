# BanaapSPI – documentation

Status: 2026-12-14

BanaapSPI sets the pin functions (pin multiplexer) and the GPIO pins of the Allwinner R40
(Banana Pi M2 Ultra / M2 Berry). It replaces the Rust project `banane-spi-setter`:

- the command line program **`BanaapSPI`** replaces `pin_multiplexer_cli`,
- the folder **`BananaPiR40GPIO/`** is a library in tsbNeoBasic source code that is placed into other
  projects. It contains the functions of `bpi_gpio_ctrl` and
  `pin_multiplexer_lib`.

Main purpose: switching the pins PC0 … PC2 to SPI0 at boot.

---

## Contents

1. [Project structure](#1-project-structure)
2. [Requirements](#2-requirements)
3. [Building and installing](#3-building-and-installing)
4. [Command line](#4-command-line)
5. [Start at boot (systemd)](#5-start-at-boot-systemd)
6. [BananaPiR40GPIO library](#6-bananapir40gpio-library)
7. [Pin numbers and pin names](#7-pin-numbers-and-pin-names)
8. [Function tables](#8-function-tables)
9. [Technical background](#9-technical-background)
10. [Migrating from the Rust original](#10-migrating-from-the-rust-original)
11. [Troubleshooting](#11-troubleshooting)
12. [Known limitations and open items](#12-known-limitations-and-open-items)

---

## 1. Project structure

```
BanaapSPI/
├── BanaapSPI.tsbnbproj        project file (console program)
├── App.tsbnb                  command line: set, get, list, help
├── BananaPiR40GPIO/           library to place into other projects
│   ├── R40Pins.tsbnb          module: pin numbers, pin names, function tables, BCM conversion
│   ├── R40Gpio.tsbnb          class: register access via /dev/mem
│   └── README.md              quick guide of the library
├── tools/package.sh           builds dist/tsbbananapi.zip (library as prelude extension)
├── tools/LIESMICH-tsbbananapi.md  template of the LIESMICH.md in the package
├── dist/                      tsbbananapi.zip and SHA256SUMS – do not change by hand
├── DOKUMENTATION.en.md        this file
├── ROADMAP.md                 open items, errors found with assessment
└── banane-spi-setter/         the old Rust project (for reference only)
```

`banane-spi-setter/` does not belong to the program: it contains no `.tsbnb` files and is not
compiled with it. It can be removed after a successful migration.

---

## 2. Requirements

**For building** (on the development machine):
- tsbNeoBasic (command line `tsbneobasic` or the IDE)

**On the board:**
- Banana Pi with Allwinner R40 (M2 Ultra / M2 Berry), 32-bit ARM Linux (armhf), e.g. Debian 11
- glibc 2.28 or newer (Debian 11 has 2.31)
- **root privileges** (or the capability `CAP_SYS_RAWIO`) for access to `/dev/mem`
- `/dev/mem` must not be locked by the kernel (it was not for the old Rust program either)

Further libraries, runtime environments or files are **not** needed. The program uses
only the system's C library (`libc`), which is present on every Linux (see
[9.3](#93-why-declares)).

---

## 3. Building and installing

### 3.1 Checking

```sh
tsbneobasic check BanaapSPI.tsbnbproj
```

### 3.2 Building for the board (cross-compiling)

```sh
tsbneobasic build BanaapSPI.tsbnbproj --target linux-armhf
```

The code is compiled for the Cortex-A7 (the CPU of the R40). Docker, `cross` or an
ARM GCC as with the Rust project are not needed.

### 3.3 Copying to the board

Copy the generated program `BanaapSPI` to the board, e.g. to `/root/BanaapSPI/`, and
make it executable:

```sh
scp BanaapSPI root@<board>:/root/BanaapSPI/
ssh root@<board> chmod +x /root/BanaapSPI/BanaapSPI
```

It is a single file; nothing has to lie next to the program.

---

## 4. Command line

```
BanaapSPI set --<pin> <funktion> [--<pin> <funktion> …]
BanaapSPI get [PORT]
BanaapSPI list [PORT]
BanaapSPI help
```

`set` and `get` need root privileges, `list` and `help` do not.

### 4.1 `set` – setting pin functions

```sh
BanaapSPI set --pc0 SPI0_MOSI --pc1 SPI0_MISO --pc2 SPI0_CLK
```

Output on success:

```
Setup Mux Pins: Finished successfully
```

- `--<pin>`: pin name from `pa0` to `pi31`, case does not matter (`--pc0`, `--PC0`).
- `<funktion>`: name of a function of this pin (see `list` and [chapter 8](#8-function-tables)).
  - case does not matter: `spi0_mosi` = `SPI0_MOSI`
  - `-` allowed instead of `_`: `SPI0-MOSI`
  - always possible: `INPUT`, `OUTPUT`, `IODisable` (also `IO_DISABLE`)
  - or directly the mode value `0` … `7`
- Any number of pin/function pairs in one call.
- **All arguments are checked first, then written.** If one argument is wrong, not a
  single register is changed.

Error messages (exit code 2, nothing is written):

| Message | Cause |
|---|---|
| `expected --<pin>, got: …` | argument does not start with `--` |
| `unknown pin: …` | not a valid pin name (PA0 … PI31) |
| `missing function for …` | the function is missing after the pin |
| `invalid value '…' for '…'` + `possible values: …` | the pin does not have this function; the possible values are listed |

### 4.2 `get` – showing the current state of a port

```sh
BanaapSPI get C
```

Reads the set mode and the level from the registers for all 32 pins of the port:

```
PC0: 3 SPI0_MOSI  level 0
PC1: 3 SPI0_MISO  level 0
PC2: 3 SPI0_CLK  level 0
PC3: 1 OUTPUT  level 1
…
PC25: 7 IODisable  level 0
```

Columns: pin name, mode value (0 … 7), name of the mode (`Reserved` if no function is
known for this value), level of the data register (0/1).

`PORT` is a letter `A` … `I` (case does not matter). Without it, **port C** applies.

### 4.3 `list` – showing the possible functions of a port

```sh
BanaapSPI list C
```

```
--pc0: INPUT, OUTPUT, NWE, SPI0_MOSI, IODisable
--pc1: INPUT, OUTPUT, NALE, SPI0_MISO, IODisable
…
```

Reads no registers, therefore needs no root. Without a port, port C applies.

### 4.4 `help`

`help`, `--help` or `-h` show the short help. A call without arguments shows it as well
(with exit code 2).

### 4.5 Exit codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | runtime error, e.g. `/dev/mem` cannot be opened (no root) – message `error: …` on stderr |
| 2 | usage error: unknown command, pin, port or function; missing arguments |

Error messages go to **stderr**, normal output to **stdout**.

---

## 5. Start at boot (systemd)

In the existing file `spi-mux-pin-setup.service` only the path is changed; the parameters
stay the same:

```ini
[Unit]
Description=Set Mux Pin on Boot

[Service]
ExecStart=/root/BanaapSPI/BanaapSPI set --pc0 SPI0_MOSI --pc1 SPI0_MISO --pc2 SPI0_CLK
Type=simple
Restart=always
RestartSec=10
User=root

[Install]
WantedBy=multi-user.target
```

Setting up, or reloading after the change:

```sh
cp spi-mux-pin-setup.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now spi-mux-pin-setup.service
systemctl status spi-mux-pin-setup.service
journalctl -u spi-mux-pin-setup.service
```

Note: with `Type=simple` and `Restart=always` systemd restarts the program every 10 seconds
after it ends and sets the pins again each time. It was the same with the original and
does no harm. Anyone who wants this only once at boot can use `Type=oneshot` and
`RemainAfterExit=yes` and remove `Restart`/`RestartSec` (a proposal, not
implemented).

---

## 6. BananaPiR40GPIO library

### 6.1 Adding it to a project

**As a package (like tsbsqlite, tsbpostgres):** unpack `dist/tsbbananapi.zip` in the project folder (next to the
`.tsbnbproj`). This creates the folder `tsbbananapi/` with the source code, this
documentation and `LIESMICH.en.md`. New version: delete the folder, unpack the new zip, build again. The
package is rebuilt with `tools/package.sh`.

**Or by hand:** copy the whole folder `BananaPiR40GPIO/` into the project folder of another
tsbNeoBasic project. Not both at once, otherwise `R40Pins` and `R40Gpio` exist
twice. All `.tsbnb` files in subfolders belong to the project automatically. The project must
be built for `linux-armhf` and run as root.

### 6.2 Module `R40Pins`

Pure conversions and tables, **without** hardware access (runs without root as well).

**Constants**

| Name | Value | Meaning |
|---|---|---|
| `ModeInput` | 0 | input |
| `ModeOutput` | 1 | output |
| `ModeIODisable` | 7 | pin switched off |
| `LevelLow` | 0 | level low |
| `LevelHigh` | 1 | level high |
| `PortCount` | 9 | ports A … I |
| `PinCount` | 288 | 9 × 32 pin numbers |

**Methods**

| Method | Description |
|---|---|
| `PinNumber(wantedName As String) As Integer` | `"PC2"` → 66. Returns **-1** for an invalid name. Case and surrounding spaces do not matter. |
| `PinName(pin As Integer) As String` | 66 → `"PC2"`. `OutOfBoundsException` outside 0 … 287. |
| `RpiBcmToBananaPin(bcm As Integer) As Integer` | Raspberry Pi BCM number → R40 pin number (table in [7.2](#72-raspberry-pi-bcm-numbers)). `InvalidArgumentException` for an unsupported number. |
| `FunctionNames(pin As Integer) As String()` | The 8 mode names of a pin; index = mode value. `""` = reserved/unknown. Index 0 = `INPUT`, 1 = `OUTPUT`, 2 … 6 = special functions, 7 = `IODisable`. |
| `FunctionMode(pin As Integer, pinFunction As String) As Integer` | Mode value (0 … 7) for a function name of this pin, otherwise **-1**. Case does not matter, `-` allowed instead of `_`, `"0"` … `"7"` are taken directly, `IO_DISABLE` = `IODisable`. |

### 6.3 Class `R40Gpio`

Accesses the GPIO registers directly via `/dev/mem`.

| Member | Description |
|---|---|
| `Constructor()` | Opens `/dev/mem` and maps the GPIO register block (0x01C20000, 4 KB). `IOException` with the system error text if that does not work (usually: no root). `PlatformNotSupportedException` on systems other than Linux. |
| `Close()` | Removes the mapping and closes `/dev/mem`. **The pins keep their setting.** Is called automatically when the object is released; calling it several times does no harm. |
| `IsOpen As Boolean` (read only) | `True` until `Close` has been called. |
| `SetPinMode(pin As Integer, mode As Integer)` | Sets mode 0 … 7. Other pins in the same register remain unchanged. |
| `PinMode(pin As Integer) As Integer` | Reads mode 0 … 7. |
| `SetFunction(pin As Integer, pinFunction As String)` | Sets the mode by name, e.g. `"SPI0_MOSI"`. Rules as for `R40Pins.FunctionMode`. |
| `FunctionName(pin As Integer) As String` | Name of the current mode (`""` for a reserved mode). |
| `SetLevel(pin As Integer, newLevel As Integer)` | Sets level 0/1 (has an effect only if the pin is set to `ModeOutput`). |
| `Level(pin As Integer) As Integer` | Reads level 0/1 from the data register. |

**Exceptions**

| Exception | When |
|---|---|
| `IOException` | `/dev/mem` cannot be opened or mapped (`ErrorNumber` = errno) |
| `PlatformNotSupportedException` | not Linux |
| `OutOfBoundsException` | pin number outside 0 … 287 |
| `InvalidArgumentException` | mode not 0 … 7, level not 0/1, unknown function name, unsupported BCM number |
| `NilObjectException` | access after `Close` |

### 6.4 Examples

**Putting SPI0 on PC0 … PC2** (corresponds to `BanaapSPI set …`):

```basic
Dim gpio As New R40Gpio
gpio.SetFunction(R40Pins.PinNumber("PC0"), "SPI0_MOSI")
gpio.SetFunction(R40Pins.PinNumber("PC1"), "SPI0_MISO")
gpio.SetFunction(R40Pins.PinNumber("PC2"), "SPI0_CLK")
gpio.Close
```

**Switching an output via the Raspberry Pi number** (corresponds to `set_gpio.py`):

```basic
Dim gpio As New R40Gpio
Dim pin As Integer = R40Pins.RpiBcmToBananaPin(22)   // BCM 22 = PH25
gpio.SetPinMode(pin, R40Pins.ModeOutput)
gpio.SetLevel(pin, R40Pins.LevelHigh)
gpio.Close
```

**Reading an input**:

```basic
Dim gpio As New R40Gpio
Dim pin As Integer = R40Pins.RpiBcmToBananaPin(17)   // BCM 17 = PI20
gpio.SetPinMode(pin, R40Pins.ModeInput)
If gpio.Level(pin) = R40Pins.LevelHigh Then Print "Taster gedrückt"
gpio.Close
```

**With error handling**:

```basic
Try
  Dim gpio As New R40Gpio
  gpio.SetFunction(R40Pins.PinNumber("PC0"), "SPI0_MOSI")
  gpio.Close
Catch e As IOException
  StdErr.WriteLine("kein Zugriff auf die Register (root?): " + e.Message)
Catch e As InvalidArgumentException
  StdErr.WriteLine(e.Message)
End Try
```

---

## 7. Pin numbers and pin names

### 7.1 Scheme

```
pin number = port × 32 + index       port: A = 0, B = 1, … I = 8
```

Examples: PA0 = 0, PB3 = 35, PC0 = 64, PC2 = 66, PH25 = 249, PI20 = 276.

These numbers are the same as in the Linux kernel (sysfs/gpiod) and in the Rust original
("banana bcm").

### 7.2 Raspberry Pi BCM numbers

`R40Pins.RpiBcmToBananaPin` converts the BCM numbers of the Raspberry Pi compatible 40-pin
header (table from `bpi_gpio_ctrl`). The column "header pin" is the physical position on the 40-pin
header according to the Raspberry Pi assignment.

| BCM | Header pin | R40 pin | Number |
|---|---|---|---|
| 0 | 27 | PI1 | 257 |
| 1 | 28 | PI0 | 256 |
| 2 | 3 | PB21 | 53 |
| 3 | 5 | PB20 | 52 |
| 4 | 7 | PB3 | 35 |
| 5 | 29 | PH0 | 224 |
| 6 | 31 | PH1 | 225 |
| 7 | 26 | PH24 | 248 |
| 8 | 24 | PC23 | 87 |
| 9 | 21 | PC1 | 65 |
| 10 | 19 | PC0 | 64 |
| 11 | 23 | PC2 | 66 |
| 12 | 32 | PD20 | 116 |
| 13 | 33 | PH2 | 226 |
| 14 | 8 | PI18 | 274 |
| 15 | 10 | PI19 | 275 |
| 16 | 36 | PH7 | 231 |
| 17 | 11 | PI20 | 276 |
| 18 | 12 | PI17 | 273 |
| 19 | 35 | PH3 | 227 |
| 20 | 38 | PH6 | 230 |
| 21 | 40 | PH5 | 229 |
| 22 | 15 | PH25 | 249 |
| 23 | 16 | PI16 | 272 |
| 24 | 18 | PH26 | 250 |
| 25 | 22 | PH27 | 251 |
| 26 | 37 | PH4 | 228 |
| 27 | 13 | PI21 | 277 |

The SPI0 pins on the header: MOSI = header pin 19 (PC0), MISO = 21 (PC1), CLK = 23 (PC2),
CS0 = 24 (PC23).

---

## 8. Function tables

Every pin has 8 modes (3 bits in the configuration register):

| Mode | Meaning |
|---|---|
| 0 | `INPUT` |
| 1 | `OUTPUT` |
| 2 … 6 | special functions (depending on the pin) |
| 7 | `IODisable` |

The special functions for ports **A, B, C and I** are in `R40Pins.tsbnb`
(`AlternateFunctions`); they were taken over unchanged from `banane-spi-setter`. For ports
D, E, F, G and H no special functions are stored – there only `INPUT`, `OUTPUT`,
`IODisable` and the mode values `0` … `7` work. PA0 has no table entry either.

Complete list of a port: `BanaapSPI list <PORT>`.

### Port C (SPI0)

| Pin | Mode 2 | Mode 3 | Mode 4 | Mode 5 | Mode 6 |
|---|---|---|---|---|---|
| PC0 | NWE | **SPI0_MOSI** | | | |
| PC1 | NALE | **SPI0_MISO** | | | |
| PC2 | NCLE | **SPI0_CLK** | | | |
| PC3 | NCE1 | | | | |
| PC4 | NCE0 | | | | |
| PC5 | NRE | SDC2_DS | | | |
| PC6 | NRB0 | SDC2_CLK | | | |
| PC7 | NRB1 | SDC2_CLK ¹ | | | |
| PC8 … PC15 | NDQ0 … NDQ7 | SDC2_D0 … SDC2_D7 | | | |
| PC16 | NWP | | | | |
| PC17 | NCE2 | | | | |
| PC18 | NCE3 | | | | |
| PC19 | NCE4 | SPI2_CS0 | | | |
| PC20 | NCE5 | SPI2_CLK | | | |
| PC21 | NCE6 | SPI2_MOSI | | | |
| PC22 | NCE7 | SPI2_MISO | | | |
| PC23 | | **SPI0_CS0** | | | |
| PC24 | NDQS | SDC2_RST | | | |

¹ probably a typo in the original (PC6 and PC7 both `SDC2_CLK`), see ROADMAP F5.

SPI0 is also located on PI10 … PI14 (mode 2: `SPI0_CS0`, `SPI0_CLK`, `SPI0_MOSI`,
`SPI0_MISO`, `SPI0_CS1`).

---

## 9. Technical background

### 9.1 Registers

| | Address |
|---|---|
| GPIO block (PIO) | `0x01C20000`, 4 KB mapped |
| Port *n* (A = 0 … I = 8) | block + `0x800` + *n* × `0x24` |
| Configuration registers 0 … 3 | port + `0x00`, `0x04`, `0x08`, `0x0C` (8 pins each, 4 bits per pin, 3 of them used) |
| Data register | port + `0x10` (1 bit per pin) |

Example PC0: port C = `0x01C20000 + 0x800 + 2 × 0x24 = 0x01C20848`, configuration register 0,
bits 0 … 3.

When writing, the register is read, only the bits of the pin are replaced, then it is
written back (read-modify-write). The other pins in the register remain unchanged.

### 9.2 Sequence

1. `open("/dev/mem", O_RDWR | O_CLOEXEC)`
2. `mmap(…, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0x01C20000)`
3. Register accesses as 32-bit memory accesses (`Ptr.UInt32`)
4. `munmap`, `close` (on `Close` or when the object is released)

### 9.3 Why Declares?

The tsbNeoBasic framework has no class for mapping physical memory. Therefore
`R40Gpio` calls five functions of the **standard C library** via `Declare`:

| Declare | libc function | Purpose |
|---|---|---|
| `c_open` | `open` | open `/dev/mem` |
| `c_mmap` | `mmap64` | map the register block |
| `c_munmap` | `munmap` | remove the mapping |
| `c_close` | `close` | close the file |
| `c_errno`, `c_strerror` | `__errno_location`, `strerror` | system errors as text into the `IOException` |

`libc` is part of every Linux system; no additional library is needed. The
Declares are public because the compiler does not accept `Private Declare`; they are not meant to be used from
outside.

---

## 10. Migrating from the Rust original

### 10.1 What is replaced

| Rust part | Replacement | Status |
|---|---|---|
| `pin_multiplexer_cli` | `BanaapSPI` (same invocation) | replaced |
| `pin_multiplexer_lib` (register tables) | `R40Pins`, `R40Gpio.SetFunction` | replaced |
| `bpi_gpio_ctrl` / `libbpi_gpio_ctrl.so` as source code | `R40Gpio`, `R40Pins.RpiBcmToBananaPin` | replaced for tsbNeoBasic programs |
| `libbpi_gpio_ctrl.so` as a C library for other languages (e.g. `set_gpio.py`) | – | **not replaced** (see 10.4) |

### 10.2 Comparison of functions

| Original (Rust / C ABI) | tsbNeoBasic |
|---|---|
| `mmap_new()` | `New R40Gpio` |
| `set_pin_mode(mem, pin, mode)` | `gpio.SetPinMode(pin, mode)` |
| `set_level(mem, pin, level)` | `gpio.SetLevel(pin, level)` |
| `rpi_bcm_to_banana_bcm_number(n)` | `R40Pins.RpiBcmToBananaPin(n)` |
| `Multiplexer` + `cfgN.modify(PCx::SPI0_MOSI)` | `gpio.SetFunction(pin, "SPI0_MOSI")` |
| – | `PinMode`, `FunctionName`, `Level`, `Close`, `R40Pins.FunctionNames` |

### 10.3 Differences in behaviour

- `set` accepts all pins PA0 … PI31 (original: only PC0 … PC24).
- `set` checks all arguments first and then writes (original: errors possible in the middle of the run).
- `--pc24` is written (original: read but ignored – ROADMAP F2).
- `get` and `list` show modes and possible functions (empty in the original).
- Function names are case-insensitive, `-` is allowed instead of `_`.
- Invalid pins, modes and levels raise an exception or produce an error message instead of
  crashing or changing neighbouring pins (original: ROADMAP F3, F4).
- Port I has the correct register address `0x920` (original: `0x8FC` = port H – ROADMAP F1).

### 10.4 If `libbpi_gpio_ctrl.so` is still needed

A console program cannot be loaded with `cdll.LoadLibrary`. Options:

1. keep the old `.so` (with errors F3, F4),
2. build a shared library from tsbNeoBasic (`@Export`, target `linux-armhf`) with the same four
   C functions – `set_gpio.py` would then remain unchanged,
3. extend `BanaapSPI` with GPIO commands and call it from scripts.

### 10.5 Steps

1. Build (chapter 3) and copy to the board.
2. Record the state beforehand: `BanaapSPI get C > vorher.txt`
3. `BanaapSPI set --pc0 SPI0_MOSI --pc1 SPI0_MISO --pc2 SPI0_CLK`
4. `BanaapSPI get C`: PC0 … PC2 must show mode 3 with `SPI0_MOSI`, `SPI0_MISO`, `SPI0_CLK`.
5. Test the SPI device on SPI0.
6. Change the service file (chapter 5), reboot, check `get C` again after booting.
7. Only then remove `banane-spi-setter`.

---

## 11. Troubleshooting

| Symptom | Cause / remedy |
|---|---|
| `error: cannot open /dev/mem: Permission denied` (exit code 1) | not started as root → `sudo` or `User=root` in the service |
| `error: cannot open /dev/mem: Operation not permitted` | kernel locks `/dev/mem` (e.g. lockdown) → check the kernel configuration |
| `error: cannot map the GPIO registers: …` | kernel does not allow mapping this range (`CONFIG_STRICT_DEVMEM`) |
| `invalid value '…' for '--pcX'` | the pin does not have this function; the message lists the possible values, otherwise `BanaapSPI list C` |
| `unknown pin: …` | check the spelling: `--pc0`, not `--c0` or `-pc0` |
| `unknown port: …` | port as a single letter `A` … `I` |
| program does not start on the board (`cannot execute binary file`) | not built for `linux-armhf` |
| `set` reports success but SPI still does not work | check with `get C`; possibly a kernel driver (device tree) occupies the pins and resets them |
| pins are wrong again after booting | service active? `systemctl status spi-mux-pin-setup.service`, `journalctl -u …` |

---

## 12. Known limitations and open items

- **Not yet tested on the board.** So far only the compiler check is green.
- Whether the register accesses via `Ptr.UInt32` are treated like `volatile` is not
  documented. Check on the board when switching the same pin in rapid succession.
- The function tables of ports B and I have not been checked against the data sheet; only
  SPI0 on PC0 … PC2 is confirmed. Suspected typos: PC6/PC7 (`SDC2_CLK`), PB15 (`JTAK_CK0`).
- No special functions are stored for ports D … H.
- No pull-up/pull-down and drive strength settings (the original did not have them either).
- Several programs changing the same registers at the same time by read-modify-write can
  overwrite each other (as in the original).

Details, assessments and status: ROADMAP.md.
