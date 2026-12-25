# tsbgauges_desktop – Zeigerinstrumente für tsbNeoBasic (Prelude-Erweiterung)

Version 1.0.1 · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer · Projektarten: Desktop; ohne `TsbGaugeView` auch Konsole (Bilder/PNG)

Moderne Zeigerinstrumente: rund (270°, Winkel einstellbar), halbrund (180°), vertikal und
horizontal; Stil modern oder klassisch, hell oder dunkel; Zonen, Sollwert, Schleppzeiger,
Mitte-Null, Einstellen mit Maus oder Finger, PNG-Export. Reiner tsbNeoBasic-Quelltext.

## Einbinden

Die Zip im Projektordner (neben der `.tsbnbproj`) entpacken. Es entsteht der Ordner
`tsbgauges_desktop/`. tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners
automatisch.

| Datei | Projektart |
|---|---|
| `Gauges/TsbGauge.tsbnb` | alle (zeichnet auf jedes `Graphics`, `ToPicture`, `SaveAsPNG`) |
| `Gauges/TsbGaugeView.tsbnb` | **nur Desktop** (`Inherits Canvas`): in Konsolen-Projekten löschen |

## Abhängigkeiten – WICHTIG

- **Braucht:** nichts.
- **Nicht zusammen mit tsbgauges_web und tsbgauges_mobile** in einem Projekt: alle drei
  enthalten `TsbGauge` (dieselbe Datei). Je Projekt nur das Paket seiner Projektart nehmen.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `README.md` | **vollständige Anleitung** mit Referenz von `TsbGauge` und den drei Views, Beispielen und Bildern (`docs/img/`) |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen, Funde an tsbNeoBasic mit Risikobewertung |

`README.md` beschreibt auch die beiden anderen Pakete und nennt `Examples/`, `tools/` und
`dist/`: Diese liegen im Quellordner tsbGauges, nicht in diesem Paket.

Hinweis für KI-Assistenten: Vor Code mit `TsbGauge` oder `TsbGaugeView` `README.md` lesen
(Abschnitte 5 und 6 sind die Referenz). `View.Value = …` zeichnet selbst neu; nach Änderungen
direkt an `View.Gauge` `Invalidate` aufrufen. Winkel in Grad, 0° = 12 Uhr, im Uhrzeigersinn.
`ApplyTheme` (auch über `FollowSystemAppearance`) ersetzt selbst gesetzte Farben.

Nicht enthalten: Beispielprojekte, Werkzeuge, Projektdateien.
