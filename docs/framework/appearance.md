# Light and dark appearance

Every program with a user interface (desktop, web, mobile, embedded) can show a **light** or a
**dark** look, or **follow the system's setting**. You choose the look for the start in the
project (the App's properties), and you can switch it in code at any time while the program
runs. The user interface changes at once, without opening windows again.

| Mode | `AppearanceModes` | Project setting | Look |
|---|---|---|---|
| Follow the system (default) | `AppearanceModes.System` | `Appearance = System` (or no line) | light or dark, as the operating system, desktop or browser is set; switches along when the user changes it |
| Light | `AppearanceModes.Light` | `Appearance = Light` | always light |
| Dark | `AppearanceModes.Dark` | `Appearance = Dark` | always dark |

## Setting the look for the start

**In the IDE:** choose the application class (`App`) in the project tree. The panel
**App properties** on the right shows **Appearance** with *Follow system*, *Light* and *Dark*.
The choice is saved in the project file at once.

Without the IDE, write the setting into the project file (below).

**In the project file** (`<Name>.tsbnbproj`), the same as a setting:

```text
tsbNeoBasic project 2
Type = Desktop
DefaultWindow = MainWindow
Appearance = Dark
```

`Appearance` accepts `System`, `Light`, `Dark` (also `0`, `1`, `2`; case does not matter).
The setting is in effect before `App.Opening` runs, so even the first window opens in that look.

## Switching while the program runs

`App.Appearance` can be read and assigned anywhere – in `Opening`, in a button's `Pressed`
event, from a menu, after loading the user's preferences:

```basic
' a PopupMenu "ThemeMenu" with the rows System, Light, Dark (in this order)
Handles Sub ThemeMenu.SelectionChanged()
  Select Case Me.SelectedRowIndex
  Case 0
    App.Appearance = AppearanceModes.System
  Case 1
    App.Appearance = AppearanceModes.Light
  Case 2
    App.Appearance = AppearanceModes.Dark
  End Select
End Sub
```

Remember the user's choice the usual way (a preferences file, a database) and set it again in
`App.Opening`:

```basic
Handles Sub Opening()
  ' 0 = System, 1 = Light, 2 = Dark (the enumeration is an Integer)
  App.Appearance = Preferences.LookChoice
End Sub
```

An assignment in code overrides the project setting until the program ends; the next start
begins with the project setting again.

## Members of the application

| Member | Signature | Description |
|---|---|---|
| Appearance | `Computed Appearance As AppearanceModes` | The mode: `System`, `Light` or `Dark`. Assigning switches the whole user interface at once. |
| IsDarkMode | `Function IsDarkMode() As Boolean` | The look **in effect** is dark: `True` for `Dark`, `False` for `Light`, the system's setting for `System`. |
| SystemIsDarkMode | `Function SystemIsDarkMode() As Boolean` | The system's own setting, whatever `Appearance` says. |
| AppearanceChanged | `Event AppearanceChanged(darkMode As Boolean)` | The look in effect changed: the program set another mode, or the system switched while the program follows it. Raised once per real change (setting `Light` while already light raises nothing). |

The enumeration `AppearanceModes` (`System` = 0, `Light` = 1, `Dark` = 2) is global.

Desktop programs also keep the global function `IsDarkMode()` (the same as `App.IsDarkMode`)
and the system colors `TextColor`, `FillColor`, `HighlightColor`, `DisabledTextColor`,
`FrameColor`, `DarkBevelColor`, `LightBevelColor`, `DarkTingeColor`, `LightTingeColor`, which
return the colors of the look in effect. Mobile programs keep `App.DarkMode` (the same as
`App.IsDarkMode`).

## Your own colors and drawing

Controls whose colors you do not set take them from the look. Colors you set yourself
(`TextColor`, `BackColor`, `FillColor` of a control, drawing in a `Canvas`) are used as they are
in both looks. Choose them with `IsDarkMode`, and set them again in `AppearanceChanged`:

```basic
Handles Sub AppearanceChanged(darkMode As Boolean)
  If darkMode Then
    MainWindow.Banner.BackColor = Color.RGB(40, 60, 90)
  Else
    MainWindow.Banner.BackColor = Color.RGB(220, 232, 250)
  End If
End Sub
```

On the desktop, windows and canvases paint again after every switch, so `Paint` code that asks
`IsDarkMode` or uses the system colors draws in the new look without more code.

## Platforms

| Platform | Follow the system reads | Light/dark is shown by |
|---|---|---|
| Linux (GTK 3) | the desktop's color scheme through the XDG desktop portal (KDE Plasma, GNOME, Xfce …; without a portal: the name of the GTK theme) | the program's own GTK settings: the dark variant of the theme, or its light/dark counterpart (`Mint-Y-Dark-Blue` ↔ `Mint-Y-Blue`, `Breeze` ↔ `Breeze-Dark`), else `Adwaita`. Nothing outside the program is changed. |
| Windows | *Settings → Personalization → Colors → app mode* | dark title bars, menu bars, menus, tooltips, dark-themed controls (also the open lists of combo boxes) and dark backgrounds of windows, fields and lists (Windows 10 1809 or later) |
| macOS | *System Settings → Appearance* | the application's `NSAppearance` (Aqua / Dark Aqua), for all windows |
| Android, iOS | the device's dark theme | the app's own controls, the status and navigation bars; on iOS also keyboards and system views |
| Web | the `prefers-color-scheme` of each visitor's browser | the page's style sheet; `App.Appearance = …` switches every open page at once (a page in a background tab when it is shown again) |
| Embedded (ESP32 display) | – (a board has no system setting: `System` shows the light look) | the LVGL theme of the display |

**Web programs:** `App.Appearance` belongs to the application, not to one session, so it is the
same for every visitor. With `System`, each browser shows its own setting; in code that runs
for a session, `IsDarkMode` and `SystemIsDarkMode` report the setting of that session's
browser (`False` outside a session), and `AppearanceChanged` is raised in the session whose
browser switched.

**Mobile programs:** with `System`, `IsDarkMode` reports the device's setting from the start,
already in `App.Opening`.

**Embedded programs:** `Appearance` replaces the older setting `EspTheme` (`light`/`dark`),
which is still read when `Appearance` is missing.

Limitations are listed in the anomaly list ([validation](../validation/en/02-anomalies.md)).
