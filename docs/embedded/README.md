# Embedded programs (ESP32)

tsbNeoBasic builds programs for ESP32 microcontrollers. A project of type `Embedded` becomes
one firmware image. You can flash that image onto a board or run it in Espressif's QEMU.
There are two kinds of programs:

- **without a user interface**: like a console program, for sensors, control and network
  services. `Print` goes to the serial port.
- **with a display**: the project's display settings (a board preset or your own
  controller, pins and resolution) add a display, touch and the `Embedded…` controls (see
  [user-interface.md](user-interface.md)).

The language is the same as on the desktop. Strings, `Format`, Currency, exceptions,
Variant, Dictionary, JSON, classes, events, timers and threads behave identically. Runtime
classes that cannot exist on a microcontroller raise `UnsupportedOperationException` when
they are used. These are windows, the web server, databases, shells and external
libraries.

- [hardware.md](hardware.md): GPIO, PWM, ADC, I2C, SPI, UART, settings in flash, system
  functions, sleep, files
- [user-interface.md](user-interface.md): displays, touch, board presets, fonts, controls
- [network.md](network.md): Wi-Fi, sockets, HTTP(S), e-mail, MQTT, SNTP, Bluetooth LE

The 8-bit chips have sections of their own: [AVR](../avr/README.md) (ATmega, ATtiny, AVR Dx/Ex)
and [PIC](../pic/README.md) (PIC10, PIC12, PIC16, PIC18), and so have the [SAM](../sam/README.md)
chips (ARM Cortex-M0+ and M4F). They work differently from the ESP32: no
operating system, no network, a few KB of memory, and the program is a HEX file.

## Chips

| Target | Chip | Notes |
|---|---|---|
| `esp32s3` | ESP32-S3 (Xtensa, 2 cores, optional PSRAM, USB) | recommended, especially with a display; the default |
| `esp32` | ESP32 (Xtensa, 2 cores) | the classic; many display boards |
| `esp32c3` | ESP32-C3 (RISC-V, 1 core) | small and cheap, no display presets |
| `esp32c6` | ESP32-C6 (RISC-V, 1 core, Wi-Fi 6) | not in QEMU |

The chip comes from the project setting `EspChip` or from `--target`.

## What has to be installed

1. **ESP-IDF 5.5** from Espressif, for example in `~/esp/esp-idf-v5.5.6`. Follow
   Espressif's installation guide (`./install.sh esp32,esp32s3,esp32c3,esp32c6`).
   tsbNeoBasic looks in `TSBNB_IDF_PATH` and `IDF_PATH` first, then in `~/esp/esp-idf*`.
2. For tests without a board, Espressif's QEMU:
   `python tools/idf_tools.py install qemu-xtensa qemu-riscv32` inside the ESP-IDF folder.

You do not need Rust. The tsbNeoBasic runtimes for the four chips come with the package.
A project with a display needs LVGL and the display drivers. ESP-IDF's component manager
fetches them from `components.espressif.com`, always in the same, fixed versions.

## Building, flashing, running

```sh
tsbneobasic build Thermometer --target esp32s3          # → build/esp32s3/<name>.bin
tsbneobasic flash Thermometer --port /dev/ttyUSB0       # build, flash, serial monitor
tsbneobasic flash Thermometer --qemu                    # build and run in QEMU
tsbneobasic flash Thermometer --qemu --seconds 10       # stop QEMU after 10 seconds
```

`build` writes `build/<chip>/<name>.bin`. That one image holds the bootloader, partition table
and program, so it can be flashed at address 0 with any flashing tool, for example
`esptool.py write_flash 0 name.bin`. The generated ESP-IDF project is written to
`~/.cache/tsbneobasic/esp/` (ESP-IDF cannot build in folders with spaces or colons), and that
folder is emptied first on every build: each `build` and `flash` runs the complete ESP-IDF build
(several minutes), so the same project always gives the same firmware, without the build date
and time ([Deterministic builds](../targets.md#deterministic-builds)).

`flash --qemu` runs the firmware in QEMU (ESP32, ESP32-S3, ESP32-C3). A program with a display
gets QEMU's window with the virtual display. With `TSBNB_QEMU_HEADLESS=1`, or without a
desktop, there is no window.

## Project settings

The settings are lines in the project file (`Key=Value`) or entries in the IDE's project
settings.

| Setting | Values | Default |
|---|---|---|
| `EspChip` | `esp32`, `esp32s3`, `esp32c3`, `esp32c6` | `esp32s3` |
| `EspFlashSize` | `2MB`, `4MB`, `8MB`, `16MB` | `4MB` |
| `EspPSRAM` | `true` for boards with external PSRAM (ESP32, ESP32-S3) | `false` |
| `EspConsole` | where `Print` and the serial monitor go: `uart` (the UART, usually behind the board's USB-serial chip), `usb` (the chip's own USB port, S3/C3/C6), `both` | `uart` |
| `EspNetwork` | `qemu`: QEMU's virtual Ethernet for tests (see [network.md](network.md)) | – |
| `EspSdkConfig` | further ESP-IDF options, separated by `;` (`CONFIG_…=…`) | – |
| `EspBoard`, `EspDisplay…`, `EspTouch…`, `EspFont…`, `EspTheme…` | display and touch, see [user-interface.md](user-interface.md) | no display |

The flash holds the program and a FAT file system mounted at `/storage`
(`SpecialFolder.ApplicationData`, `Documents` and so on; temporary files in `/storage/tmp`).
With 4 MB of flash or less the file system has 256 KB. With more flash it gets a quarter of
it, and the program gets the rest.

## The program

```vb
Class App Inherits EmbeddedApplication
  Event Run(args() As String) As Integer
    Print "Hallo vom " + EmbeddedSystem.ChipModel
    Dim led As New GPIOPin(2, GPIOPin.ModeOutput)
    Blink = New Timer
    ...
  End Event
End Class
```

`EmbeddedApplication` works like `ConsoleApplication`. `Run` runs first. After it, the program
keeps handling events as long as something is active: timers, pin events, a UART with
`DataAvailable` or a display. Without any of these it ends. `Quit` ends it at once.

When the program ends, the serial port shows
`[tsbNeoBasic] program ended with exit code N`. The chip then stays idle until it is reset
or restarted (`EmbeddedSystem.Restart`).

An unhandled exception is reported on the serial port with its class and message, and the
program ends.

## Memory

An ESP32 has about 300 KB of RAM for the program, and an ESP32-S3 with PSRAM has several MB
more. Strings, arrays and objects work as on the desktop, but large data (big files read at
once, large images) quickly fills the memory. `EmbeddedSystem.FreeMemory` shows what is left.
Threads get 20 KB of stack each. When there is no memory for a new thread, `OutOfMemoryException`
is raised.

## Not available on the device

Windows and desktop controls, the web server, database drivers, `Shell`,
loading libraries at run time and picture decoders other than PNG are not available. A
`Declare` is linked into the firmware, so it can call C functions of ESP-IDF directly. Text encodings other than UTF-8, UTF-16/32, ISO-8859-1, ASCII and
Windows-1252 are missing too. Time zones work through a built-in table of the common zones.

Wi-Fi, sockets, HTTP(S), e-mail, MQTT, time from the internet and Bluetooth LE are described in
[network.md](network.md).
