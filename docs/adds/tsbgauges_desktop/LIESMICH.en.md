# tsbgauges_desktop – gauges for tsbNeoBasic (Prelude extension)

Version 27.0.1 (since 2026-12-31, previously 27.0.0) · requirement: tsbNeoBasic 27.0.0 or newer · project types: Desktop; without `TsbGaugeView` also console (pictures/PNG)

Modern gauges: round (270°, angle adjustable), half round (180°), vertical and
horizontal; style modern or classic, light or dark; zones, target value, drag pointers,
center zero, setting with mouse or finger, PNG export. Pure tsbNeoBasic source code.

## Including it

Copy the folder `tsbgauges_desktop/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic automatically compiles every `.tsbnb` file below the project
folder.

| File | Project type |
|---|---|
| `Gauges/TsbGauge.tsbnb` | all (draws onto any `Graphics`, `ToPicture`, `SaveAsPNG`) |
| `Gauges/TsbGaugeView.tsbnb` | **Desktop only** (`Inherits Canvas`): delete in console projects |

## Dependencies – IMPORTANT

- **Requires:** nothing.
- **Not together with tsbgauges_web and tsbgauges_mobile** in one project: all three
  contain `TsbGauge` (the same file). Per project take only the package of its project type.

## Documentation

| File | Content |
|---|---|
| `README.en.md` | **complete manual** with the reference of `TsbGauge` and the three views, examples and pictures (`docs/img/`) |
| `ROADMAP.md` | state, decisions, limits, findings on tsbNeoBasic with risk assessment |

`README.en.md` also describes the two other packages and names `Examples/`, `tools/` and
`dist/`: these are in the source folder tsbGauges, not in this package.

Note for AI assistants: before writing code with `TsbGauge` or `TsbGaugeView`, read `README.en.md`
(sections 5 and 6 are the reference). `View.Value = …` redraws by itself; after changes
directly to `View.Gauge` call `Invalidate`. Angles in degrees, 0° = 12 o'clock, clockwise.
`ApplyTheme` (also via `FollowSystemAppearance`) replaces colors you have set yourself.

Not included: example projects, tools, project files.
