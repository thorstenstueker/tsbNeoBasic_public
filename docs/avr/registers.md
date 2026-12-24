# Registers and interrupts on AVR chips

This is how you program the chip itself, the way its data sheet describes it:

- every special function register is a name of the language;
- every field of a register is a member of that name;
- every interrupt vector can have a routine of yours.

You set up timers, PWM, input capture, the ADC or the USART exactly as the data sheet's tables
describe them: waveform mode, prescaler, TOP, compare outputs. Nothing is hidden behind an
abstraction, and nothing in the runtime takes hardware you did not ask for.

The hardware classes of [hardware.md](hardware.md) (`GPIOPin`, `PWMOutput`, `I2CBus` …) are
optional helpers for quick results. You can mix them with register programming, or leave them
out completely.

Contents: [registers](#registers) · [fields](#fields) · [16-bit registers](#16-bit-registers) ·
[interrupt flags](#interrupt-flags) · [interrupt routines](#interrupt-routines) ·
[variables shared with an interrupt](#variables-shared-with-an-interrupt) ·
[what the runtime uses](#what-the-runtime-uses) · [examples](#examples) ·
[compared with C](#compared-with-c-avr-gcc)

## Registers

A register's name is the one in the data sheet and in the chip's definition file
(`devices/avr/<chip>.mcu`). It reads and writes like a variable of type `UInt8`, or `UInt16`
for 16-bit registers:

```vb
OCR2A = 199                 ' write
Dim count As UInt8 = TCNT2  ' read
TCCR2A = &b00100011         ' the whole register at once (&b binary, &h hex)
DDRB = DDRB Or &b00100000   ' read, change, write
```

- **Names:** classic ATmega/ATtiny registers are called as in the data sheet: `TCCR1A`,
  `OCR1A`, `TIMSK1`, `UCSR0B`, `ADMUX`. The registers of the newer chips (tinyAVR 0/1/2,
  megaAVR 0, AVR Dx/Ex) are named module, instance and register, joined with `_`:
  `TCA0_CTRLA`, `TCA0_PER`, `PORTA_DIRSET`, `USART0_BAUD`.
- **Completion:** the IDE completes register names, and after the dot their fields, for the
  chip of the project.
- **Your names come first:** a variable, property or method of yours with the same name as a
  register hides the register. Registers are looked up last.
- **What a write costs:** a register access is a single load or store. Setting or clearing a
  single bit of a register in the low I/O range (classic AVR: data addresses 0x20–0x3F) becomes
  one `sbi` or `cbi` instruction. Its test becomes `sbis` or `sbic`.
- **Constants that do not fit** (`OCR2A = 300` on an 8-bit register) are a build error.
  Variables are cut to the register's width.

## Fields

A field is a group of bits of a register, with the name the data sheet gives it. It is a member
of the register:

```vb
TCCR2A.WGM2 = 3        ' WGM21:20 = 11
TCCR2B.CS2 = 4         ' clock select CS22:20 = 100: clk/64
TIMSK2.OCIE2A = True   ' one bit: True/False or 1/0
If TIFR2.OCF2A Then …  ' read a bit
Dim mode As UInt8 = TCCR2A.WGM2
```

- **Single-bit fields** are Booleans. They also take 0 and 1, and a variable: any value that is
  not 0 sets the bit.
- **Fields of several bits** take a number. It is shifted into place, and the other bits of the
  register stay as they were (read, change, write). A constant that does not fit the field is a
  build error. A variable is cut to the field's bits.
- **A field split over two registers** keeps its name in both, as in the device files:
  - on the ATmega2560, `TCCR4A.WGM4` holds WGM41:40 and `TCCR4B.WGM4` holds WGM43:42;
  - on the ATmega328PB, Timer2's WGM22 is the field `TCCR2B.WGM22`.

  The completion shows the fields of each register.
- **Port bits:** on the classic chips the port registers get the bit names of the data sheet:
  `PORTB.PORTB5`, `DDRB.DDB5`, `PINB.PINB5`. On the chips that have this feature (ATmega48 and
  newer, ATtiny), writing a 1 to a `PIN` bit toggles the output (`PINB.PINB5 = True`). A field
  of a `PIN` register writes only its own bit, so the other outputs stay as they are;
  `PINB.PINB5 = False` writes nothing.
- **Read, change, write is not atomic.** An interrupt that writes the same register between the
  read and the write is overwritten. `sbi`/`cbi` (single bits in the low I/O range) are atomic.
  For anything else that an interrupt routine also writes, turn interrupts off around the change
  (see [variables shared with an interrupt](#variables-shared-with-an-interrupt)).

## 16-bit registers

`TCNT1`, `OCR1A`, `ICR1`, `ADC`, `TCA0_PER` and the other 16-bit registers are one name and one
`UInt16`. Their bytes are also there as 8-bit registers with the data sheet's names: `ADCL` and
`ADCH`, `TCNT1L` and `TCNT1H`, `OCR1AL` … (the name with `L` or `H`). `ADCW` (as in avr-libc) is
the same as `ADC`. The two bytes are accessed in the order the chip needs:

- **classic AVR:** a write is the high byte first, then the low byte; a read is the low byte
  first. The high byte goes through the timer's TEMP register, as the data sheet requires;
- **AVR Dx/Ex, tinyAVR, megaAVR 0:** the low byte first, for both reads and writes.

All 16-bit registers of a timer share one TEMP register. If an interrupt routine accesses a
16-bit register of the same timer, the main program must turn interrupts off around its own
16-bit accesses.

## Interrupt flags

- **Classic AVR:** the hardware clears a timer's or external interrupt's flag when its
  interrupt routine starts.
- **Newer AVRs (tinyAVR, megaAVR 0, AVR Dx/Ex):** the routine clears the flag itself (for
  example `TCA0_INTFLAGS = 1`).
- **Without an interrupt routine** (polling), you clear a flag yourself.

**Flags are cleared by writing a 1.** Write the whole register with only that bit set:

```vb
TIFR1 = &b00000010     ' clears OCF1A, leaves the other flags alone
```

A field works too: `TIFR2.OCF2A = True` writes only that bit, as `sbi` does on the chip, and
clears only that flag. This holds for every flag register (`TIFRn`, `EIFR`, `PCIFR`, `GIFR`,
the `…_INTFLAGS` of the newer chips) and the `PIN` registers, also outside the `sbi` range.

Do not read, change and write a flag register yourself (`TIFR1 = TIFR1 Or 2`). That writes back
the 1s of every flag that is set, and clears them all.

## Interrupt routines

An interrupt routine is a `Sub` without parameters in a module, marked `Interrupt`. Its name is
the vector's name from the data sheet, without `_vect`:

```vb
Module Ticker
  Property Count As UInt16
  Interrupt Sub TIMER2_COMPA()
    Count = Count + 1
  End Sub
End Module
```

- **Names:** `INT0`, `PCINT0`, `TIMER1_CAPT`, `TIMER1_COMPA`, `TIMER2_OVF`, `USART0_RX`,
  `ADC`, `TWI0`; on the newer chips `TCA0_OVF`, `TCB1_INT`, `PORTA_PORT` and so on. A name that
  is not a vector of the chip is a build error, and the error lists all vectors of the chip.
- **The routine's name is not a name of the program.** The chip calls the routine; the program
  cannot (a call is a build error). So `ADC` stays the register everywhere, also inside
  `Interrupt Sub ADC`.
- **One routine per vector.** Different vectors have different routines.
- **Interrupts are on** when `Run` starts. A source interrupts once its enable bit is set
  (`TIMSK2.OCIE2A = True`).
  - `EmbeddedSystem.DisableInterrupts` is `cli`;
  - `EmbeddedSystem.EnableInterrupts` is `sei`.
- **The routine itself** runs with interrupts off and ends with `reti`. The compiler saves
  only the registers the routine uses. A routine that counts a variable takes about 40 clocks,
  entry and return included. A routine that calls a method also saves the registers a call
  may change.
- **What a routine must not use:** strings, Variants, `New`, arrays that are created or grow,
  `Raise`, `Try`. All of these need the memory manager or the exceptions, which the main program
  may be in the middle of. The build reports it, also when a method the routine calls uses
  them. Numbers, Booleans, module properties, fixed arrays, registers and calls of methods
  without these things are fine.
- **Latency:** the runtime keeps interrupts off only for a few clocks: while it reads the
  millisecond clock, puts a byte into the receive buffer, or starts an EEPROM write. One
  exception is software serial output. On chips without a serial port (ATtiny85 …), `Print`
  keeps interrupts off for each byte it sends, about 1 ms at 9600 baud.

## Variables shared with an interrupt

Module properties that an interrupt routine uses are `volatile`: the main program reads them
from memory every time, so a loop such as `While Ticker.Count < 50` sees the change.

The AVR is an 8-bit processor. A value of two or more bytes (`UInt16`, `Integer`, `Double`) can
be changed by the interrupt between the reads of its bytes. Read and write such values with
interrupts off:

```vb
EmbeddedSystem.DisableInterrupts
Dim n As UInt16 = Ticker.Count
EmbeddedSystem.EnableInterrupts
```

Single bytes (`UInt8`, `Boolean`) need no such care.

## What the runtime uses

The runtime takes a piece of hardware only when the program uses the feature that needs it.
The build finds out what the program uses and leaves everything else in its reset state, free
for your registers and interrupt routines.

| Hardware | Taken only when the program uses … | Otherwise |
|---|---|---|
| Timer0 overflow interrupt (classic), TCB0 (newer chips) | `Milliseconds`, `MicrosecondsCount`, `Ticks`, `Delay`, `DoEvents`, serial timeouts | Timer0/TCB0 and their vectors are free |
| the serial port's transmitter (USART0; USART1 on the ATmega32U4), polled, no interrupt | `Print`, `Serial.WriteByte` | the USART is free |
| its receiver and RX interrupt | `Input`, `Serial.Available`, `Serial.ReadByte` | the RX vector is free |
| the timer of the pin | `PWMOutput` | |
| ADC | `AnalogInput` | |
| the pin change interrupts (classic), the port interrupts (newer chips) | `GPIOPin.Edge` | their vectors are free |
| TWI / SPI | `I2CBus` / `SPIDevice` | |

- `EmbeddedSystem.DelayMicroseconds` counts clock cycles. It needs no timer, and an interrupt
  makes the wait longer by the time the routine takes.
- An interrupt routine on a vector the runtime needs is a build error that says what to leave
  out. For example, a program with `Delay` and its own `TIMER0_OVF` gets:

  ```
  error: `Interrupt Sub TIMER0_OVF`: this vector belongs to the millisecond clock, which the
  program uses (Milliseconds, MicrosecondsCount, Ticks, Delay, DoEvents, Serial timeouts …).
  Leave those out (DelayMicroseconds counts clock cycles and needs no timer) or use another timer
  ```

- The other registers of a timer the runtime uses (Timer0's compare registers, for example)
  are yours as long as you leave its mode and prescaler alone.

## Examples

All examples are tested in the simulator. They are in `tests/mcu`, and their output there is
checked with every test run.

### 40 kHz PWM with Timer2 (ATmega328PB, 8 MHz)

Mode 7 (fast PWM with TOP = OCR2A) makes any frequency from clk/256 up to clk/2, with
OCR2A + 1 steps. At 8 MHz, OCR2A = 199 gives 40 kHz in 200 steps. OC2B (PD3) carries the
signal. OCR2A is TOP, so OC2A is not available as an output.

```vb
Module Timer2
  Property Periods As UInt16
  ' TOV2: once per PWM period (at TOP)
  Interrupt Sub TIMER2_OVF()
    Periods = Periods + 1
  End Sub
End Module

Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' 40 kHz PWM on OC2B (PD3) at 8 MHz: Timer2 in mode 7 (fast PWM, TOP = OCR2A)
    DDRD.DDD3 = True              ' OC2B drives the pin only when it is an output
    OCR2A = 199                   ' TOP: 8 MHz / (199 + 1) = 40 kHz
    OCR2B = 49                    ' duty: (49 + 1) / 200 = 25 %
    TCCR2A.COM2B = 2              ' clear OC2B on compare match, set at BOTTOM
    TCCR2A.WGM2 = 3               ' WGM21:20 = 11 …
    TCCR2B.WGM22 = True           ' … and WGM22 = 1: mode 7
    TIMSK2.TOIE2 = True           ' an interrupt per period, to measure the frequency
    TCCR2B.CS2 = 1                ' clock source: clk/1, the timer starts
    EmbeddedSystem.Delay(100)
    EmbeddedSystem.DisableInterrupts
    Dim n As UInt16 = Timer2.Periods ' two bytes: read while the interrupt cannot change them
    EmbeddedSystem.EnableInterrupts
    TIMSK2.TOIE2 = False
    Print "periods in 100 ms: " + Str(n)
    ' the duty in steps of 1/200
    For duty As Integer = 0 To 199 Step 50
      OCR2B = duty
      Print "OCR2B = " + Str(OCR2B)
      EmbeddedSystem.Delay(10)
    Next
  End Function
End Class
```

Output in the simulator: `periods in 100 ms: 4007` (40 kHz; `Delay` ends a little after
100 ms), then the four duty values.

The 40 kHz interrupt runs alongside the runtime's millisecond clock (Timer0) without losing a
period. At 16 MHz, 40 kHz needs 400 steps:

- Timer1 in mode 14 with ICR1 = 399, 400 steps;
- or Timer2 with clk/8 and OCR2A = 49, 50 steps.

### A 1 ms clock of your own and a servo signal (ATmega2560, 16 MHz)

- **Timer1 in CTC mode** interrupts every millisecond.
- **Timer4 in mode 14** (fast PWM, TOP = ICR4) makes the 50 Hz servo signal on OC4A (PH3),
  with 0.5 µs steps.

The program uses no runtime clock at all.

```vb
Module Clock
  Property Ms As UInt16
  ' Timer1 compare match A: every millisecond
  Interrupt Sub TIMER1_COMPA()
    Ms = Ms + 1
  End Sub
End Module

Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' Timer1 in CTC mode (mode 4, TOP = OCR1A): 16 MHz / 8 / 2000 = 1 kHz
    OCR1A = 1999
    TCCR1B.WGM1 = 1               ' WGM13:12 = 01, WGM11:10 in TCCR1A stay 00
    TIMSK1.OCIE1A = True
    TCCR1B.CS1 = 2                ' clk/8
    ' Timer4 in mode 14 (fast PWM, TOP = ICR4): a servo signal of 50 Hz on OC4A (PH3)
    DDRH = DDRH Or &b00001000     ' PH3 is an output
    ICR4 = 39999                  ' 16 MHz / 8 / 40000 = 50 Hz
    OCR4A = 3000                  ' 3000 × 0.5 µs = 1.5 ms: the middle position
    TCCR4A.COM4A = 2              ' non-inverting
    TCCR4A.WGM4 = 2               ' WGM41:40 = 10
    TCCR4B.WGM4 = 3               ' WGM43:42 = 11
    TCCR4B.CS4 = 2                ' clk/8, the timer starts
    ' sweep from 1 ms to 2 ms, one step per servo period (20 ms on our own clock)
    Dim last As UInt16
    For pulse As Integer = 2000 To 4000 Step 500
      Do
        EmbeddedSystem.DisableInterrupts
        Dim now As UInt16 = Clock.Ms
        EmbeddedSystem.EnableInterrupts
        If now - last >= 20 Then
          last = now
          Exit
        End If
      Loop
      OCR4A = pulse
      Print "ms " + Str(last) + ": pulse " + Str(pulse \ 2) + " µs"
    Next
    ' ICF4 is set at every TOP: the PWM runs
    TIFR4 = &b00100000            ' clear ICF4: flags are cleared by writing 1
    EmbeddedSystem.Delay(25)
    Print "ICF4: " + Str(TIFR4.ICF4)
  End Function
End Class
```

Output in the simulator:

```
ms 20: pulse 1000 µs
ms 40: pulse 1250 µs
ms 60: pulse 1500 µs
ms 80: pulse 1750 µs
ms 100: pulse 2000 µs
ICF4: True
```

`Delay(25)` at the end uses the runtime clock, which takes Timer0. Timer1 and Timer4 stay
yours.

### TCA0 on the newer chips (ATmega4809)

On tinyAVR, megaAVR 0 and AVR Dx/Ex the registers carry the module's name. The routine clears
its flag itself:

```vb
Module Ticker
  Property Count As UInt16
  Interrupt Sub TCA0_OVF()
    TCA0_INTFLAGS = 1             ' on these chips the routine clears the flag (write 1)
    Count = Count + 1
  End Sub
End Module

Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' TCA0, normal mode: 3.333 MHz / 3333 = 1 kHz
    TCA0_PER = 3332
    TCA0_INTCTRL.OVF = True
    TCA0_CTRLA.ENABLE = True
    EmbeddedSystem.Delay(100)
    EmbeddedSystem.DisableInterrupts
    Dim n As UInt16 = Ticker.Count
    EmbeddedSystem.EnableInterrupts
    Print "ticks: " + Str(n) + " PER=" + Str(TCA0_PER)
  End Function
End Class
```

Output: `ticks: 100 PER=3332`.

## Compared with C (avr-gcc)

If you know AVR programming in C, here is what changes:

| C (avr-gcc, avr-libc) | tsbNeoBasic |
|---|---|
| `#include <avr/io.h>` | nothing: the project's chip decides which registers exist |
| `TCCR2A \|= (1 << WGM21) \| (1 << WGM20);` | `TCCR2A.WGM2 = 3` |
| `TCCR2B = (TCCR2B & ~0x07) \| 0x04;` | `TCCR2B.CS2 = 4` |
| `TIMSK2 \|= _BV(OCIE2A);` | `TIMSK2.OCIE2A = True` |
| `if (TIFR2 & _BV(OCF2A))` | `If TIFR2.OCF2A Then` |
| `OCR1A = 40000;` (the compiler orders the bytes) | `OCR1A = 40000` (the same) |
| `ISR(TIMER2_COMPA_vect) { … }` | `Interrupt Sub TIMER2_COMPA()` … `End Sub` in a module |
| `volatile uint16_t count;` | a module property; `volatile` is automatic when an interrupt uses it |
| `sei();` / `cli();` | `EmbeddedSystem.EnableInterrupts` / `EmbeddedSystem.DisableInterrupts` |
| `ATOMIC_BLOCK(ATOMIC_RESTORESTATE) { … }` | `DisableInterrupts` … `EnableInterrupts` |
| `PORTB ^= _BV(PB5);` | `PINB.PINB5 = True` (toggles) or `PORTB = PORTB Xor &b00100000` |
| `0b00100011`, `0x23` | `&b00100011`, `&h23` |
| `&`, `\|`, `^`, `~` | `And`, `Or`, `Xor`, `Not` (bitwise on integers) |
| `x << 4`, `x >> 4` | `x * 16`, `x \ 16` for unsigned types: the compiler makes shifts of them |
| `_delay_us(10)` | `EmbeddedSystem.DelayMicroseconds(10)` (counts cycles, no timer) |
| `main()` with `for (;;)` | `Run` with `Do` … `Loop` |
| `int` is 16 bits | `Integer` is 32 bits on AVR; use `Int16`/`UInt16`/`UInt8` where the size matters |

What is the same: the register and field names, the bit layout, the order of setup steps the
data sheet asks for, the interrupt priorities by vector number, and the timing of the generated
code. The compiler generates the C and builds it with LLVM's AVR back end.
