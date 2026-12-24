# SAM examples

Complete programs for an Arduino Zero (ATSAMD21G18A). Each one is a project: the project file with
the lines below and the `.tsbnb` files shown. For another board, change `MCU`, the pins in the
settings and the pin names in the code.

```
tsbNeoBasic project 2
Type = Embedded
MCU = ATSAMD21G18A
SerialTX = PB22
SerialRX = PB23
I2CSDA = PA22
I2CSCL = PA23
SPIMOSI = PB10
SPISCK = PB11
SPIMISO = PA12
```

All of them build for this chip. The same programs run in the simulator of the AVR chips; **on a SAM
board they have not been run yet**. The outputs are what the programs must print.

Contents:

1. [A debounced button](#a-debounced-button): a class, a button, an LED
2. [A dimmer](#a-dimmer): potentiometer, PWM, timing without `Delay`
3. [A servo](#a-servo): `PulseWidth`
4. [Serial commands](#serial-commands): `Input`, string functions, `Select Case`
5. [An I2C EEPROM](#an-i2c-eeprom): scan, write, read, exceptions
6. [An SPI flash memory](#an-spi-flash-memory): `Selected`, `Transfer`
7. [Settings in the EEPROM](#settings-in-the-eeprom): values that survive a power cut
8. [Several tasks at once](#several-tasks-at-once): the main loop pattern

## A debounced button

A mechanical button bounces: one press closes and opens the contact several times within a few
milliseconds. The class `Debouncer` accepts a new state only after it has stayed the same for
20 ms, and reports each press exactly once. Because it is a class, the program can create one
per button.

Wiring: a button from D2 to GND. No resistor is needed, because the internal pull-up keeps the
pin high while the button is open. The LED is the one on the board (D13).

```vb
' file Debouncer.tsbnb
Class Debouncer
  Private Property mPin As GPIOPin
  Private Property mStable As Boolean
  Private Property mLast As Boolean
  Private Property mSince As UInt32

  Sub Constructor(pin As Integer)
    mPin = New GPIOPin(pin, GPIOPin.ModeInput, GPIOPin.PullUp)
    mStable = mPin.Value
    mLast = mStable
  End Sub

  ' True once for every press (the pin goes low and stays low for 20 ms)
  Function Pressed() As Boolean
    Dim now As Boolean = mPin.Value
    If now <> mLast Then
      mLast = now
      mSince = EmbeddedSystem.Milliseconds
      Return False
    End If
    If now <> mStable And EmbeddedSystem.Milliseconds - mSince >= 20 Then
      mStable = now
      Return Not now
    End If
    Return False
  End Function
End Class
```

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim led As New GPIOPin(Pins.PA17, GPIOPin.ModeOutput)    ' Arduino Zero: D13
    Dim button As New Debouncer(Pins.PA14)                    ' Arduino Zero: D2, to GND
    Dim presses As Integer
    Print "press the button"
    Do
      If button.Pressed Then
        presses = presses + 1
        led.Toggle
        Print "pressed " + Str(presses) + " times"
      End If
    Loop
  End Function
End Class
```

After three presses:

```
press the button
pressed 1 times
pressed 2 times
pressed 3 times
```

How it works:

- `Pressed` must be called often, at least every few milliseconds. The main loop does nothing
  else, so that is the case.
- The time comparison `EmbeddedSystem.Milliseconds - mSince >= 20` uses a difference, which
  stays right when the counter wraps after 49 days.

## A dimmer

A potentiometer sets the brightness of an LED. The program prints the value twice a second
without stopping the dimming in between.

Wiring:

- potentiometer: the outer legs to 3.3 V and GND, the middle leg (the wiper) to A0;
- LED: with a 220 Ω resistor from D9 to GND.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim pot As New AnalogInput(Pins.PA02)          ' Arduino Zero: A0, wiper of a 10 kOhm pot
    Dim lamp As New PWMOutput(Pins.PA07, 1000)     ' Arduino Zero: D9, LED with 220 Ohm
    Dim lastPrint As UInt32
    Do
      Dim raw As Integer = pot.Read               ' 0..4095
      lamp.Value = raw \ 16                         ' 0..255
      If EmbeddedSystem.Milliseconds - lastPrint >= 500 Then
        lastPrint = EmbeddedSystem.Milliseconds
        Print "pot " + Str(raw) + " = " + Str(pot.Millivolts) + " mV, brightness " + Str(lamp.Value)
      End If
    Loop
  End Function
End Class
```

With the potentiometer in the middle, about:

```
pot 2048 = 1650 mV, brightness 128
pot 2048 = 1650 mV, brightness 128
```

- `raw \ 16` turns 0..4095 into 0..255.
- D9 (PA07) is on TCC1, a timer with 65,536 steps. For finer steps use `lamp.Duty = raw / 4095`,
  which costs floating point.
- The `If … >= 500` block is the pattern for doing something now and then without `Delay`;
  [Several tasks at once](#several-tasks-at-once) builds on it.

## A servo

Hobby servos expect a pulse every 20 ms (50 Hz). Its length sets the position: about 1 ms is one
end, 1.5 ms the middle, 2 ms the other end.

Wiring:

- the servo's signal wire (yellow or white) to D9;
- its power (red) to an external 5 V supply, with GND shared with the board. A servo drawing its
  current from the board's 5 V pin can reset the board.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim servo As New PWMOutput(Pins.PA07, 50)      ' Arduino Zero: D9; 50 Hz = 20 ms period
    For us As Integer = 1000 To 2000 Step 250     ' 1 ms = one end, 2 ms = the other end
      servo.PulseWidth(us)
      Print "pulse " + Str(us) + " us"
      EmbeddedSystem.Delay(300)
    Next
    servo.PulseWidth(1500)                         ' back to the middle
  End Function
End Class
```

```
pulse 1000 us
pulse 1250 us
pulse 1500 us
pulse 1750 us
pulse 2000 us
```

Use a pin of a TCC timer, such as D9. It has thousands of steps for the period; a pin that only a TC
timer reaches gives coarse steps.

## Serial commands

The program reads lines from the serial port and executes commands. Type them in a terminal that
sends LF at the end of a line: the Arduino Serial Monitor with *Newline*, or
`picocom -b 9600 --omap crlf --imap lfcrlf /dev/ttyACM0`.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim led As New GPIOPin(Pins.PA17, GPIOPin.ModeOutput)
    Print "commands: on, off, blink <n>, status"
    Do
      Dim line As String = Trim(Lowercase(Input))
      Dim cmd As String = NthField(line, " ", 1)
      Select Case cmd
      Case "on"
        led.Value = True
        Print "LED on"
      Case "off"
        led.Value = False
        Print "LED off"
      Case "blink"
        Dim n As Integer = Val(NthField(line, " ", 2))
        For i As Integer = 1 To n
          led.Toggle
          EmbeddedSystem.Delay(100)
          led.Toggle
          EmbeddedSystem.Delay(100)
        Next
        Print "blinked " + Str(n) + " times"
      Case "status"
        Print "LED is " + If(led.Value, "on", "off") + ", up " + Str(EmbeddedSystem.Milliseconds \ 1000) + " s, " + Str(EmbeddedSystem.FreeMemory) + " bytes free"
      Case ""
      Case Else
        Print "unknown command: " + cmd
      End Select
    Loop
  End Function
End Class
```

With the input lines `on`, `blink 2`, `status` and `dance`:

```
commands: on, off, blink <n>, status
LED on
blinked 2 times
LED is on, up 12 s, … bytes free
unknown command: dance
```

- `Input` waits for the next line.
- `Trim(Lowercase(…))` makes the commands independent of case and extra spaces.
- `NthField(line, " ", 2)` takes the second word, and `Val` turns it into a number.
- `Case ""` ignores empty lines.

This program uses many string functions.

## An I2C EEPROM

A 24C02 (or 24C32, 24C256 …) EEPROM on the I2C bus. The program lists all devices on the bus,
writes three bytes, reads them back, and shows what an absent device does.

Wiring:

- VCC to 3.3 V, GND to GND;
- SDA and SCL to the pins of the same name, each with 4.7 kΩ to 3.3 V;
- A0, A1, A2 to GND, so the address is &h50.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Const Eeprom As Integer = &h50                   ' a 24C02 EEPROM: A0..A2 to GND

  Handles Function Run(args() As String) As Integer
    Dim bus As New I2CBus(100000)                  ' Arduino Zero: SDA = PA22, SCL = PA23 (project settings)
    Dim found() As Integer = bus.Scan
    Print Str(found.Count) + " device(s) on the bus"
    For Each a As Integer In found
      Print "  &h" + Hex(a)
    Next
    If Not bus.Probe(Eeprom) Then
      Print "no EEPROM at &h" + Hex(Eeprom)
      Return 1
    End If
    ' write "Hi!" from address 16: the first byte is the memory address
    bus.Write(Eeprom, ChrB(16) + "Hi!")
    EmbeddedSystem.Delay(5)                          ' a 24Cxx needs up to 5 ms per write
    ' set the address to 16, then read 3 bytes (repeated start)
    Dim back As String = bus.WriteRead(Eeprom, ChrB(16), 3)
    Print "read back: " + back
    Try
      bus.WriteByte(&h3C, 0)                         ' a display that is not connected
    Catch e As IOException
      Print "error: " + e.Message
    End Try
  End Function
End Class
```

```
1 device(s) on the bus
  &h50
read back: Hi!
error: I2C device &h3C does not answer (write)
```

- A 24C02 takes the memory address as the first byte of a write. `ChrB(16) + "Hi!"` therefore
  writes "Hi!" from address 16.
- To read, the program writes the address and reads with a repeated start (`WriteRead`).
- Larger EEPROMs (24C32 and up) use two address bytes: `ChrB(0) + ChrB(16) + "Hi!"`.
- `Return 1` ends `Run`, and with it the program, when the EEPROM is missing.

## An SPI flash memory

Reads the JEDEC ID of a W25Qxx flash chip: maker, memory type and size.

Wiring:

- CS to D10;
- DI (MOSI), DO (MISO) and CLK (SCK) to the pins of the same name on the 6-pin SPI header.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' SPI flash (W25Q…): CS on D10 (PA18), the others on the SPI header of an Arduino Zero
    Dim flash As New SPIDevice(Pins.PA18, 4000000, 0)
    flash.Selected = True                          ' CS low for the whole command
    Call flash.TransferByte(&h9F)                  ' JEDEC ID command
    Dim id As String = flash.Transfer(ChrB(0) + ChrB(0) + ChrB(0))
    flash.Selected = False
    Print "maker &h" + Hex(AscB(MidB(id, 1, 1))) + ", type &h" + Hex(AscB(MidB(id, 2, 1))) + ", size &h" + Hex(AscB(MidB(id, 3, 1)))
  End Function
End Class
```

A real W25Q64 prints `maker &hEF, type &h40, size &h17`.

- `Selected = True` keeps CS low from the command byte to the last answer byte, as SPI devices
  require for a command.
- The three answer bytes come back as a string; `AscB(MidB(id, n, 1))` takes byte `n`.

## Settings in the EEPROM

A start counter and a setting that keep their values without power. A marker byte tells a fresh
EEPROM (all &hFF) from one this program has written.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Const Magic As Integer = &hA5                    ' marks the EEPROM as written by this program
  Const AddrMagic As Integer = 0
  Const AddrBoots As Integer = 1                   ' 2 bytes: low, high
  Const AddrLevel As Integer = 3

  Handles Function Run(args() As String) As Integer
    If EEPROM.Read(AddrMagic) <> Magic Then        ' first start: defaults
      EEPROM.Write(AddrBoots, 0)
      EEPROM.Write(AddrBoots + 1, 0)
      EEPROM.Write(AddrLevel, 128)
      EEPROM.Write(AddrMagic, Magic)
    End If
    Dim boots As Integer = EEPROM.Read(AddrBoots) + EEPROM.Read(AddrBoots + 1) * 256 + 1
    EEPROM.Write(AddrBoots, boots And &hFF)
    EEPROM.Write(AddrBoots + 1, boots \ 256)
    Print "start number " + Str(boots) + ", level " + Str(EEPROM.Read(AddrLevel)) + " (EEPROM: " + Str(EEPROM.Size) + " bytes)"
  End Function
End Class
```

```
start number 1, level 128 (EEPROM: 1024 bytes)
```

After the next reset it prints `start number 2`, and so on.

- The 16-bit counter is stored as two bytes: low (`boots And &hFF`) and high (`boots \ 256`).
- `EEPROM.Write` only writes bytes that change, which saves the flash the class uses; see
  [hardware.md](hardware.md#eeprom).
- A programmer that erases the whole chip also erases these bytes.

## Several tasks at once

A chip runs one program; there are no threads. Several things happen "at once" when the main
loop never waits and every task checks whether its time has come. Here two LEDs blink at
different rates, and a report comes once a second.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim fast As New GPIOPin(Pins.PA17, GPIOPin.ModeOutput)
    Dim slow As New GPIOPin(Pins.PA19, GPIOPin.ModeOutput)
    Dim tFast, tSlow, tReport As UInt32
    Dim loops As Integer
    Do
      Dim now As UInt32 = EmbeddedSystem.Milliseconds
      If now - tFast >= 100 Then
        tFast = now
        fast.Toggle
      End If
      If now - tSlow >= 700 Then
        tSlow = now
        slow.Toggle
      End If
      If now - tReport >= 1000 Then
        tReport = now
        Print "loops per second: " + Str(loops)
        loops = 0
      End If
      loops = loops + 1
    Loop
  End Function
End Class
```

```
loops per second: …
```

- Each task keeps the time it last ran (`tFast`, `tSlow`, `tReport`) and runs again when the
  difference reaches its interval.
- The loop runs many thousand times a second, so a task is never late by more than a fraction of a
  millisecond.
- Add tasks the same way: read a button, read a sensor, check the serial port with
  `Serial.Available`. Never use `Delay` in such a loop: it stops every task.
