# Hardware on SAM chips

The classes on this page are optional helpers. For full control, program the registers directly as
the data sheet describes them: see [registers.md](registers.md). Both can be mixed, as long as a
class and your own code do not use the same peripheral.

Every hardware class works from the chip's definition file, so the same program runs on every chip
that has the hardware. The code of a class is only in the firmware when the program uses it. The
classes are the same as on the AVR chips; the differences are in resolution and pins.

Contents: [pin names](#pin-names) · [GPIOPin](#gpiopin-digital-pins) ·
[AnalogInput](#analoginput-analog-inputs) · [PWMOutput](#pwmoutput-pwm-and-servos) ·
[I2CBus](#i2cbus) · [SPIDevice](#spidevice) · [EEPROM](#eeprom) ·
[serial port](#the-serial-port-print-input-serial) · [time](#time-embeddedsystem) ·
[application](#the-application-embeddedapplication)

## Pin names

The module `Pins` has one constant per pin of the chip, named as in the data sheet: `Pins.PA17` is
port A, bit 17. Its value is port × 32 + bit (port A = 0, B = 1 …), so `Pins.PB08` is 40. A pin the
chip's package does not have is no name, and the build stops.

On the Arduino Zero (ATSAMD21G18A):

| Arduino | Pin | Arduino | Pin | Arduino | Pin |
|---|---|---|---|---|---|
| D0 (RX) | `Pins.PA11` | D7 | `Pins.PA21` | A0 | `Pins.PA02` |
| D1 (TX) | `Pins.PA10` | D8 | `Pins.PA06` | A1 | `Pins.PB08` |
| D2 | `Pins.PA14` | D9 | `Pins.PA07` | A2 | `Pins.PB09` |
| D3 | `Pins.PA09` | D10 | `Pins.PA18` | A3 | `Pins.PA04` |
| D4 | `Pins.PA08` | D11 | `Pins.PA16` | A4 | `Pins.PA05` |
| D5 | `Pins.PA15` | D12 | `Pins.PA19` | A5 | `Pins.PB02` |
| D6 | `Pins.PA20` | D13 (LED) | `Pins.PA17` | SDA, SCL | `Pins.PA22`, `Pins.PA23` |

**Most SAM chips take at most 3.6 V at their pins.** Only the SAM C20 and C21 run at 5 V. A 5 V
signal damages the others.

## GPIOPin: digital pins

```vb
Dim led As New GPIOPin(Pins.PA17, GPIOPin.ModeOutput)
led.Value = True
led.Toggle

Dim button As New GPIOPin(Pins.PA14, GPIOPin.ModeInput, GPIOPin.PullUp)
If Not button.Value Then Print "pressed"
```

| Member | Description |
|---|---|
| `New GPIOPin(pin, mode = ModeInput, pull = PullNone)` | Sets up the pin. `IOException` when the chip has no such pin. |
| `Value As Boolean` | Reading gives the level at the pin. Setting it drives the output. |
| `Toggle` | Inverts the output. |
| `Number As Integer` | The pin number. |
| `Edge As Integer`, event `Changed(value As Boolean)` | Events at level changes, see [below](#events-of-a-pin). |

| Mode | Behaviour |
|---|---|
| `ModeInput` | Input. `pull` is `PullNone`, `PullUp` or `PullDown`. |
| `ModeOutput`, `ModeInputOutput` | Push-pull output. |
| `ModeOpenDrain` | `Value = False` pulls the pin low, `True` releases it. With `PullUp`, the internal pull-up is on while it is released. |

An output drives only a few milliamperes; the data sheet has the limits. For more current, set the
pin's `DRVSTR` bit by registers (`GPIOPin` leaves it as it is) or use a transistor.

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
Dim k As New Key(Pins.PA14, GPIOPin.ModeInput, GPIOPin.PullUp)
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
- The interrupt of the millisecond clock compares the levels: a pulse of at least one millisecond is not
  lost while the program does something else, a shorter one can be. For faster signals use the chip's
  external interrupts (EIC) by registers.
- A pin with an `Edge` stays in memory until `Edge = GPIOPin.EdgeNone`.

## AnalogInput: analog inputs

```vb
Dim pot As New AnalogInput(Pins.PA02)
Dim raw As Integer = pot.Read           ' 0..4095
Dim mv As Integer = pot.Millivolts      ' 0..VccMillivolts
```

| Member | Description |
|---|---|
| `New AnalogInput(pin)` | Prepares the converter for the pin. `IOException` when the pin is not an analog input. |
| `Read As Integer` | One conversion with **12 bits**: 0 (GND) to 4095 (supply voltage). |
| `Millivolts As Integer` | `Read × VccMillivolts / 4095`; `VccMillivolts` is a project setting, 3300 by default. |
| `Pin As Integer` | The pin. |

The reference is the analog supply voltage. The converter is calibrated with the values the
factory stored in the chip. On chips with two converters the class uses the one the pin belongs to.

## PWMOutput: PWM and servos

```vb
Dim led As New PWMOutput(Pins.PA16, 1000)   ' 1 kHz
led.Duty = 0.5                               ' half the time on
Dim servo As New PWMOutput(Pins.PA08, 50)   ' 50 Hz: hobby servos
servo.PulseWidth(1500)                       ' 1.5 ms high: the middle position
```

| Member | Description |
|---|---|
| `New PWMOutput(pin, frequency = 0)` | Starts PWM at 0 % duty. With `frequency = 0` the timer keeps its frequency; on first use that is 1 kHz. `IOException` when the pin has no PWM output. |
| `Value As Integer` | The duty from 0 (always low) to 255 (always high). |
| `Duty As Double` | The duty from 0.0 to 1.0, at the timer's full resolution. |
| `PulseWidth(microseconds)` | High time per period, for servos. |
| `Close` | Ends PWM; the pin stays an output, low. |
| `Pin As Integer` | The pin. |

- **Pins on a TCC timer** have up to 65,536 steps per period and an exact frequency. The class uses
  them first. Take these for servos.
- **Pins that only a TC timer reaches** have at most 256 steps, and the frequency is approximate.
- **Pins of the same timer share the frequency;** the last `New PWMOutput` with a frequency sets it.
  Some pins also share the compare channel, for example outputs 0 and 4 of a TCC with four
  channels: they always have the same duty. The table of the port functions in the data sheet
  shows which outputs a pin has (`TCC0/WO[4]`).
- The debugger's pins PA30 and PA31 are left out.

## I2CBus

```vb
Dim bus As New I2CBus(100000)                          ' 100 kHz; 400000 for fast mode
For Each a As Integer In bus.Scan
  Print "device at &h" + Hex(a)
Next
bus.WriteRegister(&h68, &h6B, 0)
Dim back As String = bus.WriteRead(&h50, ChrB(0) + ChrB(16), 2)
```

| Member | Description |
|---|---|
| `New I2CBus(frequency = 100000)` | Starts the I2C master. |
| `Probe(address) As Boolean` | True when a device answers at the address. |
| `Scan As Integer()` | All addresses from &h08 to &h77 that answer. |
| `WriteByte(address, value)` | Writes one byte. |
| `ReadByte(address) As Integer` | Reads one byte; -1 without an answer. |
| `WriteRegister(address, register, value)` | Writes the register number, then the value. |
| `ReadRegister(address, register) As Integer` | Writes the register number, then reads one byte; -1 without an answer. |
| `Write(address, data As String)` | Writes all bytes of `data`. |
| `Read(address, count) As String` | Reads `count` bytes. |
| `WriteRead(address, data, count) As String` | Writes `data`, then reads `count` bytes with a repeated start. |

- **Errors:** `WriteByte`, `WriteRegister`, `Write`, `Read` and `WriteRead` raise an `IOException`
  when the device does not answer or the bus fails. `ReadByte` and `ReadRegister` return -1.
- **Data as strings:** `ChrB(n)` makes a byte, `AscB(MidB(s, i, 1))` reads byte `i` (from 1).
- **Wiring:** SDA and SCL each need a pull-up resistor to 3.3 V, 4.7 kΩ for short wires.
- **Pins:** the settings `I2CSDA` and `I2CSCL`, see
  [choosing pins](building-and-running.md#choosing-pins).

## SPIDevice

```vb
Dim flash As New SPIDevice(Pins.PA05, 4000000, 0)   ' CS on PA05, 4 MHz, mode 0
flash.Selected = True                                ' CS low for the whole command
Call flash.TransferByte(&h9F)
Dim id As String = flash.Transfer(ChrB(0) + ChrB(0) + ChrB(0))
flash.Selected = False
```

| Member | Description |
|---|---|
| `New SPIDevice(cs, frequency = 1000000, mode = 0)` | A device on the SPI master. `cs` can be any digital pin. `mode` 0–3 is clock polarity × 2 + phase. |
| `TransferByte(value) As Integer` | Sends a byte and returns the byte received at the same time. |
| `Transfer(data As String) As String` | Sends all bytes and returns as many received bytes. |
| `Write(data As String)` | Sends and ignores what comes back. |
| `Selected As Boolean` | `True` pulls CS low and keeps it there. While it is `False`, every transfer pulls CS low by itself around its bytes. |
| `CS As Integer` | The chip-select pin. |

- **Frequency:** the peripheral clock divided by an even number from 2 to 512, never faster than
  asked, at most 12 MHz.
- **Pins:** the settings `SPIMOSI`, `SPIMISO` and `SPISCK`, see
  [choosing pins](building-and-running.md#choosing-pins). Give each device its own CS pin.

## EEPROM

SAM chips have no EEPROM. The class `EEPROM` keeps its bytes in the flash:

```vb
Dim n As Integer = EEPROM.Read(0)
If n = 255 Then n = 0            ' never written: 255 (&hFF)
EEPROM.Write(0, n + 1)
```

| Member | Description |
|---|---|
| `EEPROM.Size As Integer` | Size in bytes. |
| `EEPROM.Read(address) As Integer` | The byte, 0–255. `OutOfBoundsException` outside 0 to `Size - 1`. |
| `EEPROM.Write(address, value)` | Writes the byte (`value And 255`), only when it changes. |

| Chips | Default size | Where |
|---|---|---|
| SAM D2x, D1x with 64 KB of flash or more | 1024 | the last 8 KB of the flash |
| SAM D2x, D1x with less | 256 | the last 2 KB of the flash |
| SAM L21, L22, C20, C21 | an eighth of the separate data flash (128 to 1024) | the data flash; the program's flash stays whole |
| SAM D51, E5x | 2048 | the last 16 KB of the flash |

- **Another size:** the project setting `EepromBytes`, a power of two. It takes eight times as much
  flash.
- **Power failure:** every write adds a record with a checksum, and an old record is only erased
  when its bytes have a newer copy. If the power fails during a write, the byte has its old or its
  new value, and all others are unchanged. This is tested on the computer with a simulated flash
  and thousands of power failures at random points, not yet on a chip.
- **Wear:** the writes spread over the whole area. Still, do not write in a fast loop; the data
  sheet says how often the flash can be erased.
- **Time:** a write stops the program for some milliseconds when an area must be erased, on the
  SAM D51 and E5x longer. While the program's own flash is being erased or written, the processor
  waits and interrupts are late. On the SAM L and C chips, only the data flash is busy.
- **Flashing** a new program with a programmer that erases the whole chip also erases the area.
- **Order:** several bytes that belong together are not written as one. Write a counter or a
  checksum last to see whether a group is complete.

## The serial port: Print, Input, Serial

```vb
Print "temperature: " + Str(t) + " C"   ' text and line end (LF)
Dim name As String = Input              ' waits for a line
If Serial.Available > 0 Then
  Serial.WriteByte(Serial.ReadByte)     ' echo
End If
```

| Member | Description |
|---|---|
| `Print text` | Sends the text and a line end (LF; CR and LF with the project setting `SerialLineEnd = CRLF`). It takes a `String`: numbers need `Str`. |
| `Input As String` | Waits until a line arrives and returns it without the line end. The line must end with LF; CR is ignored. At most 80 characters are kept. |
| `Serial.Available As Integer` | Bytes received and not read yet. |
| `Serial.ReadByte As Integer` | The next byte, or -1 when nothing is there. |
| `Serial.WriteByte(value)` | Sends one byte. |

- **Settings:** 8 data bits, no parity, 1 stop bit, at the project's `Baud` (default 9600), up to a
  sixteenth of the peripheral clock: at 48 MHz all usual rates work; at 1 MHz, 57600 is the limit.
- **Pins:** the settings `SerialTX` and `SerialRX`, see
  [choosing pins](building-and-running.md#choosing-pins). The build says which pins are used.
- **Receiving:** an interrupt fills a buffer of 63 bytes in the background. Bytes that arrive while
  it is full are lost.
- **The chip's own USB** is not driven. `Print` goes to the pins only. On the Arduino Zero, the
  *programming port* shows what is sent on `SerialTX = PB22`, `SerialRX = PB23`.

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

## Time: EmbeddedSystem

| Member | Description |
|---|---|
| `EmbeddedSystem.Milliseconds As UInt32` | Milliseconds since the start; wraps after 49 days. |
| `EmbeddedSystem.MicrosecondsCount As UInt32` | Microseconds since the start; wraps after 71 minutes. |
| `EmbeddedSystem.Uptime As Double` | Seconds since the start. |
| `EmbeddedSystem.Delay(milliseconds)` | Waits. Interrupts keep running. |
| `EmbeddedSystem.DelayMicroseconds(microseconds)` | Waits, for short protocol pulses; calling it takes a few microseconds more at low clocks. |
| `EmbeddedSystem.FreeMemory As Integer` | Free RAM for objects, strings and arrays. |
| `EmbeddedSystem.ChipModel As String` | The chip's name, such as "ATSAMD21G18A". |
| `EmbeddedSystem.Restart` | Restarts the chip. |
| `EmbeddedSystem.EnableInterrupts`, `DisableInterrupts` | All interrupts on or off. |

Compare times as differences, `EmbeddedSystem.Milliseconds - start >= 500`: this stays right when
the counter wraps. The clock runs on the SysTick timer of the processor.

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
  were missed completely are left out. This is not a precise clock. For exact periods use a hardware
  timer by its registers.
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
| `UnhandledException` event | Gets every exception nobody catches. Without this handler, or with `False`, the runtime prints "An exception of class … was not handled". After that the program ends. |
| `DoEvents`, `DoEvents(milliseconds)` | Raises the events of pins (`Edge`) and timers; with a number it also waits that long and raises events all the while. `Delay` raises none. |

A firmware that must never stop catches exceptions in its main loop, or calls
`EmbeddedSystem.Restart` in `UnhandledException`.
