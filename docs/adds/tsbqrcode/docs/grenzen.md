# Grenzen

## Nicht enthalten

| Was | Folge | Ausweg |
|---|---|---|
| QR: gemischte Segmente (z. B. Byte + Ziffern in einem Symbol) | ein Text mit Kleinbuchstaben und langen Ziffernfolgen wird ganz im Byte-Modus kodiert, das Symbol ist etwas größer als nötig | – |
| QR: ECI (Zeichensatz-Kennung), Kanji-Modus, Micro QR, Structured Append, GS1 QR | UTF-8 ohne ECI lesen fast alle Telefone richtig, manche Scanner als Latin-1 | – |
| Data Matrix: Kodierungen C40, Text, X12, EDIFACT, Base 256 | nur ASCII (mit Ziffernpaaren): langer Text in Großbuchstaben braucht ein größeres Symbol als nötig (bis etwa ⅓ mehr) | für UDI ohne Bedeutung (meist Ziffern) |
| Data Matrix: ECI, Macro, Structured Append, DMRE (rechteckige Erweiterung ISO 21471) | – | – |
| Code 128: FNC4 (Latin-1 über 127) | Zeichen über 127 werden abgelehnt | Data Matrix oder QR |
| EAN/UPC: Zusatzsymbole (2/5 Ziffern), UPC-E, EAN-13 mit Preis-/Gewichtskodierung | – | – |
| Code 39: Prüfzeichen Modulo 43, Full-ASCII; HIBC | – | Code 128 |
| Codabar, PDF417, Aztec, DotCode, GS1 DataBar | – | – |
| GS1: nur die AIs der Tabelle in [referenz.md](referenz.md#tsbgs1) | andere AIs werden abgelehnt (nicht geraten) | Tabelle in `TsbGS1.AIInfo` erweitern, mit Test |
| GS1: Jahrhundert | Prüfung und Anzeige nehmen 2000–2099 an (GS1: gleitendes Fenster von −49/+50 Jahren); ein Schaltjahr 2100 kommt bis 2051 nicht ins Fenster | – |
| Lesen von Codes | das Modul erzeugt nur | – |

## Druck und Anzeige

- `TsbUdiLabel.ToPicture` rundet Module auf ganze Punkte; das Bild weicht dadurch um wenige
  Prozent von den mm-Maßen ab (300 dpi: 0,5 → 0,508 mm). `ToSVG` hat die genauen mm-Maße; beim
  Druck des SVG bestimmt der Drucker die Rundung.
- Schrift im Bild: die Standardschrift der Plattform (`Graphics`); im SVG „DejaVu Sans“ mit
  Ersatzschriften. Breite der Klarschrift im Layout geschätzt (0,61 × Schriftgröße je Zeichen).
- ZXing findet eine Data Matrix in einem großen Bild neben Text nicht immer (dieselbe Matrix
  allein oder im Ausschnitt liest es). Gezielte Handscanner und Telefone lesen den Ausschnitt;
  der Test prüft deshalb so. Das ist eine Eigenschaft von ZXing, kein Fehler des Symbols.

## Verlauf

Fehler, die während der Entwicklung (2026-12-14, vor jeder Freigabe) durch die unabhängigen Leser
gefunden und behoben wurden:

| Fund | gefunden durch | Behebung |
|---|---|---|
| EAN-13 mit führender **6**: Parität LGGGLG statt **LGGGLL** (Tabelle 3 von ISO/IEC 15420) – der Code war für Scanner unlesbar | ZXing las alle EAN-13 außer denen mit 6 | Tabelle korrigiert; Test mit erwarteter Parität für 6 und ZXing-Fälle für jede erste Ziffer |
| `TsbGS1.Parse`: ein `(` im Wert (im GS1-Zeichensatz erlaubt) wurde als Beginn eines neuen Elements gelesen | zufällige GS1-Werte im Gegentest | neues Element nur bei `(bekannte AI)`, feste Längen werden abgezählt; Tests mit Klammern im Wert |
| UDI-Etikett: Module abwechselnd 5 und 6 Punkte breit (0,5 mm bei 300 dpi) | ZXing fand die Data Matrix im Etikett nicht | Module auf ganze Punkte (Raster); Sanduhr/Fabrik ohne `DrawPolygon` gezeichnet |
