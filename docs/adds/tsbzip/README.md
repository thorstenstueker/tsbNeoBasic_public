# tsbzip

ZIP-Archive für tsbNeoBasic: die Klasse `TsbZipArchive` als BASIC-Dateien zum Einfügen in ein
Projekt – erstellen, lesen, ändern, entpacken, **mit Passwort** (WinZip-AES-256/192/128, auf Wunsch
ZipCrypto). Reiner tsbNeoBasic-Quelltext: Deflate, CRC-32 und AES sind selbst geschrieben, keine
Bibliothek (keine SOUP). `TsbZipArchive` hat die Member des eingebauten `ZIPArchive` (das auf der
Rust-Bibliothek `zip` beruht); Code dafür kompiliert nach Umbenennen der Klasse.

| Ordner/Datei | Inhalt |
|---|---|
| `Zip/` | die Dateien für das Programm-Projekt, Anleitung in `Zip/README.md` |
| `Zip/ZipTest.tsbnbproj`, `Zip/Test/` | Testprogramm (gehört nicht ins Programm-Projekt) |
| `tests/run-tests.sh` | erzeugt Referenzarchive, baut und startet den Test, prüft die geschriebenen Archive mit 7-Zip, unzip und Python |
| `tools/make-refs.py`, `tools/verify-out.py` | Referenzarchive (Python zipfile, Info-ZIP, 7-Zip) und Gegenprüfung |
| `tools/package.sh` | baut die Release-Pakete (zip, tar.gz, SHA256SUMS) in `dist/` |
| `docs/` | **Dokumentation**: Einstieg in `docs/README.md` |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen und Funde mit Risikobewertung |

AES kommt aus dem Projekt **tsbaes** (`../tsbaes`, Datei `TsbAes.tsbnb`); `Zip/TsbAes.tsbnb` ist eine
Kopie, `tests/run-tests.sh` und `tools/package.sh` prüfen, dass sie gleich ist.

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1; 2026-12-14), enthält tsbaes 27.0.0. Pakete: `tools/package.sh 27.0.0` → `dist/`.

Stand: 2026-12-14, geprüft mit tsbNeoBasic 27.0.0 (Linux x64, Windows x64 unter Wine).
