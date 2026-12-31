# Getting started with an AVR chip

This page takes you from an empty folder to a program running on an Arduino Uno (ATmega328P).
The steps are the same for every other AVR chip; only the chip name, the clock and the way of
flashing change.

## What you need

- tsbNeoBasic. It contains everything for building and simulating.
- To put the program on a chip:
  - only for programmers with a USB driver of their own (USBasp, AVRISP mkII …) **avrdude**: Linux package `avrdude`; Windows and macOS from the avrdude project.
  - **A board or a programmer:** an Arduino board with its bootloader needs only a USB cable. A
    bare chip needs an ISP programmer (USBasp, AVRISP mkII, an Arduino as ISP) or, for the newer
    chips, a UPDI adapter (a USB serial adapter with a resistor).
- To see what the program prints: a serial terminal. In the Arduino IDE that is the *Serial
  Monitor*; also `screen`, `picocom`, `minicom` or PuTTY.

## 1. Create the project

**In the IDE:** *File → New project → AVR project (ATmega, ATtiny)*. Give it a name, for example
`Blink`, and choose the folder. The project starts for the ATmega328P with a ready program.

**On the command line:**

```sh
tsbneobasic new Blink --kind avr
```

Both ways create a folder with two files:

```
Blink/
  Blink.tsbnbproj     the project: kind, chip and settings
  App.tsbnb           the program
```

`Blink.tsbnbproj` is a text file:

```
tsbNeoBasic project 2
Type = Embedded
MCU = ATmega328P
```

Every further class or module of your program goes into its own `.tsbnb` file in this folder. In
the IDE: the **+** button above the project tree (*Add item*).

## 2. Choose the chip and the clock

The clock must be right, or the baud rate of the serial port, `Delay` and PWM are wrong.

| Your hardware | `MCU` | `ClockHz` |
|---|---|---|
| Arduino Uno, Nano, Pro Mini 5 V | `ATmega328P` | `16000000` |
| Arduino Pro Mini 3.3 V | `ATmega328P` | `8000000` |
| Arduino Mega 2560 | `ATmega2560` | `16000000` |
| Arduino Leonardo, Micro | `ATmega32U4` | `16000000` |
| Arduino Nano Every | `ATmega4809` | `16000000` |
| a new ATmega or ATtiny from the factory (internal oscillator, CKDIV8 fuse set) | the chip | leave it out: 1 MHz |
| a new tinyAVR, megaAVR 0, AVR Dx/Ex | the chip | leave it out, or any value the chip's oscillator can make |

**In the IDE:** open *Project → Build settings …*, then go to
*Microcontroller*: choose *8-bit chip*, type part of the chip's name into the search field and
pick it. Set the clock in the same place.

**In the project file:**

```
MCU = ATmega328P
ClockHz = 16000000
```

All settings are listed in [building-and-running.md](building-and-running.md#project-settings).

## 3. Write the program

`App.tsbnb` holds the application class. Its event `Run` is the program:

```vb
Class App Inherits EmbeddedApplication
  Handles Function Run(args() As String) As Integer
    Print "Hello from " + EmbeddedSystem.ChipModel
    Dim led As New GPIOPin(Pins.PB5, GPIOPin.ModeOutput)   ' D13 of the Uno: the board's LED
    For i As Integer = 1 To 10
      led.Toggle
      EmbeddedSystem.Delay(500)
    Next
    Print "done"
  End Function
End Class
```

- `GPIOPin` is a digital pin. `Pins.PB5` is its number: port B, bit 5.
- `EmbeddedSystem.Delay(500)` waits 500 ms.
- `Print` sends a line on the serial port; on an Arduino that is the USB connection.
- When `Run` ends, the chip stops: interrupts off, sleep. A real firmware loops forever with
  `Do … Loop`.

While you type, the IDE checks the program against the chip. A pin the chip does not have, or a
class that does not exist on 8-bit chips, is underlined at once.

## 4. Run it in the simulator

**In the IDE:** *Run* (F5). The program is built and runs in the built-in simulator at the speed
of the real chip. The output panel shows what it prints. *Stop* ends it.

**On the command line:**

```sh
tsbneobasic simulate Blink
```

```
Hello from ATmega328P
done
stack: at most 85 bytes
simulation: the program ended after 5001.2 ms
```

`--ports` lists every change of the output pins with the time, which lets you check the
blinking:

```sh
tsbneobasic simulate Blink --ports --ms 2000
```

## 5. Build the HEX file

**In the IDE:** *Build* (Ctrl+B). **On the command line:** `tsbneobasic build Blink`.

```
note: ATmega328P: flash 4490 of 32768 bytes (13%), RAM 13 of 2048 bytes (0%)
built Blink/build/atmega328p/Blink.hex
```

The HEX file is `Blink/build/atmega328p/Blink.hex`. The flash and RAM figures tell you how full
the chip is. A program that does not fit is not built: the build says by how much it is too big.

## 6. Put it on the chip

Connect the Uno by USB and find its port: Linux `/dev/ttyACM0` or `/dev/ttyUSB0` (`ls /dev/tty*`
before and after plugging in), Windows `COM3` and so on (Device Manager), macOS
`/dev/cu.usbmodem…`. Then:

```sh
tsbneobasic flash Blink --port /dev/ttyACM0
```

The Arduino bootloader stays on the chip; you can flash again as often as you like. Commands for
other boards, ISP programmers and UPDI are in
[building-and-running.md](building-and-running.md#flashing).

On Linux, add your user to the group that owns the port (`dialout` on most systems,
`uucp` on Arch) if the port cannot be opened; log out and in again afterwards.

## 7. See the output

Open the port in a serial terminal at the project's baud rate (9600 unless you set `Baud`), with
8 data bits, no parity and 1 stop bit:

```sh
screen /dev/ttyACM0 9600          # end with Ctrl+A, then K
picocom -b 9600 /dev/ttyACM0      # end with Ctrl+A, then Ctrl+X
```

An Arduino Uno or Nano restarts when the port is opened, so you see the program from its start.
`Print` ends each line with LF only; if lines start further and further to the right, tell the
terminal to add CR (`picocom … --imap lfcrlf`). To type lines for `Input`, the terminal must send
LF at the end: see [hardware.md](hardware.md#the-serial-port-print-input-serial).

On the Leonardo, Micro and Nano Every, the USB connection is not the serial port that `Print`
uses. Connect a USB serial adapter to the board's TX pin, as described in
[hardware.md](hardware.md#which-pin-does-what).

## Next steps

- [examples.md](examples.md): complete programs for buttons, potentiometers, PWM, servos, serial
  commands, I2C, SPI and saved settings.
- [hardware.md](hardware.md): every hardware class in detail, and which pins of your chip do what.
- [language.md](language.md): what the language offers on the chip, and what it does not.
