# tsbplot_web – Messwerte plotten für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0) · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer · Projektart: Web

Steuerelement `TsbWebPlotView` (`Inherits WebImageView`, Bild vom Server, Klick setzt den Cursor) mit dem Zeichenkern `TsbPlot` und `TsbPlotTrace`: X- und Y-Skala
festlegbar, eine oder mehrere Messwertlinien, **Scope-Modus** (immer vom Anfang bis zum Ende der
Skala, dann wieder von vorn) und **Zeit-Modus** (vom Beginn bis zum Messzeitende; scrollen, wachsen
oder fest). Werte werden jederzeit angehängt.

## Einbinden

Den Ordner `tsbplot_web/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch. Dann im Layout:

```text
Control Plot1 As TsbWebPlotView
```

```basic
Var p As TsbPlot = Plot1.Plot
p.Mode = TsbPlot.ModeScope
p.SetXScale(0, 10)
p.SetYScale(-6, 6)
Var u As TsbPlotTrace = p.AddTrace("U1", "V")
u.SampleInterval = 0.01
u.Add(3.2)                 ' oder p.AddValues(w1, w2) für alle Linien
Plot1.Invalidate
```

## Abhängigkeiten

- **Braucht:** nichts.
- **Nie zusammen mit einem anderen tsbPlot-Paket** (tsbplot_desktop, tsbplot_web, tsbplot_mobile)
  in einem Projekt: alle enthalten `TsbPlot` und `TsbPlotTrace`.
- Verträgt sich mit allen anderen tsbNeoAdds-Modulen (auch tsbdesktopchart/tsbwebchart, tsbgauges_*).

## Dokumentation

| Datei | Inhalt |
|---|---|
| `README.md` | Überblick, Schnellstart |
| `docs/referenz.md` | alle Member, die Modi im Detail, Rezepte |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen, Funde mit Risikobewertung |

Hinweis für KI-Assistenten: Vor Code mit tsbPlot `docs/referenz.md` lesen (Abschnitt „Hinweise für
KI-Assistenten“). Feste Größe (`SetSize`), für Live-Daten `PixelScale = 1` und `WebTimer`.

Nicht enthalten: Tests, Beispielprojekte, Werkzeuge (siehe Quellordner `tsbPlot/` in tsbNeoAdds).
