# tsbqrcode – QR-Code, Data Matrix, Strichcodes, UDI für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1) · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer · Projektarten: Konsole, Desktop, Web

Klassen `TsbQRCode` (ISO/IEC 18004), `TsbDataMatrix` (ECC 200), `TsbBarcode` (Code 128, GS1-128,
EAN-13/8, UPC-A, Code 39, ITF, ITF-14), `TsbGS1`, `TsbUdiLabel`. Ausgabe als Bild, SVG oder Text.
Reiner tsbNeoBasic-Quelltext.

## Einbinden

Den Ordner `tsbqrcode/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch.

Wer nur einen Teil braucht, kann Dateien aus `QrCode/` löschen. Dabei die Abhängigkeiten im Modul
beachten: `TsbGS1` braucht `TsbDataMatrix` und `TsbBarcode`; `TsbUdiLabel` braucht `TsbGS1`,
`TsbDataMatrix` und `TsbBarcode`. `TsbQRCode` steht für sich.

## Abhängigkeiten

- **Braucht:** nichts.
- **Wird gebraucht von:** **tsbgoogleauth** (QR-Code für die Einrichtung, Klasse `TsbQRCode`). Wer
  tsbgoogleauth einbindet, muss tsbqrcode ebenfalls einbinden und darf dann `QrCode/TsbQRCode.tsbnb`
  nicht löschen.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `QrCode/README.md` | Dateien und Kurzbeispiel |
| `docs/README.md` | Einstieg in die ausführliche Dokumentation |
| `docs/einbinden.md` | Einbinden je Projektart |
| `docs/referenz.md` | alle Klassen und Member |
| `docs/beispiele.md` | Beispiele; der Code steht in `docs/beispiel/CodeBeispiele.tsbnb.txt` |
| `docs/architektur.md`, `docs/grenzen.md`, `docs/sicherheit.md`, `docs/test.md` | Aufbau, Grenzen, Sicherheit, Prüfung |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen, Funde mit Risikobewertung |

Das Beispiel heißt in diesem Paket `CodeBeispiele.tsbnb.txt` (in der Doku: `CodeBeispiele.tsbnb`),
damit es nicht ins Programm übersetzt wird. Zum Verwenden die Teile in eigenen Code kopieren.

Hinweis für KI-Assistenten: Vor Code mit diesen Klassen `docs/referenz.md` und `docs/beispiele.md`
lesen.

Nicht enthalten: Testprogramm, Testskripte, Projektdateien (siehe Quell-Repository `tsbQrCode`).
