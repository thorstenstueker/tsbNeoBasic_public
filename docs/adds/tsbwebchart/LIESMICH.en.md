# tsbwebchart – charts for tsbNeoBasic web programs (Prelude extension)

Version 27.0.0 (since 2026-12-30, previously without a number; `TsbChart` and `TsbChartSeries`
are the same files as in tsbdesktopchart 27.0.0) · requirement: tsbNeoBasic 27.0.0 or newer ·
project type: Web (Web 1)

The same charts as tsbdesktopchart, in the browser: the control `TsbWebChartView`
(a `WebImageView`, drawn on the server). No JavaScript, no library.

## Including it

Copy the folder `tsbwebchart/` from `addInstall/` into the project folder of the Web project (next to the `.tsbnbproj`).
tsbNeoBasic automatically compiles every `.tsbnb` file below the project folder.

| File | Content |
|---|---|
| `Chart/TsbChart.tsbnb` | the chart (same as in tsbdesktopchart) |
| `Chart/TsbChartSeries.tsbnb` | one data series (same as in tsbdesktopchart) |
| `Chart/TsbWebChartView.tsbnb` | the control for web pages |

## Dependencies – IMPORTANT

- **Requires:** nothing.
- **Not together with tsbdesktopchart** in one project: both contain `TsbChart` and
  `TsbChartSeries`.

## Documentation

| File | Content |
|---|---|
| `README.en.md` | manual for the web: installing, `TsbWebChartView`, differences from the desktop |
| `ROADMAP.md` | open points W-1 to W-3 (mouse events, fixed size, text measures) |
| `docs/tsbchart-referenz/README.en.md` | **reference of `TsbChart` and `TsbChartSeries`** (title, axes, legend, colors, number format, chart kinds): the manual of tsbdesktopchart 27.0.0, sections 3–5 apply here unchanged; `TsbChartView` there is the desktop counterpart of `TsbWebChartView` |

`README.en.md` names `Examples/`: the example projects are in the source repository
tsbWebChart, not in this package.

Note for AI assistants: before writing code, read `README.en.md` and `docs/tsbchart-referenz/README.en.md`. Do not anchor charts right/bottom,
change the size with `SetSize`. Call `Invalidate` after changes.

Not included: example projects, tools, project files.
