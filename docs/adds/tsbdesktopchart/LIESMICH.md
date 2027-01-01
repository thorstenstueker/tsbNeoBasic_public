# tsbdesktopchart – Diagramme für tsbNeoBasic-Desktopprogramme (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0) · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer · Projektarten: Desktop; ohne
`TsbChartView` auch Konsole (Bilder/PNG)

Säulen, Balken, gestapelt, Linien, Flächen, Torte, Ring, Streuung und Kombinationen, mit Tooltip,
Klick, hell/dunkel und PNG-Export. Reiner tsbNeoBasic-Quelltext.

## Einbinden

Den Ordner `tsbdesktopchart/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners
automatisch.

| Datei | Projektart |
|---|---|
| `Chart/TsbChart.tsbnb` | alle |
| `Chart/TsbChartSeries.tsbnb` | alle |
| `Chart/TsbChartView.tsbnb` | **nur Desktop** (`Inherits Canvas`): in Konsolen-Projekten löschen |

## Abhängigkeiten – WICHTIG

- **Braucht:** nichts.
- **Nicht zusammen mit tsbwebchart** in einem Projekt: beide enthalten `TsbChart` und
  `TsbChartSeries` (dieselben Dateien). Für Web-Programme tsbwebchart nehmen.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `README.md` | **vollständige Anleitung** mit Referenz aller Klassen, Beispielen und Bildern (`img/`) |
| `ROADMAP.md` | Stand, Entscheidungen, offene Punkte |

`README.md` nennt `Examples/`: Die Beispielprojekte liegen im Quell-Repository tsbDesktopChart,
nicht in diesem Paket.

Hinweis für KI-Assistenten: Vor Code mit `TsbChart` oder `TsbChartView` `README.md` lesen (Abschnitte
4–6 sind die Referenz). Nach jeder Änderung `Invalidate` aufrufen.

Nicht enthalten: Beispielprojekte, Werkzeuge, Projektdateien.
