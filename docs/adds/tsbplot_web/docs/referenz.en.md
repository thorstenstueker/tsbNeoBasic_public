# tsbPlot – reference

As of 27.0.0 · tsbNeoBasic 27.0.0 or newer

* [Terms](#terms)
* [The modes in detail](#the-modes-in-detail)
* [TsbPlot](#tsbplot)
* [TsbPlotTrace](#tsbplottrace)
* [TsbPlotView (Desktop)](#tsbplotview-desktop)
* [TsbWebPlotView (Web)](#tsbwebplotview-web)
* [TsbMobilePlotView (Mobile)](#tsbmobileplotview-mobile)
* [Recipes](#recipes)
* [Notes for AI assistants](#notes-for-ai-assistants)

---

## Terms

- **Plot** (`TsbPlot`): scales, settings, colors, the traces and the drawing code. Draws onto
  any `Graphics` (window, picture, mobile canvas).
- **Trace** (`TsbPlotTrace`): one measurement trace, the values with their times.
- **Time**: a number in the unit of the X scale (e.g. seconds). The times of a trace must
  not decrease.
- **Control**: `TsbPlotView`, `TsbWebPlotView`, `TsbMobilePlotView`; each has the property
  `Plot As TsbPlot`. Call `Invalidate` after changing data or settings.

## The modes in detail

### Scope (`Mode = TsbPlot.ModeScope`)

The X scale `XMinimum … XMaximum` is the width of one sweep, `XSpan` = `XMaximum -
XMinimum`. A value with the time `t` lies in sweep `k = Floor((t - XMinimum) / XSpan)` and is
drawn at `x = t - k × XSpan`.

- The **beam** stands at the newest value of all traces (`BeamPosition`). To its left is the
  current sweep.
- To the right of the beam is the **previous sweep**, except for a gap of `ScopeGap` (share of the
  scale, default 0.02) directly in front of the beam.
- `ScopeClearOnWrap = True`: to the right of the beam the picture is empty, every sweep starts on an empty
  picture.
- The axis labels show the position within the sweep (`XMinimum … XMaximum`). The cursor shows the
  real time of the value at this position (`TimeAtScaleX`).

### Time (`Mode = TsbPlot.ModeTime`)

The traces run from the first value to the newest value (end of measuring time). As long as the measurement is within
the X scale, the plot shows `XMinimum … XMaximum`. After that it depends on `TimeBehavior`:

| `TimeBehavior` | visible range when the newest value is beyond `XMaximum` |
|---|---|
| `TsbPlot.TimeScroll` (default) | `LatestTime - XSpan … LatestTime`: the window keeps its width and follows |
| `TsbPlot.TimeExpand` | `XMinimum … LatestTime`: everything since the start, the scale grows |
| `TsbPlot.TimeFixed` | `XMinimum … XMaximum`: newer values cannot be seen |

### Many values

If there are more values in the picture than 3 × the pixels in width, tsbPlot draws the smallest
and largest value per pixel column (min/max). Peaks are not lost, drawing stays fast. Points
(`ShowMarkers`) are then omitted. Each trace keeps at most `MaxPoints` values (default 100,000), the
oldest are dropped.

---

## TsbPlot

### Constants

| Name | Value | Meaning |
|---|---|---|
| `ModeScope`, `ModeTime` | 0, 1 | mode |
| `TimeScroll`, `TimeExpand`, `TimeFixed` | 0, 1, 2 | behavior in time mode |

### Data

| Member | Description |
|---|---|
| `Traces() As TsbPlotTrace` | the traces in drawing order |
| `AddTrace(name = "", unit = "") As TsbPlotTrace` | new trace |
| `RemoveTrace(t)`, `RemoveAllTraces()`, `TraceCount() As Integer` | remove, count traces |
| `ClearValues()` | delete all values of all traces (traces remain) |
| `AddValues(ParamArray values As Double)` | one value per trace (order of `Traces`), each `SampleInterval` after the last one. Fewer values than traces: the others get nothing; more: the rest is ignored |
| `AddValuesAt(t, ParamArray values As Double)` | one value per trace at time `t` |
| `HasValues() As Boolean` | any trace has values |
| `LatestTime() As Double` | time of the newest value of all traces (`XMinimum` without values) |

### Mode and scales

| Member | Default | Description |
|---|---|---|
| `Mode As Integer` | `ModeTime` | mode |
| `TimeBehavior As Integer` | `TimeScroll` | time mode: see above |
| `XMinimum`, `XMaximum As Double` | 0, 10 | X scale (time) |
| `YMinimum`, `YMaximum As Double` | -1, 1 | Y scale (values) |
| `SetXScale(min, max)`, `SetYScale(min, max)` | | set both limits; `max <= min` raises `InvalidArgumentException`. `SetYScale` switches `YAutoScale` off |
| `YAutoScale As Boolean` | False | Y scale follows the visible values, rounded to grid steps |
| `XDivisions`, `YDivisions As Integer` | 0 | number of equal parts (e.g. 10 × 8 as on an oscilloscope). 0: steps 1-2-5 × 10ⁿ fitting the size |
| `XSpan() As Double` | | `XMaximum - XMinimum` (1 if invalid) |

### Scope

| Member | Default | Description |
|---|---|---|
| `ScopeClearOnWrap As Boolean` | False | new sweep on an empty picture |
| `ScopeGap As Double` | 0.02 | gap in front of the beam (share of the scale, 0 … 0.5) |
| `ShowBeam As Boolean` | True | thin line at the beam |
| `SweepNumber() As Integer` | | number of the current sweep |
| `BeamPosition() As Double` | | position of the beam on the X scale |

### What is shown, conversion

| Member | Description |
|---|---|
| `ViewMinimum()`, `ViewMaximum() As Double` | visible X range |
| `TimeAtScaleX(x) As Double` | time of the values at position `x` of the X scale (Scope: left of the beam the current sweep, right the previous one) |
| `IsTimeShown(t) As Boolean` | values of time `t` are visible |
| `ValueAtScaleX(trace, x, ByRef value) As Boolean` | the value of a trace shown at position `x` (nearest one); False if none is shown there |
| `ShownYMinimum()`, `ShownYMaximum() As Double` | Y range of the last `Draw` (with `YAutoScale` the chosen one) |
| `XToPixel(x)`, `PixelToX(px)`, `YToPixel(v)`, `PixelToY(py)` | conversion scale ↔ pixels (after `Draw`) |
| `IsInPlot(px, py) As Boolean` | pixel lies in the drawing area |
| `PlotLeft`, `PlotTop`, `PlotWidth`, `PlotHeight As Double` | drawing area of the last `Draw` (read only) |

### Texts and appearance

| Member | Default | Description |
|---|---|---|
| `Title`, `XTitle`, `YTitle As String` | "" | heading, axis titles (Y vertical) |
| `XFormat`, `YFormat As String` | `"#,##0.###"` | format of the labels and values (`Format`) |
| `DecimalSeparator`, `ThousandsSeparator As String` | `","`, `"."` | German; English `"."`, `","` |
| `FormatNumber(v, fmt) As String` | | `Format` with these separators |
| `ShowGrid`, `ShowLegend As Boolean` | True | grid, legend (traces with names) |
| `LegendShowValues As Boolean` | False | newest value in the legend |
| `ShowCursor As Boolean`, `CursorX As Double` | False | cursor line at `CursorX` (X scale) with a box of the values of all traces. The controls set this themselves (mouse, click, finger) |
| `Padding As Double` | 10 | margin |
| `FontName As String`, `FontSize As Double` | "System", 11 | font |

### Colors

| Member | Description |
|---|---|
| `ApplyTheme(dark As Boolean)` | light or dark colors (sets all colors and `Palette`) |
| `ApplyScopeTheme()` | oscilloscope: bright traces on black, green grid |
| `BackgroundColor`, `PlotBackgroundColor`, `TextColor`, `SubtleTextColor`, `GridColor`, `AxisColor`, `BeamColor`, `CursorColor`, `BoxBackground As Color` | individual colors |
| `FillBackground As Boolean` | False: do not fill the background |
| `Palette() As Color` | colors of the traces in order (repeats) |
| `TraceColor(i) As Color` | color of trace `i` (fixed color or palette) |
| `IsDark As Boolean` | after `ApplyTheme(True)` / `ApplyScopeTheme` |

### Drawing

| Member | Description |
|---|---|
| `Draw(g As Graphics, width, height)` | draws into `0, 0, width × height` of `g` (below 20 × 20: nothing) |
| `ToPicture(width, height) As Picture` | as a picture |
| `SaveAsPNG(f As FolderItem, width, height)` | as a PNG file |

---

## TsbPlotTrace

| Member | Default | Description |
|---|---|---|
| `Constructor(name = "", unit = "")` | | |
| `Name`, `Unit As String` | | legend: `Name [Unit]` |
| `Visible As Boolean` | True | False: not drawn, not in the legend (values remain) |
| `LineWidth As Double` | 1.5 | line width (pixels, on mobile dp) |
| `ShowMarkers As Boolean`, `MarkerSize As Double` | False, 5 | point on every value |
| `SampleInterval As Double` | 1 | time step for `Add` |
| `StartTime As Double` | 0 | time of the first value of `Add` |
| `MaxPoints As Integer` | 100,000 | at most this many values, the oldest are dropped; 0: unlimited |
| `Add(value)` | | value at time `LastTime + SampleInterval` (first one: `StartTime`) |
| `AddValues(ParamArray values)` | | several values one after the other like `Add` |
| `AddPoint(t, value)` | | value at time `t`; `t < LastTime` raises `InvalidArgumentException` |
| `Clear()` | | delete all values |
| `Count() As Integer` | | number of values |
| `TimeAt(i)`, `ValueAt(i) As Double` | | value `i` (0 … Count-1); outside 0 |
| `FirstTime()`, `LastTime()`, `LastValue() As Double` | | |
| `IndexFrom(t)`, `IndexAfter(t)`, `NearestIndex(t) As Integer` | | search by time (binary) |
| `SetColor(c)`, `ResetColor()`, `HasColor()`, `FixedColor()` | | fixed color instead of palette |

---

## TsbPlotView (Desktop)

`Class TsbPlotView Inherits Canvas` – package tsbPlot_Desktop.

| Member | Description |
|---|---|
| `Plot As TsbPlot` | the plot (created on first access; assignable) |
| `CursorFollowsMouse As Boolean = True` | cursor line under the mouse, disappears on leaving |
| `FollowSystemAppearance As Boolean` | light/dark follows the system (`ApplyTheme`) |
| `SaveAsPNG(f, w = 0, h = 0)`, `ToPicture() As Picture` | picture in the size of the control |
| Event `PlotClicked(time, value)` | click in the drawing area: time of the value shown there, value of the Y scale |
| Event `CursorMoved(x)` | cursor at position `x` of the X scale |

A control with `Anchor = Left, Top, Right, Bottom` follows the window size. Live data: `Timer`
in the layout (`Control Ticker As Timer`, `Period`, `Mode = 2`), in `Action` append values and
`Plot1.Invalidate`.

## TsbWebPlotView (Web)

`Class TsbWebPlotView Inherits WebImageView` – package tsbPlot_Web. The plot is drawn on the server into a
picture (same code as on the desktop) and shown in the browser.

| Member | Description |
|---|---|
| `Plot As TsbPlot` | the plot |
| `Invalidate()`, `Refresh()` | redraw and send |
| `SetSize(w, h)` | change the size and redraw |
| `PixelScale As Double = 2` | image pixels per page pixel: 2 sharp, 1 smaller pictures (live data) |
| `CursorOnClick As Boolean = True` | a click sets the cursor line, a second click at the same position removes it |
| `SaveAsPNG(f, w, h)`, `ToPicture()`, `ToWebFile(name, w, h) As WebFile` | export, download |
| Event `PlotClicked(time, value)` | click in the drawing area |
| Event `Open()` | after the first drawing |

Limits (as with tsbWebChart): fixed size (the server does not learn of stretching by Lock right/bottom →
`SetSize`); each picture remains a resource of the session for up to 300 s (`TSBNB_WEB_RESOURCE_KEEP`). For
live data use `PixelScale = 1` and do not call `Invalidate` more often than necessary (example: 4 pictures/s with 25
values each). Live data with `WebTimer` (runs in the user's browser).

## TsbMobilePlotView (Mobile)

`Class TsbMobilePlotView Inherits MobileCanvas` – package tsbPlot_Mobile. Measures in dp.

| Member | Description |
|---|---|
| `Plot As TsbPlot` | the plot |
| `CursorFollowsFinger As Boolean = True` | cursor line where the finger is |
| `KeepCursor As Boolean` | cursor stays after lifting the finger |
| `FollowSystemAppearance As Boolean = True` | light/dark follows the app (`App.DarkMode`) |
| `ToPicture(w = 0, h = 0) As Picture` | as a picture |
| Event `PlotTapped(time, value)` | tap in the drawing area |
| Event `CursorMoved(x)` | cursor moved |

Live data: mobile layouts have no timer; create one in code:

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

Mobile apps only run on a device, emulator or simulator (`tsbneobasic build … --target android`).

---

## Recipes

**Oscilloscope look, 10 × 8 grid:**

```basic
p.ApplyScopeTheme
p.XDivisions = 10
p.YDivisions = 8
```

**Real-time time stamps:**

```basic
Private Property mStart As Double      ' in Opening: mStart = System.Microseconds
Var t As Double = (System.Microseconds - mStart) / 1000000
Plot1.Plot.AddValuesAt(t, kanal1, kanal2)
```

**Show a long measurement completely, Y automatically:** `p.Mode = TsbPlot.ModeTime`,
`p.TimeBehavior = TsbPlot.TimeExpand`, `p.YAutoScale = True`.

**New measurement:** `p.ClearValues` (traces and settings remain).

**Picture without a window (console, report):** `p.SaveAsPNG(f, 1200, 600)` – `TsbPlot` and
`TsbPlotTrace` are enough for that (in console projects delete the file of the control).

---

## Notes for AI assistants

- Never two tsbPlot packages in one project; Desktop uses `TsbPlotView`, Web `TsbWebPlotView`, Mobile
  `TsbMobilePlotView`.
- After changing data call `Invalidate` on the **control** (not on the plot).
- `AddPoint` with a time smaller than `LastTime` raises an exception; times must increase (equal
  is allowed).
- `Plot.SetXScale`/`SetYScale` check the limits; direct assignment to `XMinimum` etc. does not.
- Pixel conversions (`XToPixel` …) are only valid after a `Draw`.
- Rotated text: in tsbNeoBasic 27.0.0 not with `Graphics.Rotate` (cut off), see ROADMAP P-1.
