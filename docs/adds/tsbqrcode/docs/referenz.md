# Referenz

Alle Klassen werfen bei falschen Eingaben `InvalidArgumentException` mit einer englischen
Begründung (für das Protokoll; dem Benutzer eine eigene Meldung zeigen). Sie erzeugen nie still
ein anderes Symbol als verlangt.

Gemeinsame Ausgaben der 2D-Codes (`TsbQRCode`, `TsbDataMatrix`):

| Aufruf | Ergebnis |
|---|---|
| `IsDark(x, y) As Boolean` | Modul in Spalte x, Zeile y (0-basiert, links oben) dunkel; außerhalb `False` |
| `ToPicture(moduleSize, border, foreground, background) As Picture` | Bild, `moduleSize` Pixel je Modul (1–64), `border` Module Ruhezone, Farben (Vorgabe Schwarz auf Weiß) |
| `ToSVG(moduleSize, border, foreground, background) As String` | SVG-Dokument (ein Pfad, `crispEdges`) |
| `ToText(border, dark) As String` | Text mit `█ ▀ ▄` (zwei Modulzeilen je Textzeile) für die Konsole; `dark = False` für dunkle Konsolen |

Farben: Lesegeräte brauchen **dunkle Module auf hellem Grund** mit starkem Kontrast. Helle Module
auf dunklem Grund (invertiert) lesen viele Telefone, aber nicht jeder Scanner.

## TsbQRCode

QR-Code nach ISO/IEC 18004 (Model 2), Versionen 1–40.

| Aufruf | Bedeutung |
|---|---|
| `Shared Encode(text, eccLevel = ECCMedium, maskPattern = -1) As TsbQRCode` | kleinste Version, die `text` mit der Fehlerkorrektur `eccLevel` fasst. `maskPattern` −1: Maske mit den wenigsten Strafpunkten (Norm 7.8.3), 0–7: diese Maske (für Tests). Zu lang für Version 40: Ausnahme |
| `Shared ModeOf(text) As Integer` | der Modus, den `Encode` nimmt |
| `Version`, `Size`, `ECC`, `Mode`, `Mask` | Version (1–40), Module je Seite (21–177), Fehlerkorrektur, Modus, Maske |
| `ToPicture(6, 4)`, `ToSVG(6, 4)`, `ToText(2, True)` | Vorgaben; Ruhezone mindestens 2, Norm: 4 |

| Konstante | Wert | |
|---|---|---|
| `ECCLow`, `ECCMedium`, `ECCQuartile`, `ECCHigh` | 0–3 | etwa 7 %, 15 %, 25 %, 30 % des Symbols dürfen beschädigt sein |
| `ModeNumeric` | 1 | nur Ziffern: 3 Ziffern in 10 Bit |
| `ModeAlphanumeric` | 2 | `0–9 A–Z`, Leerzeichen, `$ % * + - . / :`: 2 Zeichen in 11 Bit |
| `ModeByte` | 4 | alles andere: die Bytes des Textes (UTF-8) |

Der Modus gilt für den ganzen Text (ein Segment): Eine Adresse in Großbuchstaben
(`HTTPS://EXAMPLE.COM/A1`) passt in den kompakteren alphanumerischen Modus, sonst wird es Byte.
Höchstmengen (Version 40, L): 7089 Ziffern, 4296 alphanumerische Zeichen, 2953 Bytes.

tsbGoogleAuth führt seit 2026-12-14 dieselbe Datei (alle 362 Prüfungen dort bestanden). Wer beide
Module nutzt, kopiert sie nur einmal.

## TsbDataMatrix

Data Matrix ECC 200 nach ISO/IEC 16022: 24 quadratische Größen (10×10 bis 144×144) und
6 rechteckige (8×18 bis 16×48).

| Aufruf | Bedeutung |
|---|---|
| `Shared Encode(text, shape = ShapeSquare) As TsbDataMatrix` | kleinste Größe der Form, die den Text fasst; Ausnahme, wenn zu lang (1558 Codewörter; 49 bei Rechteck) |
| `Shared EncodeGS1(elementString, shape = ShapeSquare)` | GS1 Data Matrix: FNC1 am Anfang, jedes `Chr(29)` wird FNC1; nur ASCII. Die Zeichenkette baut `TsbGS1` |
| `Rows`, `Columns`, `DataCapacity` | Größe in Modulen (ohne Ruhezone), Datencodewörter des Symbols |
| `ToPicture(6, 2)`, `ToSVG(6, 2)`, `ToText(2, True)` | Vorgaben; Ruhezone mindestens 1 Modul (Norm) |
| `PathData(x0, y0) As String` | SVG-Pfad der dunklen Module (ein Modul = eine Einheit), um den Code in ein größeres SVG zu setzen |

| Konstante | Wert | |
|---|---|---|
| `ShapeSquare` | 0 | nur quadratisch (Vorgabe, liest jedes Gerät) |
| `ShapeRectangle` | 1 | nur rechteckig (schmale Etiketten) |
| `ShapeAuto` | 2 | das kleinste Symbol nach Fläche; bei Gleichstand quadratisch |

Kodierung: ASCII, zwei Ziffern in einem Codewort, Bytes über 127 mit „Upper Shift“ (zwei
Codewörter). Text mit Umlauten wird als UTF-8-Bytes abgelegt. Lesegeräte zeigen ihn nur richtig,
wenn sie die Daten als UTF-8 lesen; Telefone tun das meist, Industrie-Scanner oft nicht (dann
Latin-1). Reines ASCII ist sicher.

## TsbBarcode

Strichcodes (eine Zeile Striche und Lücken). Prüfziffern werden angehängt oder, wenn
mitgegeben, geprüft.

| Aufruf | Bedeutung |
|---|---|
| `Shared Encode(barcodeKind, content, displayText = "") As TsbBarcode` | Strichcode der Art `barcodeKind`; `displayText`: Text unter dem Code, "" = aus den Daten |
| `Shared CheckDigit(digits) As Integer` | GS1-Prüfziffer (Modulo 10, Gewichte 3 und 1 von rechts) |
| `Kind`, `Data`, `HumanReadable` | Art; Daten mit Prüfziffer; Text unter dem Code |
| `ModuleCount`, `QuietZoneLeft`, `QuietZoneRight` | Module vom ersten bis letzten Strich; Ruhezone der Norm links/rechts |
| `IsBar(i)`, `Pattern` | Modul i dunkel; alle Module als "1"/"0" |
| `ToPicture(moduleWidth = 2, height = 60, showText = True, foreground, background)` | Bild; Modulbreite 1–20 Pixel, Strichhöhe 10–2000 Pixel, mit Ruhezonen, Text darunter |
| `ToSVG(…)` | dasselbe als SVG |
| `SVGContent(x0, y0, moduleWidth, height, showText, color)` | nur die SVG-Elemente, um den Code in ein größeres SVG zu setzen |

| Art (`kind`) | Daten | Ruhezone | Einsatz |
|---|---|---|---|
| `TypeCode128` (1) | ASCII 0–127, 1–80 Zeichen; Codesätze A/B/C werden so gewählt, dass der Code am kürzesten wird | 10 | Industrie, Lager, Dokumente |
| `TypeGS1_128` (2) | GS1-Elementstring (`TsbGS1`), höchstens 48 Zeichen; FNC1 am Anfang und für jedes `Chr(29)` | 10 | Logistik, UDI linear |
| `TypeEAN13` (3) | 12 Ziffern (13 mit Prüfziffer) | 11/7 | Handel (GTIN-13) |
| `TypeEAN8` (4) | 7 (8) Ziffern | 7/7 | kleine Verpackungen |
| `TypeUPCA` (5) | 11 (12) Ziffern | 9/9 | Handel USA/Kanada (GTIN-12) |
| `TypeCode39` (6) | 1–40 von `0–9 A–Z - . Leerzeichen $ / + %`; Text unter dem Code mit `*` | 10 | ältere Industrie-/Behördensysteme |
| `TypeITF` (7) | gerade Anzahl Ziffern, 2–80 | 10 | Interleaved 2 of 5 |
| `TypeITF14` (8) | 13 (14) Ziffern; im Bild mit Trägerbalken oben und unten | 10 | Umkartons (GTIN-14) |

Breitenverhältnis bei Code 39 und ITF: 3 : 1. Bei EAN/UPC sind die Randzeichen im Bild länger,
die Ziffern stehen in Gruppen darunter (erste Ziffer links neben dem Code).

## TsbGS1

GS1-Elementstrings: die Daten einer UDI (GTIN als UDI-DI; Charge, Seriennummer, Daten als UDI-PI)
und der Logistik.

| Aufruf | Bedeutung |
|---|---|
| `Add(ai, aiValue)` | Element hinzufügen. Prüft Länge, Zeichen, Prüfziffer, Datum. GTIN/SSCC ohne Prüfziffer: wird angehängt. Unbekannte AI, AI doppelt, falscher Wert: Ausnahme |
| `Shared Parse(text) As TsbGS1` | liest die Klammerform `(01)09506000134352(17)271231(10)ABC123` und prüft wie `Add` |
| `Count`, `AIAt(i)`, `ValueAt(i)`, `Value(ai)` | Elemente lesen; `Value` gibt "" ohne die AI |
| `ElementString` | Zeichenkette für das Symbol: AI und Wert hintereinander, `Chr(29)` nach jedem Wert ohne vordefinierte Länge, außer am Ende |
| `HumanReadable` | Klammerform für Menschen |
| `ToDataMatrix(shape = 0)` | GS1 Data Matrix |
| `ToGS1_128()` | GS1-128 mit der Klammerform darunter; mehr als 48 Zeichen: Ausnahme |
| `Shared AIInfo(ai)`, `Shared AIName(ai)` | Regel der AI (`Art;F/V;Länge;Prüfung;Name`) und ihr Kurzname, "" wenn unbekannt |

Bekannte AIs (Länge F = fest, V = höchstens):

| AI | Inhalt | Format | Prüfung |
|---|---|---|---|
| 00 | SSCC (Versandeinheit) | 18 Ziffern F | Prüfziffer |
| 01 | GTIN (UDI-DI) | 14 Ziffern F | Prüfziffer |
| 02 | GTIN des Inhalts | 14 Ziffern F | Prüfziffer |
| 10 | Charge/Los (LOT) | bis 20 Zeichen V | Zeichensatz 82 |
| 11, 12, 13, 15, 16, 17 | Herstell-, Fälligkeits-, Pack-, Mindesthaltbarkeits-, Verkaufs-, **Verfallsdatum** | JJMMTT F | Datum; TT = 00 erlaubt (ohne Tag) |
| 20 | Variante | 2 Ziffern F | – |
| 21 | Seriennummer (SN) | bis 20 Zeichen V | Zeichensatz 82 |
| 22, 235, 240, 241, 250, 400, 7240 | weitere Kennungen, Kundenteilenummer, Bestellnummer, Protokoll | bis 20/28/30 Zeichen V | Zeichensatz 82 |
| 30, 37 | Anzahl | bis 8 Ziffern V | – |
| 422 | Ursprungsland | 3 Ziffern F | – |
| 7003 | Verfall mit Uhrzeit | JJMMTTHHMM F | Datum mit Tag, Stunde ≤ 23, Minute ≤ 59 |
| 8200 | Produkt-URL | bis 70 Zeichen V | Zeichensatz 82 |

Zeichensatz 82 (GS1): `A–Z a–z 0–9` und `! " % & ' ( ) * + , - . / : ; < = > ? _`; kein
Leerzeichen, keine Umlaute.

Trennzeichen: Nach AIs mit **vordefinierter Länge** (beginnen mit 00–04, 11–20, 31–36, 41;
GS1 General Specifications Abb. 7.8.5-2) folgt kein Trennzeichen, nach allen anderen schon (auch
nach 422 und 7003, obwohl fest lang). Die Reihenfolge bleibt wie hinzugefügt. Empfehlung: Werte
fester Länge zuerst, variable zuletzt (spart Trennzeichen).

Klammerform mit Klammern im Wert: Ein neues Element beginnt nur bei `(` + bekannter AI + `)`.
Ein variabler Wert, der selbst so etwas enthält (z. B. `A(17)B`), ist in der Klammerform
mehrdeutig; solche Daten mit `Add` übergeben.

## TsbUdiLabel (Zubehör)

UDI-Etikett aus GS1-Daten: GS1 Data Matrix links, rechts das Symbol „UDI“ und jedes Element als
Klarschrift mit Symbol nach ISO 15223-1 (LOT und SN im Rahmen, Sanduhr für das Verfallsdatum,
Fabrik für das Herstelldatum, sonst der Kurzname), Datum zusätzlich als JJJJ-MM-TT, darunter
GS1-128 derselben Daten, wenn sie in 48 Zeichen passen.

| Aufruf | Bedeutung |
|---|---|
| `Constructor(data As TsbGS1)` | `Nil` oder leer: Ausnahme |
| `Title` | Produktname oben ("" = keiner) |
| `DataMatrixModule` (0,5) | Modulgröße der Data Matrix in mm (0,25–1,5) |
| `BarModule` (0,33), `BarHeight` (10) | Modulbreite und Höhe des GS1-128 in mm (0,25–1,0; 5–40) |
| `ShowLinear` (True), `ShowFrame` (True) | GS1-128 zeichnen; dünner Rahmen (Schnittlinie) |
| `Width`, `Height` | Größe in mm |
| `ToSVG() As String` | SVG mit Breite und Höhe in mm (zum Drucken in Originalgröße) |
| `ToPicture(dpi = 300) As Picture` | Bild für einen Etikettendrucker mit `dpi` (150–1200) |

`ToPicture` rundet jede Modulgröße auf **ganze Druckpunkte** (300 dpi: 0,5 mm → 6 Punkte =
0,508 mm, 0,33 mm → 4 Punkte = 0,339 mm), wie GS1 es für den Druck verlangt. Ungleich breite
Module (5 und 6 Punkte im Wechsel) machten den Code für Lesegeräte schwer lesbar; das Bild wird
durch das Runden um wenige Punkte größer.

Ob ein Etikett die UDI-Regeln eines Marktes erfüllt (EU MDR Anhang VI, FDA 21 CFR 801.20,
Vorgaben der Zuteilungsstelle), entscheidet der Hersteller. Das Modul zeichnet, was die Daten
sagen.
