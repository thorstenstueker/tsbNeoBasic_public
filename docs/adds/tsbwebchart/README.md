# tsbWebChart

Diagramme für Webprogramme in tsbNeoBasic (Web 1), geschrieben nur in tsbNeoBasic: keine
Bibliothek, kein JavaScript. Gleiche Art und gleicher Zeichencode wie tsbDesktopChart, das
Diagramm sieht im Browser genauso aus wie am Desktop.

![Alle Diagrammarten](docs/img/alle-arten.png)

## Einbauen

Den Ordner **`Chart/`** in den Ordner des Web-Projekts kopieren. Fertig: die drei Dateien werden
mit dem Programm übersetzt.

| Datei | Inhalt |
|---|---|
| `Chart/TsbChart.tsbnb` | das Diagramm: Daten, Einstellungen, Zeichnen (dieselbe Datei wie in tsbDesktopChart) |
| `Chart/TsbChartSeries.tsbnb` | eine Datenreihe (dieselbe Datei wie in tsbDesktopChart) |
| `Chart/TsbWebChartView.tsbnb` | das Steuerelement für Webseiten (eine `WebImageView`) |

Auf die Seite legen und füllen:

```basic
WebPage MainPage
  Layout As WebPage
    Size = 720, 460
    Visible = True
    Control Chart1 As TsbWebChartView
      Frame = 0, 0, 720, 460
      Visible = True
    End Control
  End Layout

  Handles Sub Open()
    Var c As TsbChart = Chart1.Chart
    c.Kind = TsbChart.KindBar
    c.Title = "Umsatz nach Quartal"
    c.SetCategories("Q1", "Q2", "Q3", "Q4")
    Call c.AddSeries("2025", 120, 135, 150, 170)
    Call c.AddSeries("2026", 132, 128, 171, 190)
    Chart1.Invalidate
  End Sub
End WebPage
```

## Diagrammarten

Säulen (`KindBar`), Balken (`KindHorizontalBar`), gestapelte Säulen (`KindStackedBar`), Linien
(`KindLine`), Fläche (`KindArea`), gestapelte Fläche (`KindStackedArea`), Torte (`KindPie`), Ring
(`KindDonut`), Streuung (`KindScatter`); eine Reihe kann eine eigene Art haben (Säulen mit Linie).

## TsbWebChartView

| Mitglied | Beschreibung |
|---|---|
| `Chart As TsbChart` | das gezeigte Diagramm |
| `Invalidate`, `Refresh` | neu zeichnen und an den Browser schicken (nach Änderungen) |
| `SetSize(w, h)` | Größe ändern und neu zeichnen |
| `ShowTooltipFor(s, p)`, `HideTooltip` | einen Wert hervorheben (z. B. die gewählte Zeile einer Liste) |
| `ToWebFile(name, w, h) As WebFile` | das Diagramm als PNG zum Herunterladen (`Call f.Download`; die WebFile aufbewahren) |
| `SaveAsPNG(f, w, h)`, `ToPicture` | als Datei auf dem Server / als Bild |
| `ShowTooltips As Boolean` | Tooltip und Hervorhebung unter der Maus (Standard: an) |
| `PixelScale As Double` | Bildpunkte je Seitenpunkt: 2 scharf (Standard), 1 kleinere Bilder für Live-Daten |
| Ereignis `PointClicked(seriesIndex, pointIndex)` | ein Wert wurde angeklickt |
| Ereignis `PointHovered(seriesIndex, pointIndex)` | die Maus kam auf einen Wert (-1, -1: weg) |
| Ereignis `Open` | nach dem ersten Zeichnen |

Alles Weitere (Titel, Achsen, Legende, Farben, Zahlenformat, Dunkel-Schema) hat `TsbChart`, wie in
tsbDesktopChart.

## Unterschiede zum Desktop

- **Feste Größe:** Der Server erfährt nicht, wenn der Browser ein verankertes Steuerelement
  streckt. Diagramme nicht rechts/unten verankern, die Größe im Code mit `SetSize` ändern.
- **Dunkel-Schema:** Der Server kennt das Aussehen des Browsers nicht; eine Auswahl anbieten und
  `Chart.ApplyTheme(True)` aufrufen (Beispiel 02, 03).
- **Speichern:** statt eines Dateidialogs `ToWebFile` zum Herunterladen (Beispiel 03).
- **Mausereignisse:** `TsbWebChartView` meldet sie in `Open` selbst beim Browser an
  (`xjListen`), damit sie auch ankommen, wenn die Seite Ereignisse des Diagramms behandelt
  (`ROADMAP.md`, W-1).

## Beispiele

| Ordner | Inhalt |
|---|---|
| `Examples/00_Alle` | alle Beispiele in einem Programm, Auswahl über das Menü „Beispiel“ oben links |
| `Examples/01_Einfach` | das kleinste Webprogramm mit Diagramm |
| `Examples/02_Dashboard` | vier Diagramme, Umschalter „Dunkel“ |
| `Examples/03_Interaktiv` | jede Diagrammart, Optionen, Klick, PNG-Download |
| `Examples/04_LiveDaten` | Messwerte über einen `WebTimer` |
| `Examples/05_Verknuepft` | Liste und Diagramm zeigen dieselben Daten |
| `Examples/06_AlleArten` | alle Diagrammarten untereinander |

Bauen und starten: `tsbneobasic build Examples/00_Alle`, dann
`Examples/00_Alle/build/linux-x64/Alle --port=8390` und im Browser `http://localhost:8390/`.

## Werkzeuge

- `tools/sync-examples.sh` kopiert `Chart/` in alle Beispiele; `--from-desktop` holt vorher
  `TsbChart.tsbnb` und `TsbChartSeries.tsbnb` aus `../tsbDesktopChart/Chart/`.
- `tools/screenshots.sh` macht die Bilder in `docs/img/` (laufende Beispiele, Headless-Chrome
  über `tools/webshot.py`).
