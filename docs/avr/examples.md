# AVR examples

Complete programs for an Arduino Uno (ATmega328P, `ClockHz = 16000000`). Each one is a project:
the project file with `MCU = ATmega328P` and the `.tsbnb` files shown. All of them were run in
the simulator, and the output shown is what it printed, except where a page says otherwise. For another chip, change `MCU` and the pin
names (see [hardware.md](hardware.md#which-pin-does-what)).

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
    Dim led As New GPIOPin(Pins.PB5, GPIOPin.ModeOutput)    ' Arduino Uno: D13
    Dim button As New Debouncer(Pins.PD2)                    ' Arduino Uno: D2, to GND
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

On the board, after three presses (the simulator cannot press buttons; there the program prints
only its first line):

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

- potentiometer: the outer legs to 5 V and GND, the middle leg (the wiper) to A0;
- LED: with a 220 Ω resistor from D9 to GND.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim pot As New AnalogInput(Pins.PC0)          ' Arduino Uno: A0, wiper of a 10 kOhm pot
    Dim lamp As New PWMOutput(Pins.PB1, 1000)     ' Arduino Uno: D9, LED with 220 Ohm
    Dim lastPrint As UInt32
    Do
      Dim raw As Integer = pot.Read               ' 0..1023
      lamp.Value = raw \ 4                         ' 0..255
      If EmbeddedSystem.Milliseconds - lastPrint >= 500 Then
        lastPrint = EmbeddedSystem.Milliseconds
        Print "pot " + Str(raw) + " = " + Str(pot.Millivolts) + " mV, brightness " + Str(lamp.Value)
      End If
    Loop
  End Function
End Class
```

Output in the simulator (its converter reads 512 on every channel):

```
pot 512 = 2502 mV, brightness 128
pot 512 = 2502 mV, brightness 128
```

- `raw \ 4` turns 0..1023 into 0..255.
- D9 is on Timer1, a 16-bit timer. For finer steps use `lamp.Duty = raw / 1023`, which costs
  floating point.
- The `If … >= 500` block is the pattern for doing something now and then without `Delay`;
  [Several tasks at once](#several-tasks-at-once) builds on it.

## A servo

Hobby servos expect a pulse every 20 ms (50 Hz). Its length sets the position: about 1 ms is one
end, 1.5 ms the middle, 2 ms the other end.

Wiring:

- the servo's signal wire (yellow or white) to D9;
- its power (red) to an external 5 V supply, with GND shared with the board. A servo drawing its
  current from the Uno's 5 V pin can reset the board.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim servo As New PWMOutput(Pins.PB1, 50)      ' Arduino Uno: D9; 50 Hz = 20 ms period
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

Use D9 or D10 (Timer1). Their 16 bits give a resolution of 0.5 µs at 16 MHz; an 8-bit timer only
gives coarse steps.

## Serial commands

The program reads lines from the serial port and executes commands. Type them in a terminal that
sends LF at the end of a line: the Arduino Serial Monitor with *Newline*, or
`picocom -b 9600 --omap crlf --imap lfcrlf /dev/ttyACM0`.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim led As New GPIOPin(Pins.PB5, GPIOPin.ModeOutput)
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

In the simulator, with the input lines `on`, `blink 2`, `status` and `dance`:

```
commands: on, off, blink <n>, status
LED on
blinked 2 times
LED is on, up 0 s, 1732 bytes free
unknown command: dance
```

- `Input` waits for the next line.
- `Trim(Lowercase(…))` makes the commands independent of case and extra spaces.
- `NthField(line, " ", 2)` takes the second word, and `Val` turns it into a number.
- `Case ""` ignores empty lines.

This program uses many string functions and takes 12.5 KB of flash.

## An I2C EEPROM

A 24C02 (or 24C32, 24C256 …) EEPROM on the I2C bus. The program lists all devices on the bus,
writes three bytes, reads them back, and shows what an absent device does.

Wiring:

- VCC to 5 V, GND to GND;
- SDA to A4, SCL to A5, each with 4.7 kΩ to 5 V;
- A0, A1, A2 to GND, so the address is &h50.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Const Eeprom As Integer = &h50                   ' a 24C02 EEPROM: A0..A2 to GND

  Handles Function Run(args() As String) As Integer
    Dim bus As New I2CBus(100000)                  ' Arduino Uno: SDA = A4 (PC4), SCL = A5 (PC5)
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

Wiring (a 3.3 V chip: use a level shifter, or a 3.3 V board):

- CS to D10;
- DI to D11, DO to D12, CLK to D13.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' SPI flash (W25Q…): CS on D10 (PB2), MOSI D11, MISO D12, SCK D13 of an Arduino Uno
    Dim flash As New SPIDevice(Pins.PB2, 4000000, 0)
    flash.Selected = True                          ' CS low for the whole command
    Call flash.TransferByte(&h9F)                  ' JEDEC ID command
    Dim id As String = flash.Transfer(ChrB(0) + ChrB(0) + ChrB(0))
    flash.Selected = False
    Print "maker &h" + Hex(AscB(MidB(id, 1, 1))) + ", type &h" + Hex(AscB(MidB(id, 2, 1))) + ", size &h" + Hex(AscB(MidB(id, 3, 1)))
  End Function
End Class
```

A real W25Q64 prints `maker &hEF, type &h40, size &h17`. In the simulator, MISO is wired to MOSI,
so it reads back the zeros it sent: `maker &h0, type &h0, size &h0`.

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
- `EEPROM.Write` only writes bytes that change, which saves the cells; a cell lasts about
  100,000 writes.
- Flashing through the Arduino bootloader keeps the EEPROM. Flashing with an ISP programmer
  erases it, unless the EESAVE fuse is set.

## Several tasks at once

A chip runs one program; there are no threads. Several things happen "at once" when the main
loop never waits and every task checks whether its time has come. Here two LEDs blink at
different rates, and a report comes once a second.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim fast As New GPIOPin(Pins.PB5, GPIOPin.ModeOutput)
    Dim slow As New GPIOPin(Pins.PB4, GPIOPin.ModeOutput)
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
loops per second: 7540
loops per second: 7383
```

- Each task keeps the time it last ran (`tFast`, `tSlow`, `tReport`) and runs again when the
  difference reaches its interval.
- The loop runs about 7500 times a second here, so a task is never late by more than a fraction
  of a millisecond.
- Add tasks the same way: read a button, read a sensor, check the serial port with
  `Serial.Available`. Never use `Delay` in such a loop: it stops every task.
