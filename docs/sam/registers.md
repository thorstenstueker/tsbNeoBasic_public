# Registers and interrupts on SAM chips

This is how you program the chip itself, the way its data sheet describes it: every peripheral
register is a name of the language, every field of a register is a member of that name, and every
interrupt can have a routine of yours. You can mix this with the classes of
[hardware.md](hardware.md), or leave them out.

Contents: [registers](#registers) · [fields](#fields) ·
[flags and set/clear registers](#flags-and-setclear-registers) · [clocks](#clocks) ·
[interrupt routines](#interrupt-routines) ·
[variables shared with an interrupt](#variables-shared-with-an-interrupt) ·
[what the runtime uses](#what-the-runtime-uses) · [examples](#examples) ·
[compared with C](#compared-with-c)

## Registers

A register's name is made of the instance, the mode where there is one, and the register, joined
with `_`. It reads and writes like a variable of type `UInt8`, `UInt16` or `UInt32`:

| Data sheet | Name |
|---|---|
| PORT, group A, DIRSET | `PORTA_DIRSET` |
| TC3, 16-bit mode, CC0 | `TC3_COUNT16_CC0` |
| SERCOM0, USART with internal clock, CTRLA | `SERCOM0_USART_INT_CTRLA` |
| SERCOM0, I2C master, ADDR | `SERCOM0_I2CM_ADDR` |
| GCLK, PCHCTRL of channel 30 | `GCLK_PCHCTRL30` |

```vb
PORTA_DIRSET = &h20                ' PA05 is an output
Dim pins As UInt32 = PORTA_IN
TC3_COUNT16_CC0 = 999
```

- **Where to look:** `devices/sam/<chip>.mcu` lists all registers of a chip with address, size and
  fields. Registers that all modes of a timer share have no mode in their name (`TC3_CTRLA`). The
  first edition of the SAM L21 (`ATSAML21…A`) says `SERCOM0_USART_…` instead of
  `SERCOM0_USART_INT_…`, as its data does.
- **Completion:** the IDE completes register names and their fields for the chip of the project.
- **Your names come first:** a variable, property or method with the same name hides a register.
- **Constants that do not fit** the register are a build error. Variables are cut to its width.
- **The processor's own registers** (NVIC, SysTick, SCB) are not in this list. The runtime switches
  the interrupt of every `Interrupt Sub` on.

## Fields

```vb
TC3_CTRLA.PRESCALER = 3       ' several bits: a number
TC3_CTRLA.ENABLE = True       ' one bit: True/False or 1/0
PM_APBCMASK.TC3 = True
Dim mode As UInt8 = TC3_CTRLA.WAVEGEN
```

- Writing a field reads the register, changes the field and writes it back. The other bits stay.
- A constant that does not fit the field is a build error.
- **This is not atomic.** If an interrupt routine writes the same register, turn interrupts off
  around the change.
- **Some registers may only be changed while the peripheral is off**, and writes to others take time
  (`SYNCBUSY`). The data sheet says which. The compiler does not check it.

## Flags and set/clear registers

In flag registers (`…_INTFLAG`) a 1 clears the flag, and in `…SET`, `…CLR` and `…TGL` registers
only the 1s act. A field of such a register writes only its own bits:

```vb
TC3_INTFLAG.OVF = True        ' clears OVF and no other flag
TC3_INTENSET.OVF = True
PORTA_OUTTGL = &h20           ' inverts PA05
```

Do not read, change and write a flag register yourself (`TC3_INTFLAG = TC3_INTFLAG Or 1`): that
clears every flag that is set.

## Clocks

A peripheral works only with its clocks on: the bus clock, and for most a channel of the generic
clock controller. The hardware classes do this themselves. By registers:

| Family | Bus clock | Generic clock, generator 0 |
|---|---|---|
| SAM D20, D21, D10, D11 | `PM_APBCMASK.TC3 = True` | `GCLK_CLKCTRL = &h4000 + channel` |
| the others | `MCLK_APBCMASK.TC0 = True` | `GCLK_PCHCTRL30 = &h40` (channel 30) |

The channel is in the data sheet and in the section `[clocks]` of `devices/sam/<chip>.mcu`.
Generator 0 is the clock of the processor (`ClockHz`). At 120 MHz, use generator 2 (48 MHz) for
peripherals that take at most 100 MHz: `GCLK_PCHCTRL9 = &h42`.

## Interrupt routines

An interrupt routine is a `Sub` without parameters in a module, marked `Interrupt`. Its name is the
one of the interrupt in the data sheet:

```vb
Module Ticker
  Property Count As Integer
  Interrupt Sub TC3()
    TC3_INTFLAG.OVF = True        ' the routine clears the flag itself
    Count = Count + 1
  End Sub
End Module
```

- **Names:** `TC3`, `EIC`, `SERCOM0`, `ADC`, `DMAC`; on the SAM D51 and E5x many peripherals have
  several: `SERCOM0_0`, `EIC_EXTINT_5`. `SysTick` and `HardFault` can have a routine, too. A name
  that is not an interrupt of the chip is a build error that lists all of them.
- **The flag must be cleared** in the routine, or it starts again at once and the main program
  stands still.
- **Switching on:** set the bit in the peripheral's `INTENSET`. The interrupt controller is set up by
  the runtime before `Run` starts.
- **All interrupts have the same priority.** A routine is not interrupted by another one.
- **What a routine must not use:** strings, `New`, arrays that are created or grow, `Raise`, `Try`.
  The build reports it, also in methods the routine calls. Numbers, Booleans, module properties,
  fixed arrays, registers and calls of methods without these things are fine.
- **An interrupt without a routine**, and any fault of the processor, restarts the chip. With an
  `Interrupt Sub HardFault` you decide yourself what happens.

## Variables shared with an interrupt

Module properties that an interrupt routine uses are `volatile`: the main program reads them from
memory every time. A single variable of up to 4 bytes is read and written in one step. Several
variables that belong together, and changes such as `Count = Count - 1` in the main program, need
interrupts off:

```vb
EmbeddedSystem.DisableInterrupts
Dim n As Integer = Ticker.Count
Ticker.Count = 0
EmbeddedSystem.EnableInterrupts
```

## What the runtime uses

The runtime takes hardware only when the program uses the feature that needs it. Everything else
stays in its reset state.

| Hardware | Taken only when the program uses … |
|---|---|
| the clock (always): GCLK generator 0, the oscillator, the flash wait states; at 120 MHz also the PLL 0 and the generators 1 and 2 | – |
| SysTick and its interrupt | `Milliseconds`, `MicrosecondsCount`, `Ticks`, `Delay`, `DelayMicroseconds`, `DoEvents`, `Timer`, `GPIOPin.Edge` |
| one SERCOM, its pins | `Print`, `Serial.WriteByte` |
| its receive interrupt | `Input`, `Serial.Available`, `Serial.ReadByte` |
| a second and a third SERCOM | `I2CBus`, `SPIDevice` |
| the TCC or TC timer of the pin | `PWMOutput` |
| ADC (ADC0, ADC1) | `AnalogInput` |
| the flash controller and the end of the flash or the data flash | `EEPROM` |

The build says which SERCOM and pins it has chosen. An `Interrupt Sub` on an interrupt the runtime
needs is a build error that says what to leave out.

## Examples

### A timer interrupt on the SAM D21

1000 interrupts per second from TC3, at `ClockHz = 8000000` (`tests/sam/07_interrupt_d2x`):

```vb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    PM_APBCMASK.TC3 = True
    GCLK_CLKCTRL = &h401B              ' channel 27 (TCC2, TC3), generator 0, on
    While GCLK_STATUS.SYNCBUSY
    Wend
    TC3_CTRLA.WAVEGEN = 1              ' counts to CC0
    TC3_CTRLA.PRESCALER = 3            ' 8 MHz / 8
    TC3_COUNT16_CC0 = 999
    TC3_INTENSET.OVF = True
    TC3_CTRLA.ENABLE = True
    Do
      EmbeddedSystem.Delay(1000)
      Print "interrupts: " + Str(Ticker.Count)
    Loop
  End Function
End Class
```

with the module `Ticker` from above.

### The same on the SAM C21

With `MCU = ATSAMC21J18A` at 48 MHz (`tests/sam/08_interrupt`); the routine is `Interrupt Sub TC0`:

```vb
MCLK_APBCMASK.TC0 = True
GCLK_PCHCTRL30 = &h40                ' channel of TC0 and TC1, generator 0, on
While Not GCLK_PCHCTRL30.CHEN
Wend
TC0_WAVE = 1                          ' counts to CC0
TC0_CTRLA.PRESCALER = 4               ' 48 MHz / 16
TC0_COUNT16_CC0 = 2999
TC0_INTENSET.OVF = True
TC0_CTRLA.ENABLE = True
```

## Compared with C

| C (CMSIS names) | tsbNeoBasic |
|---|---|
| `#include "sam.h"` | nothing: the project's chip decides which registers exist |
| `PORT->Group[0].DIRSET.reg = 1u << 5;` | `PORTA_DIRSET = &h20` |
| `TC3->COUNT16.CC[0].reg = 999;` | `TC3_COUNT16_CC0 = 999` |
| `TC3->COUNT16.CTRLA.bit.ENABLE = 1;` | `TC3_CTRLA.ENABLE = True` |
| `TC3->COUNT16.INTFLAG.reg = TC_INTFLAG_OVF;` | `TC3_INTFLAG.OVF = True` |
| `void TC3_Handler(void) { … }` and `NVIC_EnableIRQ(TC3_IRQn);` | `Interrupt Sub TC3()` … `End Sub` in a module |
| `volatile uint32_t count;` | a module property; `volatile` is automatic when an interrupt uses it |
| `__disable_irq();` / `__enable_irq();` | `EmbeddedSystem.DisableInterrupts` / `EmbeddedSystem.EnableInterrupts` |
| `x << 4`, `x >> 4` | `x * 16`, `x \ 16` for unsigned types |
| `main()` with `for (;;)` | `Run` with `Do` … `Loop` |
