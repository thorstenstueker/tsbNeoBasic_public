# tsbQrCode

QR-Codes, Data Matrix und Strichcodes für tsbNeoBasic – als BASIC-Dateien zum Einfügen in ein
Projekt, reiner tsbNeoBasic-Quelltext ohne Bibliothek und ohne Netzverkehr:

- `TsbQRCode` – QR-Code (ISO/IEC 18004), Versionen 1–40, L/M/Q/H, Ziffern-/Alphanumerik-/Byte-Modus
- `TsbDataMatrix` – Data Matrix ECC 200 (ISO/IEC 16022), alle 30 Größen, GS1
- `TsbBarcode` – Code 128, GS1-128, EAN-13, EAN-8, UPC-A, Code 39, ITF, ITF-14
- `TsbGS1` – GS1-Daten (UDI-DI/UDI-PI, SSCC) prüfen und aufbereiten
- `TsbUdiLabel` – Zubehör: UDI-Etikett für Medizinprodukte (SVG in mm, Bild für 300-dpi-Drucker)

| Ordner/Datei | Inhalt |
|---|---|
| `QrCode/` | die Dateien für das Programm-Projekt, Anleitung in `QrCode/README.md` |
| `QrCode/QrCodeTest.tsbnbproj`, `QrCode/Test/` | Testprogramm (gehört nicht ins Programm-Projekt) |
| `tests/run-tests.sh`, `tests/cross.py`, `tests/qr_reference.py`, `tests/zxread.cpp` | Test: erwartete Werte der Normen, dann jedes Symbol von unabhängigen Lesern geprüft (ZXing, libdmtx, eigener QR-Decoder) |
| `docs/` | **Dokumentation**: Einstieg in `docs/README.md`; Beispiel `docs/beispiel/CodeBeispiele.tsbnb` |
| `tools/package.sh` | baut die Release-Pakete (zip, tar.gz, SHA256SUMS) in `dist/` |
| `ROADMAP.md` | Stand, Entscheidungen, offene Punkte mit Bewertung |

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1), freigegeben am 2026-12-14 (Paket: `tools/package.sh 27.0.0` → `dist/`).

Voraussetzung: tsbNeoBasic 27.0.0 oder neuer.

Stand: 2026-12-14, geprüft mit tsbNeoBasic 27.0.0 (Linux x64, Windows x64 unter Wine).
