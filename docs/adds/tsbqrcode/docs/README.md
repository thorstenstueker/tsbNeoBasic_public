# tsbQrCode – Dokumentation

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1), freigegeben am 2026-12-14. Stand: 2026-12-14, geprüft mit tsbNeoBasic 27.0.0
(Linux x64, Windows x64 unter Wine).

tsbQrCode erzeugt **2D-Codes und Strichcodes** in tsbNeoBasic-Programmen:

| Klasse | Symbole |
|---|---|
| `TsbQRCode` | QR-Code (ISO/IEC 18004), Versionen 1–40, Fehlerkorrektur L/M/Q/H, Ziffern-, Alphanumerik- und Byte-Modus |
| `TsbDataMatrix` | Data Matrix ECC 200 (ISO/IEC 16022), alle 30 Größen, GS1 Data Matrix |
| `TsbBarcode` | Code 128, GS1-128, EAN-13, EAN-8, UPC-A, Code 39, ITF, ITF-14 |
| `TsbGS1` | GS1-Daten (UDI, Logistik) prüfen und für die Symbole aufbereiten |
| `TsbUdiLabel` | **Zubehör:** fertiges UDI-Etikett für Medizinprodukte (GS1 Data Matrix, Symbole nach ISO 15223-1, Klarschrift, GS1-128) als SVG in mm oder als Bild für den Etikettendrucker |

Das Modul ist **reiner tsbNeoBasic-Code** wie tsbPostgres und tsbGoogleAuth: Quelltext-Dateien,
die in das Programm-Projekt kopiert werden. Keine Bibliothek neben dem Programm, kein Netzverkehr,
keine fremden Dienste. Was es tut, steht vollständig in den `.tsbnb`-Dateien. Damit ist es Teil
des eigenen Frameworks und keine SOUP.

Ausgabe jeweils als `Picture` (Desktop, Web, Datei), SVG (Web, Druck) oder – für QR und Data
Matrix – als Text mit Blockzeichen für die Konsole.

## Voraussetzungen

| Was | Voraussetzung |
|---|---|
| tsbNeoBasic | 27.0.0 oder neuer |
| Projektart | Konsole, Desktop, Web (geprüft mit `tsbneobasic check`) |
| Anzeige | `ImageViewer`/`WebImageViewer`, SVG oder Konsole |

## Inhalt

| Datei | Inhalt |
|---|---|
| [einbinden.md](einbinden.md) | welche Dateien, zusammen mit tsbGoogleAuth, anzeigen und drucken, Fehler |
| [referenz.md](referenz.md) | alle Klassen, Aufrufe, Konstanten; GS1-AIs |
| [beispiele.md](beispiele.md) | QR-Code, Konsole, WLAN, EAN-13, Bauteil, UDI-Etikett, Versandkarton |
| [architektur.md](architektur.md) | Aufbau und Verfahren der Normen |
| [sicherheit.md](sicherheit.md) | was das Modul sicherstellt, Pflichten des Programms |
| [test.md](test.md) | Test mit unabhängigen Lesern (ZXing, libdmtx, eigener QR-Decoder) |
| [grenzen.md](grenzen.md) | was fehlt, Druck, Verlauf der Funde |
