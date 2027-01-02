# tsbbananapi – GPIO and pin multiplexer of the Banana Pi R40 for tsbNeoBasic (prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.0.1; released 2026-12-14; the test on the board is still pending, `ROADMAP.md` T1–T3) · Requirement:
tsbNeoBasic 27.0.0 or newer · Project types: console, desktop, web, library · Target:
`linux-armhf` on the Banana Pi M2 Ultra / M2 Berry (Allwinner R40), program runs as root (or
with `CAP_SYS_RAWIO`)

Module `R40Pins` (pin numbers, pin names, function tables, conversion of Raspberry Pi BCM numbers)
and class `R40Gpio` (pin function, mode and level directly via `/dev/mem`). Replaces
`bpi_gpio_ctrl`/`libbpi_gpio_ctrl.so` and `pin_multiplexer_lib` from `banane-spi-setter` (Rust).
No DLL, no library next to the program; only the system's `libc`.

## Adding it to a project

Copy the folder `tsbbananapi/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic automatically compiles every `.tsbnb` file below the project folder. Leave the folder
unchanged. New version: delete the folder,
copy the new folder from `addInstall/`, build again.

If the project already contains a copy of the folder `BananaPiR40GPIO/` (from BanaapSPI), delete it
first, otherwise `R40Pins` and `R40Gpio` exist twice.

| Folder/file | Content |
|---|---|
| `BananaPiR40GPIO/R40Pins.tsbnb` | module `R40Pins` |
| `BananaPiR40GPIO/R40Gpio.tsbnb` | class `R40Gpio` |
| `BananaPiR40GPIO/README.en.md` | quick guide with example |

```basic
Dim gpio As New R40Gpio
gpio.SetFunction(R40Pins.PinNumber("PC0"), "SPI0_MOSI")
gpio.SetFunction(R40Pins.PinNumber("PC1"), "SPI0_MISO")
gpio.SetFunction(R40Pins.PinNumber("PC2"), "SPI0_CLK")
gpio.Close
```

## Dependencies

- **Requires:** nothing.
- Compatible with all other tsbNeoAdds packages (no identical names).

## Documentation

| File | Content |
|---|---|
| `BananaPiR40GPIO/README.en.md` | quick guide, comparison with the Rust original |
| `docs/DOKUMENTATION.en.md` | complete documentation of BanaapSPI; for the package, sections 2 and 6–12 apply (sections 1 and 3–5 describe the command line program, which is not in the package) |
| `ROADMAP.md` | status, open items, findings with risk assessment |

Note for AI assistants: before writing code with `R40Gpio`/`R40Pins`, read `BananaPiR40GPIO/README.en.md` and
`docs/DOKUMENTATION.en.md` sections 6–8 and 12. Pin number = port × 32 + index (PC2 = 66).
Errors arrive as exceptions (`IOException`, `InvalidArgumentException`, `OutOfBoundsException`,
`NilObjectException`, `PlatformNotSupportedException`).

Not included: the command line program `App.tsbnb` (set/get/list), project file (see the project
BanaapSPI).
