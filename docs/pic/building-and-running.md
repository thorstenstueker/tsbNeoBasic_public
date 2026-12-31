# Building, simulating and flashing PIC programs

Contents: [project settings](#project-settings) · [building](#building) · [the IDE](#in-the-ide) ·
[the simulator](#the-simulator) · [flashing](#flashing) ·
[clock and configuration words](#clock-and-configuration-words) ·
[looking up classes](#looking-up-classes-and-members) · [problems and solutions](#problems-and-solutions)

## Project settings

The settings are lines in the project file (`.tsbnbproj`). In the IDE you set them in
*Project → Build settings … → Microcontroller*.

| Setting | Default | Meaning |
|---|---|---|
| `Type` | – | `Embedded` for every microcontroller project |
| `MCU` | – | the chip, for example `PIC16F18857`, `PIC12F675` or `PIC18F45K22`. Case does not matter. |
| `ClockHz` | 16 MHz on chips with OSCFRQ, a 4-bit IRCF or a 16 MHz internal oscillator (most enhanced midrange and PIC18 K chips); 8 MHz on other chips with an internal oscillator; else 4 MHz | The CPU clock. The startup code sets the internal oscillator to it. Chips without an internal oscillator need a crystal of exactly this frequency. |
| `Baud` | 9600 | Speed of the serial port. |
| `SerialLineEnd` | `LF` | The end of a line sent by `Print`: `LF`, or `CRLF` for terminal programs that need a carriage return. |
| `IntegerBits` | 16 | Width of `Integer`: 32 makes programs bigger and slower. |
| `StringBytes` | 32 | The longest text made while the program runs, in bytes (4 to 60). Every variable that can hold one takes this plus 3 bytes of RAM; see [language.md](language.md#strings-and-print). |
| `SerialPin` | chips without a serial port: RA0 or GP0; chips with pin select: the pin next to the receive pin's default (RC6 on the PIC16F18857) | The pin `Print` sends on. |
| `VccMillivolts` | 5000 | The supply voltage, for `AnalogInput.Millivolts`. |

Example:

```
tsbNeoBasic project 2
Type = Embedded
MCU = PIC16F18857
Baud = 19200
VccMillivolts = 3300
```

The compile-time constants `TargetPIC`, `TargetMCU`, `Target8Bit` and `TargetEmbedded` are true,
so one program can serve PIC and AVR chips:

```vb
#If TargetPIC Then
  Dim led As New GPIOPin(Pins.RB5, GPIOPin.ModeOutput)
#Else
  Dim led As New GPIOPin(Pins.PB5, GPIOPin.ModeOutput)
#EndIf
```

## Building

```sh
tsbneobasic build MyProject                        # for the chip in MCU
tsbneobasic build MyProject --target PIC16F877A    # another chip, without changing the project
tsbneobasic check MyProject                        # only check, build nothing
```

The build writes two files:

- `MyProject/build/<chip>/MyProject.hex`: Intel HEX, with the configuration words;
- `MyProject.lst`: every instruction with its address and the method it belongs to.

It also reports all three limits:

```
note: PIC16F18857: program memory 1090 of 32768 words (3%), RAM 66 of 4096 bytes (1%), call stack 5 of 16 levels
built MyProject/build/pic16f18857/MyProject.hex
```

- Program memory is counted in words (14 or 12 bits) on PIC10/12/16, and in bytes on PIC18, as
  in the data sheets. The PIC18 listing shows byte addresses.
- RAM is all of it: there is no heap, so this is the whole memory the program uses.
- When a limit is exceeded, the build stops and says by how much.

## In the IDE

- **New project:** *File → New project → PIC project (PIC10, 12, 16, 18)*.
- **Choose the chip:** click `App` in the project tree; the panel *App properties* shows
  *Microcontroller → 8-bit chip* (the same as *Project → Build settings … → Microcontroller*).
  Type part of the name into the search field; the scrollable list holds every chip with a
  definition file. **Clock** offers the family's usual values (internal oscillator, crystals,
  crystals for exact baud rates) or any value in Hz; **Baud** the usual rates. `Integer` width
  and serial pin are set there too. The toolbar shows the chosen chip.
- **Build** (Ctrl+B) makes the HEX file. Errors, including the PIC rules (a `New` in a loop,
  recursion, strings), appear in the error list with file and line.
- **Run** (F5) builds the program and runs it in the simulator, at the speed of the real chip, and
  opens the **Simulator** window:
  - **Chip:** the package with every pin as the firmware drives it – red: output high, grey:
    output low, blue: input high, outlined: input low. Click an input pin to apply the opposite
    level from outside (a button, a switch; outlined yellow), right-click to let it go. The
    tooltip names all functions of the pin.
  - **Ports:** the same as rows of bits per port, with the value.
  - **Analog inputs (ADC):** a slider per channel (0–1023) sets what a conversion reads.
  - **Serial port:** what the firmware sends; a line typed there is sent to it.
  - *Stop* ends the run, *Start* builds and runs again; the last state stays visible. The output
    panel shows what the program prints as well.
- **Typing:** completion and the error check know the chip. They offer only its pins and the PIC
  classes.
- **Help:** *Help → Microcontrollers: PIC* opens this section.

## The simulator

```sh
tsbneobasic simulate MyProject [--chip PIC12F675] [--ms 5000] [--ports] [--input "1s0"] [--adc 2=700]
tsbneobasic simulate firmware.hex --chip PIC16F877A --clock 20000000
```

| Option | Meaning |
|---|---|
| `--chip` | Another chip than the project's `MCU` (required for a `.hex` file). |
| `--ms` | Stop after this many milliseconds of chip time (default 10000). |
| `--ports` | List every change of an output port with its time, for example `PORTB = 0x20`. |
| `--input` | Characters the serial receiver gets (LF is added). Repeat it for several lines. |
| `--clock` | The clock of a `.hex` file; projects use `ClockHz`. |
| `--adc` | What an ADC channel converts to, `channel=value` (0–1023), e.g. `--adc 2=700`. Repeat it for several channels. |

The simulator runs the real firmware, instruction by instruction, on a model of the chip:

| Part | What the model does |
|---|---|
| CPU | The baseline, midrange, enhanced midrange and PIC18 cores, classic and Q series: banks and the access bank, indirect access (FSR, INDF, POSTINC, PLUSW …), table reads, the hardware stack, interrupts. |
| Serial port | `Print` output from EUSART/USART or the UART module; `--input` characters arrive at the receiver. Output on the software serial pin is decoded too. |
| Timers | Timer0; Timer2/4/6 with period register, prescaler and postscaler; Timer1/3/5 (16 bits) from the instruction clock or Fosc. Their flags interrupt when enabled. So `Milliseconds`, `Delay` and your own timer interrupts run in chip time. |
| Pins | Ports with pull-ups and their global enable bit. An input without an outside signal reads its pull-up level. |
| ADC | Channel n reads (100 + 37 × n) mod 1024 (channel 0 reads 100, channel 1 reads 137) unless `--adc` or the simulator window sets it. The converter must be switched on, as on the chip. |
| EEPROM | Erased (&hFF) at the start. The unlock sequence is checked as the chip does: a write without the exact sequence is refused. |
| I2C | The MSSP and the I2C module of the newer PIC18, with one device: a 256-byte memory at address &h50, like a 24C02. The first byte written sets its address pointer. Other addresses do not answer. |
| SPI | The MSSP and the SPI module of the newer PIC18. SDI is wired to SDO: every byte sent comes back. |
| PWM | The timers count, but the CCP/PWM outputs are not driven as a signal. |

At the end it prints the deepest call stack (`call stack: at most 5 levels`).

The simulator is for testing logic and output. Timing-critical code, real sensors and
electrical questions need the chip.

## Flashing

A PIC programmer writes the HEX file: PICkit 3/4/5, MPLAB SNAP or ICD 4/5. Their USB protocol is not
published, so tsbNeoBasic calls Microchip's `ipecmd`. It comes with **MPLAB X** (free from Microchip,
not part of tsbNeoBasic).

```sh
tsbneobasic flash MyProject --programmer pickit4
tsbneobasic flash MyProject --programmer pickit5 --power 3.3      # the PICkit powers the chip
tsbneobasic flash MyProject --programmer snap --monitor /dev/ttyUSB0
```

- The names are `pickit5`, `pickit4`, `pickit3`, `snap`, `icd4`, `icd5`. The project settings
  `Programmer` and `ProgrammerPower` keep both for the project.
- **In the IDE:** choose the programmer in **Project → Build settings …**, then *Chip on the programmer*
  in the toolbar; **Run** writes the chip.
- `ipecmd` is looked for in the search path and in the usual folder of MPLAB X; `TSBNB_IPECMD` names
  another one.
- This call is tested with a stand-in for `ipecmd`, not yet with a programmer.

The same by hand:

**MPLAB IPE** is free from Microchip and comes with MPLAB X. It supports PICkit 3/4/5, MPLAB SNAP,
ICD 4/5 and PM3.

1. Choose the device and press *Apply*.
2. Choose the tool and press *Connect*.
3. Choose the HEX file with *Browse* and press *Program*.

**On the command line**, `ipecmd` (in MPLAB X's `mplab_platform/mplab_ipe` folder) does the same:

```sh
ipecmd -TPPK4 -P16F18857 -M -F"build/pic16f18857/MyProject.hex"        # PICkit 4
ipecmd -TPPK4 -P18F45K22 -M -F"build/pic18f45k22/MyProject.hex" -W5    # PICkit 4, powers the chip with 5 V
```

| Option | Meaning |
|---|---|
| `-T` | The tool, for example `PPK4` for a PICkit 4; `ipecmd` without arguments lists the codes of all tools |
| `-P` | The device, without "PIC" |
| `-M` | Program the whole chip: program memory, EEPROM and configuration |
| `-F` | The HEX file |
| `-W5` | Power the chip from the PICkit at 5 V (`-W3.3` for 3.3 V) |

**Things to know:**

- The HEX file contains the configuration words, so no configuration has to be set in the
  programmer.
- **MPLAB SNAP** can neither power the chip nor make the high programming voltage. It needs
  low-voltage programming, which the chips have switched on by default (LVP), and the board must
  be powered.
- **PICkit 3:** current MPLAB versions no longer support it for many newer chips; use a PICkit 4/5
  or SNAP for those.
- Other programmers read the same Intel HEX file with their own software.

**Connections** (ICSP, the programmer's pin 1 is MCLR):

| Programmer | Chip |
|---|---|
| 1 MCLR/VPP | MCLR (with 10 kΩ to VDD on the board) |
| 2 VDD | VDD |
| 3 GND | VSS |
| 4 PGD | ICSPDAT (PGD) |
| 5 PGC | ICSPCLK (PGC) |
| 6 PGM/LVP | PGM, only on older chips that need it (PIC16F877A RB3 …) |

## Clock and configuration words

The build writes the configuration words:

- **the oscillator:** the internal one where the chip has one. Chips without one get a crystal
  setting: HS above 4 MHz, XT up to 4 MHz;
- **the watchdog:** off;
- **PIC18:** the extended instruction set and the vectored interrupts off, so programs run in the
  classic mode with one interrupt vector at 0x08; port B digital;
- **every other bit** (MCLR, brown-out, low-voltage programming, code protection …) keeps the
  default value of Microchip's device data.

The startup code then sets the internal oscillator to `ClockHz`.

| Chip | `ClockHz` |
|---|---|
| with a flexible internal oscillator (PIC16F18xxx, PIC16F1xxx, PIC18 K/Q) | leave it out (16 MHz), or another frequency the oscillator offers (the data sheet's OSCFRQ or IRCF table) |
| with a fixed 4 MHz internal oscillator (PIC12F675, PIC16F628A) | leave it out |
| without an internal oscillator (PIC16F84A, PIC16F877A, PIC18F452) | the crystal's frequency, for example `ClockHz = 20000000` |

J-series chips (PIC18F46J50 …) keep their configuration words in the last bytes of the program
memory; the HEX file puts them there.

**Baud rate and clock:** the serial port divides the clock. At 4 MHz, 9600 and 19200 baud work;
at 16 MHz, 115200 works on chips with a 16-bit baud rate generator (enhanced midrange, PIC18).
Chips without a serial port send by counted cycles, where 9600 is the safe choice.

## Looking up classes and members

`tsbneobasic api` shows what the framework of the project's chip really has:

```sh
tsbneobasic api MyProject                   # all classes and modules
tsbneobasic api MyProject SPIDevice         # one class with its members
tsbneobasic api MyProject Pins              # the pins of the chip
tsbneobasic api MyProject --find Delay      # every name containing "Delay"
```

## Problems and solutions

| Problem | Cause and solution |
|---|---|
| The build: "New … may run more than once" | A `New` in a loop, or in a method/constructor called from several places. Create the object once in `Run` and pass it on; see [language.md](language.md#the-memory-model). |
| The build: "… calls itself … recursion is not possible" | Rewrite the recursion as a loop. |
| The build: "strings made while the program runs are not available" | `+` or `Str` outside `Print`. Join inside `Print`; see [language.md](language.md#strings-and-print). |
| The build: "comparing strings is not available" | Compare numbers instead, for example state numbers or ASCII codes. |
| The build: "floating point numbers are not available on baseline PIC chips" | `/` or a `Double`. Use `\` and integers (fixed point), or a chip of a larger family. |
| The build: the program or RAM does not fit | Smaller types (`UInt8`, `Int16`), fewer 32-bit calculations, smaller arrays; or a larger chip. |
| The serial output is garbage | Wrong baud rate in the terminal, or (with a crystal) `ClockHz` differs from the crystal. |
| No serial output | On chips with pin select, the output is on `SerialPin` (RC6 by default on the PIC16F18857), not necessarily on the pin the data sheet calls TX. On chips without a serial port, it is on RA0/GP0. |
| Received bytes are lost | The receiver holds two bytes: read `Serial.ReadByte` often, and avoid long `Delay`s. |
| `Milliseconds` runs slow | The program does not read the clock often enough (every 16 ms at 16 MHz); see [hardware.md](hardware.md#time-embeddedsystem). |
| The chip does not start after programming | MCLR without its 10 kΩ pull-up; a chip without an internal oscillator but no crystal; or a missing decoupling capacitor. |
| MPLAB IPE: "Target device ID (0x0) is an invalid device ID" | Wiring (PGD/PGC swapped), no power, or a SNAP with a chip whose LVP is off. |
| PWM does not work on a pin | The pin is not a CCP/PWM pin (chips without pin select), or outside the ports the pin select allows. |
| I2C: `Probe` finds nothing | Missing pull-up resistors, SDA/SCL swapped, or a chip family without pin-select codes (see [hardware.md](hardware.md#pins-of-i2c-spi-and-pwm)). |
