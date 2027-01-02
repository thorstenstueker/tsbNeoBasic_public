# BananaPiR40GPIO

GPIO and pin multiplexer access for the Allwinner R40 (Banana Pi M2 Ultra / M2 Berry) via
`/dev/mem`, in tsbNeoBasic. Port of `banane-spi-setter` (`bpi_gpio_ctrl` and
`pin_multiplexer_lib`, Rust).

## Adding it to a project

Copy the whole folder `BananaPiR40GPIO/` into the project folder of another tsbNeoBasic project.
All `.tsbnb` files in subfolders belong to the project automatically.

- `R40Pins.tsbnb` – module: pin numbers, pin names, function tables, RPi BCM conversion
- `R40Gpio.tsbnb` – class: register access (mode, function, level)

The program must run as root (or with `CAP_SYS_RAWIO`) and be built for `linux-armhf`.

## Examples

```basic
// Put SPI0 on PC0 … PC2 (like pin_multiplexer_cli set --pc0 SPI0_MOSI …)
Dim gpio As New R40Gpio
gpio.SetFunction(R40Pins.PinNumber("PC0"), "SPI0_MOSI")
gpio.SetFunction(R40Pins.PinNumber("PC1"), "SPI0_MISO")
gpio.SetFunction(R40Pins.PinNumber("PC2"), "SPI0_CLK")

// Switch a pin via the Raspberry Pi BCM number (like set_gpio.py)
Dim pin As Integer = R40Pins.RpiBcmToBananaPin(22)
gpio.SetPinMode(pin, R40Pins.ModeOutput)
gpio.SetLevel(pin, R40Pins.LevelHigh)
gpio.Close
```

| Original (Rust / C ABI) | tsbNeoBasic |
|---|---|
| `mmap_new()` | `New R40Gpio` |
| `set_pin_mode(mem, pin, mode)` | `gpio.SetPinMode(pin, mode)` |
| `set_level(mem, pin, level)` | `gpio.SetLevel(pin, level)` |
| `rpi_bcm_to_banana_bcm_number(n)` | `R40Pins.RpiBcmToBananaPin(n)` |
| `Multiplexer` + `cfgN.modify(PCx::SPI0_MOSI)` | `gpio.SetFunction(pin, "SPI0_MOSI")` |
| – | `PinMode`, `FunctionName`, `Level` (read), `R40Pins.FunctionNames` |

Errors: `IOException` (open/map), `InvalidArgumentException` (unknown function, mode/level
out of range, unsupported BCM number), `OutOfBoundsException` (pin number),
`NilObjectException` (after `Close`).
