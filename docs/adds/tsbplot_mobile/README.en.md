# tsbPlot – plotting measured values for tsbNeoBasic

Prelude extension for **tsbNeoBasic** (from 27.0.0), built like tsbPostgres and the other
tsbNeoAdds: pure tsbNeoBasic source code, the folder is put into the project and compiled firmly into
the program when building. No installer, no DLL, no JavaScript.

tsbPlot draws measured values over time: X and Y scale can be set, one or more
measurement traces, two modes:

| Mode | Behavior |
|---|---|
| **Scope** (`TsbPlot.ModeScope`) | like an oscilloscope: the traces are always written from the start to the end of the X scale. At the end the beam starts again at the beginning and overwrites the previous sweep (with a small gap in front of the beam) – or clears the picture (`ScopeClearOnWrap`). |
| **Time** (`TsbPlot.ModeTime`) | the traces run from the start of the measurement to the end of measuring time (the newest value). If the measurement runs beyond the X scale: the window scrolls along (`TimeScroll`), the scale grows (`TimeExpand`) or the scale stays fixed (`TimeFixed`). |

Measured values can be added at any time: one by one with a fixed sample rate (`Add`), with their own time
(`AddPoint`) or for all traces at once (`AddValues`, `AddValuesAt`).

![Desktop, scope mode](docs/img/desktop-scope.png)

## Three packages

| Package | Control | Project type |
|---|---|---|
| **tsbPlot_Desktop** | `TsbPlotView` (`Inherits Canvas`), cursor follows the mouse | Desktop; in console projects delete `TsbPlotView.tsbnb` and create pictures with `TsbPlot` |
| **tsbPlot_Web** | `TsbWebPlotView` (`Inherits WebImageView`), a click sets the cursor | Web |
| **tsbPlot_Mobile** | `TsbMobilePlotView` (`Inherits MobileCanvas`), cursor follows the finger | Mobile (Android, iOS) |

All three contain the same drawing core `TsbPlot` and `TsbPlotTrace`: a plot looks the same in the browser
and on the phone as on the desktop. **That is why two tsbPlot packages never belong in the same
project** (the classes would exist twice). tsbPlot gets along with tsbdesktopchart/tsbwebchart (no
identical class names).

| Web | Mobile (Android, finger on the plot) |
|---|---|
| ![Web, time mode](docs/img/web-time.png) | ![Mobile](docs/img/mobile-scope.png) |

## Including it

1. Unpack the zip of the package (`dist/tsbPlot_Desktop-<version>.zip`, `…_Web…`, `…_Mobile…`) **in
   the project folder**, that is, next to the `.tsbnbproj`.
2. Put a control on the window / page / screen:

```text
Control Plot1 As TsbPlotView          ' Desktop
Control Plot1 As TsbWebPlotView       ' Web
Control Plot1 As TsbMobilePlotView    ' Mobile
```

3. Build. New version: delete the folder of the package, unpack the new zip, build again.

## Quick start

```basic
Handles Sub Opening()
  Var p As TsbPlot = Plot1.Plot
  p.Mode = TsbPlot.ModeScope          ' or TsbPlot.ModeTime
  p.SetXScale(0, 10)                  ' X: 0 … 10 s
  p.SetYScale(-6, 6)                  ' Y: -6 … 6 V   (or p.YAutoScale = True)
  p.XTitle = "Zeit [s]"
  p.YTitle = "Spannung [V]"
  Var u1 As TsbPlotTrace = p.AddTrace("U1", "V")
  Var u2 As TsbPlotTrace = p.AddTrace("U2", "V")
  u1.SampleInterval = 0.01            ' 100 values per second
  u2.SampleInterval = 0.01
End Sub

Handles Sub Ticker.Action()           ' Timer (Desktop, Mobile) or WebTimer (Web)
  Plot1.Plot.AddValues(LeseKanal(1), LeseKanal(2))   ' one value per trace
  Plot1.Invalidate
End Sub
```

Values with their own time (e.g. time stamps of the measuring device in seconds since the start):

```basic
u1.AddPoint(t, wert)                  ' t must not be smaller than u1.LastTime
Plot1.Plot.AddValuesAt(t, w1, w2)     ' all traces at the same time
```

The time is a number in the unit of the X scale (usually seconds). For real time:
`(System.Microseconds - start) / 1000000`.

## Documentation

| File | Content |
|---|---|
| [docs/referenz.en.md](docs/referenz.en.md) | all classes and members, modes in detail, controls per platform |
| ROADMAP.md | state, decisions, limits, findings with risk assessment |

## Structure of the repository

| Folder/file | Content |
|---|---|
| `Source/Core/` | **master** of the drawing core: `TsbPlot.tsbnb`, `TsbPlotTrace.tsbnb` |
| `Source/Desktop/`, `Source/Web/`, `Source/Mobile/` | the controls per platform |
| `Tests/CoreTest/` | console test project (`@Test`) of the core and sample pictures |
| `Examples/Desktop|Web|Mobile/01_Messung/` | example per platform: two traces, 100 values/s, mode selection |
| `tools/sync.sh` | copies `Source/` into tests and examples (never change their `Plot/` folders by hand) |
| `tools/package.sh` | builds the three packages into `dist/` |
| `tools/screenshots.sh`, `tools/webshot.py` | pictures for the documentation (`docs/img/`) |
| `tools/liesmich/` | templates of the `LIESMICH.en.md` per package |

## Testing and building

```sh
tools/sync.sh                                        # Source/ → tests and examples
tsbneobasic test Tests/CoreTest                      # tests of the core
Tests/run-tests.sh                                   # plus operation on the desktop and in Chrome
tsbneobasic run Tests/CoreTest -- /tmp/plots         # sample pictures of all modes as PNG
tsbneobasic build Examples/Desktop/01_Messung
tsbneobasic build Examples/Web/01_Messung
tsbneobasic build Examples/Mobile/01_Messung --target android
tools/package.sh 27.0.0                              # dist/tsbPlot_*-27.0.0.zip + SHA256SUMS
```

Mobile projects only run on a device, Android emulator or iOS simulator, not as a desktop window.
