# AVR microcontrollers (ATmega, ATtiny, AVR Dx/Ex)

This section is complete in itself. It covers everything you need to program an AVR chip with
tsbNeoBasic. You do not need the rest of the documentation: the desktop, web and mobile parts
describe classes that do not exist on a chip with 2 KB of RAM.

## What you get

tsbNeoBasic turns a BASIC program into firmware for 8-bit AVR chips:

- classic **ATmega** and **ATtiny**: the chips of the Arduino Uno, Nano, Mega and Leonardo,
  ATtiny84/85 and others;
- **tinyAVR 0/1/2**, such as the ATtiny1614 or ATtiny3216;
- **megaAVR 0**, such as the ATmega4809 of the Arduino Nano Every;
- **AVR Dx and Ex**, such as the AVR128DA48 or AVR64DD32.

The result is an Intel HEX file. `tsbneobasic flash` or the IDE writes it to the chip, through the
Arduino bootloader, an Arduino as ISP programmer or UPDI. Before that you can run the program on your computer in
the built-in AVR simulator. It shows what the program prints, how the pins change and how much
stack it uses.

You program the hardware directly: every register and field of the data sheet is a name of the
language, and every interrupt vector can have an `Interrupt Sub`
([registers.md](registers.md)). The hardware classes (`GPIOPin`, `PWMOutput`, `I2CBus` …) are
optional helpers on top. The runtime takes a timer or the serial port only when the program uses
a feature that needs it.

Everything is included in tsbNeoBasic. The bundled zig, with LLVM's AVR back end, compiles the
generated code, and its linker links it. Startup code, interrupt vectors, arithmetic, floating
point and the HEX writer are tsbNeoBasic's own. You do not install avr-gcc, avr-libc or the
Arduino IDE, and no GPL tool is used.

## The pages of this section

| Page | Read it when you want to … |
|---|---|
| [registers.md](registers.md) | program the chip as its data sheet describes it: registers and their fields by name, timers, PWM modes and every other peripheral set up by hand, interrupt routines, which hardware the runtime takes and when, differences from C |
| [getting-started.md](getting-started.md) | make the first project: create it, write it, simulate it, put it on an Arduino Uno, see its output |
| [language.md](language.md) | know which parts of the language work on AVR chips: types, strings, arrays, classes, exceptions, memory, and what is missing |
| [hardware.md](hardware.md) | use the optional hardware classes for quick results: pins, buttons, analog inputs, PWM and servos, I2C, SPI, the EEPROM, the serial port and time: every class with every member, its behaviour and its errors |
| [examples.md](examples.md) | start from complete, tested programs: debounced button, dimmer, servo, serial commands, I2C EEPROM, SPI flash, saved settings, several tasks at once |
| [building-and-running.md](building-and-running.md) | build, use the simulator, flash with avrdude, set the clock and the fuses, and solve problems |

## A program in one look

```vb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim led As New GPIOPin(Pins.PB5, GPIOPin.ModeOutput)   ' the LED of an Arduino Uno (D13)
    Dim pot As New AnalogInput(Pins.PC0)                    ' a potentiometer on A0
    Do
      led.Toggle
      EmbeddedSystem.Delay(100 + pot.Read)                  ' 100..1123 ms
      Print "pot: " + Str(pot.Read)
    Loop
  End Function
End Class
```

- `App` is the application. Its event `Run` is the program. A firmware normally never leaves
  `Run`: it loops.
- `Print` writes a line to the serial port, at 9600 baud by default.
- `Pins.PB5` is pin 5 of port B. The names are the ones in the chip's data sheet, not the Arduino
  numbers; [hardware.md](hardware.md) has the Arduino table.

## Chips

All 285 AVR chips of Microchip's device packs have a definition file in `devices/avr/`, with
memories, interrupts, pins, peripherals and fuses. The hardware classes read these files, so a
class works on every chip that has the hardware.

| Family | Examples | Notes |
|---|---|---|
| classic ATmega | ATmega328P, ATmega2560, ATmega1284P, ATmega32U4, ATmega644P | Arduino Uno/Nano (328P), Mega (2560), Leonardo/Micro (32U4) |
| classic ATtiny | ATtiny85, ATtiny84, ATtiny861, ATtiny1634, ATtiny167 | chips without a serial port send `Print` on a pin |
| tinyAVR 0/1/2 | ATtiny1614, ATtiny3216, ATtiny1627, ATtiny814 | constants are read straight from the flash and need no RAM |
| megaAVR 0 | ATmega4809, ATmega4808, ATmega808 | Arduino Nano Every |
| AVR Dx, Ex | AVR128DA48, AVR128DB48, AVR64DD32, AVR32EA32, AVR32EB32 | |

**How big a chip must be:** a program contains what it uses. Memory management for objects is
always there; handling exceptions (`Try`, the event `UnhandledException`, destructors) adds about
2 KB as soon as the program has one of them. Measured on the ATmega328P:

| Program | Flash |
|---|---|
| `Print` of a calculated number, nothing else | 2.5 KB |
| the same with one `Double` calculation | 5 KB |
| blinking LED | 4 KB (ATtiny45: 3 KB, ATtiny25: 2 KB) |
| the start program of a new project (blinking LED and `Print`) | 4.5 KB |
| the dimmer from [examples.md](examples.md) (analog input, PWM, `Print`) | 7 KB |
| the I2C example (scan, write, read, exceptions) | 11.5 KB |
| the serial command example (`Input`, string functions, `Select Case` on strings) | 12.5 KB |

RAM is rarely the limit: these programs use 5–50 bytes of static RAM, and the rest is free for
objects, strings and the stack. **8 KB of flash fits small programs; 16–32 KB is comfortable.**

**Chips with 4 KB of flash or less** (ATtiny45, ATtiny412, ATmega48 …) fit programs that use pins,
waiting and a few texts. Set `IntegerBits = 16`, use registers instead of the hardware classes
where it gets tight, and avoid `Double`. Two things differ there:

- `Delay` and `DoEvents` count clocks instead of reading the millisecond clock: the timer stays
  free, and interrupt routines lengthen the wait by the time they take.
- With 2 KB or less (ATtiny25, ATtiny2313, ATtiny202 …) an exception nobody handles stops the chip
  without a text. Test such a program on a bigger chip in the simulator first.

On the ATtiny13 (1 KB of flash, 64 bytes of RAM) only a program that works with registers fits.

These chips are not supported, and the build says so:

- the reduced core (ATtiny4/5/9/10/20/40/102/104), with 16 registers and 32–256 bytes of RAM;
- ATtiny11/12/15, which have no RAM.

## What is not there yet

- **Programmers with a USB driver of their own** (USBasp, AVRISP mkII …) and setting fuses from the
  IDE: `tsbneobasic flash` calls an installed avrdude and has `--fuse`, see
  [building-and-running.md](building-and-running.md#flashing).
- **More hardware classes** (by registers all of it is usable already):
  - I2C and SPI on the USI (ATtiny85, ATtiny84);
  - a second I2C, SPI or serial port;
  - other pin routes (PORTMUX);
  - the timers named in [hardware.md](hardware.md).
- **Not tested on a chip:** the NVM commands of the AVR Ex chips follow the data sheet and run
  only in the simulator so far.

Other microcontrollers: the ESP32 is in [../embedded/README.md](../embedded/README.md), the
8-bit PIC chips are in [../pic/README.md](../pic/README.md), the ARM chips of the SAM families in
[../sam/README.md](../sam/README.md).
