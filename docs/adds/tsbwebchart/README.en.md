# tsbWebChart

Charts for web programs in tsbNeoBasic (Web 1), written only in tsbNeoBasic: no
library, no JavaScript. Same kind and same drawing code as tsbDesktopChart; the
chart looks exactly the same in the browser as on the desktop.

![All chart kinds](docs/img/alle-arten.png)

## Installing

Copy the folder **`Chart/`** into the folder of the Web project. Done: the three files are
compiled with the program.

| File | Content |
|---|---|
| `Chart/TsbChart.tsbnb` | the chart: data, settings, drawing (the same file as in tsbDesktopChart) |
| `Chart/TsbChartSeries.tsbnb` | one data series (the same file as in tsbDesktopChart) |
| `Chart/TsbWebChartView.tsbnb` | the control for web pages (a `WebImageView`) |

Put it on the page and fill it:

```basic
WebPage MainPage
  Layout As WebPage
    Size = 720, 460
    Visible = True
    Control Chart1 As TsbWebChartView
      Frame = 0, 0, 720, 460
      Visible = True
    End Control
  End Layout

  Handles Sub Open()
    Var c As TsbChart = Chart1.Chart
    c.Kind = TsbChart.KindBar
    c.Title = "Umsatz nach Quartal"
    c.SetCategories("Q1", "Q2", "Q3", "Q4")
    Call c.AddSeries("2025", 120, 135, 150, 170)
    Call c.AddSeries("2026", 132, 128, 171, 190)
    Chart1.Invalidate
  End Sub
End WebPage
```

## Chart kinds

Columns (`KindBar`), bars (`KindHorizontalBar`), stacked columns (`KindStackedBar`), lines
(`KindLine`), area (`KindArea`), stacked area (`KindStackedArea`), pie (`KindPie`), ring
(`KindDonut`), scatter (`KindScatter`); a series can have its own kind (columns with a line).

## TsbWebChartView

| Member | Description |
|---|---|
| `Chart As TsbChart` | the chart shown |
| `Invalidate`, `Refresh` | redraw and send to the browser (after changes) |
| `SetSize(w, h)` | change the size and redraw |
| `ShowTooltipFor(s, p)`, `HideTooltip` | highlight a value (e.g. the selected row of a list) |
| `ToWebFile(name, w, h) As WebFile` | the chart as PNG for download (`Call f.Download`; keep the WebFile) |
| `SaveAsPNG(f, w, h)`, `ToPicture` | as a file on the server / as a picture |
| `ShowTooltips As Boolean` | tooltip and highlighting under the mouse (default: on) |
| `PixelScale As Double` | image pixels per page pixel: 2 sharp (default), 1 smaller pictures for live data |
| Event `PointClicked(seriesIndex, pointIndex)` | a value was clicked |
| Event `PointHovered(seriesIndex, pointIndex)` | the mouse came onto a value (-1, -1: gone) |
| Event `Open` | after the first drawing |

Everything else (title, axes, legend, colors, number format, dark scheme) is provided by `TsbChart`, as in
tsbDesktopChart.

## Differences from the desktop

- **Fixed size:** the server does not learn when the browser stretches an anchored control.
  Do not anchor charts right/bottom; change the size in code with `SetSize`.
- **Dark scheme:** the server does not know the appearance of the browser; offer a selection and
  call `Chart.ApplyTheme(True)` (examples 02, 03).
- **Saving:** instead of a file dialog, `ToWebFile` for download (example 03).
- **Mouse events:** `TsbWebChartView` registers them with the browser itself in `Open`
  (`xjListen`), so that they also arrive when the page handles events of the chart
  (`ROADMAP.md`, W-1).

## Examples

| Folder | Content |
|---|---|
| `Examples/00_Alle` | all examples in one program, selection via the menu “Beispiel” at the top left |
| `Examples/01_Einfach` | the smallest web program with a chart |
| `Examples/02_Dashboard` | four charts, switch “Dunkel” |
| `Examples/03_Interaktiv` | every chart kind, options, click, PNG download |
| `Examples/04_LiveDaten` | measured values via a `WebTimer` |
| `Examples/05_Verknuepft` | list and chart show the same data |
| `Examples/06_AlleArten` | all chart kinds one below the other |

Build and start: `tsbneobasic build Examples/00_Alle`, then
`Examples/00_Alle/build/linux-x64/Alle --port=8390` and in the browser `http://localhost:8390/`.

## Tools

- `tools/sync-examples.sh` copies `Chart/` into all examples; `--from-desktop` first fetches
  `TsbChart.tsbnb` and `TsbChartSeries.tsbnb` from `../tsbDesktopChart/Chart/`.
- `tools/screenshots.sh` makes the pictures in `docs/img/` (running examples, headless Chrome
  via `tools/webshot.py`).
