# tsbplot_desktop – plotting measured values for tsbNeoBasic (Prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.0.0) · requirement: tsbNeoBasic 27.0.0 or newer · project type: Desktop (console: delete `TsbPlotView.tsbnb`, `TsbPlot` draws into pictures)

Control `TsbPlotView` (`Inherits Canvas`, cursor follows the mouse) with the drawing core `TsbPlot` and `TsbPlotTrace`: X and Y scale
can be set, one or more measurement traces, **scope mode** (always from the start to the end of the
scale, then from the beginning again) and **time mode** (from the start to the end of measuring time; scrolling, growing
or fixed). Values can be appended at any time.

## Including it

Copy the folder `tsbplot_desktop/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic automatically compiles every `.tsbnb` file below the project folder. Then in the layout:

```text
Control Plot1 As TsbPlotView
```

```basic
Var p As TsbPlot = Plot1.Plot
p.Mode = TsbPlot.ModeScope
p.SetXScale(0, 10)
p.SetYScale(-6, 6)
Var u As TsbPlotTrace = p.AddTrace("U1", "V")
u.SampleInterval = 0.01
u.Add(3.2)                 ' or p.AddValues(w1, w2) for all traces
Plot1.Invalidate
```

## Dependencies

- **Requires:** nothing.
- **Never together with another tsbPlot package** (tsbplot_desktop, tsbplot_web, tsbplot_mobile)
  in one project: all contain `TsbPlot` and `TsbPlotTrace`.
- Gets along with all other tsbNeoAdds modules (also tsbdesktopchart/tsbwebchart, tsbgauges_*).

## Documentation

| File | Content |
|---|---|
| `README.en.md` | overview, quick start |
| `docs/referenz.en.md` | all members, the modes in detail, recipes |
| `ROADMAP.md` | state, decisions, limits, findings with risk assessment |

Note for AI assistants: before writing code with tsbPlot, read `docs/referenz.en.md` (section “Notes for
AI assistants”). After appending values call `Plot1.Invalidate`, live data with a `Timer`.

Not included: tests, example projects, tools (see source folder `tsbPlot/` in tsbNeoAdds).
