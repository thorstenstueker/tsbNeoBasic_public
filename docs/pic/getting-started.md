# Getting started with a PIC chip

This page takes you from an empty folder to a program running on a PIC16F18857 on a breadboard.
The steps are the same for every other PIC; only the chip name and the pins change.

## What you need

- tsbNeoBasic. It contains everything for building and simulating.
- To put the program on a chip:
  - **A programmer:** a PICkit 4 or 5, an MPLAB SNAP, or another programmer for PIC chips;
  - **its software:** MPLAB IPE is free from Microchip and comes with MPLAB X; or the
    programmer's own software.
- For the hardware: the chip, a 5 V or 3.3 V supply, a 100 nF capacitor between VDD and VSS, an
  LED with a 330 Ω resistor and a 10 kΩ resistor from MCLR to VDD.
- To see what the program prints: a USB serial adapter (3.3 V or 5 V, as the chip) and a serial
  terminal (`picocom`, `screen`, PuTTY, the Arduino IDE's Serial Monitor …).

No crystal is needed: the program runs on the chip's internal oscillator.

## 1. Create the project

**In the IDE:** *File → New project → PIC project (PIC10, 12, 16, 18)*. Give it a name and choose
the folder. The project starts for the PIC16F1847 with a ready program.

**On the command line:**

```sh
tsbneobasic new Blink --kind pic
```

Both ways create a folder with two files:

```
Blink/
  Blink.tsbnbproj     the project: kind, chip and settings
  App.tsbnb           the program
```

Every further class or module goes into its own `.tsbnb` file in this folder. In the IDE: the
**+** button above the project tree (*Add item*).

## 2. Choose the chip

**In the IDE:** open *Project → Build settings …*, then go to *Microcontroller*: choose
*8-bit chip*, type part of the chip's name (`18857`) into the search field and pick it.

**In the project file:**

```
tsbNeoBasic project 2
Type = Embedded
MCU = PIC16F18857
```

The clock needs no setting. The program switches the internal oscillator to 16 MHz on chips that
can do it, or to 8 or 4 MHz. Chips without an internal oscillator (PIC16F84A, PIC16F877A) need a
crystal, and then `ClockHz` must be the crystal's frequency. All settings are in
[building-and-running.md](building-and-running.md#project-settings).

## 3. Write the program

```vb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Print "Hello from " + EmbeddedSystem.ChipModel
    Dim led As New GPIOPin(Pins.RB5, GPIOPin.ModeOutput)
    For i As Integer = 1 To 10
      led.Toggle
      EmbeddedSystem.Delay(500)
    Next
    Print "done"
  End Function
End Class
```

- `GPIOPin` is a digital pin. `Pins.RB5` is port B, bit 5.
- `Print` sends a line on the serial port.
- When `Run` ends, the chip sleeps. A real firmware loops forever with `Do … Loop`.

While you type, the IDE checks the program against the chip and the PIC rules. A pin the chip
does not have, a `Variant`, or a `New` in a loop are underlined or reported by the build.

## 4. Run it in the simulator

**In the IDE:** *Run* (F5). **On the command line:**

```sh
tsbneobasic simulate Blink
```

```
Hello from PIC16F18857
done
call stack: at most 4 levels
simulation: the program ended after 4999.5 ms
```

With `--ports` the simulator lists every change of an output port, so you can check the
blinking:

```
     0.443 ms  PORTB = 0x20
   500.344 ms  PORTB = 0x00
  1000.245 ms  PORTB = 0x20
```

## 5. Build the HEX file

**In the IDE:** *Build* (Ctrl+B). **On the command line:** `tsbneobasic build Blink`.

```
note: PIC16F18857: program memory 855 of 32768 words (2%), RAM 55 of 4096 bytes (1%), call stack 4 of 16 levels
built Blink/build/pic16f18857/Blink.hex
```

- `Blink/build/pic16f18857/Blink.hex` is the firmware, with the configuration words included.
- `Blink.lst` next to it lists every instruction with its address.

## 6. Wire it

For a PIC16F18857 (28 pins, DIP):

| Pin | Connect to |
|---|---|
| 20 (VDD) | +5 V, with 100 nF to pin 8 or 19 |
| 8 and 19 (VSS) | GND |
| 1 (MCLR) | 10 kΩ to +5 V, and the programmer's MCLR |
| 26 (RB5) | LED with 330 Ω to GND |
| 17 (RC6) | RX of the USB serial adapter: the serial output |
| 28 (RB7 / ICSPDAT), 27 (RB6 / ICSPCLK) | the programmer's PGD and PGC |

Other chips have other pin numbers: the data sheet's pin diagram shows VDD, VSS, MCLR, ICSPDAT and
ICSPCLK. The serial output pin is in [hardware.md](hardware.md#the-serial-port-print-serial).

## 7. Put it on the chip

With MPLAB IPE:

1. Connect the programmer: MCLR, VDD, VSS, PGD (ICSPDAT) and PGC (ICSPCLK); pin 1 of the
   programmer is MCLR.
2. Start MPLAB IPE and choose the device (`PIC16F18857`), then *Apply*.
3. Choose the tool (PICkit 5, SNAP …) and press *Connect*.
4. Choose the HEX file under *Browse* and press *Program*.

With MPLAB X installed, `tsbneobasic flash Blink --programmer pickit4` does all of this. By hand, `ipecmd`
does the same:

```sh
ipecmd -TPPK4 -P16F18857 -M -F"Blink/build/pic16f18857/Blink.hex"     # PICkit 4
```

`-T` names the programmer (`ipecmd` without arguments lists the codes). A PICkit can also power
the chip (`-W5` for 5 V); a SNAP cannot. More in
[building-and-running.md](building-and-running.md#flashing).

## 8. See the output

Open the USB serial adapter's port at 9600 baud, 8 data bits, no parity, 1 stop bit:

```sh
picocom -b 9600 --imap lfcrlf /dev/ttyUSB0
```

`Print` ends each line with LF; `--imap lfcrlf` shows each line at the left edge. For terminals without such an option set `SerialLineEnd = CRLF` in the project.

## Next steps

- [language.md](language.md): what works without a heap, and how to write programs that fit.
- [examples.md](examples.md): complete programs for buttons, potentiometers, PWM, servos, serial
  commands, I2C, SPI and saved settings.
- [hardware.md](hardware.md): every hardware class in detail, with the pins of your chip.
