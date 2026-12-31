# Building and flashing SAM programs

Contents: [project settings](#project-settings) · [clock](#clock) ·
[choosing pins](#choosing-pins) · [building](#building) · [the IDE](#in-the-ide) ·
[flashing](#flashing) · [testing on a board](#testing-on-a-board) ·
[problems and solutions](#problems-and-solutions)

## Project settings

The settings are lines in the project file (`.tsbnbproj`). In the IDE you set them in
*Project → Build settings … → Microcontroller*.

| Setting | Default | Meaning |
|---|---|---|
| `Type` | – | `Embedded` for every microcontroller project |
| `MCU` | – | the chip, for example `ATSAMD21G18A`. Case does not matter. |
| `ClockHz` | 48 MHz; SAM L21, L22: 16 MHz | the CPU clock in Hz, see [clock](#clock) |
| `Baud` | 9600 | speed of the serial port |
| `SerialLineEnd` | `LF` | The end of a line sent by `Print`: `LF`, or `CRLF` for terminal programs that need a carriage return. |
| `VccMillivolts` | 3300 | the supply voltage: the reference of `AnalogInput.Millivolts` |
| `IntegerBits` | 32 | width of `Integer`: 16 or 32 |
| `SerialTX`, `SerialRX` | chosen by the compiler | pins of the serial port |
| `I2CSDA`, `I2CSCL` | chosen by the compiler | pins of `I2CBus` |
| `SPIMOSI`, `SPIMISO`, `SPISCK` | chosen by the compiler | pins of `SPIDevice` |
| `BootloaderBytes` | 0 | bytes a bootloader takes at the start of the flash; the program begins behind it |
| `EepromBytes` | see [hardware.md](hardware.md#eeprom) | size of the class `EEPROM` |

The compile-time constants `TargetSAM`, `TargetARM`, `Target32Bit`, `TargetMCU` and
`TargetEmbedded` are true; `Target8Bit` is false.

## Clock

The start code sets the clock from the chip's internal oscillators. No crystal and no fuse is
needed. `ClockHz` takes these values; any other is a build error that lists them:

| Family | `ClockHz` |
|---|---|
| SAM D20, D21, D10, D11 | 48000000 (default), 8000000, 4000000, 2000000, 1000000 |
| SAM L21, L22 | 16000000 (default), 12000000, 8000000, 4000000 |
| SAM C20, C21 | 48000000 (default), 24000000, 16000000, 12000000, 8000000, 6000000, 4000000, 3000000 |
| SAM D51, E51, E53, E54 | 48000000, 120000000, 24000000, 16000000, 12000000, 8000000 |

- **Accuracy:** the internal oscillators are exact to a few per cent at most over temperature and
  voltage. That is enough for the serial port; it is not a clock for measuring time over hours.
  Look up the numbers in the data sheet. For a better clock, set up a crystal by registers.
- **Supply voltage:** the flash is set up for a supply of 2.7 V or more. Below that, the highest
  clocks need more wait states: change them in `NVMCTRL_CTRLB.RWS` first thing in `Run`, and use
  a lower `ClockHz`.
- **At 120 MHz** the peripherals get 48 MHz.

## Choosing pins

The serial port, I2C and SPI each need a serial unit of the chip (SERCOM). The units can use many
pins. Without settings the compiler takes usual pins that are free, and the build says which:

```
note: serial port: SERCOM3, TX PA22, RX PA23, 9600 baud
note: I2C: SERCOM0, SDA PA08, SCL PA09
note: SPI: SERCOM1, MOSI PA16, MISO PA18, SCK PA17
```

A finished board has its pins fixed: name them. For the Arduino Zero:

```
SerialTX = PA10
SerialRX = PA11
I2CSDA = PA22
I2CSCL = PA23
SPIMOSI = PB10
SPISCK = PB11
SPIMISO = PA12
```

The chip sets the rules, and the build reports pins that break them:

- **TX** is on pad 0 of a unit, on the Cortex-M0+ chips also on pad 2; **RX** is on another pad of
  the same unit.
- **SDA** is on pad 0 and **SCL** on pad 1 of one unit. Use pins the data sheet lists as I2C pins.
- **MOSI and SCK** are on pads 0 and 1, or 3 and 1, on the Cortex-M0+ also 2 and 3, or 0 and 3;
  **MISO** is on one of the other two.
- The three functions need three different units. The smallest chips have only two or three.
- The compiler never chooses the pins of the debugger (PA30, PA31) and USB (PA24, PA25) by itself.

Only what the program uses is set up: a program without `Print` takes no serial unit.

## Building

```sh
tsbneobasic build MyProject                          # for the chip in MCU
tsbneobasic build MyProject --target ATSAME54P20A    # another chip, without changing the project
tsbneobasic check MyProject                          # only check, build nothing
```

The build writes to `MyProject/build/<chip>/`:

| File | Use |
|---|---|
| `MyProject.hex` | Intel HEX with addresses, for programmers |
| `MyProject.bin` | the bare bytes; they belong at the address `BootloaderBytes` |
| `MyProject.uf2` | only with `BootloaderBytes`, for the SAM D21, L21, D51 and E5x: for UF2 bootloaders |
| `MyProject.elf` | with symbols, for a debugger |

**RAM** in the build's message counts the global variables only; the heap and the stack use the
rest.

## In the IDE

- **Choose the chip:** *App properties → Microcontroller → chip without an operating system*. Type
  part of the name into the search field, for example `samd21g18`. **Clock** offers the values
  above; below it are the pins, the bootloader and the EEPROM.
- **Build** (Ctrl+B) makes the files. **Run** (F5) also copies the firmware to a board whose UF2
  drive is mounted. There is no simulator.
- **Serial output:** choose the serial port in the toolbar. *Run* then shows what the board sends
  after the transfer, at the speed in `Baud`, until *Stop*. **Monitor** shows it without building
  and transferring, also for a board you flash with a programmer. Nothing is sent to the board;
  for `Input` use a terminal program.
- **Typing:** completion and the error check know the chip's pins, registers and fields.
- **Help:** *Help → Microcontrollers: SAM* opens this section.

## Flashing

**Boards with a UF2 bootloader** (many SAM D21 and D51 boards): the bootloader appears as a USB
drive after pressing reset twice.

1. Set `BootloaderBytes`: 8192 for the SAM D21, 16384 for the SAM D51 and E5x. The board's
   documentation or the file `INFO_UF2.TXT` on the drive tells more.
2. `tsbneobasic flash MyProject` builds and copies the `.uf2` file to the drive. With several
   boards, name the drive: `--port /run/media/me/FEATHERBOOT`. You can also copy the file yourself.

The command checks that the board on the drive has the chip family of the firmware.

With `--monitor /dev/ttyACM0` (Windows: `--monitor COM3`) the command then shows the board's serial
output until Ctrl+C. The port is opened before the transfer, so the first lines are not lost.
`tsbneobasic monitor /dev/ttyACM0 --baud 9600` only shows the output.

**Boards with a debugger or a programmer** (Xplained Pro, Curiosity Nano; Atmel-ICE, MPLAB SNAP,
PICkit): write the `.hex` file with the manufacturer's tools, MPLAB X IPE or Microchip Studio. Leave
`BootloaderBytes` at 0. This overwrites a bootloader that is on the chip.

**Arduino Zero and MKR boards** (SAM D21) come with the SAM-BA bootloader at their USB port. It takes
8192 bytes:

1. Set `BootloaderBytes = 8192`.
2. Press the reset button twice quickly; the board then waits in the bootloader (its LED fades in and out).
3. `tsbneobasic flash MyProject --port /dev/ttyACM0` (Windows: `--port COM3`) builds, erases the flash behind the
   bootloader, writes the program and compares it. In the IDE, choose the port in the toolbar and press *Run*.

As long as an Arduino sketch is on the board, step 2 is not needed: the port itself starts the bootloader. A program made
with tsbNeoBasic does not use USB, so after it the button is needed, and `Print` appears at the pins of the serial port,
not at the USB port. The chip is asked for its number first; another one than a SAM D21 is not changed. The bootloader
itself is never written. **Not yet tried on a board** (tested against a bootloader played after its source).

## Testing on a board

`tests/sam` in the source has a test program for each part of the hardware, with the wires to
connect and the output the board must print: see `tests/sam/README.md`.

## Problems and solutions

| Problem | Cause and solution |
|---|---|
| No serial output | `Print` uses other pins than the board's USB connection: compare the build's message with the board's schematic and set `SerialTX` and `SerialRX`. |
| The output is garbage | The terminal's baud rate differs from `Baud`. |
| The program does not start behind a bootloader | `BootloaderBytes` is missing or wrong. |
| The board no longer shows its UF2 drive | A `.hex` file without `BootloaderBytes` has overwritten the bootloader. Write the bootloader again with a programmer. |
| The program starts again and again | A fault, or an interrupt that is switched on without an `Interrupt Sub`: both restart the chip. Every `Interrupt Sub` must also clear its flag. |
| `Input` never returns | The terminal sends CR only. Set it to send LF (picocom: `--omap crlf`). |
| I2C: no device answers | Missing pull-up resistors on SDA and SCL, or other pins than the board's. |
| "… does not fit into …" | Fewer string functions and no `Double`, or a chip with more flash. |
| "the program uses what chips like the … do not have" | See [language.md](language.md). |
| "no free serial unit (SERCOM) …" | The chip has too few units for serial port, I2C and SPI together, or the pins in the settings block each other. |
