# PIC examples

Complete programs, most of them for a PIC16F18857 (28 pins, internal oscillator at 16 MHz). Each
one is a project: the project file with `MCU = PIC16F18857` and the `.tsbnb` files shown. All of
them were run in the simulator, and the output shown is what it printed, except where a section
says otherwise. For another chip, change `MCU` and the pin names; [hardware.md](hardware.md#common-chips)
shows where the modules are.

All examples follow the PIC rules from [language.md](language.md):

- every `New` runs once, before the main loop;
- text is joined only inside `Print`;
- only integers are used.

Contents:

1. [A debounced button](#a-debounced-button): a class, a button, an LED
2. [A dimmer](#a-dimmer): potentiometer, PWM, timing without `Delay`
3. [A servo](#a-servo): exact pulses with `DelayMicroseconds`
4. [A running light](#a-running-light): arrays of objects and of numbers
5. [Serial commands](#serial-commands): single bytes with `Serial`
6. [An I2C EEPROM](#an-i2c-eeprom): scan, write, read
7. [An SPI flash memory](#an-spi-flash-memory): `Selected`, `TransferByte`
8. [Settings in the EEPROM](#settings-in-the-eeprom): values that survive a power cut
9. [Several tasks at once](#several-tasks-at-once): the main loop pattern

## A debounced button

A mechanical button bounces: one press closes and opens the contact several times within a few
milliseconds. The class `Debouncer` accepts a new state only after it has stayed the same for
20 ms, and reports each press once.

Wiring: a button from RB0 to GND (the internal pull-up keeps the pin high), and an LED with
330 Ω from RA0 to GND.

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
    Dim led As New GPIOPin(Pins.RA0, GPIOPin.ModeOutput)
    Dim button As New Debouncer(Pins.RB0)          ' button from RB0 to GND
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

On the chip, after three presses (the simulator cannot press buttons; there the program prints
only its first line):

```
press the button
pressed 1 times
pressed 2 times
pressed 3 times
```

- The `New GPIOPin` inside the constructor is allowed here because the program creates exactly
  one `Debouncer`. For two buttons, pass the `GPIOPin` into the constructor instead, as the
  `Blinker` class in [language.md](language.md#classes-modules-interfaces) does.
- `Pressed` reads the clock (`Milliseconds`) on every call, which keeps the clock running; see
  [hardware.md](hardware.md#time-embeddedsystem).

## A dimmer

A potentiometer sets the brightness of an LED; the value is printed twice a second.

Wiring:

- potentiometer: the outer legs to VDD and GND, the wiper to RA0;
- LED: with 330 Ω from RC2 to GND.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim pot As New AnalogInput(Pins.RA0)          ' wiper of a 10 kOhm pot
    Dim lamp As New PWMOutput(Pins.RC2, 1000)     ' LED with 220 Ohm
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

In the simulator (its converter reads 100 on channel 0):

```
pot 100 = 488 mV, brightness 25
pot 100 = 488 mV, brightness 25
```

- `raw \ 4` turns 0..1023 into 0..255.
- `lastPrint` is a `UInt32`, because milliseconds exceed the 16 bits of `Integer` after 33 seconds.

## A servo

Servos need a pulse every 20 ms, which is below the lowest PWM frequency of a PIC (see
[hardware.md](hardware.md#servos)). A `GPIOPin` and `DelayMicroseconds` make the pulse.

Wiring:

- the servo's signal wire to RB0;
- its power to a separate 5 V supply, with GND shared with the chip.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' a servo needs a pulse every 20 ms: 1000 us = one end, 1500 us = middle, 2000 us = other end
    Dim servo As New GPIOPin(Pins.RB0, GPIOPin.ModeOutput)
    Dim positions() As Integer = Array(1000, 1500, 2000)
    For p As Integer = 0 To positions.LastIndex
      Print "pulse " + Str(positions(p)) + " us"
      For i As Integer = 1 To 25                     ' 25 periods = half a second per position
        servo.Value = True
        EmbeddedSystem.DelayMicroseconds(positions(p))
        servo.Value = False
        EmbeddedSystem.Delay(18)                     ' the rest of the 20 ms period
      Next
    Next
  End Function
End Class
```

The simulator with `--ports` shows the pulses (1.033 ms, 1.533 ms and 2.033 ms, every 19 ms):

```
     2.023 ms  PORTB = 0x01
     3.057 ms  PORTB = 0x00
    21.082 ms  PORTB = 0x01
    22.115 ms  PORTB = 0x00
   …
   480.252 ms  PORTB = 0x01
   481.785 ms  PORTB = 0x00
```

## A running light

Four LEDs on RB0–RB3 light up one after the other, at four speeds. The example shows arrays of
objects and of numbers. It is written for the PIC16F1847.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' four LEDs as a running light; every New is written out once (not in a loop)
    Dim leds(3) As GPIOPin
    leds(0) = New GPIOPin(Pins.RB0, GPIOPin.ModeOutput)
    leds(1) = New GPIOPin(Pins.RB1, GPIOPin.ModeOutput)
    leds(2) = New GPIOPin(Pins.RB2, GPIOPin.ModeOutput)
    leds(3) = New GPIOPin(Pins.RB3, GPIOPin.ModeOutput)
    Dim pause() As Integer = Array(50, 100, 200, 400)   ' milliseconds per round
    For round As Integer = 0 To pause.LastIndex
      For i As Integer = 0 To leds.LastIndex
        leds(i).Value = True
        EmbeddedSystem.Delay(pause(round))
        leds(i).Value = False
      Next
      Print "round " + Str(round + 1) + " of " + Str(pause.Count) + " done"
    Next
  End Function
End Class
```

```
round 1 of 4 done
round 2 of 4 done
round 3 of 4 done
round 4 of 4 done
```

The four `New GPIOPin` are written out one by one, because a `New` in a `For` loop would run
four times.

## Serial commands

`Input` waits for a whole line, and the program stands still meanwhile. A program with other work to do
takes commands of a single character, read with `Serial.ReadByte` and compared as numbers (the ASCII code). Wiring: a USB serial
adapter, its RX to RC6 and its TX to RC7.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim led As New GPIOPin(Pins.RA0, GPIOPin.ModeOutput)
    Print "commands: 1 = on, 0 = off, s = status"
    Do
      Dim c As Integer = Serial.ReadByte          ' -1: nothing received
      Select Case c
      Case 49                                      ' "1"
        led.Value = True
        Print "LED on"
      Case 48                                      ' "0"
        led.Value = False
        Print "LED off"
      Case 115                                     ' "s"
        Print "LED is " + Str(led.Value) + ", up " + Str(EmbeddedSystem.Milliseconds \ 1000) + " s"
      End Select
    Loop
  End Function
End Class
```

In the simulator with the input `1s0`:

```
commands: 1 = on, 0 = off, s = status
LED on
LED is True, up 0 s
LED off
```

- `Select Case c` with ASCII codes: 49 is "1", 48 is "0", 115 is "s".
- The main loop reads the port all the time; it must not wait long, because the receiver holds
  only two bytes.

## An I2C EEPROM

A 24C02 EEPROM on the I2C bus. The program scans the bus, writes a byte, reads it back, and
checks for a device that is not there.

Wiring:

- VCC, GND;
- SDA to RC4 and SCL to RC3, each with 4.7 kΩ to VDD;
- A0–A2 to GND, so the address is &h50.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Const Eeprom As Integer = &h50                   ' a 24C02 EEPROM: A0..A2 to GND

  Handles Function Run(args() As String) As Integer
    Dim bus As New I2CBus(100000)                  ' SCL = RC3, SDA = RC4
    Dim count As Integer
    For a As Integer = &h08 To &h77                ' a scan: every address that answers
      If bus.Probe(a) Then
        count = count + 1
        Print "device at address " + Str(a)
      End If
    Next
    Print Str(count) + " device(s)"
    If bus.Probe(Eeprom) Then
      bus.WriteRegister(Eeprom, 16, 42)            ' memory address 16 := 42
      EmbeddedSystem.Delay(5)                      ' a 24Cxx needs up to 5 ms per write
      Print "address 16 holds " + Str(bus.ReadRegister(Eeprom, 16))
    End If
    If bus.ReadByte(&h3C) < 0 Then
      Print "no display at &h3C"
    End If
  End Function
End Class
```

```
device at address 80
1 device(s)
address 16 holds 42
no display at &h3C
```

- The scan prints addresses in decimal (80 = &h50); `Hex(address)` prints them in hexadecimal.
- A 24C02 takes the memory address as its "register": `WriteRegister(Eeprom, 16, 42)` writes 42
  to address 16. It needs up to 5 ms per write before it answers again.

## An SPI flash memory

Reads the JEDEC ID of a W25Qxx flash chip.

Wiring (a 3.3 V chip: run the PIC at 3.3 V too):

- CS to RC0;
- CLK to RC3, DO to RC4, DI to RC5.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    ' SPI flash (W25Q…): CS on RC0; SCK = RC3, SDI = RC4, SDO = RC5
    Dim flash As New SPIDevice(Pins.RC0, 4000000, 0)
    flash.Selected = True                          ' CS low for the whole command
    Call flash.TransferByte(&h9F)                  ' JEDEC ID command
    Dim maker As Integer = flash.TransferByte(0)
    Dim kind As Integer = flash.TransferByte(0)
    Dim size As Integer = flash.TransferByte(0)
    flash.Selected = False
    Print "maker " + Str(maker) + ", type " + Str(kind) + ", size " + Str(size)
  End Function
End Class
```

A real W25Q64 prints `maker 239, type 64, size 23` (&hEF, &h40, &h17). In the simulator, SDI is
wired to SDO, so it reads back the zeros it sent: `maker 0, type 0, size 0`.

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
start number 1, level 128 (EEPROM: 256 bytes)
```

- The 16-bit counter is stored as two bytes: low (`boots And &hFF`) and high (`boots \ 256`).
- `EEPROM.Write` only writes bytes that change.
- Programming the chip usually erases the EEPROM, unless the programmer is told to keep it.

## Several tasks at once

Two LEDs blink at different rates and a report comes once a second. The main loop never waits:
every task checks whether its time has come.

```vb
' file App.tsbnb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Dim fast As New GPIOPin(Pins.RA0, GPIOPin.ModeOutput)
    Dim slow As New GPIOPin(Pins.RA1, GPIOPin.ModeOutput)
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
loops per second: 2797
loops per second: 2773
```

- Every pass of the loop reads `Milliseconds`, which also keeps the PIC clock running.
- The loop runs about 2800 times a second at 16 MHz, so every task runs within a millisecond of
  its time.
- The class version of this pattern is the `Blinker` in
  [language.md](language.md#classes-modules-interfaces).
