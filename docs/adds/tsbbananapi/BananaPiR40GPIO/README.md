# BananaPiR40GPIO

GPIO- und Pin-Multiplexer-Zugriff für den Allwinner R40 (Banana Pi M2 Ultra / M2 Berry) über
`/dev/mem`, in tsbNeoBasic. Portierung von `banane-spi-setter` (`bpi_gpio_ctrl` und
`pin_multiplexer_lib`, Rust).

## Einbinden

Den ganzen Ordner `BananaPiR40GPIO/` in den Projektordner eines anderen tsbNeoBasic-Projekts
kopieren. Alle `.tsbnb`-Dateien in Unterordnern gehören automatisch zum Projekt.

- `R40Pins.tsbnb` – Modul: Pinnummern, Pinnamen, Funktionstabellen, RPi-BCM-Umrechnung
- `R40Gpio.tsbnb` – Klasse: Registerzugriff (Modus, Funktion, Pegel)

Das Programm muss als root laufen (oder mit `CAP_SYS_RAWIO`) und für `linux-armhf` gebaut werden.

## Beispiele

```basic
// SPI0 auf PC0 … PC2 legen (wie pin_multiplexer_cli set --pc0 SPI0_MOSI …)
Dim gpio As New R40Gpio
gpio.SetFunction(R40Pins.PinNumber("PC0"), "SPI0_MOSI")
gpio.SetFunction(R40Pins.PinNumber("PC1"), "SPI0_MISO")
gpio.SetFunction(R40Pins.PinNumber("PC2"), "SPI0_CLK")

// Pin über Raspberry-Pi-BCM-Nummer schalten (wie set_gpio.py)
Dim pin As Integer = R40Pins.RpiBcmToBananaPin(22)
gpio.SetPinMode(pin, R40Pins.ModeOutput)
gpio.SetLevel(pin, R40Pins.LevelHigh)
gpio.Close
```

| Original (Rust / C-ABI) | tsbNeoBasic |
|---|---|
| `mmap_new()` | `New R40Gpio` |
| `set_pin_mode(mem, pin, mode)` | `gpio.SetPinMode(pin, mode)` |
| `set_level(mem, pin, level)` | `gpio.SetLevel(pin, level)` |
| `rpi_bcm_to_banana_bcm_number(n)` | `R40Pins.RpiBcmToBananaPin(n)` |
| `Multiplexer` + `cfgN.modify(PCx::SPI0_MOSI)` | `gpio.SetFunction(pin, "SPI0_MOSI")` |
| – | `PinMode`, `FunctionName`, `Level` (lesen), `R40Pins.FunctionNames` |

Fehler: `IOException` (öffnen/mappen), `InvalidArgumentException` (unbekannte Funktion, Modus/Pegel
außerhalb des Bereichs, nicht unterstützte BCM-Nummer), `OutOfBoundsException` (Pinnummer),
`NilObjectException` (nach `Close`).
