# Building, simulating and flashing AVR programs

Contents: [project settings](#project-settings) · [building](#building) ·
[the IDE](#in-the-ide) · [the simulator](#the-simulator) ·
[flashing](#flashing) · [clock and fuses](#clock-and-fuses) ·
[looking up classes](#looking-up-classes-and-members) · [problems and solutions](#problems-and-solutions)

## Project settings

The settings are lines in the project file (`.tsbnbproj`). In the IDE you set them in
*Project → Build settings … → Microcontroller*.

| Setting | Default | Meaning |
|---|---|---|
| `Type` | – | `Embedded` for every microcontroller project |
| `MCU` | – | the chip, for example `ATmega328P`, `ATtiny85` or `AVR128DA48`. Case does not matter. |
| `ClockHz` | classic chips: 1 MHz (internal 8 MHz / 8); tinyAVR, megaAVR 0, AVR Ex: 3.333 MHz; AVR Dx: 4 MHz | The CPU clock in Hz. On the newer chips the startup code sets the clock to this value. On classic chips it must match the clock the fuses give, see [clock and fuses](#clock-and-fuses). |
| `Baud` | 9600 | Speed of the serial port (`Print`, `Input`, `Serial`). |
| `SerialLineEnd` | `LF` | The end of a line sent by `Print`: `LF`, or `CRLF` for terminal programs that need a carriage return. |
| `VccMillivolts` | 5000 | The supply voltage: the reference of `AnalogInput.Millivolts`. |
| `IntegerBits` | 32 | Width of `Integer`: 16 makes programs smaller and faster, but `Integer` then ends at 32767. |
| `SerialPin` | PB1, else PA1, PD1, PC1 | Only for chips without a serial port: the pin `Print` sends on. |
| `Programmer`, `ProgrammerBaud` | what suits the chip | How the chip is written, see [flashing](#flashing). |
| `SerialRxPin` | none | Only for chips without a serial port: the pin `Input` receives on, for example `PB2`. |

Example for an Arduino Uno:

```
tsbNeoBasic project 2
Type = Embedded
MCU = ATmega328P
ClockHz = 16000000
Baud = 115200
```

The compile-time constants `TargetAVR`, `TargetMCU`, `Target8Bit` and `TargetEmbedded` are true:

```vb
#If TargetAVR Then
  Const LedPin = 13          ' Pins.PB5
#Else
  Const LedPin = 21
#EndIf
```

## Building

```sh
tsbneobasic build MyProject                       # for the chip in MCU
tsbneobasic build MyProject --target ATtiny85     # another chip, without changing the project
tsbneobasic check MyProject                       # only check, build nothing
```

The build writes `MyProject/build/<chip>/MyProject.hex` (Intel HEX) and `MyProject.elf`, and
reports how full the chip is:

```
note: compiling for ATmega328P (atmega328p, 16000000 Hz) …
note: ATmega328P: flash 6812 of 32768 bytes (20%), RAM 25 of 2048 bytes (1%)
built MyProject/build/atmega328p/MyProject.hex
```

- **RAM** counts the global variables only. The heap and the stack use the rest while the program
  runs.
- When the program does not fit, the build stops and says by how many bytes it is too big.

## In the IDE

- **New project:** *File → New project → AVR project (ATmega, ATtiny)*.
- **Choose the chip:** click `App` in the project tree; the panel *App properties* shows
  *Microcontroller → 8-bit chip* (the same as *Project → Build settings … → Microcontroller*).
  Type part of the name into the search field; the scrollable list holds every chip with a
  definition file. **Clock** offers the family's usual values (internal oscillator, crystals,
  crystals for exact baud rates) or any value in Hz; **Baud** the usual rates. `Integer` width
  and serial pin are set there too. The toolbar shows the chosen chip.
- **Build** (Ctrl+B) makes the HEX file. Errors appear in the error list with file and line.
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
- **Typing:** completion and the error check know the chip. They offer only its pins and the
  8-bit classes, and underline `Pins.PD7` on an ATtiny85 or a class like `Dictionary`.
- **Help:** *Help → Microcontrollers: AVR* opens this section.

## The simulator

```sh
tsbneobasic simulate MyProject [--chip ATtiny85] [--ms 5000] [--ports] [--input "a line"] [--adc 3=700] [--release]
tsbneobasic simulate firmware.hex --chip ATmega328P --clock 16000000
```

| Option | Meaning |
|---|---|
| `--chip` | Another chip than the project's `MCU` (required for a `.hex` file). |
| `--ms` | Stop after this many milliseconds of chip time (default 10000). |
| `--ports` | List every change of an output port with its time, for example `PORTB = 0x20`. |
| `--input` | A line the serial port receives (LF is added). Repeat it for several lines. |
| `--adc` | What an ADC channel converts to, `channel=value` (0–1023), e.g. `--adc 3=700`. Repeat it for several channels; the others read 512. |
| `--clock` | The clock of a `.hex` file; projects use `ClockHz`. |

The simulator runs the real firmware, instruction by instruction, on a model of the chip:

| Part | What the model does |
|---|---|
| CPU | All AVR instruction sets including AVR8X (tinyAVR, megaAVR 0, Dx/Ex), with exact cycle counts. |
| Serial port | `Print` output; `--input` lines; the receive interrupt. The software serial pin of chips without a USART is decoded too. |
| Timers | The classic 8- and 16-bit timers in every waveform mode (normal, CTC, fast PWM, phase correct, TOP = 0xFF/OCRnA/ICRn), both prescaler tables, compare and overflow flags, ICF when ICRn is TOP; TCA in single mode and TCB0 of the newer chips. Flags interrupt when enabled, as on the chip. So `Milliseconds`, `Delay` and your own timer interrupts run in chip time. |
| Pins | Ports with pull-ups. An input without an outside signal reads its pull-up level, so a button with `PullUp` reads `True`. |
| ADC | Every channel reads 512 (half the supply) unless `--adc` sets it. Classic chips: a conversion takes 13 ADC clocks (the first after `ADEN` 25) at the prescaler `ADPS`; then `ADIF` is set and interrupts through the `ADC` vector when `ADIE` is set; `ADLAR` adjusts the result to the left; auto trigger (`ADATE`) by `ADTS`: free running, analog comparator, INT0, Timer0 compare A/overflow, Timer1 compare B/overflow/capture, on the rising edge of the flag as on the chip. Newer chips: the conversion ends at once, `RESRDY` interrupts. |
| EEPROM | Erased (&hFF) at the start. Classic chips check the EEMPE/EEPE timing as the chip does, and the NVM controller of the newer chips is modelled. |
| I2C (TWI) | One device on the bus: a 256-byte memory at address &h50, like a 24C02. The first byte written sets its address pointer, and every byte moves it on. Other addresses do not answer. |
| SPI | MISO is wired to MOSI: every byte sent comes back. |
| PWM | The timers count, but the output pins (OCnx) are not driven as a signal. |

At the end it prints the deepest stack use (`stack: at most 133 bytes`). Compare that with the
free RAM, so that the stack does not run into the heap.

The simulator is for testing logic and output. Timing-critical code, real sensors and
electrical questions need the chip.

## Flashing

`tsbneobasic flash` builds the project, writes it to the chip, reads it back and compares. In the
IDE choose the board in the toolbar (instead of *Simulator*) and press **Run**.

```sh
tsbneobasic flash MyProject --port /dev/ttyACM0
tsbneobasic flash MyProject --port COM3 --monitor COM3      # then show the serial output
```

| Hardware | `--programmer` | Without the option it is used for |
|---|---|---|
| Arduino Uno, Nano (bootloader, STK500 version 1) | `arduino` | ATmega without USB |
| Arduino Mega 2560 (bootloader, STK500 version 2) | `wiring` | ATmega640/1280/1281/2560/2561 |
| Arduino Leonardo, Micro (bootloader, AVR109) | `avr109` | ATmega16U4/32U4, AT90USB |
| an Arduino with the sketch *ArduinoISP* | `arduino-isp` | ATtiny |
| USB serial adapter at the UPDI pin | `updi` | tinyAVR 0/1/2, megaAVR 0, AVR Dx/Ex |
| USBasp, AVRISP mkII, Nano Every … | `usbasp`, `avrispmkii`, `jtag2updi` … | – |

- The last row calls **avrdude**, because these programmers need its USB drivers. avrdude is free
  software (GPL) and not part of tsbNeoBasic: install it yourself.
- `--baud 57600` for an Arduino Nano with the old bootloader.
- Serial ports are `/dev/ttyACM0` or `/dev/ttyUSB0` on Linux (your user must be in the group
  `dialout`), `COM3` etc. on Windows, and `/dev/cu.usbmodem…` or `/dev/cu.usbserial…` on macOS.
- The project settings `Programmer` and `ProgrammerBaud` keep both for the project (IDE: **Project →
  Build settings …**).
- Before anything is written the signature of the chip is compared with the chip of the project.
- **A UPDI adapter** is a USB serial adapter with a 470 Ω–1 kΩ resistor from its TX to the
  chip's UPDI pin; RX goes straight to the UPDI pin.
- **Flashing with ISP or UPDI** erases the whole chip, the EEPROM included unless the EESAVE fuse
  is set. It also removes an Arduino bootloader; to put the bootloader back, use the Arduino IDE
  (*Burn Bootloader*). A chip that is locked against reading is erased when it is opened over UPDI.

These protocols are tested against simulated programmers (avrdude writes to the same ones), not yet
with real boards.

## Clock and fuses

The HEX file holds only the program. The clock source, the brown-out detector and similar
options are fuses: bits that stay on the chip and are set separately.

**Classic ATmega and ATtiny:** the clock comes from the fuses, and `ClockHz` must match it.

| Situation | Clock | `ClockHz` |
|---|---|---|
| a new chip from the factory: internal 8 MHz oscillator, CKDIV8 set | 1 MHz | leave it out |
| an Arduino board (16 MHz crystal, fuses set by the bootloader) | 16 MHz | `16000000` |
| a 3.3 V Pro Mini | 8 MHz | `8000000` |

You can change the clock of a bare ATmega328P with an ISP programmer:

| Low fuse | Clock |
|---|---|
| `0x62` | factory setting: internal 8 MHz / 8 = 1 MHz |
| `0xE2` | internal 8 MHz |
| `0xFF` | external crystal of 8 MHz or more |

For example `tsbneobasic flash MyProject --programmer arduino-isp --port /dev/ttyACM0 --fuse CKDIV8=1`
(or `avrdude -c usbasp -p m328p -U lfuse:w:0xE2:m`) gives `0xE2`, then `ClockHz = 8000000`. `--fuse` changes
one field of a fuse and leaves the others; it can be given several times. Other chips
have other fuse bits: look in the data sheet or in `devices/avr/<chip>.mcu`, section `[fuse LOW]`. A bit
is 1 when it is *not* programmed. A setting is given by its name or its number; where Microchip uses a name
twice, only by its number (the message lists them). In the IDE, **Fuses …** beside the chosen board reads
the fuses of the chip, shows every field with its meaning, and writes what you change. Settings after which the chip could no longer be programmed
(`RSTDISBL`, `SPIEN`, `DWEN`, `RSTPINCFG`, `UPDIPINCFG`) are refused.
**Set fuses with care:** a fuse that selects a crystal the board does not have stops the chip
until a crystal or an outside clock is connected.

**tinyAVR, megaAVR 0, AVR Dx/Ex:** no fuse change is needed. The startup code sets the clock
prescaler (tinyAVR, megaAVR 0, AVR Ex) or the oscillator frequency (AVR Dx) to `ClockHz`. Possible
values are the oscillator frequency divided by 1, 2, 4, 6, 8 … (16/20 MHz oscillators), or 1, 2,
3, 4, 8 … 24 MHz on the AVR Dx.

**Baud rate and clock:** the serial port divides the clock. At 1 MHz, 9600 baud is the fastest
reliable rate; at 8 MHz, 38400 works and 115200 is borderline; at 16 MHz, 115200 works.

## Looking up classes and members

`tsbneobasic api` shows what the framework of the project's chip really has:

```sh
tsbneobasic api MyProject                   # all classes and modules
tsbneobasic api MyProject I2CBus            # one class with its members
tsbneobasic api MyProject Pins              # the pins of the chip
tsbneobasic api MyProject --find Delay      # every name containing "Delay"
```

## Problems and solutions

| Problem | Cause and solution |
|---|---|
| The serial output is garbage | `ClockHz` does not match the real clock (an Arduino needs 16000000), or the terminal's baud rate differs from `Baud`. |
| No output at all on a Leonardo, Micro or Nano Every | Their USB connection is not the serial port `Print` uses. Connect a USB serial adapter to TX, see [hardware.md](hardware.md#which-pin-does-what). |
| `Input` never returns | The terminal sends CR only. Set it to send LF (Arduino Serial Monitor: *Newline*; picocom: `--omap crlf`). |
| `Delay(1000)` takes 8 seconds | The chip runs at 1 MHz (factory fuses) but `ClockHz` says 8 MHz, or the other way round. |
| avrdude: `not in sync` / `programmer is not responding` | Wrong port or baud rate (old Nano: `-b 57600`), or the board is a Leonardo, which needs a double reset first. |
| avrdude: `cannot open port … permission denied` (Linux) | Add your user to the `dialout` group (Arch: `uucp`) and log in again. |
| avrdude: `device signature = 0x000000` | ISP wiring, missing power, or a chip whose fuses select a missing crystal. |
| The build says "the program uses what 8-bit chips … do not have" | A feature that does not exist on 8-bit chips: see [language.md](language.md). |
| The build says the program does not fit | Use `IntegerBits = 16`, avoid `Double`, fewer string functions; or a chip with more flash. |
| `fatal: OutOfMemoryException` | The heap is full: fewer objects and strings at once, smaller arrays, `UInt8` instead of `Integer`. Watch `EmbeddedSystem.FreeMemory`. |
| The chip resets now and then | Servos or motors on the board's supply: power them separately. Or `EmbeddedSystem.Restart`/an exception in `UnhandledException`. |
| I2C: every address answers, or none does | Missing pull-up resistors on SDA/SCL, or SDA and SCL swapped. |
| PWM does not work on a pin | The pin is not a compare output at its default place, or it is TX/RX of the serial port. The `IOException` names the pin. |
