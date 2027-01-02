# tsbGoogleAuth

Zweiter Faktor mit Einmal-Codes (Google Authenticator und kompatible Apps, TOTP nach RFC 6238) für
tsbNeoBasic: die Klasse `TsbAuthenticator` mit Zustand, Tresor, Wiederherstellungscodes und
QR-Code-Generator (`TsbQRCode`, ISO/IEC 18004) für die Einrichtung, als
BASIC-Dateien zum Einfügen in ein Projekt. Reiner tsbNeoBasic-Quelltext, ohne Bibliothek und ohne
Netzverkehr. Das Modul setzt die Regeln einer sicheren Prüfung selbst durch: jeder Code nur einmal,
Sperre und Blockade gegen Durchprobieren, strenge Eingabe, Vergleich in konstanter Zeit.

| Ordner/Datei | Inhalt |
|---|---|
| `Authenticator/` | die Dateien für das Programm-Projekt, Anleitung in `Authenticator/README.md` |
| `Authenticator/AuthenticatorTest.tsbnbproj`, `Authenticator/Test/` | Testprogramm (gehört nicht ins Programm-Projekt) |
| `tests/run-tests.sh`, `tests/totp_reference.py`, `tests/qr_reference.py`, `tests/qr_cross.py` | Test mit Gegencheck gegen eine unabhängige Python-Umsetzung (TOTP) und einen unabhängigen QR-Decoder |
| `docs/` | **Dokumentation**: Einstieg in `docs/README.md`; Beispiel `docs/beispiel/TwoFactor.tsbnb` |
| `tools/package.sh` | baut die Release-Pakete (zip, tar.gz, SHA256SUMS) in `dist/` |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen und Funde mit Risikobewertung |

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1; freigegeben 2026-12-14). Pakete: `tools/package.sh 27.0.0` → `dist/`.

Voraussetzung: tsbNeoBasic 27.0.0 oder neuer, Systemuhr über NTP.

Stand: 2026-12-13, geprüft mit tsbNeoBasic 27.0.0 (Linux x64, Windows x64 unter Wine).
