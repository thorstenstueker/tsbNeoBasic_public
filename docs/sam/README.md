# SAM microcontrollers (ARM Cortex-M0+ and Cortex-M4F)

This section is complete in itself. It covers everything you need to program a SAM chip with
tsbNeoBasic, without an operating system ("bare metal"). You do not need the rest of the
documentation: the desktop, web and mobile parts describe classes that do not exist on a
microcontroller.

**Status: the hardware has not been tried on a board yet.** Every program is built for the chips,
and all register addresses and bits the runtime uses are compared with the manufacturer's data
for all 154 chips. The language itself runs correctly on a Cortex-M0 and a Cortex-M4 (in an
emulator). What the peripherals really do is only shown on an evaluation board: run the programs of
`tests/sam` on yours before you rely on it.

## What you get

tsbNeoBasic turns a BASIC program into firmware for these families:

| Family | Core | Default clock | Notes |
|---|---|---|---|
| SAM D20, D21, D10, D11 | Cortex-M0+ | 48 MHz | Arduino Zero and MKR boards (D21) |
| SAM L21, L22 | Cortex-M0+ | 16 MHz | low power |
| SAM C20, C21 | Cortex-M0+ | 48 MHz | 5 V supply |
| SAM D51, E51, E53, E54 | Cortex-M4F, with floating point | 48 MHz, or 120 MHz | |

The result is an Intel HEX file, a binary image (`.bin`) and, for boards with a UF2 bootloader, a
`.uf2` file.

You program the hardware directly: every register and field of the data sheet is a name of the
language, and every interrupt can have an `Interrupt Sub` ([registers.md](registers.md)). The
hardware classes (`GPIOPin`, `PWMOutput`, `I2CBus` …) are optional helpers on top. The runtime
takes a serial unit, a timer or the SysTick only when the program uses a feature that needs it.

Everything is included in tsbNeoBasic. The bundled zig compiles the generated code with LLVM's
ARM back end, and its linker links it. Start code, interrupt vectors, linker script, arithmetic
and floating point are tsbNeoBasic's own. You do not install an ARM compiler, CMSIS or the Arduino
IDE, and no GPL tool is used. **There is no simulator for these chips:** test on a board.

## The pages of this section

| Page | Read it when you want to … |
|---|---|
| [getting-started.md](getting-started.md) | make the first project and put it on a board |
| [registers.md](registers.md) | program the chip as its data sheet describes it: registers and fields by name, interrupt routines, which hardware the runtime takes and when |
| [language.md](language.md) | know which parts of the language work: types, strings, arrays, classes, exceptions, memory, and what is missing |
| [hardware.md](hardware.md) | use the optional hardware classes: pins, analog inputs, PWM and servos, I2C, SPI, the EEPROM, the serial port and time |
| [examples.md](examples.md) | start from complete programs |
| [building-and-running.md](building-and-running.md) | build, choose clock and pins, flash, and solve problems |

## A program in one look

```vb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim led As New GPIOPin(Pins.PA17, GPIOPin.ModeOutput)   ' the LED of an Arduino Zero (D13)
    Dim pot As New AnalogInput(Pins.PA02)                    ' a potentiometer on A0
    Do
      led.Toggle
      EmbeddedSystem.Delay(100 + pot.Read \ 4)               ' 100..1123 ms
      Print "pot: " + Str(pot.Read)
    Loop
  End Function
End Class
```

- `App` is the application. Its event `Run` is the program. A firmware normally never leaves
  `Run`: it loops.
- `Print` writes a line to the serial port, at 9600 baud by default. The build says on which pin.
- `Pins.PA17` is pin 17 of port A. The names are the ones in the chip's data sheet.

## Chips

All 154 chips of these families in Microchip's device packs have a definition file in
`devices/sam/`, with memories, interrupts, pins, clocks, peripherals and registers.

**How big a chip must be:** a program that prints and blinks takes about 3 KB of flash, one
with analog input and PWM about 9 KB, one that uses most string functions and floating point
about 14 KB. The chips with 8 KB (`…13A`) only fit small programs.

## What is not there yet

- Evaluation on boards (see above).
- Cortex-M7 (SAM E70, S70, V70, V71).
- Flashing with SAM-BA or through a debug probe: use the manufacturer's tools for it, see
  [building-and-running.md](building-and-running.md#flashing).
- Hardware classes for USB, CAN, DMA, the DAC, a second serial port, I2C or SPI, and sleep modes.
  By registers all of it is usable already.

Other microcontrollers: the ESP32 is in [../embedded/README.md](../embedded/README.md), the 8-bit
chips are in [../avr/README.md](../avr/README.md) and [../pic/README.md](../pic/README.md).
