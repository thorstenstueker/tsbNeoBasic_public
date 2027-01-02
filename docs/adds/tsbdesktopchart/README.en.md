# tsbDesktopChart – charts for tsbNeoBasic

Charts for tsbNeoBasic programs: columns, bars, stacked columns, lines, areas,
stacked areas, pie, ring (donut), scatter (XY) and combinations of these. With title,
legend, axis titles, values on the columns, tooltip under the mouse, clicking on values, light
and dark appearance and export as PNG.

**Pure tsbNeoBasic source code.** No shared object, no DLL and no dylib is loaded.
The files are compiled firmly into the program when building; there is no further file next to the
program.

Version 27.0.0 (since 2026-12-30, previously 1.0.0; 2026-12-12), tested with tsbNeoBasic 27.0.0 on Linux x64 (GTK 3).

![Dashboard](img/screenshot-02-dashboard.png)

---

## Contents

1. [Including](#1-including)
2. [Quick start](#2-quick-start)
3. [Chart kinds](#3-chart-kinds)
4. [Reference: TsbChart](#4-reference-tsbchart)
5. [Reference: TsbChartSeries](#5-reference-tsbchartseries)
6. [Reference: TsbChartView](#6-reference-tsbchartview)
7. [Examples with screenshots](#7-examples-with-screenshots)
8. [Tips and limits](#8-tips-and-limits)

---

## 1. Including

Copy the files from this folder into the folder of your own project, if you like into a
subfolder such as `Chart/`. tsbNeoBasic automatically takes every `.tsbnb` file below the project folder
into the project; no entry in the `.tsbnbproj` is necessary.

| File | Content | Project type |
|---|---|---|
| `TsbChart.tsbnb` | the chart: data, settings, drawing, PNG export | all (Desktop, console, Web) |
| `TsbChartSeries.tsbnb` | one data series | all |
| `TsbChartView.tsbnb` | the control for windows (`Inherits Canvas`): tooltip, click, size | Desktop only |

```text
MeinProjekt/
  MeinProjekt.tsbnbproj
  App.tsbnb
  MainWindow.tsbnb
  Chart/
    TsbChart.tsbnb
    TsbChartSeries.tsbnb
    TsbChartView.tsbnb      (only in Desktop projects)
```

In console and Web projects **leave out `TsbChartView.tsbnb`**, because there is no
`Canvas` there. Pictures are created there with `TsbChart` (`ToPicture`, `SaveAsPNG`).

The folder `img/` does **not** belong in the project. It only contains the pictures of this manual.

---

## 2. Quick start

### In a window

Create a `TsbChartView` in the layout of the window, in the layout editor or as text:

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

![Simple](img/screenshot-01-einfach.png)

After every change to data or settings call **`Chart1.Invalidate`** so that it is
redrawn.

### Without a window (PNG file)

```basic
Var c As New TsbChart
c.Kind = TsbChart.KindLine
c.Title = "Temperatur"
c.SetCategories("Jan", "Feb", "Mär", "Apr")
Call c.AddSeries("2026", 1.2, 2.5, 5.8, 9.9)
c.SaveAsPNG(SpecialFolder.Desktop.Child("temperatur.png"), 800, 480)
```

---

## 3. Chart kinds

`c.Kind = …`; every kind can also be given to individual series (see combination).

| Constant | Kind | Picture |
|---|---|---|
| `TsbChart.KindBar` | columns (several series side by side) | ![](img/bar.png) |
| `TsbChart.KindHorizontalBar` | bars (horizontal) | ![](img/hbar.png) |
| `TsbChart.KindStackedBar` | stacked columns | ![](img/stacked.png) |
| `TsbChart.KindLine` | lines (straight, smooth, dashed) | ![](img/line.png) |
| `TsbChart.KindArea` | areas | ![](img/area.png) |
| `TsbChart.KindStackedArea` | stacked areas | – |
| `TsbChart.KindPie` | pie | ![](img/pie.png) |
| `TsbChart.KindDonut` | ring with the total in the middle | ![](img/donut.png) |
| `TsbChart.KindScatter` | scatter (XY points) | ![](img/scatter.png) |
| Combination | columns with a line, dark appearance | ![](img/combo-dark.png) |

**Combination:** the chart has one kind, individual series another:

```basic
c.Kind = TsbChart.KindBar
Call c.AddSeries("Bestellungen", 320, 280, 410, 390)
Var ziel As TsbChartSeries = c.AddSeries("Ziel", 300, 320, 340, 380)
ziel.Kind = TsbChart.KindLine
ziel.Dashed = True
```

`KindBar`, `KindStackedBar`, `KindLine`, `KindArea` and
`KindStackedArea` can be combined. Pie, ring, scatter and bars always apply to the whole chart.

**Pie and ring** show the **first visible series**. Its values are the slices; the names
of the slices are in `Categories`. Values ≤ 0 are left out.

**Scatter:** create points with `AddPoint(x, y)`:

```basic
c.Kind = TsbChart.KindScatter
Var s As New TsbChartSeries("Messung")
s.AddPoint(160, 58)
s.AddPoint(172, 70)
c.AddExistingSeries(s)
```

---

## 4. Reference: TsbChart

### Data

| Member | Description |
|---|---|
| `Kind As Integer` | kind of the chart (`KindBar` …), default `KindBar` |
| `Categories() As String` | names along the category axis or of the pie slices |
| `Series() As TsbChartSeries` | the data series |
| `SetCategories(ParamArray names As String)` | sets all categories: `c.SetCategories("Jan", "Feb")` |
| `AddSeries(name, ParamArray values As Double) As TsbChartSeries` | creates a series and returns it |
| `AddExistingSeries(s As TsbChartSeries)` | appends a finished series |
| `SeriesNamed(name) As TsbChartSeries` | series with this name or `Nil` |
| `SeriesCount() As Integer` | number of series |
| `ClearData()` | removes series and categories, the settings remain |

### Texts and numbers

| Member | Description |
|---|---|
| `Title`, `Subtitle As String` | heading and subtitle |
| `XAxisTitle`, `YAxisTitle As String` | axis titles (the Y title is vertical) |
| `ValueFormat As String` | format of the values (as `Format`), default `"#,##0.##"` |
| `XValueFormat As String` | format of the x values for scatter |
| `ValueSuffix As String` | appended to every value, e.g. `" €"`, `" %"`, `" kWh"` |
| `DecimalSeparator`, `ThousandsSeparator As String` | default German: `","` and `"."` (→ `1.234,5`). English: `"."` and `","` |
| `CenterText`, `CenterCaption As String` | ring: large and small text in the middle (empty: total and name of the series) |
| `FormatValue(v) As String` | value as text with format, separators and suffix |
| `FormatNumber(v, format) As String` | `Format` with the configured separators |

### Appearance

| Member | Default | Description |
|---|---|---|
| `LegendPosition As Integer` | `LegendBottom` | `LegendNone`, `LegendTop`, `LegendBottom`, `LegendRight` |
| `ShowGrid As Boolean` | `True` | grid lines of the value axis |
| `ShowCategoryGrid As Boolean` | `False` | grid lines between the categories |
| `ShowValues As Boolean` | `False` | value on every column or point, in pie and ring instead of percent |
| `ShowPercentages As Boolean` | `True` | pie and ring: percent on the slices |
| `ColorByCategory As Boolean` | `False` | one series: every column in its own color, the legend then shows the categories |
| `AutoScale As Boolean` | `True` | `False`: value axis from `AxisMinimum` to `AxisMaximum` |
| `AxisMinimum`, `AxisMaximum As Double` | 0, 100 | fixed value axis |
| `XAutoScale`, `XAxisMinimum`, `XAxisMaximum` | | the same for the x axis of the scatter chart |
| `BarGap As Double` | 0.3 | free share between column groups (0 … 0.9) |
| `BarRadius As Double` | 3 | corner radius of the columns in pixels, 0 = square |
| `DonutHole As Double` | 0.58 | size of the hole in the ring (0.2 … 0.9 of the radius) |
| `Padding As Double` | 16 | margin in pixels |
| `FontName As String` | `"System"` | font of all texts |
| `FontSize As Double` | 12 | base size in points, the title is 1.45 times as large |

The value axis automatically gets “round” steps (1, 2, 2.5, 5 × 10ⁿ). Columns and areas
always start at 0. Category names that stand too close are thinned out.

### Colors

| Member | Description |
|---|---|
| `ApplyTheme(dark As Boolean)` | light or dark colors for background, texts, grid, tooltip (the palette stays) |
| `IsDark As Boolean` | `True` after `ApplyTheme(True)` |
| `Palette() As Color` | colors of the series or slices in order, repeats |
| `SetPalette(ParamArray colors As Color)` | own palette: `c.SetPalette(&c003F5C, &cFFA600)` |
| `UseDefaultPalette()` | back to the 10 default colors |
| `BackgroundColor`, `TextColor`, `SubtleTextColor`, `GridColor`, `AxisColor`, `TooltipBackground`, `TooltipTextColor` | can be set individually (after `ApplyTheme`) |
| `FillBackground As Boolean` | `False`: do not fill the background (transparent in `ToPicture`) |
| `ColorOfSeries(i) As Color`, `PaletteColor(i) As Color` | color of a series or palette color |
| `Lighter(c, anteil)`, `Darker(c, anteil)` (Shared) | lighten/darken a color |

A series can have a fixed color: `s.SetColor(&c2F6FDE)`.

### Output

| Member | Description |
|---|---|
| `Draw(g As Graphics, width, height)` | draws into any `Graphics` from (0, 0), e.g. in the `Paint` of your own canvas or when printing |
| `DrawAt(g, x, y, width, height)` | draws into a section, e.g. several charts on one printed page |
| `ToPicture(width, height) As Picture` | the chart as a picture |
| `SaveAsPNG(f As FolderItem, width, height)` | save as a PNG file |

### Tooltip and hits (for your own controls)

| Member | Description |
|---|---|
| `HitTest(x, y, ByRef series, ByRef point) As Boolean` | which value lies at (x, y) in the last `Draw`? |
| `TooltipText(series, point) As String` | text of the tooltip (lines separated by `Chr(10)`) |
| `TooltipAnchor(series, point, ByRef x, ByRef y) As Boolean` | where the tooltip points |
| `DrawTooltip(g, text, x, y, width, height)` | draws a tooltip |
| `HighlightSeries`, `HighlightPoint As Integer` | highlighted value (-1 = none) |
| `CategoryName(i) As String` | name of category i |

---

## 5. Reference: TsbChartSeries

| Member | Default | Description |
|---|---|---|
| `Name As String` | | in legend and tooltip |
| `Values() As Double` | | the values, one per category |
| `XValues() As Double` | | scatter: x values (empty: 0, 1, 2 …) |
| `Kind As Integer` | -1 | own kind for combinations, -1 = kind of the chart |
| `Visible As Boolean` | `True` | `False`: not drawn, not in the legend |
| `LineWidth As Double` | 2.5 | line width |
| `ShowMarkers As Boolean` | `True` | points on lines and areas |
| `MarkerSize As Double` | 7 | diameter of the points |
| `Smooth As Boolean` | `False` | smooth curve (Catmull-Rom) instead of straight segments |
| `Dashed As Boolean` | `False` | dashed line |
| `ConnectPoints As Boolean` | `False` | scatter: connect the points in order |
| `Constructor(name = "")` | | `New TsbChartSeries("Umsatz")` |
| `Add(v)`, `AddValues(ParamArray v)` | | append values |
| `AddPoint(x, y)` | | scatter: append a point |
| `Clear()` | | remove all values |
| `Count() As Integer`, `ValueAt(i)`, `XAt(i)` | | read |
| `SetColor(c)`, `ResetColor()`, `HasColor()`, `FixedColor()` | | fixed color instead of palette |

Values may be changed directly in the array (`s.Values(3) = 42`, `s.Values.RemoveAt(0)`);
redraw afterwards.

---

## 6. Reference: TsbChartView

`Class TsbChartView Inherits Canvas`, only for Desktop projects.

| Member | Description |
|---|---|
| `Chart As TsbChart` | the chart shown (created on first access, can be replaced) |
| `ShowTooltips As Boolean` | default `True`: highlight the value under the mouse and show the tooltip |
| `FollowSystemAppearance As Boolean` | default `False`. `True`: light/dark follows the system (`IsDarkMode`) |
| `ShowTooltipFor(series, point)` | highlight a value by code and show the tooltip (e.g. for the selected row of a list) |
| `HideTooltip()` | remove the highlighting |
| `SaveAsPNG(f, width = 0, height = 0)` | save as PNG (0 = size of the control), without highlighting |
| `ToPicture() As Picture` | picture in the size of the control |
| Event `PointClicked(seriesIndex, pointIndex)` | a value was clicked |
| Event `PointHovered(seriesIndex, pointIndex)` | the mouse has come onto a value (-1, -1: away from it) |

```basic
Handles Sub Chart1.PointClicked(seriesIndex As Integer, pointIndex As Integer)
  Var t As String = Chart1.Chart.TooltipText(seriesIndex, pointIndex)
  Status.Text = t.ReplaceAll(Chr(10), " – ")
End Sub
```

`TsbChartView` handles `Paint`, `MouseMove`, `MouseExit` and `MouseDown` itself. For clicks
use the events `PointClicked` and `PointHovered`. With `Anchor` the size follows the
window; drawing is always at the current size.

---

## 7. Examples with screenshots

The example projects are in the source folder of tsbDesktopChart under `Examples/`. Each
example has its own copy of the files in `Chart/`, exactly like a project of your own.
Building and starting:

```sh
tsbneobasic run Examples/01_Einfach
```

### 00 PNGExport (console)

Without a window: writes all chart kinds as PNG into a folder
(`PNGExport /pfad/zum/ordner`). The pictures in [section 3](#3-chart-kinds) come from it.

### 01 Einfach (simple)

One window, one chart, about 15 lines of code (see [Quick start](#2-quick-start)).

![01 Simple](img/screenshot-01-einfach.png)

### 02 Dashboard

Four charts in a 2×2 grid that grow with the window: columns with a dashed
plan line, smooth area, ring with the legend on the right, stacked columns. Follows the light or
dark appearance of the system.

![02 Dashboard](img/screenshot-02-dashboard.png)

```basic
Var goal As TsbChartSeries = c.AddSeries("Plan", 80, 80, 85, 90, 95, 100)
goal.Kind = TsbChart.KindLine
goal.Dashed = True
goal.ShowMarkers = False
' …
Sales.FollowSystemAppearance = True
```

### 03 Interaktiv (interactive)

The same data in every chart kind: choose the kind in the popup, toggle values, smooth lines, dark
appearance and legend position, click a value (shown at the bottom), save as PNG.

![03 Interactive](img/screenshot-03-interaktiv.png)

```basic
Handles Sub KindMenu.SelectionChanged()
  Chart1.Chart.Kind = KindMenu.SelectedRowIndex   ' the order in the menu = KindBar … KindScatter
  Chart1.Invalidate
End Sub

Handles Sub SaveButton.Action()
  Var f As FolderItem = GetSaveFolderItem("", "diagramm.png")
  If f <> Nil Then Chart1.SaveAsPNG(f, 1200, 700)
End Sub
```

### 04 Live data

A `Timer` adds a measured value every half second; the chart keeps the last 60.
Fixed value axis 0 … 100, pause button.

![04 Live data](img/screenshot-04-livedaten.png)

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

### 05 List and chart

A `ListBox` and a bar chart with the same data: the selected row is highlighted in the
chart (`ShowTooltipFor`), a click on a bar selects the row.

![05 List and chart](img/screenshot-05-verknuepft.png)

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

## 8. Tips and limits

- **Redrawing:** call `Chart1.Invalidate` after changes.
- **Many values:** lines without points (`ShowMarkers = False`) look calmer from about 50 values on.
- **Printing:** `chart.DrawAt(g, x, y, w, h)` with the `Graphics` of the printed page.
- **Several charts, one file:** create a `New Picture(w, h)` and call `DrawAt` several times.
- **Vertical text:** the Y axis title is drawn via a picture rotated pixel by pixel,
  because rotated text is cut off in tsbNeoBasic 27.0.0 (runtime error, reported).
  On screens with scaling 2 this title can therefore look somewhat softer than the rest of the text.
- **Not included:** second value axis, logarithmic axis, animations, zooming/panning,
  rotated category names (names that are too long are thinned out).
