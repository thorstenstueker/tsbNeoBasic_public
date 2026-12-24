# PIC microcontrollers (PIC10, PIC12, PIC16, PIC18)

This section is complete in itself. It covers everything you need to program an 8-bit PIC chip
with tsbNeoBasic. You do not need the rest of the documentation: the desktop, web and mobile
parts describe classes and language features that do not exist on a chip with a few hundred
bytes of RAM.

## What you get

tsbNeoBasic turns a BASIC program into firmware for 8-bit PIC chips:

| Core | Examples |
|---|---|
| **Baseline** | PIC10F200, PIC12F508/509, PIC16F54/57/59, PIC16F527 |
| **Midrange** | PIC12F675, PIC12F683, PIC16F84A, PIC16F628A, PIC16F877A, PIC16F88, PIC16F887 |
| **Enhanced midrange** | PIC12F1840, PIC16F1847, PIC16F1459, PIC16F18857, PIC16F15376, PIC16F18146 |
| **PIC18**, including the K40, K42, K83 and Q series | PIC18F452, PIC18F4550, PIC18F45K22, PIC18F47K40, PIC18F26K83, PIC18F27Q43, PIC18F57Q84 |

The result is an Intel HEX file with the configuration words included. A PIC programmer
(PICkit, MPLAB SNAP …) writes it to the chip. Before that you can run the program on your
computer in the built-in PIC simulator. It shows what the program prints, how the pins change and
how deep the call stack gets.

You program the hardware directly: every register and field of the data sheet is a name of the
language, and the program can have an `Interrupt Sub` ([registers.md](registers.md)). The
hardware classes (`GPIOPin`, `PWMOutput`, `I2CBus` …) are optional helpers on top. The runtime
takes a timer or the serial port only when the program uses a feature that needs it, and it uses
no interrupts.

The code generator, assembler and simulator are tsbNeoBasic's own. You need no XC8, no MPLAB X,
no gputils, and no GPL tool is used. MPLAB IPE, or another programmer's software, is only needed
to write the HEX file to the chip.

## How PIC programs differ

PIC chips are much smaller than AVR chips, from 16 bytes to a few KB of RAM, and they keep return
addresses in a hardware stack of 2 to 127 levels. tsbNeoBasic therefore builds PIC programs
without a heap. Every variable and every object gets a fixed address when the program is built.
The consequences:

- **`New` runs only once per place in the program,** not in a loop.
- **No recursion.**
- **Strings have a fixed maximum length** (setting `StringBytes`, default 32 bytes). `Print` puts texts
  and numbers together as it sends them, without a buffer.
- **Arrays have a fixed size.**
- **No floating point and no exceptions yet.**

In return, a program runs on a PIC12F675 with 64 bytes of RAM. The build reports every limit
with a clear message. [language.md](language.md) explains the model and what works.

## The pages of this section

| Page | Read it when you want to … |
|---|---|
| [registers.md](registers.md) | program the chip as its data sheet describes it: registers and their fields by name, timers, CCP/PWM, pin select and every other peripheral set up by hand, the interrupt routine, which hardware the runtime takes and when, differences from C |
| [getting-started.md](getting-started.md) | make the first project: create it, write it, simulate it, flash it, see its output |
| [language.md](language.md) | know how the language works without a heap: types, strings, arrays, classes, what is missing, and how to write programs that fit |
| [hardware.md](hardware.md) | use pins, buttons, analog inputs, PWM, I2C, SPI, the EEPROM, the serial port and time: every class with every member and its behaviour |
| [examples.md](examples.md) | start from complete, tested programs: debounced button, dimmer, servo, running light, serial commands, I2C EEPROM, SPI flash, saved settings, several tasks at once |
| [building-and-running.md](building-and-running.md) | build, use the simulator, flash with MPLAB IPE and a PICkit or SNAP, choose the clock, and solve problems |

## A program in one look

```vb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim led As New GPIOPin(Pins.RB5, GPIOPin.ModeOutput)
    Dim pot As New AnalogInput(Pins.RA0)
    Do
      led.Toggle
      EmbeddedSystem.Delay(100 + pot.Read)            ' 100..1123 ms
      Print "pot: " + Str(pot.Read)
    Loop
  End Function
End Class
```

- `App` is the application. Its event `Run` is the program, which normally loops forever.
- `Print` writes a line to the serial port, at 9600 baud by default. Chips without a serial port
  send it bit by bit on a pin.
- `Pins.RB5` is pin 5 of port B, as in the data sheet. Chips with GPIO name their pins
  `Pins.GP0` … `Pins.GP5`.

## Chips

All 1107 PIC chips of Microchip's device packs have a definition file in `devices/pic/`, with
memories, banks, pins, peripherals, peripheral pin select and configuration words. The hardware
classes read these files, so a class works on every chip that has the hardware.

- A small program builds and runs on 566 of the 590 PIC10/12/16 chips and on all 517 PIC18
  chips. The others have too little RAM or program memory even for a blinking LED, and the build
  says so.
- Sizes measured on the PIC16F18857:

| Program | Program memory | RAM |
|---|---|---|
| the start program of a new project (blinking LED, `Print`) | 855 words | 55 bytes |
| saved settings in the EEPROM | 843 words | 56 bytes |
| I2C scan and EEPROM access | 1090 words | 66 bytes |
| serial commands | 1538 words | 88 bytes |
| dimmer (analog input, PWM, timing) | 4060 words | 146 bytes |

The dimmer is bigger because the PWM frequency is computed with 32-bit division.

## What is not there yet

- **Flashing from the IDE:** for now MPLAB IPE or another programmer does it, see
  [building-and-running.md](building-and-running.md).
- **Language:** floating point, exceptions, `Input`, and arrays that grow.
- **Hardware classes** (by registers all of it is usable already):
  - EEPROM on the PIC18 Q10;
  - I2C and SPI on chips whose device data lack pin-select codes (PIC16F1614–1619,
    PIC16F1764–1779, PIC18 J94/J99).
- **16-bit chips** (PIC24, dsPIC) follow after the 8-bit chips.

Other microcontrollers: the ESP32 is in [../embedded/README.md](../embedded/README.md), the AVR
chips (ATmega, ATtiny) are in [../avr/README.md](../avr/README.md).
