# tsbDesktopChart – Diagramme für tsbNeoBasic

Diagramme für tsbNeoBasic-Programme: Säulen, Balken, gestapelte Säulen, Linien, Flächen,
gestapelte Flächen, Torte, Ring (Donut), Streuung (XY) und Kombinationen daraus. Mit Titel,
Legende, Achsentiteln, Werten an den Säulen, Tooltip unter der Maus, Klick auf Werte, hellem
und dunklem Aussehen und Export als PNG.

**Reiner tsbNeoBasic-Quelltext.** Es wird kein Shared Object, keine DLL und keine dylib geladen.
Die Dateien werden beim Bauen fest in das Programm übersetzt, neben dem Programm liegt keine
weitere Datei.

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0; 2026-12-12), geprüft mit tsbNeoBasic 27.0.0 unter Linux x64 (GTK 3).

![Dashboard](img/screenshot-02-dashboard.png)

---

## Inhalt

1. [Einbinden](#1-einbinden)
2. [Schnellstart](#2-schnellstart)
3. [Diagrammarten](#3-diagrammarten)
4. [Referenz: TsbChart](#4-referenz-tsbchart)
5. [Referenz: TsbChartSeries](#5-referenz-tsbchartseries)
6. [Referenz: TsbChartView](#6-referenz-tsbchartview)
7. [Beispiele mit Screenshots](#7-beispiele-mit-screenshots)
8. [Tipps und Grenzen](#8-tipps-und-grenzen)

---

## 1. Einbinden

Die Dateien aus diesem Ordner in den Ordner des eigenen Projekts kopieren, gern in einen
Unterordner wie `Chart/`. tsbNeoBasic nimmt jede `.tsbnb`-Datei unterhalb des Projektordners
automatisch in das Projekt auf, ein Eintrag in der `.tsbnbproj` ist nicht nötig.

| Datei | Inhalt | Projektart |
|---|---|---|
| `TsbChart.tsbnb` | das Diagramm: Daten, Einstellungen, Zeichnen, PNG-Export | alle (Desktop, Konsole, Web) |
| `TsbChartSeries.tsbnb` | eine Datenreihe | alle |
| `TsbChartView.tsbnb` | das Steuerelement für Fenster (`Inherits Canvas`): Tooltip, Klick, Größe | nur Desktop |

```text
MeinProjekt/
  MeinProjekt.tsbnbproj
  App.tsbnb
  MainWindow.tsbnb
  Chart/
    TsbChart.tsbnb
    TsbChartSeries.tsbnb
    TsbChartView.tsbnb      (nur in Desktop-Projekten)
```

In Konsolen- und Web-Projekten **`TsbChartView.tsbnb` weglassen**, denn dort gibt es keinen
`Canvas`. Mit `TsbChart` entstehen dort Bilder (`ToPicture`, `SaveAsPNG`).

Der Ordner `img/` gehört **nicht** ins Projekt. Er enthält nur die Bilder dieser Anleitung.

---

## 2. Schnellstart

### Im Fenster

Im Layout des Fensters ein `TsbChartView` anlegen, im Layout-Editor oder als Text:

```basic
Window MainWindow
  Layout As Window
    Size = 720, 460
    Title = "Umsatz"
    Visible = True
    Resizeable = True
    Control Chart1 As TsbChartView
      Frame = 0, 0, 720, 460
      Anchor = Left, Top, Right, Bottom
    End Control
  End Layout

  Handles Sub Opening()
    Var c As TsbChart = Chart1.Chart
    c.Kind = TsbChart.KindBar
    c.Title = "Umsatz nach Quartal"
    c.Subtitle = "in Tausend Euro"
    c.SetCategories("Q1", "Q2", "Q3", "Q4")
    Call c.AddSeries("2025", 120, 135, 150, 170)
    Call c.AddSeries("2026", 132, 128, 171, 190)
    c.ShowValues = True
    Chart1.Invalidate
  End Sub
End Window
```

![Einfach](img/screenshot-01-einfach.png)

Nach jeder Änderung an Daten oder Einstellungen **`Chart1.Invalidate`** aufrufen, damit neu
gezeichnet wird.

### Ohne Fenster (PNG-Datei)

```basic
Var c As New TsbChart
c.Kind = TsbChart.KindLine
c.Title = "Temperatur"
c.SetCategories("Jan", "Feb", "Mär", "Apr")
Call c.AddSeries("2026", 1.2, 2.5, 5.8, 9.9)
c.SaveAsPNG(SpecialFolder.Desktop.Child("temperatur.png"), 800, 480)
```

---

## 3. Diagrammarten

`c.Kind = …`, jede Art kann auch einzelnen Reihen gegeben werden (siehe Kombination).

| Konstante | Art | Bild |
|---|---|---|
| `TsbChart.KindBar` | Säulen (mehrere Reihen nebeneinander) | ![](img/bar.png) |
| `TsbChart.KindHorizontalBar` | Balken (waagrecht) | ![](img/hbar.png) |
| `TsbChart.KindStackedBar` | gestapelte Säulen | ![](img/stacked.png) |
| `TsbChart.KindLine` | Linien (gerade, glatt, gestrichelt) | ![](img/line.png) |
| `TsbChart.KindArea` | Flächen | ![](img/area.png) |
| `TsbChart.KindStackedArea` | gestapelte Flächen | – |
| `TsbChart.KindPie` | Torte | ![](img/pie.png) |
| `TsbChart.KindDonut` | Ring mit Summe in der Mitte | ![](img/donut.png) |
| `TsbChart.KindScatter` | Streuung (XY-Punkte) | ![](img/scatter.png) |
| Kombination | Säulen mit Linie, dunkles Aussehen | ![](img/combo-dark.png) |

**Kombination:** Das Diagramm hat eine Art, einzelne Reihen eine andere:

```basic
c.Kind = TsbChart.KindBar
Call c.AddSeries("Bestellungen", 320, 280, 410, 390)
Var ziel As TsbChartSeries = c.AddSeries("Ziel", 300, 320, 340, 380)
ziel.Kind = TsbChart.KindLine
ziel.Dashed = True
```

Kombinieren lassen sich `KindBar`, `KindStackedBar`, `KindLine`, `KindArea` und
`KindStackedArea`. Torte, Ring, Streuung und Balken gelten immer für das ganze Diagramm.

**Torte und Ring** zeigen die **erste sichtbare Reihe**. Ihre Werte sind die Stücke, die Namen
der Stücke stehen in `Categories`. Werte ≤ 0 werden ausgelassen.

**Streuung:** Punkte mit `AddPoint(x, y)` anlegen:

```basic
c.Kind = TsbChart.KindScatter
Var s As New TsbChartSeries("Messung")
s.AddPoint(160, 58)
s.AddPoint(172, 70)
c.AddExistingSeries(s)
```

---

## 4. Referenz: TsbChart

### Daten

| Mitglied | Beschreibung |
|---|---|
| `Kind As Integer` | Art des Diagramms (`KindBar` …), Vorgabe `KindBar` |
| `Categories() As String` | Namen entlang der Kategorienachse bzw. der Torten-Stücke |
| `Series() As TsbChartSeries` | die Datenreihen |
| `SetCategories(ParamArray names As String)` | setzt alle Kategorien: `c.SetCategories("Jan", "Feb")` |
| `AddSeries(name, ParamArray values As Double) As TsbChartSeries` | legt eine Reihe an und gibt sie zurück |
| `AddExistingSeries(s As TsbChartSeries)` | hängt eine fertige Reihe an |
| `SeriesNamed(name) As TsbChartSeries` | Reihe mit diesem Namen oder `Nil` |
| `SeriesCount() As Integer` | Anzahl Reihen |
| `ClearData()` | entfernt Reihen und Kategorien, die Einstellungen bleiben |

### Texte und Zahlen

| Mitglied | Beschreibung |
|---|---|
| `Title`, `Subtitle As String` | Überschrift und Unterzeile |
| `XAxisTitle`, `YAxisTitle As String` | Achsentitel (der Y-Titel steht senkrecht) |
| `ValueFormat As String` | Format der Werte (wie `Format`), Vorgabe `"#,##0.##"` |
| `XValueFormat As String` | Format der x-Werte bei Streuung |
| `ValueSuffix As String` | an jeden Wert angehängt, z. B. `" €"`, `" %"`, `" kWh"` |
| `DecimalSeparator`, `ThousandsSeparator As String` | Vorgabe deutsch: `","` und `"."` (→ `1.234,5`). Englisch: `"."` und `","` |
| `CenterText`, `CenterCaption As String` | Ring: großer und kleiner Text in der Mitte (leer: Summe und Name der Reihe) |
| `FormatValue(v) As String` | Wert als Text mit Format, Trennzeichen und Suffix |
| `FormatNumber(v, format) As String` | `Format` mit den eingestellten Trennzeichen |

### Darstellung

| Mitglied | Vorgabe | Beschreibung |
|---|---|---|
| `LegendPosition As Integer` | `LegendBottom` | `LegendNone`, `LegendTop`, `LegendBottom`, `LegendRight` |
| `ShowGrid As Boolean` | `True` | Gitterlinien der Wertachse |
| `ShowCategoryGrid As Boolean` | `False` | Gitterlinien zwischen den Kategorien |
| `ShowValues As Boolean` | `False` | Wert an jeder Säule bzw. jedem Punkt, in Torte und Ring statt Prozent |
| `ShowPercentages As Boolean` | `True` | Torte und Ring: Prozent auf den Stücken |
| `ColorByCategory As Boolean` | `False` | eine Reihe: jede Säule in eigener Farbe, die Legende zeigt dann die Kategorien |
| `AutoScale As Boolean` | `True` | `False`: Wertachse von `AxisMinimum` bis `AxisMaximum` |
| `AxisMinimum`, `AxisMaximum As Double` | 0, 100 | feste Wertachse |
| `XAutoScale`, `XAxisMinimum`, `XAxisMaximum` | | dasselbe für die x-Achse der Streuung |
| `BarGap As Double` | 0.3 | freier Anteil zwischen Säulengruppen (0 … 0.9) |
| `BarRadius As Double` | 3 | Eckenradius der Säulen in Pixeln, 0 = eckig |
| `DonutHole As Double` | 0.58 | Größe des Lochs im Ring (0.2 … 0.9 des Radius) |
| `Padding As Double` | 16 | Rand in Pixeln |
| `FontName As String` | `"System"` | Schrift aller Texte |
| `FontSize As Double` | 12 | Grundgröße in Punkt, der Titel ist 1,45-mal so groß |

Die Wertachse bekommt automatisch „runde“ Schritte (1, 2, 2,5, 5 × 10ⁿ). Säulen und Flächen
beginnen immer bei 0. Zu dicht stehende Kategorienamen werden ausgedünnt.

### Farben

| Mitglied | Beschreibung |
|---|---|
| `ApplyTheme(dark As Boolean)` | helle oder dunkle Farben für Hintergrund, Texte, Gitter, Tooltip (die Palette bleibt) |
| `IsDark As Boolean` | `True` nach `ApplyTheme(True)` |
| `Palette() As Color` | Farben der Reihen bzw. Stücke der Reihe nach, wiederholt sich |
| `SetPalette(ParamArray colors As Color)` | eigene Palette: `c.SetPalette(&c003F5C, &cFFA600)` |
| `UseDefaultPalette()` | zurück zu den 10 Standardfarben |
| `BackgroundColor`, `TextColor`, `SubtleTextColor`, `GridColor`, `AxisColor`, `TooltipBackground`, `TooltipTextColor` | einzeln setzbar (nach `ApplyTheme`) |
| `FillBackground As Boolean` | `False`: Hintergrund nicht füllen (durchsichtig in `ToPicture`) |
| `ColorOfSeries(i) As Color`, `PaletteColor(i) As Color` | Farbe einer Reihe bzw. Palettenfarbe |
| `Lighter(c, anteil)`, `Darker(c, anteil)` (Shared) | Farbe aufhellen/abdunkeln |

Eine Reihe kann eine feste Farbe haben: `s.SetColor(&c2F6FDE)`.

### Ausgabe

| Mitglied | Beschreibung |
|---|---|
| `Draw(g As Graphics, width, height)` | zeichnet in ein beliebiges `Graphics` ab (0, 0), z. B. im `Paint` eines eigenen Canvas oder beim Drucken |
| `DrawAt(g, x, y, width, height)` | zeichnet in einen Ausschnitt, z. B. mehrere Diagramme auf eine Druckseite |
| `ToPicture(width, height) As Picture` | das Diagramm als Bild |
| `SaveAsPNG(f As FolderItem, width, height)` | als PNG-Datei speichern |

### Tooltip und Treffer (für eigene Steuerelemente)

| Mitglied | Beschreibung |
|---|---|
| `HitTest(x, y, ByRef series, ByRef point) As Boolean` | welcher Wert liegt beim letzten `Draw` an (x, y)? |
| `TooltipText(series, point) As String` | Text des Tooltips (Zeilen mit `Chr(10)` getrennt) |
| `TooltipAnchor(series, point, ByRef x, ByRef y) As Boolean` | wohin der Tooltip zeigt |
| `DrawTooltip(g, text, x, y, width, height)` | zeichnet einen Tooltip |
| `HighlightSeries`, `HighlightPoint As Integer` | hervorgehobener Wert (-1 = keiner) |
| `CategoryName(i) As String` | Name der Kategorie i |

---

## 5. Referenz: TsbChartSeries

| Mitglied | Vorgabe | Beschreibung |
|---|---|---|
| `Name As String` | | in Legende und Tooltip |
| `Values() As Double` | | die Werte, einer je Kategorie |
| `XValues() As Double` | | Streuung: x-Werte (leer: 0, 1, 2 …) |
| `Kind As Integer` | -1 | eigene Art für Kombinationen, -1 = Art des Diagramms |
| `Visible As Boolean` | `True` | `False`: nicht gezeichnet, nicht in der Legende |
| `LineWidth As Double` | 2.5 | Linienbreite |
| `ShowMarkers As Boolean` | `True` | Punkte auf Linien und Flächen |
| `MarkerSize As Double` | 7 | Durchmesser der Punkte |
| `Smooth As Boolean` | `False` | glatte Kurve (Catmull-Rom) statt gerader Stücke |
| `Dashed As Boolean` | `False` | gestrichelte Linie |
| `ConnectPoints As Boolean` | `False` | Streuung: Punkte in Reihenfolge verbinden |
| `Constructor(name = "")` | | `New TsbChartSeries("Umsatz")` |
| `Add(v)`, `AddValues(ParamArray v)` | | Werte anhängen |
| `AddPoint(x, y)` | | Streuung: Punkt anhängen |
| `Clear()` | | alle Werte entfernen |
| `Count() As Integer`, `ValueAt(i)`, `XAt(i)` | | lesen |
| `SetColor(c)`, `ResetColor()`, `HasColor()`, `FixedColor()` | | feste Farbe statt Palette |

Werte dürfen direkt im Array geändert werden (`s.Values(3) = 42`, `s.Values.RemoveAt(0)`);
danach neu zeichnen.

---

## 6. Referenz: TsbChartView

`Class TsbChartView Inherits Canvas`, nur für Desktop-Projekte.

| Mitglied | Beschreibung |
|---|---|
| `Chart As TsbChart` | das gezeigte Diagramm (wird beim ersten Zugriff angelegt, kann ersetzt werden) |
| `ShowTooltips As Boolean` | Vorgabe `True`: Wert unter der Maus hervorheben und Tooltip zeigen |
| `FollowSystemAppearance As Boolean` | Vorgabe `False`. `True`: hell/dunkel folgt dem System (`IsDarkMode`) |
| `ShowTooltipFor(series, point)` | Wert per Code hervorheben und Tooltip zeigen (z. B. für die gewählte Zeile einer Liste) |
| `HideTooltip()` | Hervorhebung entfernen |
| `SaveAsPNG(f, width = 0, height = 0)` | als PNG speichern (0 = Größe des Steuerelements), ohne Hervorhebung |
| `ToPicture() As Picture` | Bild in Größe des Steuerelements |
| Event `PointClicked(seriesIndex, pointIndex)` | ein Wert wurde angeklickt |
| Event `PointHovered(seriesIndex, pointIndex)` | die Maus ist auf einen Wert gekommen (-1, -1: weg davon) |

```basic
Handles Sub Chart1.PointClicked(seriesIndex As Integer, pointIndex As Integer)
  Var t As String = Chart1.Chart.TooltipText(seriesIndex, pointIndex)
  Status.Text = t.ReplaceAll(Chr(10), " – ")
End Sub
```

`TsbChartView` behandelt `Paint`, `MouseMove`, `MouseExit` und `MouseDown` selbst. Für Klicks
die Events `PointClicked` und `PointHovered` verwenden. Die Größe folgt mit `Anchor` dem
Fenster, gezeichnet wird immer in der aktuellen Größe.

---

## 7. Beispiele mit Screenshots

Die Beispielprojekte liegen im Quellordner von tsbDesktopChart unter `Examples/`. Jedes
Beispiel hat seine eigene Kopie der Dateien in `Chart/`, genau so wie ein eigenes Projekt.
Bauen und starten:

```sh
tsbneobasic run Examples/01_Einfach
```

### 00 PNGExport (Konsole)

Ohne Fenster: schreibt alle Diagrammarten als PNG in einen Ordner
(`PNGExport /pfad/zum/ordner`). Die Bilder in [Abschnitt 3](#3-diagrammarten) stammen daraus.

### 01 Einfach

Ein Fenster, ein Diagramm, etwa 15 Zeilen Code (siehe [Schnellstart](#2-schnellstart)).

![01 Einfach](img/screenshot-01-einfach.png)

### 02 Dashboard

Vier Diagramme im 2×2-Raster, die mit dem Fenster mitwachsen: Säulen mit gestrichelter
Plan-Linie, glatte Fläche, Ring mit Legende rechts, gestapelte Säulen. Folgt dem hellen bzw.
dunklen Aussehen des Systems.

![02 Dashboard](img/screenshot-02-dashboard.png)

```basic
Var goal As TsbChartSeries = c.AddSeries("Plan", 80, 80, 85, 90, 95, 100)
goal.Kind = TsbChart.KindLine
goal.Dashed = True
goal.ShowMarkers = False
' …
Sales.FollowSystemAppearance = True
```

### 03 Interaktiv

Dieselben Daten in jeder Diagrammart: Art im Popup wählen, Werte, glatte Linien, dunkles
Aussehen und Legendenposition umschalten, Wert anklicken (Anzeige unten), als PNG speichern.

![03 Interaktiv](img/screenshot-03-interaktiv.png)

```basic
Handles Sub KindMenu.SelectionChanged()
  Chart1.Chart.Kind = KindMenu.SelectedRowIndex   ' die Reihenfolge im Menü = KindBar … KindScatter
  Chart1.Invalidate
End Sub

Handles Sub SaveButton.Action()
  Var f As FolderItem = GetSaveFolderItem("", "diagramm.png")
  If f <> Nil Then Chart1.SaveAsPNG(f, 1200, 700)
End Sub
```

### 04 Live-Daten

Ein `Timer` fügt jede halbe Sekunde einen Messwert hinzu, das Diagramm behält die letzten 60.
Feste Wertachse 0 … 100, Pause-Knopf.

![04 Live-Daten](img/screenshot-04-livedaten.png)

```basic
Handles Sub Ticker.Action()
  mTemp.Add(neuerWert)
  Chart1.Chart.Categories.Add(Str(mTick))
  While Chart1.Chart.Categories.LastIndex >= 60
    Chart1.Chart.Categories.RemoveAt(0)
    mTemp.Values.RemoveAt(0)
  Wend
  Chart1.Invalidate
End Sub
```

### 05 Liste und Diagramm

Eine `ListBox` und ein Balkendiagramm mit denselben Daten: Die gewählte Zeile wird im
Diagramm hervorgehoben (`ShowTooltipFor`), ein Klick auf einen Balken wählt die Zeile.

![05 Liste und Diagramm](img/screenshot-05-verknuepft.png)

```basic
Handles Sub Table.SelectionChanged()
  If Table.SelectedRowIndex < 0 Then
    Chart1.HideTooltip
  Else
    Chart1.ShowTooltipFor(0, Table.SelectedRowIndex)
  End If
End Sub

Handles Sub Chart1.PointClicked(seriesIndex As Integer, pointIndex As Integer)
  Table.SelectedRowIndex = pointIndex
End Sub
```

---

## 8. Tipps und Grenzen

- **Neu zeichnen:** Nach Änderungen `Chart1.Invalidate` aufrufen.
- **Viele Werte:** Linien ohne Punkte (`ShowMarkers = False`) sehen ab etwa 50 Werten ruhiger aus.
- **Drucken:** `chart.DrawAt(g, x, y, w, h)` mit dem `Graphics` der Druckseite.
- **Mehrere Diagramme, eine Datei:** `New Picture(w, h)` anlegen und mehrmals `DrawAt` aufrufen.
- **Senkrechter Text:** Der Y-Achsentitel wird über ein pixelweise gedrehtes Bild gezeichnet,
  weil gedrehter Text in tsbNeoBasic 27.0.0 abgeschnitten wird (Fehler der Laufzeit, gemeldet).
  Auf Bildschirmen mit Skalierung 2 kann dieser Titel daher etwas weicher aussehen als der übrige Text.
- **Nicht enthalten:** zweite Wertachse, logarithmische Achse, Animationen, Zoomen/Verschieben,
  gedrehte Kategorienamen (zu lange Namen werden ausgedünnt).
