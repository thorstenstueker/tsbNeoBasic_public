# Hardware classes (ESP32)

These classes exist in `Embedded` projects only. Pins are the chip's GPIO numbers as printed
on the board (`GPIO 4` → `4`). Errors from the chip, such as a pin that does not exist, a bus
that cannot start or a device that does not answer, raise `IOException` with ESP-IDF's error
name in the message.

Events (`GPIOPin.Changed`, `UART.DataAvailable`, timers, the controls of the display) arrive
on the program's own task, like events on the desktop. As long as one is active, the program
keeps running after `Run`.

## GPIOPin – digital in and out

```vb
Dim led As New GPIOPin(2, GPIOPin.ModeOutput)
led.Value = True
led.Toggle

Dim button As New Taster(0, GPIOPin.ModeInput, GPIOPin.PullUp)   ' Taster Inherits GPIOPin
button.Edge = GPIOPin.EdgeFalling                                ' raises Changed(value)
```

| Member | |
|---|---|
| `Constructor(pin, mode = ModeInput, pull = PullNone)` | `ModeInput`, `ModeOutput`, `ModeOpenDrain`, `ModeInputOutput`; `PullNone`, `PullUp`, `PullDown` |
| `Value As Boolean` | read the level, or set it (outputs) |
| `Toggle()` | invert the output |
| `Edge As Integer` | `EdgeNone`, `EdgeRising`, `EdgeFalling`, `EdgeBoth`: which changes raise `Changed` |
| `Event Changed(value As Boolean)` | the level changed |
| `Number As Integer`, `Close()` | the pin; stop watching it |

## PWMOutput – dimming, motors, servos

```vb
Dim dimmer As New PWMOutput(5)          ' 5 kHz, 10 bits
dimmer.Duty = 0.25                      ' 25 % on
Dim servo As New PWMOutput(18, 50, 14)  ' 50 Hz for a servo
servo.PulseWidth(1500)                  ' middle position
```

| Member | |
|---|---|
| `Constructor(pin, frequency = 5000, resolutionBits = 10)` | uses one of the chip's LEDC channels |
| `Duty As Double` | 0.0 – 1.0 |
| `Frequency As Integer` | Hz |
| `PulseWidth(microseconds)` | sets the duty from a pulse length (servos: 500–2500 µs at 50 Hz) |
| `Close()` | releases the channel |

## AnalogInput – voltages (ADC)

```vb
Dim poti As New AnalogInput(1)          ' ADC1 pin, 0–3.1 V range
Print Str(poti.Millivolts) + " mV"
```

| Member | |
|---|---|
| `Constructor(pin, attenuation = Attenuation12dB)` | `Attenuation0dB` (to about 0.95 V), `Attenuation2_5dB`, `Attenuation6dB`, `Attenuation12dB` (to about 3.1 V) |
| `Read() As Integer` | the raw value (12 bits) |
| `Millivolts() As Integer` | calibrated voltage (-1 without calibration data) |

Only ADC1 pins work while Wi-Fi is on. The ADC driver is built into the firmware only when the
program uses `AnalogInput`.

## I2CBus – sensors, displays, port expanders

```vb
Dim bus As New I2CBus(21, 22)                       ' SDA, SCL, 400 kHz
For Each a As Integer In bus.Scan
  Print "device at &h" + Hex(a)
Next
Dim raw As String = bus.ReadRegister(&h76, &hD0, 1) ' BME280: chip ID
```

| Member | |
|---|---|
| `Constructor(sda, scl, frequency = 400000, port = 0)` | |
| `Scan() As Integer()` | the addresses (&h08–&h77) that answer |
| `Probe(address) As Boolean` | does a device answer? |
| `Write(address, data)`, `Read(address, count) As String` | bytes as String |
| `WriteRead(address, data, count) As String` | write, then read (repeated start) |
| `ReadRegister(address, register, count)`, `WriteRegister(address, register, data)` | the usual register access |
| `Close()` | |

## SPIDevice

```vb
Dim chip As New SPIDevice(12, 11, 13, 10, 8000000)  ' SCLK, MOSI, MISO, CS, 8 MHz
Dim answer As String = chip.Transfer(ChrB(&h9F) + ChrB(0) + ChrB(0) + ChrB(0))
```

| Member | |
|---|---|
| `Constructor(sclk, mosi, miso, cs, frequency = 1000000, mode = 0, host = 1)` | host 1 = SPI2, 2 = SPI3; pins -1 when unused |
| `Transfer(data) As String` | full duplex: sends the bytes, returns as many received bytes |
| `Write(data)` | send only |
| `Close()` | |

## UART – serial ports

On the ESP32 serial ports are opened with `UART` and its pins. Programs for computers
(Linux, Raspberry Pi, Windows, macOS) use `Serial` / `SerialConnection` instead, see
[Serial ports](../framework/system.md#serial-ports).

```vb
Dim gps As New GPSPort(1, 17, 16, 9600)   ' GPSPort Inherits UART, handles DataAvailable
gps.Write("$PMTK220,1000*1F" + EndOfLine.Windows)
```

| Member | |
|---|---|
| `Constructor(port, txPin, rxPin, baud = 115200, bits = 8, parity = ParityNone, stopBits = 1)` | port 1 or 2 (port 0 carries the console; the ESP32-C3 has ports 0 and 1 only) |
| `Write(data)` | |
| `Event DataAvailable()` | bytes have arrived |
| `BytesAvailable`, `ReadAll() As String`, `Read(count) As String` | |
| `Loopback(onOff)` | connects TX to RX inside the chip (tests) |
| `Close()` | |

## EmbeddedSettings – values kept in flash

Settings survive restarts and power loss. They are kept in the chip's NVS, not in the file
system. Keys have at most 15 characters; longer keys raise `InvalidArgumentException`.

```vb
Dim starts As Integer = EmbeddedSettings.IntegerValue("starts") + 1
EmbeddedSettings.SetInteger("starts", starts)
EmbeddedSettings.SetString("ssid", "Werkstatt")
```

`StringValue(key, default = "")`, `SetString`, `IntegerValue(key, default = 0)`, `SetInteger`,
`HasKey`, `Remove`, `RemoveAll`.

## EmbeddedSystem – the chip

| Member | |
|---|---|
| `FreeMemory`, `MinimumFreeMemory`, `PSRAMSize` | bytes |
| `Uptime As Double` | seconds since the start |
| `ChipModel`, `ChipRevision`, `Cores`, `HasWiFi`, `HasBluetoothLE`, `MACAddress` | |
| `Temperature As Double` | the chip's sensor in °C (NaN without one) |
| `ResetReason`, `WakeupCause` | why the chip started (1 power on, 3 software restart, 4 crash, 8 deep sleep …) or woke up (0 none, 4 timer, 2/3 pin) |
| `Restart()` | |
| `DeepSleep(seconds)` | sleeps with almost no power; the program then starts again from the beginning |
| `LightSleep(seconds)` | pauses; the program goes on afterwards |
| `WakeOnPin(pin, level)` | a pin that ends deep sleep |

## Files

`FolderItem`, `TextInputStream`, `TextOutputStream` and `BinaryStream` work on the flash file
system mounted at `/storage`. `SpecialFolder.ApplicationData`, `Documents` and the other
folders point there, and temporary files go to `/storage/tmp`. On the first start the file
system is formatted.

## QEMU

QEMU emulates the chip but no outside world. Pins read back nothing (`False`), the UART
loopback stays empty, and I2C finds no devices. Programs still run, so logic, timers,
settings, files and the display can be tested without a board.
