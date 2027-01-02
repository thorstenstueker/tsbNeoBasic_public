# tsbPlot – Referenz

Stand 27.0.0 · tsbNeoBasic 27.0.0 oder neuer

* [Begriffe](#begriffe)
* [Die Modi im Detail](#die-modi-im-detail)
* [TsbPlot](#tsbplot)
* [TsbPlotTrace](#tsbplottrace)
* [TsbPlotView (Desktop)](#tsbplotview-desktop)
* [TsbWebPlotView (Web)](#tsbwebplotview-web)
* [TsbMobilePlotView (Mobile)](#tsbmobileplotview-mobile)
* [Rezepte](#rezepte)
* [Hinweise für KI-Assistenten](#hinweise-für-ki-assistenten)

---

## Begriffe

- **Plot** (`TsbPlot`): Skalen, Einstellungen, Farben, die Linien und der Zeichencode. Zeichnet auf
  jedes `Graphics` (Fenster, Bild, Mobile-Canvas).
- **Linie** (`TsbPlotTrace`): eine Messwertlinie, die Werte mit ihren Zeiten.
- **Zeit**: eine Zahl in der Einheit der X-Skala (z. B. Sekunden). Die Zeiten einer Linie dürfen
  nicht kleiner werden.
- **Steuerelement**: `TsbPlotView`, `TsbWebPlotView`, `TsbMobilePlotView`; jedes hat die Eigenschaft
  `Plot As TsbPlot`. Nach dem Ändern von Daten oder Einstellungen `Invalidate` aufrufen.

## Die Modi im Detail

### Scope (`Mode = TsbPlot.ModeScope`)

Die X-Skala `XMinimum … XMaximum` ist die Breite eines Durchlaufs (Sweep), `XSpan` = `XMaximum -
XMinimum`. Ein Wert mit der Zeit `t` liegt im Durchlauf `k = Floor((t - XMinimum) / XSpan)` und wird
bei `x = t - k × XSpan` gezeichnet.

- Der **Strahl** steht beim neuesten Wert aller Linien (`BeamPosition`). Links davon steht der
  laufende Durchlauf.
- Rechts vom Strahl steht der **vorige Durchlauf**, bis auf eine Lücke von `ScopeGap` (Anteil der
  Skala, Standard 0,02) direkt vor dem Strahl.
- `ScopeClearOnWrap = True`: rechts vom Strahl ist das Bild leer, jeder Durchlauf beginnt auf leerem
  Bild.
- Die Achsenbeschriftung zeigt die Position im Durchlauf (`XMinimum … XMaximum`). Der Cursor zeigt die
  echte Zeit des Werts an dieser Stelle (`TimeAtScaleX`).

### Zeit (`Mode = TsbPlot.ModeTime`)

Die Linien laufen vom ersten Wert bis zum neuesten Wert (Messzeitende). Solange die Messung innerhalb
der X-Skala liegt, zeigt der Plot `XMinimum … XMaximum`. Danach je nach `TimeBehavior`:

| `TimeBehavior` | sichtbarer Bereich, wenn der neueste Wert hinter `XMaximum` liegt |
|---|---|
| `TsbPlot.TimeScroll` (Standard) | `LatestTime - XSpan … LatestTime`: das Fenster behält seine Breite und folgt |
| `TsbPlot.TimeExpand` | `XMinimum … LatestTime`: alles seit Beginn, die Skala wächst |
| `TsbPlot.TimeFixed` | `XMinimum … XMaximum`: neuere Werte sind nicht zu sehen |

### Viele Werte

Liegen mehr Werte im Bild als 3 × Pixel in der Breite, zeichnet tsbPlot je Pixelspalte den kleinsten
und größten Wert (min/max). Spitzen gehen dabei nicht verloren, das Zeichnen bleibt schnell. Punkte
(`ShowMarkers`) entfallen dann. Jede Linie behält höchstens `MaxPoints` Werte (Standard 100 000), die
ältesten fallen weg.

---

## TsbPlot

### Konstanten

| Name | Wert | Bedeutung |
|---|---|---|
| `ModeScope`, `ModeTime` | 0, 1 | Modus |
| `TimeScroll`, `TimeExpand`, `TimeFixed` | 0, 1, 2 | Verhalten im Zeit-Modus |

### Daten

| Member | Beschreibung |
|---|---|
| `Traces() As TsbPlotTrace` | die Linien in Zeichenreihenfolge |
| `AddTrace(name = "", unit = "") As TsbPlotTrace` | neue Linie |
| `RemoveTrace(t)`, `RemoveAllTraces()`, `TraceCount() As Integer` | Linien entfernen, zählen |
| `ClearValues()` | alle Werte aller Linien löschen (Linien bleiben) |
| `AddValues(ParamArray values As Double)` | je Linie ein Wert (Reihenfolge von `Traces`), jeweils `SampleInterval` nach dem letzten. Weniger Werte als Linien: die übrigen bekommen nichts; mehr: der Rest wird ignoriert |
| `AddValuesAt(t, ParamArray values As Double)` | je Linie ein Wert zur Zeit `t` |
| `HasValues() As Boolean` | irgendeine Linie hat Werte |
| `LatestTime() As Double` | Zeit des neuesten Werts aller Linien (`XMinimum` ohne Werte) |

### Modus und Skalen

| Member | Standard | Beschreibung |
|---|---|---|
| `Mode As Integer` | `ModeTime` | Modus |
| `TimeBehavior As Integer` | `TimeScroll` | Zeit-Modus: siehe oben |
| `XMinimum`, `XMaximum As Double` | 0, 10 | X-Skala (Zeit) |
| `YMinimum`, `YMaximum As Double` | -1, 1 | Y-Skala (Werte) |
| `SetXScale(min, max)`, `SetYScale(min, max)` | | setzen beide Grenzen; `max <= min` löst `InvalidArgumentException` aus. `SetYScale` schaltet `YAutoScale` aus |
| `YAutoScale As Boolean` | False | Y-Skala folgt den sichtbaren Werten, auf Rasterschritte gerundet |
| `XDivisions`, `YDivisions As Integer` | 0 | Anzahl gleicher Teile (z. B. 10 × 8 wie beim Oszilloskop). 0: Schritte 1-2-5 × 10ⁿ passend zur Größe |
| `XSpan() As Double` | | `XMaximum - XMinimum` (1, wenn ungültig) |

### Scope

| Member | Standard | Beschreibung |
|---|---|---|
| `ScopeClearOnWrap As Boolean` | False | neuer Durchlauf auf leerem Bild |
| `ScopeGap As Double` | 0,02 | Lücke vor dem Strahl (Anteil der Skala, 0 … 0,5) |
| `ShowBeam As Boolean` | True | dünne Linie am Strahl |
| `SweepNumber() As Integer` | | Nummer des laufenden Durchlaufs |
| `BeamPosition() As Double` | | Lage des Strahls auf der X-Skala |

### Was gezeigt wird, Umrechnung

| Member | Beschreibung |
|---|---|
| `ViewMinimum()`, `ViewMaximum() As Double` | sichtbarer X-Bereich |
| `TimeAtScaleX(x) As Double` | Zeit der Werte, die an der Stelle `x` der X-Skala stehen (Scope: links vom Strahl laufender, rechts voriger Durchlauf) |
| `IsTimeShown(t) As Boolean` | Werte der Zeit `t` sind sichtbar |
| `ValueAtScaleX(trace, x, ByRef value) As Boolean` | der an Stelle `x` gezeigte Wert einer Linie (nächstliegender); False, wenn dort keiner gezeigt wird |
| `ShownYMinimum()`, `ShownYMaximum() As Double` | Y-Bereich des letzten `Draw` (mit `YAutoScale` der gewählte) |
| `XToPixel(x)`, `PixelToX(px)`, `YToPixel(v)`, `PixelToY(py)` | Umrechnung Skala ↔ Pixel (nach `Draw`) |
| `IsInPlot(px, py) As Boolean` | Pixel liegt in der Zeichenfläche |
| `PlotLeft`, `PlotTop`, `PlotWidth`, `PlotHeight As Double` | Zeichenfläche des letzten `Draw` (nur lesen) |

### Texte und Aussehen

| Member | Standard | Beschreibung |
|---|---|---|
| `Title`, `XTitle`, `YTitle As String` | "" | Überschrift, Achsentitel (Y senkrecht) |
| `XFormat`, `YFormat As String` | `"#,##0.###"` | Format der Beschriftung und der Werte (`Format`) |
| `DecimalSeparator`, `ThousandsSeparator As String` | `","`, `"."` | deutsch; englisch `"."`, `","` |
| `FormatNumber(v, fmt) As String` | | `Format` mit diesen Trennzeichen |
| `ShowGrid`, `ShowLegend As Boolean` | True | Raster, Legende (Linien mit Namen) |
| `LegendShowValues As Boolean` | False | neuester Wert in der Legende |
| `ShowCursor As Boolean`, `CursorX As Double` | False | Cursorlinie an `CursorX` (X-Skala) mit Kasten der Werte aller Linien. Die Steuerelemente setzen das selbst (Maus, Klick, Finger) |
| `Padding As Double` | 10 | Rand |
| `FontName As String`, `FontSize As Double` | "System", 11 | Schrift |

### Farben

| Member | Beschreibung |
|---|---|
| `ApplyTheme(dark As Boolean)` | helle oder dunkle Farben (setzt alle Farben und `Palette`) |
| `ApplyScopeTheme()` | Oszilloskop: helle Linien auf Schwarz, grünes Raster |
| `BackgroundColor`, `PlotBackgroundColor`, `TextColor`, `SubtleTextColor`, `GridColor`, `AxisColor`, `BeamColor`, `CursorColor`, `BoxBackground As Color` | einzelne Farben |
| `FillBackground As Boolean` | False: Hintergrund nicht füllen |
| `Palette() As Color` | Farben der Linien der Reihe nach (wiederholt sich) |
| `TraceColor(i) As Color` | Farbe der Linie `i` (feste Farbe oder Palette) |
| `IsDark As Boolean` | nach `ApplyTheme(True)` / `ApplyScopeTheme` |

### Zeichnen

| Member | Beschreibung |
|---|---|
| `Draw(g As Graphics, width, height)` | zeichnet in `0, 0, width × height` von `g` (unter 20 × 20: nichts) |
| `ToPicture(width, height) As Picture` | als Bild |
| `SaveAsPNG(f As FolderItem, width, height)` | als PNG-Datei |

---

## TsbPlotTrace

| Member | Standard | Beschreibung |
|---|---|---|
| `Constructor(name = "", unit = "")` | | |
| `Name`, `Unit As String` | | Legende: `Name [Unit]` |
| `Visible As Boolean` | True | False: nicht gezeichnet, nicht in der Legende (Werte bleiben) |
| `LineWidth As Double` | 1,5 | Linienstärke (Pixel, auf Mobile dp) |
| `ShowMarkers As Boolean`, `MarkerSize As Double` | False, 5 | Punkt auf jedem Wert |
| `SampleInterval As Double` | 1 | Zeitabstand für `Add` |
| `StartTime As Double` | 0 | Zeit des ersten Werts von `Add` |
| `MaxPoints As Integer` | 100 000 | höchstens so viele Werte, älteste fallen weg; 0: unbegrenzt |
| `Add(value)` | | Wert zur Zeit `LastTime + SampleInterval` (erster: `StartTime`) |
| `AddValues(ParamArray values)` | | mehrere Werte nacheinander wie `Add` |
| `AddPoint(t, value)` | | Wert zur Zeit `t`; `t < LastTime` löst `InvalidArgumentException` aus |
| `Clear()` | | alle Werte löschen |
| `Count() As Integer` | | Anzahl Werte |
| `TimeAt(i)`, `ValueAt(i) As Double` | | Wert `i` (0 … Count-1); außerhalb 0 |
| `FirstTime()`, `LastTime()`, `LastValue() As Double` | | |
| `IndexFrom(t)`, `IndexAfter(t)`, `NearestIndex(t) As Integer` | | Suche nach Zeit (binär) |
| `SetColor(c)`, `ResetColor()`, `HasColor()`, `FixedColor()` | | feste Farbe statt Palette |

---

## TsbPlotView (Desktop)

`Class TsbPlotView Inherits Canvas` – Paket tsbPlot_Desktop.

| Member | Beschreibung |
|---|---|
| `Plot As TsbPlot` | der Plot (beim ersten Zugriff erzeugt; zuweisbar) |
| `CursorFollowsMouse As Boolean = True` | Cursorlinie unter der Maus, verschwindet beim Verlassen |
| `FollowSystemAppearance As Boolean` | hell/dunkel folgt dem System (`ApplyTheme`) |
| `SaveAsPNG(f, w = 0, h = 0)`, `ToPicture() As Picture` | Bild in Größe des Steuerelements |
| Event `PlotClicked(time, value)` | Klick in die Zeichenfläche: Zeit des dort gezeigten Werts, Wert der Y-Skala |
| Event `CursorMoved(x)` | Cursor auf Stelle `x` der X-Skala |

Steuerelement mit `Anchor = Left, Top, Right, Bottom` folgt der Fenstergröße. Live-Daten: `Timer`
im Layout (`Control Ticker As Timer`, `Period`, `Mode = 2`), in `Action` Werte anhängen und
`Plot1.Invalidate`.

## TsbWebPlotView (Web)

`Class TsbWebPlotView Inherits WebImageView` – Paket tsbPlot_Web. Der Plot wird auf dem Server in ein
Bild gezeichnet (gleicher Code wie am Desktop) und im Browser gezeigt.

| Member | Beschreibung |
|---|---|
| `Plot As TsbPlot` | der Plot |
| `Invalidate()`, `Refresh()` | neu zeichnen und senden |
| `SetSize(w, h)` | Größe ändern und neu zeichnen |
| `PixelScale As Double = 2` | Bildpixel je Seitenpixel: 2 scharf, 1 kleinere Bilder (Live-Daten) |
| `CursorOnClick As Boolean = True` | Klick setzt die Cursorlinie, zweiter Klick an derselben Stelle nimmt sie weg |
| `SaveAsPNG(f, w, h)`, `ToPicture()`, `ToWebFile(name, w, h) As WebFile` | Export, Download |
| Event `PlotClicked(time, value)` | Klick in die Zeichenfläche |
| Event `Open()` | nach dem ersten Zeichnen |

Grenzen (wie tsbWebChart): feste Größe (der Server erfährt kein Strecken durch Lock right/bottom →
`SetSize`); jedes Bild bleibt bis zu 300 s als Ressource der Sitzung (`TSBNB_WEB_RESOURCE_KEEP`). Für
Live-Daten `PixelScale = 1` und nicht öfter als nötig `Invalidate` (Beispiel: 4 Bilder/s mit je 25
Werten). Live-Daten mit `WebTimer` (läuft im Browser des Benutzers).

## TsbMobilePlotView (Mobile)

`Class TsbMobilePlotView Inherits MobileCanvas` – Paket tsbPlot_Mobile. Maße in dp.

| Member | Beschreibung |
|---|---|
| `Plot As TsbPlot` | der Plot |
| `CursorFollowsFinger As Boolean = True` | Cursorlinie, wo der Finger ist |
| `KeepCursor As Boolean` | Cursor bleibt nach dem Loslassen stehen |
| `FollowSystemAppearance As Boolean = True` | hell/dunkel folgt der App (`App.DarkMode`) |
| `ToPicture(w = 0, h = 0) As Picture` | als Bild |
| Event `PlotTapped(time, value)` | Tippen in die Zeichenfläche |
| Event `CursorMoved(x)` | Cursor bewegt |

Live-Daten: Mobile-Layouts haben keinen Timer; im Code anlegen:

```basic
Private Property mTicker As Timer

Handles Sub Opening()
  mTicker = New Timer
  mTicker.Period = 50
  AddHandler mTicker.Action, AddressOf Tick
  mTicker.Mode = Timer.ModeMultiple
End Sub

Private Sub Tick(sender As Timer)
  Plot1.Plot.AddValues(w1, w2)
  Plot1.Invalidate
End Sub
```

Mobile-Apps laufen nur auf Gerät, Emulator, Simulator (`tsbneobasic build … --target android`).

---

## Rezepte

**Oszilloskop-Look, 10 × 8 Raster:**

```basic
p.ApplyScopeTheme
p.XDivisions = 10
p.YDivisions = 8
```

**Echtzeit-Zeitstempel:**

```basic
Private Property mStart As Double      ' in Opening: mStart = System.Microseconds
Var t As Double = (System.Microseconds - mStart) / 1000000
Plot1.Plot.AddValuesAt(t, kanal1, kanal2)
```

**Lange Messung ganz zeigen, Y automatisch:** `p.Mode = TsbPlot.ModeTime`,
`p.TimeBehavior = TsbPlot.TimeExpand`, `p.YAutoScale = True`.

**Neue Messung:** `p.ClearValues` (Linien und Einstellungen bleiben).

**Bild ohne Fenster (Konsole, Bericht):** `p.SaveAsPNG(f, 1200, 600)` – dafür reicht `TsbPlot` und
`TsbPlotTrace` (in Konsolen-Projekten die Datei des Steuerelements löschen).

---

## Hinweise für KI-Assistenten

- Nie zwei tsbPlot-Pakete in einem Projekt; Desktop nimmt `TsbPlotView`, Web `TsbWebPlotView`, Mobile
  `TsbMobilePlotView`.
- Nach Datenänderung `Invalidate` am **Steuerelement** aufrufen (nicht am Plot).
- `AddPoint` mit kleinerer Zeit als `LastTime` löst eine Ausnahme aus; Zeiten müssen steigen (gleich
  ist erlaubt).
- `Plot.SetXScale`/`SetYScale` prüfen die Grenzen; direkte Zuweisung an `XMinimum` usw. nicht.
- Pixel-Umrechnungen (`XToPixel` …) gelten erst nach einem `Draw`.
- Gedrehter Text: in tsbNeoBasic 27.0.0 nicht mit `Graphics.Rotate` (abgeschnitten), siehe ROADMAP P-1.
