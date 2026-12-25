# Test

```
tests/run-tests.sh [-v]
```

Ablauf (etwa 30 Sekunden):

1. **Bauen** von `QrCode/QrCodeTest.tsbnbproj`; eine Warnung des Compilers gilt als Fehler.
2. **Erwartete Werte** (Testprogramm, 285 Prüfungen): Kapazitäten aus Tabelle 7 von
   ISO/IEC 18004 für alle Modi und Stufen (Versionen 1, 2, 10, 40 – jeweils höchste Menge und
   eine mehr), alle 30 Data-Matrix-Größen und ihre Grenzen (Tabelle 7 von ISO/IEC 16022),
   veröffentlichte Prüfziffern (GS1 09506000134352, EAN 4006381333931, UPC 036000291452,
   EAN-8 96385074, SSCC 106141412345678908), Muster von Start-, Stopp-, Prüf- und FNC1-Zeichen,
   EAN-Parität, GS1-Regeln (Trennzeichen, Datum, Schaltjahr, Zeichensatz, Klammern im Wert),
   alle Fehlerfälle, Bild- und SVG-Größen, Maskierung im SVG.
3. **Unabhängige Prüfung** (`tests/cross.py`), nichts davon nutzt den Code des Moduls:

| Symbol | geprüft durch | Anzahl |
|---|---|---:|
| QR-Code | `tests/qr_reference.py`: eigener Decoder nach ISO/IEC 18004 (jedes Modul, Format- und Versionsbits, Reed-Solomon-Syndrome, Füllbytes, alle drei Modi); dazu die kleinste Version, hier aus Tabelle 9 der Norm berechnet | 144 |
| QR-Code | ZXing (zxing-cpp) liest jedes Symbol, Stufen L/M/Q/H, Masken 0–7, Versionen 1–40 | 184 |
| Data Matrix | **libdmtx** baut dieselben Daten in derselben Größe: jedes Modul muss gleich sein (Platzierung, Reed-Solomon, Auffüllen, FNC1) – alle 30 Größen, Ziffernpaare, Upper Shift | 130 |
| Data Matrix | ZXing liest jedes Symbol (GS1: Kennung `]d2`) | 130 |
| GS1 | Elementstring hier noch einmal gebaut (Trennregel aus Abb. 7.8.5-2), zufällige AIs, Reihenfolgen, Werte mit Sonderzeichen | 40 |
| GS1-128 | ZXing (Kennung `]C1`, Inhalt mit GS) | 25 |
| EAN-13 (jede erste Ziffer), EAN-8, UPC-A, ITF, ITF-14, Code 39, Code 128 (Ziffernfolgen, Steuerzeichen, gemischt) | ZXing | 140 |
| UDI-Etikett (300 dpi) | ZXing: Data Matrix im Ausschnitt um das Symbol (wie ein gezielter Handscanner), GS1-128 im ganzen Etikett | 3 |

4. **Übersetzen** in neuen Konsolen-, Desktop- und Webprojekten ohne Warnung, und das Beispiel
   `docs/beispiel/CodeBeispiele.tsbnb.txt`. (Bei Desktop und Web prüft `check` von tsbNeoBasic 27
   nur die Syntax; die Typprüfung läuft im Konsolenprojekt.)

## Voraussetzungen

Python 3 mit PIL (Pillow), g++, libdmtx 0.7.x (`libdmtx.so.0`), libZXing 2.x mit Headern.
Fedora: `libdmtx`, `zxing-cpp`, `zxing-cpp-devel`. Ohne Header-Paket: Quelltext derselben
Version entpacken und `ZXING_INCLUDE=<zxing-cpp-x.y.z>/core/src` setzen. Geprüft am 2026-12-14
mit zxing-cpp 2.2.1 (Quelltext-Archiv SHA-256
`02078ae15f19f9d423a441f205b1d1bee32349ddda7467e2c84e8f08876f8635`, nur die Header benutzt;
Bibliothek aus Fedora) und libdmtx 0.7.8.

Die Prüfwerkzeuge sind nur Testwerkzeuge; sie kommen nicht in das Programm.

## Weitere Prüfungen am 2026-12-14

| Prüfung | Ergebnis |
|---|---|
| Windows x64 (Build `--target windows-x64`, unter Wine) | 285 Prüfungen ohne Fehler; Etikett aus dem Windows-Build: Data Matrix und GS1-128 von ZXing gelesen |
| tsbGoogleAuth mit dieser `TsbQRCode.tsbnb` (in einer Kopie) | 362 Prüfungen und 130 QR-Gegenprüfungen ohne Fehler |
| Scan mit Telefon (Nutzer, Musterbogen am Bildschirm: QR Byte/Alphanumerik, Data Matrix, EAN-13, Code 128, Code 39, UDI-Etikett) | **alle lesbar** |
| Handscanner (Nutzer, liest vom Bildschirm), derselbe Musterbogen | **alle lesbar** |
| Druckqualität eines gedruckten Etiketts (Prüfgerät ISO/IEC 15415/15416) | nicht gemessen; hängt von Drucker und Material ab, bei Bedarf je Produkt |
