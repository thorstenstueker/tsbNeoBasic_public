# tsbGauges

Moderne Zeigerinstrumente für tsbNeoBasic-Programme: **rund** (270° oder frei wählbar),
**halbrund** (180°), **vertikal** und **horizontal**, jeweils im Stil **modern** oder
**klassisch**, hell oder dunkel. Reiner tsbNeoBasic-Quelltext, keine Shared Library, kein
JavaScript. Die Dateien werden wie bei tsbPostgres einfach in das Projekt gelegt und fest in das
Programm übersetzt.

![Übersicht hell](docs/img/uebersicht.png)

| Paket | Inhalt | Projektart |
|---|---|---|
| `tsbGauges_Desktop` | `TsbGauge.tsbnb` + `TsbGaugeView.tsbnb` (Canvas) | Desktop (auch Konsole: nur `TsbGauge`, PNG) |
| `tsbGauges_Web` | `TsbGauge.tsbnb` + `TsbWebGaugeView.tsbnb` (WebImageView) | Web |
| `tsbGauges_Mobile` | `TsbGauge.tsbnb` + `TsbMobileGaugeView.tsbnb` (MobileCanvas) | Mobile (Android, iOS) |

`TsbGauge` ist in allen drei Paketen dieselbe Datei: Sie zeichnet auf jedes `Graphics`. Die Views
sind nur dünne Hüllen (Steuerelement, Größe, Maus/Finger).

Version 27.0.1 (seit 2026-12-31, vorher 27.0.0), geprüft mit tsbNeoBasic 27.0.0 und 27.1.1 unter Linux x64 (Desktop, Web,
Konsole) und Android x86_64 im Emulator (Mobile). Siehe ROADMAP.md.

---

## 1. Einbinden

1. Die Zip des passenden Pakets aus `dist/` **im Projektordner** entpacken (neben der
   `.tsbnbproj`). Es entsteht z. B. der Ordner `tsbGauges_Desktop/`.
2. Bauen. tsbNeoBasic nimmt jede `.tsbnb` unterhalb des Projektordners automatisch auf.

```text
MeinProjekt/
  MeinProjekt.tsbnbproj
  App.tsbnb
  MainWindow.tsbnb
  tsbGauges_Desktop/      ← aus tsbGauges_Desktop-27.0.1.zip
    TsbGauge.tsbnb
    TsbGaugeView.tsbnb
```

Nur **ein** Paket pro Projekt einlegen (sonst gibt es `TsbGauge` doppelt). Neue Version: Ordner
löschen, neue Zip entpacken.

## 2. Schnellstart

### Desktop

```basic
' im Layout des Fensters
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
  Tacho.Value = 128          ' setzt den Wert und zeichnet neu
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
  Druck.Gauge.SetTrafficLight(6, 8)   ' grün / gelb ab 6 / rot ab 8
  Druck.Value = 6.42                  ' zeichnet auf dem Server, schickt das Bild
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
  Tank.Editable = True               ' Wert mit dem Finger einstellen
  Tank.Value = 640
End Sub
```

### Ohne Fenster (Konsole, Server): PNG

```basic
Var g As New TsbGauge
g.Kind = TsbGauge.KindHalf
g.SetRange(0, 120, 20)
g.Value = 68.5
g.SaveAsPNG(SpecialFolder.Desktop.Child("vorlauf.png"), 400, 280)
```

## 3. Arten und Stile

| `Kind` | Form | `Style` modern | `Style` klassisch |
|---|---|---|---|
| `KindRound` | rund, `StartAngle` −135°, `SweepAngle` 270° (frei einstellbar) | ![](docs/img/rund-modern.png) | ![](docs/img/rund-klassisch.png) |
| `KindHalf` | halbrund 180° | ![](docs/img/halb-modern.png) | ![](docs/img/halb-klassisch.png) |
| `KindVertical` | senkrechte Skala | ![](docs/img/vertikal-modern.png) | ![](docs/img/vertikal-klassisch.png) |
| `KindHorizontal` | waagerechte Skala | ![](docs/img/horizontal-modern.png) | ![](docs/img/horizontal-klassisch.png) |

Weitere Beispiele: Drehzahlmesser mit 240° und Schleppzeigern (`rund-drehzahl.png`), Ring ohne
Nadel (`rund-ring.png`), Mitte-Null-Instrument −50 … +50 (`halb-mitte-null.png`). Jedes Bild gibt
es auch dunkel (`…-dark.png`), siehe docs/img/.

**Zeiger** (`Pointer`): `PointerNeedle` (Nadel bzw. Dreieck an der Skala), `PointerMarker`
(kurze Marke auf der Skala bzw. Strich über den Balken), `PointerNone` (nur das farbige Band).

## 4. Screenshots der Beispielprogramme

| Desktop (GTK, Linux) | Web (Chrome) | Mobile (Android) |
|---|---|---|
| ![](docs/img/desktop-hell.png) | ![](docs/img/web-hell.png) | ![](docs/img/mobile-hell.png) |
| ![](docs/img/desktop-dunkel.png) | ![](docs/img/web-dunkel.png) | ![](docs/img/mobile-dunkel.png) |

## 5. Referenz `TsbGauge`

### Skala und Wert

| Member | Bedeutung | Vorgabe |
|---|---|---|
| `Kind` | `KindRound`, `KindHalf`, `KindVertical`, `KindHorizontal` | `KindRound` |
| `Style` | `StyleModern`, `StyleClassic` | `StyleModern` |
| `Pointer` | `PointerNeedle`, `PointerMarker`, `PointerNone` | `PointerNeedle` |
| `Value` | angezeigter Wert; außerhalb der Skala bleibt der Zeiger am Ende stehen, der Text zeigt den echten Wert | 0 |
| `Minimum`, `Maximum`, `SetRange(lo, hi, step)` | Skala (`Maximum < Minimum` dreht die Richtung um) | 0, 100 |
| `MajorStep` | Abstand der beschrifteten Striche (0: automatisch) | 0 |
| `MinorTicks` | kleine Striche zwischen zwei beschrifteten | 4 |
| `Origin` | hier beginnt das Wertband (auf die Skala begrenzt): 0 ergibt bei −50 … 50 ein Mitte-Null-Instrument | 0 |
| `StartAngle`, `SweepAngle` | nur `KindRound`: Winkel von `Minimum` (0° = 12 Uhr, im Uhrzeigersinn) und überstrichener Winkel | −135, 270 |

### Texte

| Member | Bedeutung | Vorgabe |
|---|---|---|
| `Title`, `Unit` | Beschriftung und Einheit | leer |
| `ValueFormat`, `LabelFormat` | Format (wie `Format`) von Wert und Skala | `#,##0.0`, `#,##0.##` |
| `DecimalSeparator`, `ThousandsSeparator` | deutsch `,` und `.`; englisch `.` und `,` | `,`, `.` |
| `ValueText` | statt des Werts anzeigen (z. B. `"AUS"`) | leer |
| `FontName`, `FontScale` | Schrift und Größenfaktor (die Größe folgt sonst der Instrumentgröße) | `System`, 1 |
| `FormattedValue` | der Wert, wie er angezeigt wird | |

### Anzeige

| Member | Bedeutung | Vorgabe |
|---|---|---|
| `ShowValue`, `ShowScale`, `ShowLabels` | Wert, Striche, Zahlen | True |
| `ShowValueBand` | farbiges Band von `Origin` bis zum Wert | True |
| `ShowTarget`, `Target` | Sollwert-Marke | False |
| `ShowPeaks`, `PeakLow`, `PeakHigh`, `ResetPeaks` | Schleppzeiger für kleinsten/größten Wert | False |
| `UseZoneColor` | Band und Wert nehmen die Farbe der Zone, in der der Wert liegt | True |
| `Padding` | freier Rand in Pixeln | 8 |

### Zonen und Farben

| Member | Bedeutung |
|---|---|
| `AddZone(von, bis, farbe)`, `ClearZones`, `ZoneCount` | farbige Bereiche der Skala |
| `SetTrafficLight(warn, alarm)` | grün/gelb/rot; mit `warn > alarm` umgekehrt (niedrig ist schlecht, z. B. Tank) |
| `ZoneGreen`, `ZoneYellow`, `ZoneRed` | die Standardfarben (Shared) |
| `ApplyTheme(dunkel)` | setzt alle Farben hell oder dunkel; danach einzelne Farben ändern |
| `BackgroundColor`, `FillBackground` | Hintergrund; `False`: transparent |
| `FaceColor`, `BezelColor`, `BezelHighlight` | Zifferblatt und Rand (klassisch) |
| `TrackColor`, `AccentColor` | Spur und Wertband |
| `NeedleColor`, `HubColor`, `TickColor` | Zeiger, Nabe, Striche |
| `TextColor`, `SubtleTextColor`, `TargetColor`, `PeakColor` | Texte und Marken |
| `ColorAt(v)` | Farbe des Bands beim Wert v |

### Ausgabe

| Member | Bedeutung |
|---|---|
| `Draw(g, w, h)` | zeichnet in `g` von (0, 0) mit der Größe w × h |
| `ToPicture(w, h)`, `SaveAsPNG(datei, w, h)` | Bild bzw. PNG-Datei |
| `ValueAt(x, y)` | Wert der Skala an einem Punkt der letzten Zeichnung (Maus, Finger) |
| `Contains(x, y)` | liegt der Punkt auf dem Instrument? |

## 6. Referenz der Views

| Member | `TsbGaugeView` (Desktop) | `TsbWebGaugeView` (Web) | `TsbMobileGaugeView` (Mobile) |
|---|---|---|---|
| `Gauge` | das Instrument | das Instrument | das Instrument |
| `Value` | setzt den Wert und zeichnet neu | setzt den Wert, schickt neues Bild | setzt den Wert und zeichnet neu |
| `Editable`, `EditStep` | Klick/Ziehen stellt den Wert ein | Klick stellt den Wert ein | Finger stellt den Wert ein |
| Event `ValueChanged(newValue)` | ja | ja | ja |
| `FollowSystemAppearance` | hell/dunkel mit dem System | – | hell/dunkel mit der App |
| `Invalidate` | neu zeichnen nach Änderungen an `Gauge` | neu zeichnen und senden | neu zeichnen |
| sonst | `ToPicture`, `SaveAsPNG` | `PixelScale` (Standard 2 = scharf auf HiDPI), `SetSize`, `ToWebFile`, `SaveAsPNG`, Event `Open` | `ToPicture` |

Wichtig: Nach Änderungen direkt an `Gauge` (z. B. `Gauge.Title = …`) `Invalidate` aufrufen;
`View.Value = …` zeichnet selbst neu. `FollowSystemAppearance` ruft `ApplyTheme` auf und ersetzt
dabei selbst gesetzte Farben.

**Web:** Das Bild wird auf dem Server gezeichnet. Der Browser meldet dem Server nicht, wenn er ein
Steuerelement streckt; die Größe daher im Code setzen (`SetSize`). Für schnelle Live-Werte
`PixelScale = 1` (kleinere Bilder).

## 7. Aufbau des Repositorys

| Ordner/Datei | Inhalt |
|---|---|
| `Source/Core/TsbGauge.tsbnb` | der Zeichenkern (hier wird entwickelt) |
| `Source/Desktop/`, `Source/Web/`, `Source/Mobile/` | die Views |
| `Examples/Console/00_Galerie` | schreibt alle Bilder in `docs/img/` |
| `Examples/Desktop/01_Dashboard`, `Examples/Web/01_Dashboard`, `Examples/Mobile/01_Dashboard` | Dashboard mit allen Arten |
| `Examples/Shared/GaugeDemos.tsbnb` | die Beispiel-Instrumente (nur für die Beispiele) |
| `tools/sync.sh` | kopiert `Source/` in alle Beispiele |
| `tools/build-all.sh` | baut alle Beispiele |
| `tools/screenshots.sh` | erzeugt alle Bilder und Screenshots (Galerie, Desktop, Web, Mobile) |
| `tools/package.sh` | baut `dist/tsbGauges_{Desktop,Web,Mobile}-<version>.zip` und `SHA256SUMS` |
| `docs/img/` | Bilder und Screenshots |
| `docs/galerie/index.html` | Galerie-Seite aller Screenshots (öffnet die Bilder aus `docs/img/` über `img/`) |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen, offene Punkte |
