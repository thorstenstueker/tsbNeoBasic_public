# Einbinden

## 1. Dateien ins Projekt

Die Dateien aus `QrCode/` in den Ordner des Programm-Projekts kopieren (ohne `Test/`, `build/`
und `QrCodeTest.tsbnbproj`). Man braucht nicht alle:

| Datei | Inhalt | braucht |
|---|---|---|
| `TsbQRCode.tsbnb` | QR-Code | – |
| `TsbDataMatrix.tsbnb` | Data Matrix ECC 200 | – |
| `TsbBarcode.tsbnb` | Code 128, GS1-128, EAN-13/8, UPC-A, Code 39, ITF, ITF-14 | – |
| `TsbGS1.tsbnb` | GS1-Elementstrings (UDI-Daten) prüfen und bauen | `TsbDataMatrix`, `TsbBarcode` |
| `TsbUdiLabel.tsbnb` | UDI-Etikett (Zubehör) | `TsbGS1`, `TsbDataMatrix`, `TsbBarcode` |

Beispiele: nur QR-Codes → `TsbQRCode.tsbnb`. Strichcodes für Artikel → `TsbBarcode.tsbnb`.
UDI-Etiketten → alle außer `TsbQRCode.tsbnb`.

Die Dateien werden fest in das Programm übersetzt. Neben dem Programm liegt keine weitere Datei,
keine Bibliothek. Sie übersetzen ohne Warnung in Konsolen-, Desktop- und Webprojekten.

Alle Dateien eines Standes gehören zusammen (Version in `VERSION` des Pakets). Nicht einzeln
ändern: Änderungen gehören in dieses Repository, mit Test (siehe [test.md](test.md)).

## 2. Zusammen mit tsbGoogleAuth

tsbGoogleAuth führt seit 2026-12-14 **dieselbe** `TsbQRCode.tsbnb` (gepflegt hier). Wer beide
Module nutzt, kopiert die Datei nur einmal; zwei Dateien mit derselben Klasse übersetzen nicht.
Bei unterschiedlichem Stand die neuere aus tsbQrCode nehmen.

## 3. Anzeigen und drucken

| Ziel | Aufruf |
|---|---|
| Desktop-Fenster | `ImageViewer1.Image = q.ToPicture(6, 4)` |
| Web-Seite | `WebImageViewer1.Picture = q.ToPicture(6, 4)` oder das SVG in eine Seite setzen (`q.ToSVG(6, 4)`) |
| Datei | `q.ToPicture(8, 4).Save(f, Picture.Formats.PNG)` |
| Konsole | `Print q.ToText(2, True)` (helle Konsole) oder `ToText(2, False)` (dunkle) |
| Etikettendrucker | `label.ToPicture(300)` bei 300 dpi; Druck **ohne Skalierung** (100 %), sonst werden die Module ungleich |
| Druck in Originalgröße | `label.ToSVG` (Maße in mm) |

Größe: Für Telefone reichen beim QR-Code 4–8 Pixel je Modul am Bildschirm. Für den Druck zählt
die Modulgröße in mm: QR mindestens etwa 0,4 mm, Data Matrix (GS1 Gesundheitswesen) meist
0,255–0,615 mm, EAN-13 Nennmaß 0,33 mm.

## 4. Fehler behandeln

Falsche Eingaben (zu lang, falsche Prüfziffer, unbekannte AI, Datum ungültig) werfen
`InvalidArgumentException`:

```
Try
  Dim d As TsbGS1 = TsbGS1.Parse(TextField1.Text)
  ImageViewer1.Image = d.ToDataMatrix.ToPicture(6, 2)
Catch e As InvalidArgumentException
  MessageBox("Die GS1-Daten sind ungültig: " + e.Message)
End Try
```

Der Text der Ausnahme ist englisch und nennt die AI und den Grund. Für Benutzer eine eigene
Meldung zeigen, wenn nötig.
