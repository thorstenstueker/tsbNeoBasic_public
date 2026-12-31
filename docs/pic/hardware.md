# Hardware on PIC chips

The classes on this page are optional helpers. For full control, program the registers
directly as the data sheet describes them: see [registers.md](registers.md). Both can be mixed,
as long as a class and your own code do not use the same peripheral.

Every hardware class works from the chip's definition file: registers, modules and pins come from
there, so the same program runs on every chip that has the hardware. The code of a class is only
in the program when the program uses it.

PIC programs have no exceptions yet. Where an AVR or desktop class would raise one, the PIC
classes return a value that says so (-1 or 0), or do nothing. Each class below lists that
behaviour.

Contents: [pin names](#pin-names) · [GPIOPin](#gpiopin-digital-pins) ·
[AnalogInput](#analoginput-analog-inputs) · [PWMOutput](#pwmoutput-pwm) · [servos](#servos) ·
[I2CBus](#i2cbus) · [SPIDevice](#spidevice) · [pins of I2C, SPI and PWM](#pins-of-i2c-spi-and-pwm) ·
[EEPROM](#eeprom) · [serial port](#the-serial-port-print-serial) · [time](#time-embeddedsystem) ·
[application](#the-application-embeddedapplication) · [common chips](#common-chips)

## Pin names

The module `Pins` has one constant per pin of the chip, named as in the data sheet:

- `Pins.RB5` is port B, bit 5. Its value is port × 8 + bit (port A = 0, B = 1 …), so `Pins.RB5`
  is 13.
- Chips with a GPIO port (PIC10F, PIC12F) name their pins `Pins.GP0` … `Pins.GP5`.
- The module is generated from the chip's definition file. A pin the chip does not have is
  underlined in the editor and stops the build.
- Because a pin is a number, it can be computed: `Pins.RB0 + i`.

`tsbneobasic api MyProject Pins` lists the pins of the project's chip.

## GPIOPin: digital pins

```vb
Dim led As New GPIOPin(Pins.RB5, GPIOPin.ModeOutput)
led.Value = True                ' high
led.Toggle                      ' low again

Dim button As New GPIOPin(Pins.RB0, GPIOPin.ModeInput, GPIOPin.PullUp)
If Not button.Value Then        ' a button to GND reads False while pressed
  Print "pressed"
End If
```

| Member | Description |
|---|---|
| `New GPIOPin(pin, mode = ModeInput, pull = PullNone)` | Sets up the pin and switches its analog function off. |
| `Value As Boolean` | Reading gives the level at the pin (the PORT register). Setting it writes the output latch (LAT, or PORT on chips without LAT). |
| `Toggle` | Inverts the output. |
| `Number As Integer` | The pin number. |

The `mode` values:

| Mode | Behaviour |
|---|---|
| `ModeInput` | Input. |
| `ModeOutput` | Output (TRIS bit cleared). |
| `ModeInputOutput` | Like `ModeOutput`; reading `Value` gives the real pin level. |
| `ModeOpenDrain` | `Value = False` pulls the pin low. `Value = True` releases it, so another device or a pull-up makes it high. With `PullUp`, the internal pull-up is on while it is released. The pin starts released; reading `Value` gives the real level. |

**Pull-ups (`pull = PullUp`):**

- Chips with WPUx registers (most enhanced midrange and PIC18 chips) switch the pull-up of each
  pin on its own.
- Older chips (PIC16F84A, PIC16F628A, PIC16F877A, PIC18F4550 …) only have pull-ups on port B,
  and one bit switches all of them on at once. `PullUp` on any port B pin then switches them all
  on. On other ports, `PullUp` has no effect.
- The class also sets the global enable bit (OPTION_REG or INTCON2) where the chip has one.
- `PullDown` has no effect: PIC chips have no pull-down resistors. Use a resistor to GND.

**Errors:** none. A pin number the chip does not have cannot be written, because `Pins` only has
the chip's pins.

Electrical limits: a pin gives about 25 mA. An LED needs a series resistor (330 Ω–1 kΩ). Relays
and motors need a transistor or driver.

## AnalogInput: analog inputs

```vb
Dim pot As New AnalogInput(Pins.RA0)
Dim raw As Integer = pot.Read           ' 0..1023
Dim mv As Integer = pot.Millivolts      ' 0..VccMillivolts
```

| Member | Description |
|---|---|
| `New AnalogInput(pin)` | Makes the pin an analog input and switches the converter on. |
| `Read As Integer` | One conversion: 0 (GND) to 1023 (supply voltage). It waits until the conversion is done. **0 when the pin has no analog function.** |
| `Millivolts As Integer` | `Read × VccMillivolts / 1023`. `VccMillivolts` is a project setting, 5000 by default; set it to 3300 for 3.3 V. |
| `Pin As Integer` | The pin. |

- The converter runs on its own RC clock, so it works at every CPU clock.
- 12-bit converters give their upper 10 bits.
- 8-bit converters (PIC16F7x, PIC16C7x) give steps of 4.
- Covered: the classic ADC, the ADC with computation (ADCC) and the differential converters of
  the PIC16F18xxx/17xxx.
- The reference is the supply voltage. Never put more than the supply voltage on a pin.

## PWMOutput: PWM

```vb
Dim led As New PWMOutput(Pins.RC2, 1000)    ' 1 kHz
led.Value = 64                               ' a quarter of the time on
led.Close                                    ' a normal output again, low
```

| Member | Description |
|---|---|
| `New PWMOutput(pin, frequency = 0)` | Starts PWM on the pin at 0 % duty; `frequency = 0` means 1 kHz. **When the pin cannot carry PWM, nothing happens**, and `Value` has no effect; for a pin given as a constant the build says so and names the pins with PWM. |
| `Value As Integer` | The duty from 0 (always low) to 255 (always high); other values are clamped. The module works with 10 bits inside. |
| `Close` | Ends PWM; the pin stays an output, low. |
| `Pin As Integer` | The pin. |

All PWM outputs use Timer2, so **they share one frequency**: the last `New PWMOutput` sets it.

**Frequency range:** Timer2 counts at most 256 steps with a prescaler of up to 16 (classic Timer2)
or 128 (the newer Timer2 of the K40, K42, Q series and PIC16F18xxx).

| Clock | Lowest frequency (classic / newer Timer2) | Highest frequency at full resolution |
|---|---|---|
| 16 MHz | 977 Hz / 122 Hz | 15.6 kHz |
| 8 MHz | 488 Hz / 61 Hz | 7.8 kHz |
| 4 MHz | 244 Hz / 31 Hz | 3.9 kHz |

A lower `frequency` gives the lowest possible one. A higher one is possible, with fewer steps.
Servos need 50 Hz, which is below this range: see [Servos](#servos).

**Which pins:** chips without pin select have fixed pins, for example RC2 (CCP1) and RC1 (CCP2)
on the PIC16F877A. On chips with pin select, the module can be routed to the ports the chip
allows, for example ports B and C on the PIC16F18857. `AnalogInput` and other classes cannot
use the pin at the same time.

## Servos

A hobby servo expects a pulse every 20 ms: about 1000 µs for one end, 1500 µs for the middle and
2000 µs for the other end. `PWMOutput` cannot go down to 50 Hz, but a `GPIOPin` and
`DelayMicroseconds` make the pulse exactly:

```vb
Dim servo As New GPIOPin(Pins.RB0, GPIOPin.ModeOutput)
Do
  servo.Value = True
  EmbeddedSystem.DelayMicroseconds(1500)     ' the position
  servo.Value = False
  EmbeddedSystem.Delay(18)                    ' the rest of the period
Loop
```

The simulator measured pulses of 1.033 ms, 1.533 ms and 2.033 ms for 1000, 1500 and 2000 µs at
16 MHz, so the overhead is about 33 µs. The program can do other short work in the 18 ms gap.
[examples.md](examples.md#a-servo) has the full program.

## I2CBus

I2C connects sensors, displays, EEPROMs and clocks with two wires: SDA (data) and SCL (clock).
Every device has a 7-bit address (&h08–&h77).

```vb
Dim bus As New I2CBus(100000)                          ' 100 kHz
If bus.Probe(&h50) Then
  bus.WriteRegister(&h50, 16, 42)                       ' register (memory address) 16 := 42
  Print "address 16 holds " + Str(bus.ReadRegister(&h50, 16))
End If
If bus.ReadByte(&h3C) < 0 Then
  Print "no display"
End If
```

| Member | Description |
|---|---|
| `New I2CBus(frequency = 100000)` | Starts the I2C master (MSSP, or the I2C module of the K42, K83 and Q series). |
| `Probe(address) As Boolean` | True when a device answers at the address. |
| `WriteByte(address, value)` | Writes one byte. |
| `ReadByte(address) As Integer` | Reads one byte; **-1 when the device does not answer.** |
| `WriteRegister(address, register, value)` | Writes the register number, then the value. |
| `ReadRegister(address, register) As Integer` | Writes the register number, then reads one byte with a repeated start; **-1 when the device does not answer.** |

- **Writes report nothing.** Use `Probe` before writing to a device that might be missing.
- **No multi-byte methods:** `Scan`, `Write`, `Read` and `WriteRead` (with strings) do not exist on
  PIC chips. Read several registers one by one with `ReadRegister`. For a scan, loop over the
  addresses with `Probe`, as in [examples.md](examples.md#an-i2c-eeprom).
- **Frequency:** the MSSP divides the clock, so 100 kHz and 400 kHz are possible at 16 MHz. The
  I2C module of the K42, K83 and Q series always runs at 100 kHz, and gives up a transfer after a
  while when the bus hangs; that transfer then returns -1.
- **Wiring:** SDA and SCL each need a pull-up resistor to the supply, 4.7 kΩ for short wires.

## SPIDevice

SPI uses four wires: SCK (clock), SDO (data out, to the device's SDI/MOSI), SDI (data in, from the
device's SDO/MISO) and one chip-select (CS) line per device.

```vb
Dim flash As New SPIDevice(Pins.RC0, 4000000, 0)   ' CS on RC0, 4 MHz, mode 0

Dim status As Integer = flash.TransferByte(&h05)   ' CS goes low and high again by itself

flash.Selected = True                              ' a command over several bytes
Call flash.TransferByte(&h9F)
Dim maker As Integer = flash.TransferByte(0)
flash.Selected = False
```

| Member | Description |
|---|---|
| `New SPIDevice(cs, frequency = 1000000, mode = 0)` | A device on the SPI master (MSSP, or the SPI module of the K42, K83 and Q series). `cs` can be any digital pin; it starts high (not selected). `mode` 0–3 is clock polarity × 2 + phase, as in the device's data sheet. |
| `TransferByte(value) As Integer` | Sends a byte and returns the byte received at the same time. CS is pulled low around it, unless `Selected` is `True`. |
| `Selected As Boolean` | `True` pulls CS low and keeps it there; `False` releases it. |

- **Frequency:** the fastest of clock/4, clock/16 and clock/64 that is not above `frequency`. At
  16 MHz that is 4 MHz, 1 MHz or 250 kHz.
- **One byte at a time:** `Transfer` and `Write` with strings do not exist on PIC chips; call
  `TransferByte` once per byte.
- **Several devices:** create one `SPIDevice` per device, each with its own CS pin.

## Pins of I2C, SPI and PWM

**Chips without pin select** use the module's fixed pins, for example on the PIC16F877A, 16F887
and PIC18F45K22:

| Signal | Pin |
|---|---|
| SCK / SCL | RC3 |
| SDI / SDA | RC4 |
| SDO | RC5 |
| PWM (CCP1, CCP2) | RC2, RC1 |

The PIC18F4550 has SDA/SDI on RB0, SCL/SCK on RB1 and SDO on RC7. RC7 is also the serial
receiver, so SPI and serial receiving exclude each other there.

**Chips with pin select** (PIC16F18xxx, PIC16F15xxx, PIC18 K40/K42/K83/Q …):

- the class routes the module to RC3 (clock), RC4 (SDA or SDI) and RC5 (SDO), where the chip
  allows it, and else to other allowed pins;
- **chips with 8, 14 or 20 pins:** the serial port may have one of these pins (RC4 on many 14-pin
  chips, RA0 on 8-pin chips). When the program also uses `Print` or `Serial`, the bus line goes to
  another pin, and the build names it: `the serial port uses RC4, so SDA/SDI is on RC1`;
- the routing is done once at startup and does not change.

**PIC18 J94/J99:** I2C has the fixed pins RC3 (SCL) and RC4 (SDA). SPI is on RC3 (SCK), RC5 (SDI) and
RC4 (SDO), so use I2C or SPI, not both. `Print` sends on RC6 and the chip receives on RC7;
`SerialPin` can move the output to the pins RP2, RP6, RP10 … of the data sheet.

## EEPROM

The EEPROM keeps bytes when the power is off.

```vb
Dim n As Integer = EEPROM.Read(0)
If n = 255 Then n = 0            ' an erased EEPROM reads 255 (&hFF)
EEPROM.Write(0, n + 1)
```

| Member | Description |
|---|---|
| `EEPROM.Size As Integer` | Size in bytes, for example 256 on the PIC16F18857, PIC16F877A and PIC18F45K22, or 128 on the PIC12F675. **0 when the chip has none:** many newer PIC16 chips have none. |
| `EEPROM.Read(address) As Integer` | The byte, 0–255; **-1 outside 0 to `Size - 1`**. |
| `EEPROM.Write(address, value)` | Writes the byte when it differs, and waits until it is written (a few ms). **Ignored outside the EEPROM.** Interrupts are off during the unlock sequence. |

- **Supported:** chips with EECON1, the PIC16F18xxx (NVMREGS), the PIC18 K40/K42/K83, and the
  PIC18 Q series.
- **Wear:** a cell lasts about 100,000 writes. Do not write in a fast loop.
- **Flashing:** programming the chip usually erases the EEPROM as well. MPLAB IPE can keep it: in
  *Advanced Mode*, choose to preserve the EEPROM memory before programming.

## The serial port: Print, Serial

`Print` writes a line. The class `Serial` sends and receives single bytes. `Input`
waits for a whole line.

```vb
Print "pot: " + Str(pot.Read) + " = " + Str(pot.Millivolts) + " mV"

Dim c As Integer = Serial.ReadByte   ' -1: nothing received
If c = 13 Then
  Print "Enter"
End If
Serial.WriteByte(65)                 ' "A"
```

| Member | Description |
|---|---|
| `Print text` | Sends the text and LF (byte 10; CR and LF with the project setting `SerialLineEnd = CRLF`). The text can join constants and `Str(…)` of numbers and Booleans with `+`; see [language.md](language.md#strings-and-print). |
| `Input As String` | Waits for a line and returns it without its end. The program does nothing else meanwhile. Needs a chip that receives (build error on others). |
| `Serial.Available As Integer` | 1 when a received byte is waiting, else 0. |
| `Serial.ReadByte As Integer` | The next received byte, or -1. A receive overrun is cleared, so the receiver keeps working. |
| `Serial.WriteByte(value)` | Sends one byte. |

**Settings:** 8 data bits, no parity, 1 stop bit, at the project's `Baud` (default 9600).

**The hardware port:** EUSART/USART, or the UART module (U1) of the PIC18 K42, K83 and Q series.

- Without pin select it uses its fixed pins: TX RC6 and RX RC7 on most 28/40-pin chips.
- With pin select, TX goes to `SerialPin`, which defaults to the pin next to the receive pin's
  default (RC6 on the PIC16F18857). RX stays at its default pin.

**No receive buffer:** the hardware holds only 2 bytes. Read with `Serial.ReadByte` at least once
per byte time (1 ms at 9600 baud), or bytes are lost. Do not use long `Delay`s while you expect
input.

**Chips without a serial port** (PIC10F, PIC12F675, PIC16F84A, the baseline chips …):

- `Print` sends bit by bit on `SerialPin` (default RA0 or GP0), timed by counted instruction
  cycles.
- Nothing can be received: `Serial.Available` is 0 and `ReadByte` -1.

## Time: EmbeddedSystem

| Member | Description |
|---|---|
| `EmbeddedSystem.Milliseconds As UInt32` | Milliseconds since the start; **wraps after 71 minutes** on PIC chips. |
| `EmbeddedSystem.MicrosecondsCount As UInt32` | Microseconds since the start; wraps after 71 minutes. |
| `EmbeddedSystem.Uptime As Double` | Seconds since the start; wraps after 71 minutes. |
| `EmbeddedSystem.Delay(milliseconds)` | Waits, up to 32767 ms per call. |
| `EmbeddedSystem.DelayMicroseconds(microseconds)` | Waits by counted instruction cycles. |
| `EmbeddedSystem.FreeMemory As Integer` | RAM bytes no variable uses (fixed when the program is built). |
| `EmbeddedSystem.ChipModel As String` | The chip's name, such as "PIC16F18857". |
| `EmbeddedSystem.Restart` | Restarts the chip. |

**How the clock works:** Timer0 runs freely with the prescaler 1:256, so it advances in steps of
64 µs at 16 MHz and 256 µs at 4 MHz. Each call of `Milliseconds` or `MicrosecondsCount` adds the
steps since the last call. Therefore:

- **A program that uses the clock must read it often enough:** at least every 16 ms at 16 MHz,
  every 65 ms at 4 MHz, or time gets lost.
- `Delay` waits on the clock itself in such a program, so it keeps the clock running. In programs
  that never read the clock, `Delay` counts instruction cycles.
- Long work between two clock readings (a long `Print` at 9600 baud takes about 1 ms per
  character) makes the clock slow. Keep loops short, or read the clock in between.

Timer0 belongs to the clock; do not use it otherwise.

## The application: EmbeddedApplication

```vb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' the program
  End Function
End Class
```

| Member | Description |
|---|---|
| `Run` event | The program. When it returns, the chip sleeps. |
| `UnhandledException` event | Exists for compatibility; never raised on PIC chips (no exceptions). |
| `DoEvents(milliseconds)` | Waits like `Delay`. |

## Common chips

| Chip | Pins | Serial TX/RX | I2C SDA/SCL | SPI SCK/SDI/SDO | PWM | EEPROM |
|---|---|---|---|---|---|---|
| PIC12F675 | 8 | none: `SerialPin` GP0 | – | – | – | 128 bytes |
| PIC16F84A | 18 | none: `SerialPin` RA0 | – | – | – | 64 bytes |
| PIC16F877A, PIC16F887 | 40 | RC6/RC7 | RC4/RC3 | RC3/RC4/RC5 | RC2, RC1 | 256 bytes |
| PIC16F18857 | 28 | RC6 (`SerialPin`)/RC7 | RC4/RC3 | RC3/RC4/RC5 | ports B, C | 256 bytes |
| PIC18F45K22 | 40 | RC6/RC7 | RC4/RC3 | RC3/RC4/RC5 | RC2, RC1 | 256 bytes |
| PIC18F4550 | 40 | RC6/RC7 | RB0/RB1 | RB1/RB0/RC7 | RC2, RC1 | 256 bytes |

For any chip, the data sheet's pin table shows where the modules are. `tsbneobasic api MyProject
Pins` lists the pin names.
