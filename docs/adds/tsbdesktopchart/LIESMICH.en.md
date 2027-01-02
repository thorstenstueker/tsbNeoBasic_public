# tsbdesktopchart – charts for tsbNeoBasic desktop programs (Prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.0.0) · requirement: tsbNeoBasic 27.0.0 or newer · project types: Desktop; without
`TsbChartView` also console (pictures/PNG)

Columns, bars, stacked, lines, areas, pie, ring, scatter and combinations, with tooltip,
click, light/dark and PNG export. Pure tsbNeoBasic source code.

## Including it

Copy the folder `tsbdesktopchart/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic automatically compiles every `.tsbnb` file below the project
folder.

| File | Project type |
|---|---|
| `Chart/TsbChart.tsbnb` | all |
| `Chart/TsbChartSeries.tsbnb` | all |
| `Chart/TsbChartView.tsbnb` | **Desktop only** (`Inherits Canvas`): delete in console projects |

## Dependencies – IMPORTANT

- **Requires:** nothing.
- **Not together with tsbwebchart** in one project: both contain `TsbChart` and
  `TsbChartSeries` (the same files). For web programs take tsbwebchart.

## Documentation

| File | Content |
|---|---|
| `README.en.md` | **complete manual** with the reference of all classes, examples and pictures (`img/`) |
| `ROADMAP.md` | state, decisions, open points |

`README.en.md` names `Examples/`: the example projects are in the source repository tsbDesktopChart,
not in this package.

Note for AI assistants: before writing code with `TsbChart` or `TsbChartView`, read `README.en.md` (sections
4–6 are the reference). Call `Invalidate` after every change.

Not included: example projects, tools, project files.
