# Registers and interrupts on PIC chips

This is how you program the chip itself, the way its data sheet describes it:

- every special function register is a name of the language;
- every field of a register is a member of that name;
- the program can have an interrupt routine.

You set up timers, CCP and PWM modules, pin select, the ADC or the EUSART with the data sheet's
register tables. Nothing is hidden behind an abstraction, and nothing in the runtime takes
hardware you did not ask for.

The hardware classes of [hardware.md](hardware.md) (`GPIOPin`, `PWMOutput`, `I2CBus` …) are
optional helpers for quick results. You can mix them with register programming, or leave them
out completely.

Contents: [registers](#registers) · [fields](#fields) · [16-bit registers](#16-bit-registers) ·
[the interrupt routine](#the-interrupt-routine) ·
[variables shared with the interrupt](#variables-shared-with-the-interrupt) ·
[what the runtime uses](#what-the-runtime-uses) · [examples](#examples) ·
[compared with C](#compared-with-c-xc8)

## Registers

A register's name is the one in the data sheet and in the chip's definition file
(`devices/pic/<chip>.mcu`). It reads and writes like a variable of type `UInt8`, or `UInt16`
for 16-bit registers:

```vb
T2PR = 99                    ' write
Dim count As UInt8 = TMR0L   ' read
CCP1CON = &h8F               ' the whole register at once (&h hex, &b binary)
LATA = LATA Or &b00001000    ' read, change, write
```

- **Banks are handled for you.** The compiler selects the bank (RP bits, BSR or MOVLB) for
  every register access. You never write bank switching code.
- **Single bits** become `BSF` and `BCF`, and their tests `BTFSS` and `BTFSC`.
- **Two names:** a register whose data sheet name differs from the device file's is also known
  by the data sheet name. For example, on the PIC16F18857 `T2TMR` is also `TMR2` and `T2PR` is
  also `PR2`.
- **Completion:** the IDE completes register names, and after the dot their fields, for the
  chip of the project.
- **Your names come first:** a variable, property or method of yours with the same name as a
  register hides the register. Registers are looked up last.
- **Constants that do not fit** (`T2PR = 300`) are a build error. Variables are cut to the
  register's width.

## Fields

A field is a group of bits of a register, with the name the data sheet gives it. It is a member
of the register:

```vb
T2CON.CKPS = 4          ' prescaler bits 6:4 = 100: 1:16
T2CON.ON = True         ' one bit: True/False or 1/0
PIE4.TMR2IE = True
If PIR4.TMR2IF Then …   ' read a bit
TRISC.TRISC2 = False    ' RC2 is an output
LATA.LATA3 = True
```

- **Single-bit fields** are Booleans. They also take 0 and 1, and a variable: any value that is
  not 0 sets the bit.
- **Fields of several bits** take a number. It is shifted into place, and the other bits stay
  as they were (read, change, write). A constant that does not fit is a build error. A variable
  is cut to the field's bits.
- **Fields with two names** in the device file (`GIE_GIEH`, `PEIE_GIEL` on the PIC18) can be
  written with either name: `INTCON.PEIE`, `INTCON.GIEL` or `INTCON.PEIE_GIEL`.
- **Interrupt flags** (`PIRx`) are cleared by writing 0: `PIR4.TMR2IF = False`. A read, change,
  write of a flag register is safe on the PIC.

## 16-bit registers

`TMR1`, `CCPR1`, `ADRES` and the other register pairs are one name and one `UInt16`. A read
takes the low byte first, and a write writes the high byte first. That is the order Timer1's
16-bit read/write mode (RD16) and the CCP registers need.

## The interrupt routine

A PIC has one interrupt vector (PIC18: the high-priority vector at 0x08), so a program has at
most one interrupt routine. It is a `Sub` without parameters in a module, marked `Interrupt`.
Its name is yours. It tests the flags to see which source interrupted, and clears them:

```vb
Module Timer2
  Property Count As UInt16
  Interrupt Sub Isr()
    If PIR4.TMR2IF Then
      PIR4.TMR2IF = False
      Count = Count + 1
    End If
  End Sub
End Module
```

**Enabling the interrupt takes three things**, as the data sheet describes:

1. the source's enable bit (`PIE4.TMR2IE = True`);
2. for peripheral interrupts, `INTCON.PEIE = True`;
3. `EmbeddedSystem.EnableInterrupts`, which sets GIE (GIEH on the PIC18).

Interrupts are off when the program starts. `EmbeddedSystem.DisableInterrupts` clears GIE.

**What the compiler does:**

- **Saving the context:**
  - mid-range PIC16: W, STATUS, PCLATH and FSR are saved in the common RAM;
  - enhanced mid-range (PIC16F1xxx, PIC16F18xxx): the hardware saves the core registers;
  - PIC18: W, STATUS and BSR go to the fast register stack, FSR0 and PROD are saved, and the
    routine returns with `RETFIE FAST`.

  The compiler's scratch bytes are saved as well.
- **Variables:** the routine's local variables get their own memory, apart from the main
  program's.
- **Call stack:** the routine's call depth plus two levels is added to the main program's. The
  build checks the total against the chip's hardware stack.
- **PIC18 priorities:** leave `RCON.IPEN` at 0 (the reset value). With IPEN on, low-priority
  interrupts would go to the vector at 0x18, which only returns, so their flag would interrupt
  again and again. One routine serves all sources: test the urgent one first.
- **Chips without interrupts:** the baseline chips (PIC10F2xx, PIC12F5xx, PIC16F5x) have no
  interrupts. `Interrupt Sub` there is a build error.

**What the routine must not use:**

- **Strings, Variants, `New`, arrays that are created or grow.** The build reports it, also when
  a method the routine calls uses them.
- **Methods the main program also calls.** A PIC method has fixed memory for its variables;
  there is no data stack. If both called one method, one would overwrite the other's variables.
  The build names the method: give the routine its own.
- **Multiplication, division and waiting.** These use shared helper routines, so they are an
  error when both the routine and the main program use them. Keep that arithmetic in one place,
  usually the main program. Additions, subtractions, comparisons, bit operations and
  multiplications or divisions by powers of two need no helper.

**Latency:** the runtime turns interrupts off only where the hardware needs it, and only in
programs that have an interrupt routine:

- **EEPROM and flash writes:** for the five instructions of the unlock sequence (0x55, 0xAA,
  WR), which no interrupt may split.
- **The software serial port** of chips without a EUSART (PIC12F675 …): for each byte `Print`
  sends, so that the bits keep their timing. That is about 1 ms at 9600 baud.

## Variables shared with the interrupt

The PIC is an 8-bit processor. A value of two or more bytes can be changed by the interrupt
between the reads of its bytes. Read such values with interrupts off:

```vb
EmbeddedSystem.DisableInterrupts
Dim n As UInt16 = Timer2.Count
EmbeddedSystem.EnableInterrupts
```

Single bytes (`UInt8`, `Boolean`) need no such care.

## What the runtime uses

The runtime takes a piece of hardware only when the program uses the feature that needs it.
Everything else stays in its reset state, free for your registers and your interrupt routine.
**The runtime uses no interrupts at all.**

| Hardware | Taken only when the program uses … | Otherwise |
|---|---|---|
| Timer0 (counts freely, polled) | `Milliseconds`, `MicrosecondsCount`, `Ticks` | Timer0 stays in its reset state |
| the EUSART (polled) | `Print`, `Serial` | free |
| Timer2 and a CCP/PWM module | `PWMOutput` | free |
| ADC | `AnalogInput` | free |
| MSSP / I2C / SPI module | `I2CBus` / `SPIDevice` | free |

- **`Delay` and `DelayMicroseconds`** count instruction cycles: no timer. The time an interrupt
  routine takes makes the wait longer.
- **With the clock in use** (Milliseconds etc.), `Delay` waits on Timer0 instead, so it stays
  exact even with interrupts.
- **Baseline chips:** the start code always writes OPTION, because only that gives the T0CKI
  pin back to the port.

## Examples

All examples are tested in the simulator. They are in `tests/pic`, and their output there is
checked with every test run.

### 40 kHz PWM with CCP1 and pin select, interrupt every 10th period (PIC16F18857, 16 MHz)

```vb
Module Timer2
  Property Count As UInt16
  ' the only interrupt routine of a PIC: it checks which flag is set and clears it
  Interrupt Sub Isr()
    If PIR4.TMR2IF Then
      PIR4.TMR2IF = False
      Count = Count + 1
    End If
  End Sub
End Module

Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' 40 kHz PWM with CCP1 on RC2, Timer2 as time base, at 16 MHz
    TRISC.TRISC2 = False          ' the pin is an output
    RC2PPS = 9                    ' pin select: RC2 carries CCP1 (output code 0x09)
    T2CLKCON.CS = 1               ' Timer2 counts Fosc/4 = 4 MHz
    T2PR = 99                     ' period: 4 MHz / 100 = 40 kHz
    CCPR1 = 100                   ' duty, 10 bits right aligned: 100 / (4 × 100) = 25 %
    CCP1CON = &h8F                ' EN = 1, FMT = 0, MODE = 1111: PWM
    ' every 10th period an interrupt: postscaler 1:10 (OUTPS = 9)
    T2CON.OUTPS = 9
    PIE4.TMR2IE = True
    INTCON.PEIE = True
    T2CON.ON = True
    EmbeddedSystem.EnableInterrupts
    EmbeddedSystem.Delay(100)
    EmbeddedSystem.DisableInterrupts
    Print "interrupts in 100 ms: " + Str(Timer2.Count)
  End Function
End Class
```

Output in the simulator: `interrupts in 100 ms: 414`. That is 4 kHz; `Delay` counts
instruction cycles and lasts longer by the time the 400 interrupts take.

The PWM resolution is 4 × (T2PR + 1) steps: 400 steps at 40 kHz. At 32 MHz the same setup
gives 80 kHz, or 40 kHz with T2PR = 199 and 800 steps.

### 10-bit PWM and a 10 ms tick with Timer1 (PIC18F45K22, 16 MHz)

```vb
Module Ticks
  Property Count As UInt16
  Interrupt Sub Isr()
    If PIR1.TMR1IF Then
      TMR1 = 60536                ' 65536 - 5000: the next overflow in 10 ms
      PIR1.TMR1IF = False
      Count = Count + 1
    End If
  End Sub
End Module

Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' 10-bit PWM with CCP1 on RC2 at 16 MHz: Timer2, prescaler 1:4, PR2 = 249: 4 kHz
    TRISC.TRISC2 = False
    PR2 = 249
    T2CON.T2CKPS = 1              ' 1:4
    T2CON.TMR2ON = True
    CCP1CON.CCP1M = 12            ' 1100: PWM
    SetDuty(500)                  ' of 4 × (PR2 + 1) = 1000: 50 %
    ' Timer1: Fosc/4, prescaler 1:8 (500 kHz), an interrupt every 10 ms
    T1CON.T1CKPS = 3
    TMR1 = 60536
    PIE1.TMR1IE = True
    INTCON.PEIE = True
    T1CON.TMR1ON = True
    EmbeddedSystem.EnableInterrupts
    EmbeddedSystem.Delay(100)
    EmbeddedSystem.DisableInterrupts
    Print "10 ms ticks in 100 ms: " + Str(Ticks.Count)
    Print "CCPR1L = " + Str(CCPR1L) + ", DC1B = " + Str(CCP1CON.DC1B)
  End Function

  ' the 10-bit duty: the upper 8 bits in CCPR1L, the lower 2 in CCP1CON.DC1B
  Sub SetDuty(duty As UInt16)
    CCPR1L = duty \ 4
    CCP1CON.DC1B = duty And 3
  End Sub
End Class
```

Output in the simulator:

```
10 ms ticks in 100 ms: 10
CCPR1L = 125, DC1B = 0
```

The same register names (PR2, T2CON, PIR1, PIE1, INTCON.PEIE) exist on the classic mid-range
chips such as the PIC16F877A. `tests/pic/13_registers_classic` runs one program on both.

## Compared with C (XC8)

If you know PIC programming in C, here is what changes:

| C (XC8) | tsbNeoBasic |
|---|---|
| `#include <xc.h>` | nothing: the project's chip decides which registers exist |
| `T2CONbits.ON = 1;` | `T2CON.ON = True` |
| `T2CONbits.CKPS = 0b100;` | `T2CON.CKPS = 4` (or `&b100`) |
| `if (PIR4bits.TMR2IF)` | `If PIR4.TMR2IF Then` |
| `PIR4bits.TMR2IF = 0;` | `PIR4.TMR2IF = False` |
| `CCPR1 = 100;` | `CCPR1 = 100` |
| `void __interrupt() isr(void) { … }` | `Interrupt Sub Isr()` … `End Sub` in a module |
| `volatile uint16_t count;` | a module property; the compiler knows the routine changes it |
| `ei();` / `di();`, `INTCONbits.GIE = 1;` | `EmbeddedSystem.EnableInterrupts` / `EmbeddedSystem.DisableInterrupts`, or `INTCON.GIE = True` |
| `#pragma config …` | written by the build (oscillator, watchdog off …), see [building-and-running.md](building-and-running.md#clock-and-configuration-words) |
| `__delay_ms(10)` | `EmbeddedSystem.Delay(10)` |
| `0b00100011`, `0x23` | `&b00100011`, `&h23` |
| `&`, `\|`, `^`, `~` | `And`, `Or`, `Xor`, `Not` (bitwise on integers) |
| `x << 4`, `x >> 4` | `x * 16`, `x \ 16`: the compiler makes shifts of them |
| banking by hand in assembly | never: the compiler selects the bank |
| reentrant functions (XC8 duplicates functions called from both) | an error: give the interrupt routine its own methods |

What is the same: the register and field names, the bit layout, the order of setup steps the
data sheet asks for, and that the code is the chip's own instructions. The PIC code generator is
tsbNeoBasic's own and writes the HEX file directly.
