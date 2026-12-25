# tsbwebchart – Diagramme für tsbNeoBasic-Webprogramme (Prelude-Erweiterung)

Version: keine eigene Versionsnummer festgelegt (Stand 2026-12-12; `TsbChart` und `TsbChartSeries`
sind dieselben Dateien wie in tsbdesktopchart 1.0.0) · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer ·
Projektart: Web (Web 1)

Dieselben Diagramme wie tsbdesktopchart, im Browser: das Steuerelement `TsbWebChartView`
(eine `WebImageView`, gezeichnet auf dem Server). Kein JavaScript, keine Bibliothek.

## Einbinden

Die Zip im Projektordner des Web-Projekts (neben der `.tsbnbproj`) entpacken. Es entsteht der Ordner
`tsbwebchart/`. tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch.

| Datei | Inhalt |
|---|---|
| `Chart/TsbChart.tsbnb` | das Diagramm (gleich wie in tsbdesktopchart) |
| `Chart/TsbChartSeries.tsbnb` | eine Datenreihe (gleich wie in tsbdesktopchart) |
| `Chart/TsbWebChartView.tsbnb` | das Steuerelement für Webseiten |

## Abhängigkeiten – WICHTIG

- **Braucht:** nichts.
- **Nicht zusammen mit tsbdesktopchart** in einem Projekt: beide enthalten `TsbChart` und
  `TsbChartSeries`.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `README.md` | Anleitung für das Web: Einbauen, `TsbWebChartView`, Unterschiede zum Desktop |
| `ROADMAP.md` | offene Punkte W-1 bis W-3 (Mausereignisse, feste Größe, Textmaße) |
| `docs/tsbchart-referenz/README.md` | **Referenz von `TsbChart` und `TsbChartSeries`** (Titel, Achsen, Legende, Farben, Zahlenformat, Diagrammarten): die Anleitung von tsbdesktopchart 1.0.0, Abschnitte 3–5 gelten hier unverändert; `TsbChartView` dort ist das Desktop-Gegenstück zu `TsbWebChartView` |

`README.md` nennt `Examples/`: Die Beispielprojekte liegen im Quell-Repository
tsbWebChart, nicht in diesem Paket.

Hinweis für KI-Assistenten: Vor Code `README.md` und `docs/tsbchart-referenz/README.md` lesen. Diagramme nicht rechts/unten verankern,
die Größe mit `SetSize` ändern. Nach Änderungen `Invalidate` aufrufen.

Nicht enthalten: Beispielprojekte, Werkzeuge, Projektdateien.
