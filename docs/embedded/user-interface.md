# User interface on the ESP32

An embedded project gets a display through its settings: a board preset, or its own controller,
resolution and pins. Without these settings the program has no user interface, and nothing for
it is built into the firmware.

Underneath, LVGL (MIT license) draws the controls. The display and touch drivers are Espressif's
`esp_lcd` components (Apache-2.0). Fonts are generated from Noto Sans (SIL Open Font License)
when the firmware is built. All of them are permissive licenses: nothing has to be bought, and
nothing places conditions on your program.

## Board presets

| `EspBoard` | Board |
|---|---|
| `qemu` | QEMU's virtual display, 320×240 (tests without hardware) |
| `esp32-2432s028` | ESP32-2432S028 ("Cheap Yellow Display"): ESP32, ILI9341 2.8" 320×240, XPT2046 touch |
| `lilygo-t-display` | LilyGO T-Display: ESP32, ST7789 1.14" 240×135, no touch |
| `esp32-s3-box-3` | ESP32-S3-BOX-3: ESP32-S3, 2.4" 320×240, GT911 touch |

A preset fills in all the settings below. Any of them can still be set in the project and then
wins, for example `EspDisplayRotation=270` for a board mounted the other way round.

```
Type=Embedded
EspChip=esp32
EspBoard=esp32-2432s028
```

## Your own display

| Setting | Meaning | Default |
|---|---|---|
| `EspDisplay` | controller: `st7789`, `ili9341`, `ili9488`, `st7796`, `gc9a01` (SPI), `rgb` (parallel RGB, ESP32-S3), `qemu`, `none` | none |
| `EspDisplayWidth`, `EspDisplayHeight` | the panel's own resolution (before rotation) | 320 × 240 |
| `EspDisplayRotation` | 0, 90, 180, 270 | 0 |
| `EspDisplayMirrorX`, `EspDisplayMirrorY` | mirror the picture | false |
| `EspDisplayInvert` | invert colors (many ST7789 panels need it) | false |
| `EspDisplayBGR` | blue and red swapped | false |
| `EspDisplayGapX`, `EspDisplayGapY` | offset of the visible area in the controller's memory (small ST7789 panels) | 0 |
| `EspDisplayClockMHz` | SPI clock | 40 |
| `EspDisplaySPIHost` | 1 = SPI2, 2 = SPI3 | 1 |
| `EspDisplayBufferLines` | lines drawn at once (RAM: width × lines × 2 bytes, twice) | 1/8 of the panel |
| `EspPinSCLK`, `EspPinMOSI`, `EspPinMISO`, `EspPinCS`, `EspPinDC`, `EspPinReset` | SPI pins, -1 when not connected | -1 |
| `EspPinBacklight`, `EspBacklightOn` | backlight pin and the level that turns it on | -1, 1 |
| `EspRGBPins`, `EspRGBData`, `EspRGBTiming` | for `rgb`: `de,vsync,hsync,pclk`; the 16 data pins (B0–B4, G0–G5, R0–R4); `pclk_hz,hsync_pulse,hsync_back,hsync_front,vsync_pulse,vsync_back,vsync_front,pclk_negative` | – |

## Touch

| Setting | Meaning | Default |
|---|---|---|
| `EspTouch` | `xpt2046` (SPI, resistive), `ft5x06` / `ft6x36`, `gt911`, `cst816s` (I2C, capacitive), `none` | none |
| `EspTouchSDA`, `EspTouchSCL`, `EspTouchI2CPort` | I2C pins of the capacitive controllers | -1, -1, 0 |
| `EspTouchCS`, `EspTouchSCLK`, `EspTouchMOSI`, `EspTouchMISO`, `EspTouchSPIHost` | XPT2046: its own pins, or the display's bus | the display's |
| `EspTouchInt`, `EspTouchReset` | interrupt and reset pins | -1 |
| `EspTouchSwapXY`, `EspTouchMirrorX`, `EspTouchMirrorY` | match the touch to the picture | false |

## Fonts and theme

| Setting | Meaning | Default |
|---|---|---|
| `EspFontSizes` | sizes in pixels, each regular and bold | `14,20,28` |
| `EspFontDefault` | the size of controls without `SetFont` | 20 (14 on small displays) |
| `Appearance` | `Light` or `Dark` (also in the IDE: the App's properties); `System` is light, a board has no system setting. `App.Appearance` switches the display while the program runs, see [appearance](../framework/appearance.md) | light |
| `EspTheme` | older name: `light` or `dark`, used when `Appearance` is missing | light |
| `EspThemeColor`, `EspThemeSecondaryColor` | accent colors as `&hRRGGBB` / `#RRGGBB` | blue, orange |

Each font holds ASCII, Latin-1, Latin Extended-A and the common punctuation, including €, „“
and –. `SetFont` picks the nearest size the project has. Each size takes flash, roughly
10–60 KB depending on the size.

## Controls

All controls are created in code with their parent: `Nil` for the current screen, or a screen,
container or tab page.

```vb
Dim title As New EmbeddedLabel(Nil, "Gewächshaus")
title.SetFont(28, True)
title.Align(EmbeddedControl.AlignTopMiddle, 0, 8)

Dim pump As New EmbeddedSwitch(Nil)
pump.SetBounds(20, 60, 60, 30)
AddHandler pump.ValueChanged, AddressOf PumpChanged

Dim level As New EmbeddedProgressBar(Nil)
level.SetBounds(20, 110, 280, 16)
level.Value = 70
```

| Class | Members (besides those of `EmbeddedControl`) |
|---|---|
| `EmbeddedLabel` | `Text` |
| `EmbeddedButton` | `Caption`; events `Pressed`, `LongPressed` |
| `EmbeddedSwitch`, `EmbeddedCheckBox` | `Value As Boolean` (check box: `Caption`); event `ValueChanged` |
| `EmbeddedSlider`, `EmbeddedProgressBar`, `EmbeddedArc` | `Value`, `Minimum`, `Maximum`; event `ValueChanged` |
| `EmbeddedTextField`, `EmbeddedTextArea` | `Text`, `Hint`, `Password`; events `TextChanged` (typing, and code setting `Text`; not for the text given to the constructor), `Submitted`; touching the field opens the on-screen keyboard |
| `EmbeddedDropdown`, `EmbeddedRoller` | `AddRow`, `RemoveAllRows`, `SelectedIndex`, `SelectedText`; event `ValueChanged` |
| `EmbeddedList` | `AddRow`, `RemoveAllRows`; event `RowSelected(index)` |
| `EmbeddedChart` | `AddValue(v)`, `Minimum`, `Maximum`, `PointCount`: a line that scrolls |
| `EmbeddedImage` | `LoadPNG(data As String)`, `LoadPNG(f As FolderItem)` |
| `EmbeddedLED` | `Value As Boolean` |
| `EmbeddedSpinner` | turns while something is busy |
| `EmbeddedContainer` | groups controls (background, border) |
| `EmbeddedTabView` | `AddTab(title) As EmbeddedContainer`, `SelectedTab`; event `ValueChanged` |
| `EmbeddedMessageBox` | `New EmbeddedMessageBox(title, message, "Ja,Nein", closeButton)`; event `ButtonPressed(index)` |

`EmbeddedControl`, the base of all controls, has:

- **Position:** `Left`, `Top`, `Width`, `Height` (-1 = as large as the content), `SetBounds`,
  and `Align(where, dx, dy)` relative to the parent, with `AlignCenter`, `AlignTopLeft`,
  `AlignTopMiddle`, `AlignTopRight`, `AlignBottomLeft`, `AlignBottomMiddle`,
  `AlignBottomRight`, `AlignLeftMiddle`, `AlignRightMiddle`. An aligned control keeps its
  place when its content changes size. Reading `Left`, `Top`, `Width` and `Height` gives the
  place and size as laid out: after `Align` where the control is, with -1 the size its content
  needs.
- **State:** `Visible`, `Enabled`, `Close()`.
- **Look:** `BackgroundColor`, `TextColor`, `BorderColor`, `AccentColor` (the indicator of
  sliders, bars, arcs, switches and the chart line), `CornerRadius`, `BorderWidth`, `Padding`,
  `TextAlignment` (0 left, 1 center, 2 right), and `SetFont(size, bold)`.
- **Events:** `Pressed` and `LongPressed`.

`EmbeddedSymbol` has LVGL's built-in symbols for captions: `OK`, `Close`, `Home`, `Settings`,
`Power`, `WiFi`, `Bluetooth`, `BatteryFull`, `BatteryEmpty`, `Play`, `Pause`, `Stop`, `Left`,
`Right`, `Up`, `Down`, `Plus`, `Minus`, `Refresh`, `Warning`, `Bell`, `Edit`, `Trash`, `Save`,
`GPS`. For example: `New EmbeddedButton(Nil, EmbeddedSymbol.Save + " Speichern")`.

`EmbeddedDisplay.Width` and `EmbeddedDisplay.Height` give the size after rotation.

## Screens

An `EmbeddedScreen` is a page. Controls created with it as parent appear when the screen is
shown:

```vb
Settings = New EmbeddedScreen
Dim back As New EmbeddedButton(Settings, EmbeddedSymbol.Left + " Zurück")
...
Settings.Show(EmbeddedScreen.AnimationMoveLeft)
```

The animations are `AnimationNone`, `AnimationMoveLeft`, `AnimationMoveRight` and
`AnimationFade`. The screen that exists from the start is `EmbeddedScreen.Main`, so
`EmbeddedScreen.Main.Show(EmbeddedScreen.AnimationMoveRight)` goes back to it. Controls with
the parent `Nil` go to the screen shown at that moment.

## Events and timing

The display is drawn and touch is read every 10 ms on the program's own task. Control events
arrive there too, like events on the desktop, so a control can be changed from any event
handler without locking. Long work in an event handler blocks the display. Use a `Timer` to
split such work into steps, or move it to a `Thread` and pass the results back to the display
through a timer.

A program with a display keeps running after `Run` until `Quit`.

## Without hardware

`EspBoard=qemu` runs the program in QEMU with a virtual 320×240 display (`tsbneobasic flash
--qemu`, ESP32-S3). QEMU has no touch, so controls can only be operated in code there.
