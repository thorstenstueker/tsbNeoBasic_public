# tsbGauges

Modern gauges for tsbNeoBasic programs: **round** (270° or freely selectable),
**half round** (180°), **vertical** and **horizontal**, each in the style **modern** or
**classic**, light or dark. Pure tsbNeoBasic source code, no shared library, no
JavaScript. As with tsbPostgres, the files are simply put into the project and compiled firmly into the
program.

![Overview light](docs/img/uebersicht.png)

| Package | Content | Project type |
|---|---|---|
| `tsbGauges_Desktop` | `TsbGauge.tsbnb` + `TsbGaugeView.tsbnb` (Canvas) | Desktop (console too: only `TsbGauge`, PNG) |
| `tsbGauges_Web` | `TsbGauge.tsbnb` + `TsbWebGaugeView.tsbnb` (WebImageView) | Web |
| `tsbGauges_Mobile` | `TsbGauge.tsbnb` + `TsbMobileGaugeView.tsbnb` (MobileCanvas) | Mobile (Android, iOS) |

`TsbGauge` is the same file in all three packages: it draws onto any `Graphics`. The views
are only thin wrappers (control, size, mouse/finger).

Version 27.0.1 (since 2026-12-31, previously 27.0.0), tested with tsbNeoBasic 27.0.0 and 27.1.1 on Linux x64 (desktop, web,
console) and Android x86_64 in the emulator (mobile). See ROADMAP.md.

---

## 1. Including

1. Unpack the zip of the matching package from `dist/` **in the project folder** (next to the
   `.tsbnbproj`). This creates, for example, the folder `tsbGauges_Desktop/`.
2. Build. tsbNeoBasic automatically takes in every `.tsbnb` below the project folder.

```text
MeinProjekt/
  MeinProjekt.tsbnbproj
  App.tsbnb
  MainWindow.tsbnb
  tsbGauges_Desktop/      ← from tsbGauges_Desktop-27.0.1.zip
    TsbGauge.tsbnb
    TsbGaugeView.tsbnb
```

Put only **one** package per project (otherwise `TsbGauge` exists twice). New version: delete the folder,
unpack the new zip.

## 2. Quick start

### Desktop

```basic
' in the layout of the window
Control Tacho As TsbGaugeView
  Frame = 20, 20, 300, 300
End Control

Handles Sub Opening()
  Var g As TsbGauge = Tacho.Gauge
  g.Kind = TsbGauge.KindRound
  g.Style = TsbGauge.StyleModern
  g.SetRange(0, 220, 20)
  g.Title = "Geschwindigkeit"
  g.Unit = "km/h"
  g.ValueFormat = "0"
  g.AddZone(180, 220, TsbGauge.ZoneRed)
  Tacho.Value = 128          ' sets the value and redraws
End Sub
```

### Web

```basic
Control Druck As TsbWebGaugeView
  Frame = 20, 20, 300, 300
  Visible = True
End Control

Handles Sub Open()
  Druck.Gauge.Kind = TsbGauge.KindRound
  Druck.Gauge.Style = TsbGauge.StyleClassic
  Druck.Gauge.SetRange(0, 10, 1)
  Druck.Gauge.SetTrafficLight(6, 8)   ' green / yellow from 6 / red from 8
  Druck.Value = 6.42                  ' draws on the server, sends the picture
End Sub
```

### Mobile

```basic
Control Tank As TsbMobileGaugeView
  Frame = 0, 0, 120, 260
End Control

Handles Sub Opening()
  Tank.Gauge.Kind = TsbGauge.KindVertical
  Tank.Gauge.SetRange(0, 1000, 200)
  Tank.Gauge.Unit = "Liter"
  Tank.Editable = True               ' set the value with a finger
  Tank.Value = 640
End Sub
```

### Without a window (console, server): PNG

```basic
Var g As New TsbGauge
g.Kind = TsbGauge.KindHalf
g.SetRange(0, 120, 20)
g.Value = 68.5
g.SaveAsPNG(SpecialFolder.Desktop.Child("vorlauf.png"), 400, 280)
```

## 3. Kinds and styles

| `Kind` | Shape | `Style` modern | `Style` classic |
|---|---|---|---|
| `KindRound` | round, `StartAngle` −135°, `SweepAngle` 270° (freely adjustable) | ![](docs/img/rund-modern.png) | ![](docs/img/rund-klassisch.png) |
| `KindHalf` | half round 180° | ![](docs/img/halb-modern.png) | ![](docs/img/halb-klassisch.png) |
| `KindVertical` | vertical scale | ![](docs/img/vertikal-modern.png) | ![](docs/img/vertikal-klassisch.png) |
| `KindHorizontal` | horizontal scale | ![](docs/img/horizontal-modern.png) | ![](docs/img/horizontal-klassisch.png) |

Further examples: tachometer with 240° and drag pointers (`rund-drehzahl.png`), ring without
needle (`rund-ring.png`), center-zero instrument −50 … +50 (`halb-mitte-null.png`). Every picture also
exists in dark (`…-dark.png`), see docs/img/.

**Pointers** (`Pointer`): `PointerNeedle` (needle or triangle at the scale), `PointerMarker`
(short mark on the scale or line across the bar), `PointerNone` (only the colored band).

## 4. Screenshots of the example programs

| Desktop (GTK, Linux) | Web (Chrome) | Mobile (Android) |
|---|---|---|
| ![](docs/img/desktop-hell.png) | ![](docs/img/web-hell.png) | ![](docs/img/mobile-hell.png) |
| ![](docs/img/desktop-dunkel.png) | ![](docs/img/web-dunkel.png) | ![](docs/img/mobile-dunkel.png) |

## 5. Reference `TsbGauge`

### Scale and value

| Member | Meaning | Default |
|---|---|---|
| `Kind` | `KindRound`, `KindHalf`, `KindVertical`, `KindHorizontal` | `KindRound` |
| `Style` | `StyleModern`, `StyleClassic` | `StyleModern` |
| `Pointer` | `PointerNeedle`, `PointerMarker`, `PointerNone` | `PointerNeedle` |
| `Value` | displayed value; outside the scale the pointer stops at the end, the text shows the real value | 0 |
| `Minimum`, `Maximum`, `SetRange(lo, hi, step)` | scale (`Maximum < Minimum` reverses the direction) | 0, 100 |
| `MajorStep` | distance of the labelled ticks (0: automatic) | 0 |
| `MinorTicks` | small ticks between two labelled ones | 4 |
| `Origin` | the value band starts here (limited to the scale): 0 gives a center-zero instrument at −50 … 50 | 0 |
| `StartAngle`, `SweepAngle` | `KindRound` only: angle of `Minimum` (0° = 12 o'clock, clockwise) and swept angle | −135, 270 |

### Texts

| Member | Meaning | Default |
|---|---|---|
| `Title`, `Unit` | label and unit | empty |
| `ValueFormat`, `LabelFormat` | format (as `Format`) of value and scale | `#,##0.0`, `#,##0.##` |
| `DecimalSeparator`, `ThousandsSeparator` | German `,` and `.`; English `.` and `,` | `,`, `.` |
| `ValueText` | show instead of the value (e.g. `"AUS"`) | empty |
| `FontName`, `FontScale` | font and size factor (the size otherwise follows the instrument size) | `System`, 1 |
| `FormattedValue` | the value as it is displayed | |

### Display

| Member | Meaning | Default |
|---|---|---|
| `ShowValue`, `ShowScale`, `ShowLabels` | value, ticks, numbers | True |
| `ShowValueBand` | colored band from `Origin` to the value | True |
| `ShowTarget`, `Target` | target value mark | False |
| `ShowPeaks`, `PeakLow`, `PeakHigh`, `ResetPeaks` | drag pointers for the smallest/largest value | False |
| `UseZoneColor` | band and value take the color of the zone in which the value lies | True |
| `Padding` | free margin in pixels | 8 |

### Zones and colors

| Member | Meaning |
|---|---|
| `AddZone(von, bis, farbe)`, `ClearZones`, `ZoneCount` | colored ranges of the scale |
| `SetTrafficLight(warn, alarm)` | green/yellow/red; with `warn > alarm` reversed (low is bad, e.g. tank) |
| `ZoneGreen`, `ZoneYellow`, `ZoneRed` | the default colors (Shared) |
| `ApplyTheme(dunkel)` | sets all colors to light or dark; change individual colors afterwards |
| `BackgroundColor`, `FillBackground` | background; `False`: transparent |
| `FaceColor`, `BezelColor`, `BezelHighlight` | dial and bezel (classic) |
| `TrackColor`, `AccentColor` | track and value band |
| `NeedleColor`, `HubColor`, `TickColor` | pointer, hub, ticks |
| `TextColor`, `SubtleTextColor`, `TargetColor`, `PeakColor` | texts and marks |
| `ColorAt(v)` | color of the band at value v |

### Output

| Member | Meaning |
|---|---|
| `Draw(g, w, h)` | draws into `g` from (0, 0) with the size w × h |
| `ToPicture(w, h)`, `SaveAsPNG(datei, w, h)` | picture or PNG file |
| `ValueAt(x, y)` | scale value at a point of the last drawing (mouse, finger) |
| `Contains(x, y)` | does the point lie on the instrument? |

## 6. Reference of the views

| Member | `TsbGaugeView` (Desktop) | `TsbWebGaugeView` (Web) | `TsbMobileGaugeView` (Mobile) |
|---|---|---|---|
| `Gauge` | the instrument | the instrument | the instrument |
| `Value` | sets the value and redraws | sets the value, sends a new picture | sets the value and redraws |
| `Editable`, `EditStep` | click/drag sets the value | click sets the value | finger sets the value |
| Event `ValueChanged(newValue)` | yes | yes | yes |
| `FollowSystemAppearance` | light/dark with the system | – | light/dark with the app |
| `Invalidate` | redraw after changes to `Gauge` | redraw and send | redraw |
| otherwise | `ToPicture`, `SaveAsPNG` | `PixelScale` (default 2 = sharp on HiDPI), `SetSize`, `ToWebFile`, `SaveAsPNG`, event `Open` | `ToPicture` |

Important: after changing `Gauge` directly (e.g. `Gauge.Title = …`), call `Invalidate`;
`View.Value = …` redraws by itself. `FollowSystemAppearance` calls `ApplyTheme` and thereby
replaces colors you have set yourself.

**Web:** the picture is drawn on the server. The browser does not tell the server when it stretches a
control; therefore set the size in code (`SetSize`). For fast live values use
`PixelScale = 1` (smaller pictures).

## 7. Structure of the repository

| Folder/file | Content |
|---|---|
| `Source/Core/TsbGauge.tsbnb` | the drawing core (development happens here) |
| `Source/Desktop/`, `Source/Web/`, `Source/Mobile/` | the views |
| `Examples/Console/00_Galerie` | writes all pictures into `docs/img/` |
| `Examples/Desktop/01_Dashboard`, `Examples/Web/01_Dashboard`, `Examples/Mobile/01_Dashboard` | dashboard with all kinds |
| `Examples/Shared/GaugeDemos.tsbnb` | the example instruments (only for the examples) |
| `tools/sync.sh` | copies `Source/` into all examples |
| `tools/build-all.sh` | builds all examples |
| `tools/screenshots.sh` | creates all pictures and screenshots (gallery, desktop, web, mobile) |
| `tools/package.sh` | builds `dist/tsbGauges_{Desktop,Web,Mobile}-<version>.zip` and `SHA256SUMS` |
| `docs/img/` | pictures and screenshots |
| `docs/galerie/index.html` | gallery page of all screenshots (opens the pictures from `docs/img/` via `img/`) |
| `ROADMAP.md` | state, decisions, limits, open points |
