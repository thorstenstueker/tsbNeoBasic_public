# Test

```sh
MUSTANG=/pfad/Mustang-CLI-2.27.0.jar tests/run-tests.sh
```

Dauer etwa 40 Sekunden. Gebraucht werden Compiler, LibreOffice, Python 3 mit lxml, Poppler, Ghostscript, Java und die
[Mustang-CLI](validator.md). `NO_VALIDATOR=1` lässt den Validator ausdrücklich weg.

| Teil | Inhalt |
|---|---|
| Testprogramm (62 Prüfungen) | Runden (200 000 Produkte auf den Cent), Summen, Sonderzeichen, 24 Regeln von `Validate` einzeln, Einbetten, Auslesen, Ablehnungen, Storno, alle Steuerkategorien, Zusammenführen, 1500 beschädigte Dateien |
| Vorlagen | PDF/A-2 und PDF/A-3 aus LibreOffice, PDF/A aus `PDFDocument`; PDF/A-1 wird abgelehnt |
| `pruefen.py`, ohne Code des Moduls | Reihenfolge der XML, Summen nachgerechnet, Anhang, Metadaten, Querverweise; Poppler und Ghostscript öffnen jede Datei ohne Meldung |
| Validator, gültig | 11 XML-Dateien und 4 PDF-Dateien |
| Validator, Gegenprobe | 5 absichtlich falsche Dateien (Summe, Steuer, fehlender Verkäufer, falsche Einheit, kein PDF/A) müssen ungültig sein |
| Einmalig, nicht in `run-tests.sh` | 200 000 zufällige Positionen mit Rabatt und Steuer, mit Python `Decimal` nachgerechnet: kein Cent Abweichung. 15 000 zufällig beschädigte Dateien: gelesen oder `TsbZugferdException`, kein Hänger |
| Übersetzen | Konsole, Desktop, Web und das Beispiel ohne Warnung |

## Ergebnisse am 2026-12-24

| System | Ergebnis |
|---|---|
| Linux x64, tsbNeoBasic 27.1.0, Mustang 2.27.0 | alles bestanden |
| Windows x64 unter Wine | Testprogramm bestanden, erzeugtes PDF laut Validator gültig |
| Linux arm64, Linux armhf, macOS arm64 | nur übersetzt |

Nicht geprüft: Import in Buchhaltungsprogramme, fremde E-Rechnungen, gezielt bösartige PDF-Dateien.

Bei dieser Prüfung gefunden und behoben: Z-1 bis Z-4, siehe `ROADMAP.md`.
