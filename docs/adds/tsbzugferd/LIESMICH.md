# tsbzugferd – E-Rechnungen (ZUGFeRD / Factur-X) für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0) · geprüft mit tsbNeoBasic 27.1.0 · Projektarten: Konsole, Desktop, Web

Erzeugt die Rechnungs-XML nach EN 16931, bettet sie in ein PDF/A-3 ein und liest sie wieder aus. Dazu ein
Zusammenführer für PDF-Dateien mit Stempel. Reiner tsbNeoBasic-Quelltext.

## Einbinden

Den Ordner `tsbzugferd/` in den Projektordner legen (neben die `.tsbnbproj`). tsbNeoBasic übersetzt jede
`.tsbnb`-Datei unterhalb des Projektordners automatisch.

## Abhängigkeiten

- **Braucht:** nichts. Verträgt sich mit allen anderen Adds.
- Die PDF-Vorlage muss schon PDF/A-2 oder PDF/A-3 sein (LibreOffice oder `PDFDocument` mit `PDFA = True`).

## Dokumentation

| Datei | Inhalt |
|---|---|
| `docs/README.md` | Einstieg, Begriffe |
| `docs/einbinden.md` | erste Rechnung, PDF-Vorlage |
| `docs/referenz.md` | alle Klassen und Member, Einheiten, Steuerkategorien |
| `docs/beispiele.md` | Rabatt, Storno, Ausland, Anzahlung; Programm in `docs/beispiel/` (`.tsbnb.txt`) |
| `docs/validator.md` | Rechnungen mit dem Validator prüfen |
| `docs/fehler.md`, `docs/sicherheit.md`, `docs/grenzen.md` | Meldungen, Sicherheit, Grenzen |
| `docs/architektur.md`, `docs/test.md` | Aufbau, Prüfung |
| `ROADMAP.md` | Stand, offene Punkte |

Hinweis für KI-Assistenten: Vor Code mit diesen Klassen `docs/referenz.md` und `docs/grenzen.md` lesen. Häufige
Fehler: PDF als Text statt mit `BinaryStream` gelesen, gewöhnliches PDF als Vorlage, Summen im Layout selbst
gerechnet, Storno mit negativem Preis statt negativer Menge, `Round2(a * b)` statt `RoundedProduct(a, b)` (rundet
zweimal, Cent-Fehler).

Nicht enthalten: Testprogramm, Testskripte, Projektdateien (siehe Quellordner `tsbZugferd`), der Validator.
