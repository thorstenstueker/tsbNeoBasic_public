# Getting started with a SAM chip

## 1. Create the project

In the IDE: *File → New project → SAM project (Cortex-M0+, M4F)*. Or:

```sh
tsbneobasic new Blink --kind sam
```

The project has two files. `Blink.tsbnbproj`:

```
tsbNeoBasic project 2
Type = Embedded
MCU = ATSAMD21G18A
```

and `App.tsbnb`:

```vb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Print "Hello from " + EmbeddedSystem.ChipModel
    Dim led As New GPIOPin(Pins.PA17, GPIOPin.ModeOutput)
    For i As Integer = 1 To 10
      led.Toggle
      EmbeddedSystem.Delay(500)
    Next
    Print "done"
  End Function
End Class
```

## 2. Set the chip and the pins of your board

- **Chip:** `MCU` is the full name printed on the chip, with `AT` in front: `ATSAMD21J18A`,
  `ATSAME54P20A`.
- **LED:** look up in the board's user guide which pin it is on, and write that pin instead of
  `Pins.PA17`. On many boards the LED lights when the pin is low.
- **Serial port:** look up which pins lead to the board's USB serial connection, and set them as
  `SerialTX` and `SerialRX`. Without these settings the compiler chooses a free pair and says
  which. See [choosing pins](building-and-running.md#choosing-pins).

## 3. Build

```sh
tsbneobasic build Blink
```

```
note: compiling for ATSAMD21G18A (Cortex-M0+, 48000000 Hz) …
note: serial port: SERCOM3, TX PA22, 9600 baud
note: ATSAMD21G18A: flash 5712 of 262144 bytes (2%), RAM 76 of 32768 bytes (0%)
built Blink/build/atsamd21g18a/Blink.hex
```

## 4. Put it on the board

- **A board with a UF2 bootloader:** set `BootloaderBytes`, press the board's reset button twice so
  that its drive appears, then `tsbneobasic flash Blink` (in the IDE: *Run*).
- **An evaluation board with a debugger**, such as Microchip's Xplained Pro boards: write the `.hex`
  file with MPLAB X IPE or Microchip Studio.

Details are in [flashing](building-and-running.md#flashing).

## 5. See the output

Open the board's serial port with a terminal at 9600 baud, 8 data bits, no parity, 1 stop bit:

```sh
picocom -b 9600 --omap crlf --imap lfcrlf /dev/ttyACM0
```

After a reset the board prints `Hello from ATSAMD21G18A`, the LED changes ten times, then comes
`done`.
