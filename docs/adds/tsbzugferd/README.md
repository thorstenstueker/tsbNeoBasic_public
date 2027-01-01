# tsbZugferd

E-Rechnungen für tsbNeoBasic: Rechnungsdaten nach EN 16931 als XML (`factur-x.xml`) erzeugen, in ein PDF/A-3
einbetten und wieder auslesen (ZUGFeRD 2.x / Factur-X 1.x). Dazu ein Zusammenführer für PDF-Dateien mit Stempel.
Reiner tsbNeoBasic-Quelltext, keine Bibliothek neben dem Programm.

| Ordner/Datei | Inhalt |
|---|---|
| `Zugferd/` | die Dateien für das Programm-Projekt, Kurzanleitung in `Zugferd/README.md` |
| `docs/` | **Dokumentation**, Einstieg in `docs/README.md`; Beispiel in `docs/beispiel/` |
| `ZugferdTest.tsbnbproj`, `Test/` | Testprogramm (gehört nicht ins Programm-Projekt) |
| `tests/run-tests.sh`, `tests/pruefen.py` | Test mit Validator und unabhängiger Prüfung |
| `ROADMAP.md` | Stand, behobene Mängel, offene Punkte |

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0), Stand 2026-12-24. Geprüft mit tsbNeoBasic 27.1.0 (Linux x64, Windows x64 unter Wine) und dem
Validator Mustang 2.27.0. Freigegeben am 2026-12-24.
