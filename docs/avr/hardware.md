# Hardware on AVR chips

The classes on this page are optional helpers. For full control, program the registers
directly as the data sheet describes them: see [registers.md](registers.md). Both can be mixed,
as long as a class and your own code do not use the same peripheral.

Every hardware class works from the chip's definition file: registers, timers and pins come from
there, so the same program runs on every chip that has the hardware. The code of a class is only
in the firmware when the program uses the class.

Contents: [pin names](#pin-names) · [GPIOPin](#gpiopin-digital-pins) ·
[AnalogInput](#analoginput-analog-inputs) · [PWMOutput](#pwmoutput-pwm-and-servos) ·
[I2CBus](#i2cbus) · [SPIDevice](#spidevice) · [EEPROM](#eeprom) ·
[serial port](#the-serial-port-print-input-serial) · [time](#time-embeddedsystem) ·
[application](#the-application-embeddedapplication) · [which pin does what](#which-pin-does-what)

## Pin names

The module `Pins` has one constant per pin of the chip. The names follow the data sheet:

- `Pins.PB5` is port B, bit 5, and its value is port × 8 + bit (port A = 0, B = 1 …). `Pins.PB5`
  is therefore 13 and `Pins.PD2` is 26.
- The module is generated from the chip's definition file. `Pins.PD2` only exists on chips with
  that pin; on other chips the editor underlines it and the build stops.
- Because a pin is a number, it can be computed: `Pins.PB0 + i`.

On the Arduino Uno (ATmega328P):

| Arduino | Pin | Arduino | Pin | Arduino | Pin |
|---|---|---|---|---|---|
| D0 (RX) | `Pins.PD0` | D7 | `Pins.PD7` | A0 | `Pins.PC0` |
| D1 (TX) | `Pins.PD1` | D8 | `Pins.PB0` | A1 | `Pins.PC1` |
| D2 | `Pins.PD2` | D9 | `Pins.PB1` | A2 | `Pins.PC2` |
| D3 | `Pins.PD3` | D10 | `Pins.PB2` | A3 | `Pins.PC3` |
| D4 | `Pins.PD4` | D11 | `Pins.PB3` | A4 (SDA) | `Pins.PC4` |
| D5 | `Pins.PD5` | D12 | `Pins.PB4` | A5 (SCL) | `Pins.PC5` |
| D6 | `Pins.PD6` | D13 (LED) | `Pins.PB5` | | |

## GPIOPin: digital pins

```vb
Dim led As New GPIOPin(Pins.PB5, GPIOPin.ModeOutput)
led.Value = True                ' high
led.Toggle                      ' low again

Dim button As New GPIOPin(Pins.PD2, GPIOPin.ModeInput, GPIOPin.PullUp)
If Not button.Value Then        ' a button to GND reads False while pressed
  Print "pressed"
End If
```

| Member | Description |
|---|---|
| `New GPIOPin(pin, mode = ModeInput, pull = PullNone)` | Sets up the pin. |
| `Value As Boolean` | Reading gives the level at the pin. Setting it drives the output. |
| `Toggle` | Inverts the output. |
| `Number As Integer` | The pin number. |
| `Edge As Integer`, event `Changed(value As Boolean)` | Events at level changes, see [below](#events-of-a-pin). |

The `mode` values:

| Mode | Behaviour |
|---|---|
| `ModeInput` | Input. `pull = PullUp` switches the internal pull-up on (20–50 kΩ). |
| `ModeOutput` | Push-pull output, low at the start. |
| `ModeInputOutput` | Like `ModeOutput`; reading `Value` gives the real pin level. |
| `ModeOpenDrain` | `Value = False` pulls the pin low. `Value = True` releases it, so another device or a pull-up resistor makes it high. With `PullUp`, the internal pull-up is on while the pin is released. Use it for buses with several drivers and for 3.3 V devices on a 5 V chip. |

Errors:

- `IOException` when the chip has no such pin.
- `UnsupportedOperationException` for `PullDown`: AVR chips have no pull-down resistors. Use a
  resistor to GND, or wire the button to GND and use `PullUp`.

Electrical limits: an output gives about 20 mA. An LED needs a series resistor (220–1000 Ω).
Relays and motors need a transistor or driver.

**Buttons bounce:** one press gives several changes within a few milliseconds. The `Debouncer`
class in [examples.md](examples.md#a-debounced-button) solves that.

### Events of a pin

`Edge` chooses the level changes that raise the event `Changed`. You handle an event in a class of
your own that inherits from `GPIOPin`:

```vb
' file Key.tsbnb
Class Key Inherits GPIOPin
  Handles Sub Changed(value As Boolean)
    If Not value Then Print "pressed"
  End Sub
End Class

' in Run
Dim k As New Key(Pins.PD2, GPIOPin.ModeInput, GPIOPin.PullUp)
k.Edge = GPIOPin.EdgeFalling
Do
  DoEvents(100)                 ' raises the events
Loop
```

| `Edge` | Raises `Changed` |
|---|---|
| `EdgeNone` | never (the default) |
| `EdgeRising`, `EdgeFalling` | when the pin goes high, low |
| `EdgeBoth` | at both |

- **An event comes only from `DoEvents`**, not in the middle of other code. So the handler may use
  everything: strings, `Print`, exceptions.
- `value` is the level now, when the handler runs. Several changes before the next `DoEvents` raise
  one event.
- An interrupt notes the change (pin change interrupt; on the newer chips the interrupt of the port),
  so a short pulse is not lost while the program does something else. Below a few microseconds a
  pulse can be missed on the classic chips.
- These interrupts then belong to the runtime: your own `Interrupt Sub PCINT0` or `PORTA_PORT` in the
  same program is a build error.
- `IOException` for a pin without such an interrupt. Chips without pin change interrupts (ATmega8,
  ATmega16, ATmega128, ATtiny26 …) have it for every pin; use their external interrupts INT0, INT1 …
  by `Interrupt Sub` there.
- A pin with an `Edge` stays in memory until `Edge = GPIOPin.EdgeNone`.

## AnalogInput: analog inputs

```vb
Dim pot As New AnalogInput(Pins.PC0)
Dim raw As Integer = pot.Read           ' 0..1023
Dim mv As Integer = pot.Millivolts      ' 0..VccMillivolts
```

| Member | Description |
|---|---|
| `New AnalogInput(pin)` | Prepares the converter for the pin. `IOException` when the pin is not an analog input. |
| `Read As Integer` | One conversion: 0 (GND) to 1023 (supply voltage). It waits until the conversion is done. |
| `Millivolts As Integer` | `Read × VccMillivolts / 1023`. `VccMillivolts` is a project setting, 5000 by default; set it to 3300 on a 3.3 V board. |
| `Pin As Integer` | The pin. |

The reference is the supply voltage. A voltage above it, or below GND, damages the pin: divide
higher voltages with two resistors. A changing supply moves all readings with it. For stable
values, average several readings:

```vb
Dim sum As Integer
For i As Integer = 1 To 8
  sum = sum + pot.Read
Next
Dim smooth As Integer = sum \ 8
```

## PWMOutput: PWM and servos

PWM switches a pin on and off quickly. The share of the time it is on (the duty) sets the
brightness of an LED or the speed of a motor.

```vb
Dim led As New PWMOutput(Pins.PB1, 1000)    ' 1 kHz
led.Value = 64                               ' a quarter of the time on
led.Duty = 0.5                               ' half the time
led.Close                                    ' a normal output again, low

Dim servo As New PWMOutput(Pins.PB2, 50)    ' 50 Hz: the period of hobby servos
servo.PulseWidth(1500)                       ' 1.5 ms high: the middle position
```

| Member | Description |
|---|---|
| `New PWMOutput(pin, frequency = 0)` | Starts PWM on the pin at 0 % duty. With `frequency = 0` the timer keeps its frequency; on first use that is 1 kHz. `IOException` when the pin has no PWM output. |
| `Value As Integer` | The duty from 0 (always low) to 255 (always high); other values are clamped. |
| `Duty As Double` | The duty from 0.0 to 1.0, at the timer's full resolution (16 bits on 16-bit timers). |
| `PulseWidth(microseconds)` | High time per period, for servos: 1000–2000 µs at 50 Hz (most servos: 1000 = one end, 1500 = middle, 2000 = other end). |
| `Close` | Ends PWM; the pin stays an output, low. |
| `Pin As Integer` | The pin. |

**Which pins and timers work:**

- **Classic ATmega/ATtiny:** every pin wired to a compare output (OCnA/OCnB/OCnC) of a timer at
  its default place. Pins of the same timer share the frequency, and the last `New PWMOutput`
  with a frequency sets it.
  - 8-bit timers (Timer2): prescaler 1 to 1024, so the frequency is approximate.
  - 16-bit timers (Timer1, 3, 4, 5): the frequency is exact. `Duty` and `PulseWidth` use 16 bits,
    which suits servos best.
  - Timer0 counts the milliseconds of `EmbeddedSystem`. Its pins (PD5, PD6 on the ATmega328P)
    always run at clock / 16384, which is 976 Hz at 16 MHz, and ignore `frequency`.
- **tinyAVR, megaAVR 0, AVR Dx/Ex:** TCA0 (and TCA1) in split mode, with 6 outputs and 8-bit
  steps.
- **Not used:**
  - other pin routes (PORTMUX);
  - TCB and TCD of the newer chips;
  - Timer1 with PLL of the ATtiny85/861;
  - the 10-bit Timer4 of the ATmega32U4;
  - the TX and RX pins of the serial port.

**Arduino Uno PWM pins:**

| Pin | Arduino | Timer |
|---|---|---|
| `PB1`, `PB2` | D9, D10 | Timer1, 16-bit: the best choice for servos |
| `PB3`, `PD3` | D11, D3 | Timer2, 8-bit |
| `PD5`, `PD6` | D5, D6 | Timer0, fixed 976 Hz |

## I2CBus

I2C connects sensors, displays, EEPROMs and clocks with two wires: SDA (data) and SCL (clock).
Every device has a 7-bit address.

```vb
Dim bus As New I2CBus(100000)                          ' 100 kHz; 400000 for fast mode

For Each a As Integer In bus.Scan                      ' who is there?
  Print "device at &h" + Hex(a)
Next

bus.WriteRegister(&h68, &h6B, 0)                       ' MPU-6050: wake up
Dim whoAmI As Integer = bus.ReadRegister(&h68, &h75)    ' -1: no answer

bus.Write(&h50, ChrB(16) + "AB")                       ' bytes as a string
Dim back As String = bus.WriteRead(&h50, ChrB(16), 2)  ' write, repeated start, read 2
Print Hex(AscB(MidB(back, 1, 1)))
```

| Member | Description |
|---|---|
| `New I2CBus(frequency = 100000)` | Starts the chip's I2C master (TWI) on its default pins. `UnsupportedOperationException` when the chip has none. |
| `Probe(address) As Boolean` | True when a device answers at the address. |
| `Scan As Integer()` | All addresses from &h08 to &h77 that answer. |
| `WriteByte(address, value)` | Writes one byte. |
| `ReadByte(address) As Integer` | Reads one byte; -1 without an answer. |
| `WriteRegister(address, register, value)` | Writes the register number, then the value: the usual way to set a sensor register. |
| `ReadRegister(address, register) As Integer` | Writes the register number, then reads one byte with a repeated start; -1 without an answer. |
| `Write(address, data As String)` | Writes all bytes of `data`. |
| `Read(address, count) As String` | Reads `count` bytes. |
| `WriteRead(address, data, count) As String` | Writes `data`, then reads `count` bytes without releasing the bus (repeated start). Most sensors are read this way. |

**Errors:** `WriteByte`, `WriteRegister`, `Write`, `Read` and `WriteRead` raise an `IOException`
when the device does not answer, for example "I2C device &h3C does not answer (write)", or when
the bus fails. `ReadByte` and `ReadRegister` return -1 instead, which suits polling.

**Data as strings:** `ChrB(n)` makes a byte, `AscB(MidB(s, i, 1))` reads byte `i` (counted from 1),
and `LenB(s)` is the number of bytes. 16-bit values from sensors:

```vb
Dim r As String = bus.WriteRead(&h68, ChrB(&h3B), 2)   ' high byte, low byte
Dim v As Integer = AscB(MidB(r, 1, 1)) * 256 + AscB(MidB(r, 2, 1))
If v > 32767 Then v = v - 65536                         ' signed
```

**Wiring:** SDA and SCL each need a pull-up resistor to the supply, 4.7 kΩ for short wires. The
class switches the internal pull-ups on, but they are too weak for a real bus. Many breakout
boards already have the resistors. On the Uno, SDA is A4 (`PC4`) and SCL is A5 (`PC5`).

**Chips without a TWI master:** chips that only have a USI (ATtiny85, ATtiny84, ATtiny861,
ATtiny167 …) or only a TWI slave (ATtiny1634) are not supported yet.

## SPIDevice

SPI is fast and uses four wires: SCK (clock), MOSI (master out), MISO (master in) and one
chip-select (CS) line per device. It is used by flash memories, SD cards, displays and
converters.

```vb
Dim flash As New SPIDevice(Pins.PB2, 4000000, 0)   ' CS on PB2, 4 MHz, mode 0

' one byte: CS goes low and high again by itself
Dim status As Integer = flash.TransferByte(&h05)

' a command over several bytes: hold CS low
flash.Selected = True
Call flash.TransferByte(&h9F)
Dim id As String = flash.Transfer(ChrB(0) + ChrB(0) + ChrB(0))
flash.Selected = False
```

| Member | Description |
|---|---|
| `New SPIDevice(cs, frequency = 1000000, mode = 0)` | A device on the chip's SPI master. `cs` can be any digital pin; it starts high (not selected). `mode` 0–3 is clock polarity × 2 + phase, as in the device's data sheet. `UnsupportedOperationException` when the chip has no SPI. |
| `TransferByte(value) As Integer` | Sends a byte and returns the byte received at the same time. |
| `Transfer(data As String) As String` | Sends all bytes and returns as many received bytes. |
| `Write(data As String)` | Sends and ignores what comes back. |
| `Selected As Boolean` | `True` pulls CS low and keeps it there; `False` releases it. While `Selected` is `False`, every transfer pulls CS low by itself around its bytes. |
| `CS As Integer` | The chip-select pin. |

**Frequency:** it is rounded down to clock / 2, 4, 8, 16, 32, 64 or 128. At 16 MHz that gives
8 MHz, 4 MHz, 2 MHz, 1 MHz and so on.

**Several devices:** create one `SPIDevice` per device, each with its own CS pin.

**Pins:**

- SCK, MOSI and MISO are fixed. On the Uno they are D13 (`PB5`), D11 (`PB3`) and D12 (`PB4`). The
  board's LED on D13 flickers with the clock.
- The hardware SS pin (`PB2`, D10) is made an output, because an input there would end master
  mode. It is the usual CS pin.

## EEPROM

The EEPROM keeps bytes when the power is off: settings, counters, calibration values.

```vb
Dim n As Integer = EEPROM.Read(0)
If n = 255 Then n = 0            ' an erased EEPROM reads 255 (&hFF)
EEPROM.Write(0, n + 1)
```

| Member | Description |
|---|---|
| `EEPROM.Size As Integer` | Size in bytes, for example 1024 on the ATmega328P, 4096 on the ATmega2560, 512 on the ATtiny85. 0 when the chip has none. |
| `EEPROM.Read(address) As Integer` | The byte, 0–255. `OutOfBoundsException` outside 0 to `Size - 1`. |
| `EEPROM.Write(address, value)` | Writes the byte (`value And 255`). It writes only when the byte changes, and waits until the write is done (about 3.4 ms). `OutOfBoundsException` outside the EEPROM. |

- **Wear:** a cell lasts about 100,000 writes. Do not write in a fast loop; write when a value
  really changes.
- **Values larger than a byte:** store them over several addresses, as in
  [examples.md](examples.md#settings-in-the-eeprom).
- **What happens when you flash:** flashing with an ISP programmer or UPDI erases the whole chip,
  the EEPROM included, unless the EESAVE fuse is set. Then the EEPROM reads 255 everywhere.
  Flashing through the Arduino bootloader leaves the EEPROM as it is.

Classic chips use the EEMPE/EEPE sequence; the newer chips use their NVM controller.

## The serial port: Print, Input, Serial

`Print` writes a line and `Input` reads one. The class `Serial` works with single bytes.

```vb
Print "temperature: " + Str(t) + " C"   ' text and line end (LF)

Dim name As String = Input              ' waits for a line
Print "hello " + name

If Serial.Available > 0 Then
  Dim b As Integer = Serial.ReadByte    ' 0..255
  Serial.WriteByte(b)                   ' echo
End If
```

| Member | Description |
|---|---|
| `Print text` | Sends the text and a line end (LF, byte 10; CR and LF with the project setting `SerialLineEnd = CRLF`). It takes a `String`: numbers need `Str`. It waits until the bytes are in the transmitter, so at 9600 baud a character takes about 1 ms. |
| `Input As String` | Waits until a line arrives and returns it without the line end. **The line must end with LF** (`\n`); CR is ignored. At most 80 characters are kept. Nothing is echoed. |
| `Serial.Available As Integer` | Bytes received and not read yet. |
| `Serial.ReadByte As Integer` | The next byte, or -1 when nothing is there. |
| `Serial.WriteByte(value)` | Sends one byte. |

**Settings:** 8 data bits, no parity, 1 stop bit, at the project's `Baud` (default 9600). The port
is the chip's first USART: USART0, or USART1 when that is the only one, as on the ATmega32U4.
Fast baud rates need a fast clock: at 1 MHz, 9600 is the limit; at 8 or 16 MHz, 115200 works.

**Receiving:** an interrupt fills a buffer of 31 bytes in the background. `Input` and `Serial`
read from the same buffer. Bytes that arrive while the buffer is full are lost, so read often
enough.

### Event of the serial port

```vb
' file Commands.tsbnb
Class Commands Inherits SerialReceiver
  Property Line As String
  Handles Sub DataAvailable()
    Dim b As Integer = Serial.ReadByte
    If b = 10 Then
      Print "command: " + Line
      Line = ""
    ElseIf b <> 13 Then
      Line = Line + Chr(b)
    End If
  End Sub
End Class

' in Run
Dim c As New Commands
Do
  DoEvents(100)
Loop
```

| Member | Description |
|---|---|
| `DataAvailable` event | Received bytes wait. Raised by `DoEvents`, again and again until they are read: read at least one byte in the handler. |
| `Close`, `Open` | Ends the events, starts them again. A `SerialReceiver` is open from `New` on and stays in memory until `Close`. |

On chips without a serial port the event never comes.

### Terminal programs

**Your terminal must send LF at the end of a line:**

| Terminal | Setting |
|---|---|
| Arduino Serial Monitor | line ending *Newline* or *Both NL & CR* |
| picocom | `picocom -b 9600 --omap crlf --imap lfcrlf /dev/ttyACM0` (sends CR LF, shows each line at the left edge; without `--imap lfcrlf` when the project has `SerialLineEnd = CRLF`) |
| PuTTY | *Terminal → Implicit CR in every LF*; PuTTY sends CR only, so use `Serial` and treat CR (13) as the end, or send Ctrl+J |
| screen | sends CR only, so `Input` never returns: use `Serial` and treat CR (13) as the end |

**Chips without a serial port** (ATtiny85, ATtiny861 …):

- `Print` sends bit by bit on the pin `SerialPin` (project setting, default `PB1`), with exact
  timing; interrupts are off during each character.
- `Input` receives bit by bit on the pin `SerialRxPin` (project setting, no default). Without the
  setting nothing is received and **`Input` waits forever**; the build says so.
- A line is only received while `Input` waits. What arrives while the program does something else,
  also while it prints, is lost: let the other side wait for a prompt. `Serial.Available` is
  always 0 and `Serial.ReadByte` -1.
- The clock must be at least 48 times the baud rate: 9600 baud at 1 MHz, 115200 at 8 MHz. Your own
  interrupt routines delay the reception; keep them shorter than a quarter of a bit.
- The pin has the pull-up on. The line is idle high, as from a USB serial adapter with 5 V or
  3.3 V levels (not RS-232).

## Time: EmbeddedSystem

| Member | Description |
|---|---|
| `EmbeddedSystem.Milliseconds As UInt32` | Milliseconds since the start; wraps after 49 days. |
| `EmbeddedSystem.MicrosecondsCount As UInt32` | Microseconds since the start; wraps after 71 minutes. |
| `EmbeddedSystem.Uptime As Double` | Seconds since the start. |
| `EmbeddedSystem.Delay(milliseconds)` | Waits. Interrupts keep running, so the serial port still receives. Chips with up to 4 KB of flash count clocks: interrupt routines lengthen the wait. |
| `EmbeddedSystem.DelayMicroseconds(microseconds)` | Waits exactly, for short protocol pulses. |
| `EmbeddedSystem.FreeMemory As Integer` | Free RAM for objects, strings and arrays. |
| `EmbeddedSystem.ChipModel As String` | The chip's name, such as "ATmega328P". |
| `EmbeddedSystem.Restart` | Restarts the chip through the watchdog. |

**Timing without `Delay`:** compare times as differences, `EmbeddedSystem.Milliseconds - start >=
500`. This stays right when the counter wraps. [examples.md](examples.md#several-tasks-at-once)
runs several things at once this way.

The clock runs on Timer0 on the classic chips and on TCB0 on the newer ones. Do not use these
timers otherwise.

## Timer: something every n milliseconds

```vb
' file Beat.tsbnb
Class Beat Inherits Timer
  Handles Sub Action()
    Print "tick"
  End Sub
End Class

' in Run
Dim b As New Beat
b.Period = 500
Do
  DoEvents(100)
Loop
```

| Member | Description |
|---|---|
| `Period As Integer` | Milliseconds between two events; 1000 at the start. Setting it starts the time again. |
| `Mode As Integer` | `ModeMultiple` (the default), `ModeSingle` (once, then off) or `ModeOff`. Also as `RunMode`. |
| `Reset` | Starts the time again. |
| `Action`, `Run` events | The time is over. |

- A timer runs from `New` on, and stays in memory until its mode is `ModeOff`.
- **The events come from `DoEvents` only.** A program that calls it seldom gets them late; periods that
  were missed completely are left out. This is not a precise clock: on classic chips it
  moves in steps of up to 64 clocks. For exact periods use a hardware timer by its registers.
- A handler that takes long delays the other events. Do not call `DoEvents` in a handler of the same
  timer.
- A class or module of your own named `Timer` takes the place of this one.

## The application: EmbeddedApplication

```vb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' the program
  End Function

  Handles Function UnhandledException(error As RuntimeException) As Boolean
    Print "error: " + error.Message
    Return True                         ' handled: no report of its own
  End Function
End Class
```

| Member | Description |
|---|---|
| `Run` event | The program. `args` is empty. When `Run` returns, the chip stops: interrupts off, sleep. |
| `UnhandledException` event | Gets every exception nobody catches. Return `True` when you have reported it yourself. Without this handler, or with `False`, the runtime prints "An exception of class … was not handled" on the serial port. After that the program ends. |
| `DoEvents`, `DoEvents(milliseconds)` | Raises the events of pins (`Edge`) and timers; with a number it also waits that long and raises events all the while. `Delay` raises none. |

A firmware that must never stop catches exceptions in its main loop, or calls
`EmbeddedSystem.Restart` in `UnhandledException`.

## Which pin does what

Which pins carry I2C, SPI, PWM and the serial port depends on the chip. Look at the pinout
diagram in the chip's data sheet: the classes use the default pins (no PORTMUX). Common chips:

| Chip | Serial TX/RX | I2C SDA/SCL | SPI SCK/MOSI/MISO | PWM (timer) | Analog |
|---|---|---|---|---|---|
| ATmega328P (Uno, Nano) | PD1/PD0 | PC4/PC5 | PB5/PB3/PB4 | PB1, PB2 (Timer1, 16-bit); PB3, PD3 (Timer2); PD5, PD6 (Timer0, fixed) | PC0–PC5 |
| ATmega2560 (Mega) | PE1/PE0 | PD1/PD0 | PB1/PB2/PB3 | PB5, PB6, PB7 (Timer1); PE3, PE4, PE5 (Timer3); PH3, PH4, PH5 (Timer4); PL3, PL4, PL5 (Timer5); PB4, PH6 (Timer2); PG5 (Timer0, fixed) | PF0–PF7, PK0–PK7 |
| ATmega32U4 (Leonardo, Micro) | PD3/PD2 (USART1) | PD1/PD0 | PB1/PB2/PB3 | PB5, PB6, PB7 (Timer1); PC6 (Timer3); PD0 (Timer0, fixed) | PF0, PF1, PF4–PF7, PD4, PD6, PD7, PB4–PB6 |
| ATmega4809 (Nano Every) | PA0/PA1 (USART0) | PA2/PA3 | PA6/PA4/PA5 | PA0–PA5 (TCA0) | PD0–PD7, PE0–PE3, PF2–PF5 |
| ATtiny1614 | PB2/PB3 | PB1/PB0 | PA3/PA1/PA2 | PB0, PB1, PB2, PA3, PA4, PA5 (TCA0) | PA0–PA7, PB0, PB1 |
| AVR128DA48 | PA0/PA1 | PA2/PA3 | PA6/PA4/PA5 | PA0–PA5 (TCA0) | PD0–PD7, PE0–PE3 … |
| ATtiny85 | none: `SerialPin` (PB1), `SerialRxPin` | USI: not supported | USI: not supported | PB0, PB1 (Timer0, fixed) | PB2, PB4 (PB5 is the reset pin) |

A pin can only do one thing at a time. On the ATmega4809, for example, PA0 and PA1 are both the
serial port and PWM outputs: while `Print` uses them, they are no PWM outputs.

**Boards whose USB connection is not the chip's first serial port:**

- Leonardo and Micro (ATmega32U4): their USB connection is the chip's own USB, which tsbNeoBasic
  does not drive. `Print` goes to TX pin D1 (`PD3`).
- Nano Every (ATmega4809): its USB chip is wired to USART3, while `Print` uses USART0 (`PA0`).

On these boards, connect a USB serial adapter (3.3 V or 5 V, as the board) to the TX pin and GND
to see the output.
