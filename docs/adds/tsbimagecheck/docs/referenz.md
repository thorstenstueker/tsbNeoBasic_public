# tsbimagecheck – Referenz

## TsbImageUploader (nur Web)

Erbt von `WebFileUploader`; `Upload`, `Filter`, `MultiSelect`, `Limit` und die übrigen Ereignisse bleiben gleich.
`UploadComplete` gehört dem Add, Seiten verwenden stattdessen:

| Member | Beschreibung |
|---|---|
| `Checker As TsbImageCheck` | die Grenzen und erlaubten Formate |
| `ImageAccepted(File As WebUploadedFile, Image As TsbImageResult)` (Ereignis) | Bild bestanden. `File.Data` und `File.MIMEType` stammen aus der Prüfung, `File.Name` vom Besucher |
| `ImageRejected(FileName As String, Result As TsbImageResult)` (Ereignis) | Datei abgelehnt und verworfen |
| `ImagesChecked(AcceptedCount As Integer, RejectedCount As Integer)` (Ereignis) | alle Dateien dieses Uploads sind geprüft |

## TsbImageCheck

| Member | Vorgabe | Beschreibung |
|---|---|---|
| `Check(bytes As String) As TsbImageResult` | | prüft; der Inhalt der Datei löst keine Ausnahme aus |
| `Filter() As String` | | die erlaubten Formate für `WebFileUploader.Filter` |
| `MaxBytes` | 10485760 | Dateigröße (10 MiB) |
| `MaxWidth`, `MaxHeight` | 10000 | Pixel je Seite |
| `MaxPixels` | 25000000 | Breite × Höhe. Ein geöffnetes Bild braucht 4 Bytes je Pixel, kurzzeitig bis zum Doppelten. Auf Geräten mit wenig Speicher kleiner wählen |
| `MaxFrames` | 500 | Einzelbilder eines GIF |
| `AllowPNG`, `AllowJPEG`, `AllowGIF`, `AllowBMP` | `True` | erlaubte Formate |
| `TestDecode` | `True` | das Bild zum Schluss probeweise öffnen. Aus: schneller, `Picture` bleibt `Nil`, beschädigte Pixeldaten bleiben unbemerkt |

## TsbImageResult

| Member | Beschreibung |
|---|---|
| `OK As Boolean` | `True`: angenommen |
| `Code As Integer` | `Accepted` 0, `TooLarge` 1, `UnknownFormat` 2, `NotAllowed` 3, `Damaged` 4 |
| `Reason As String` | Grund der Ablehnung, englisch, für das Protokoll |
| `Format As String` | `"PNG"`, `"JPEG"`, `"GIF"`, `"BMP"`, erkannt am Inhalt |
| `MIMEType()`, `Extension()` | passend zum Inhalt (`"image/jpeg"`, `".jpg"`) |
| `Width`, `Height` | Größe in Pixeln, 0 bei Ablehnung |
| `Data As String` | die Bytes bis zum Bildende, `""` bei Ablehnung |
| `RemovedBytes As Integer` | so viele Bytes hinter dem Bildende wurden entfernt (manche Handyfotos haben dort Zusatzdaten) |
| `Picture As Picture` | das geöffnete Bild, `Nil` bei Ablehnung oder ohne `TestDecode` |

## Was geprüft wird

| Format | Prüfung |
|---|---|
| alle | Dateigröße, Maße größer 0 und innerhalb der Grenzen, Ende vorhanden; gerechnet in 64 Bit |
| PNG | Reihenfolge, Länge und Prüfsumme (CRC) jedes Blocks, Werte im Kopf, Palette, keine unbekannten Pflichtblöcke |
| JPEG | Länge jedes Abschnitts, genau ein Kopf, 8 Bit, 1, 3 oder 4 Farbkanäle, höchstens 100 Durchgänge. Nur die Verfahren baseline, extended und progressiv |
| GIF | Blockketten, jedes Einzelbild innerhalb der Bildfläche, Palette, Zahl der Einzelbilder |
| BMP | 24 oder 32 Bit, nicht gepackt; die Pixeldaten liegen vollständig in der Datei |

## Grenzen

- Ein manipuliertes Bild, das alle Regeln einhält, wird angenommen. Die Prüfung senkt das Risiko durch fremde Bilder
  deutlich; eine Garantie gegen unbekannte Fehler beim Öffnen ist sie nicht.
- Die Prüfung läuft in der Sitzung und hält bei einem normalen Web-Programm solange die anderen auf: rund 0,7 s für
  ein JPEG mit 12 Megapixeln (Linux x64), auf kleinen Geräten länger. Kleinere Grenzen verkürzen das.
- JPEG in Graustufen wird mit tsbNeoBasic 27.2.0 abgelehnt, weil die Laufzeit solche Bilder nicht öffnet.

## Geprüft

Mit tsbNeoBasic 27.2.0 unter Linux x64 (`tests/run-tests.sh 20000`): 22 gültige Bilder angenommen, 43 manipulierte
abgelehnt, 20.000 zufällig beschädigte ohne Programmende, Upload in einem Web-Programm über HTTP.
Nicht ausgeführt: Windows, macOS, ARM, Bedienung in einem echten Browser; Desktop und Mobile nur übersetzt geprüft.
