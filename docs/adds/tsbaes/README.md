# tsbaes

AES für tsbNeoBasic: die Klasse `TsbAes` als eine BASIC-Datei zum Einfügen in ein Projekt. Reiner
tsbNeoBasic-Quelltext ohne Bibliothek (keine SOUP), damit es in mehreren Produkten (z. B. tsbzip)
benutzt werden kann.

- Blockchiffre AES nach FIPS-197 mit 128-, 192- und 256-Bit-Schlüssel
- Betriebsarten ECB, CBC (mit oder ohne PKCS#7-Auffüllung) und CTR (Zähler Big Endian nach
  SP 800-38A oder Little Endian wie WinZip-AES)
- Selbsttest `TsbAes.SelfTest` gegen die Beispiele aus FIPS-197 und SP 800-38A

| Ordner/Datei | Inhalt |
|---|---|
| `Aes/TsbAes.tsbnb` | **die** Datei für das Programm-Projekt, Kurzanleitung in `Aes/README.md` |
| `Aes/AesTest.tsbnbproj`, `Aes/Test/` | Testprogramm (gehört nicht ins Programm-Projekt) |
| `tests/run-tests.sh` | prüft die Sollwerte, baut und startet den Test |
| `tools/make-vectors.py` | erzeugt die Sollwerte `Aes/Test/Vectors.tsbnb` mit Python `cryptography` (OpenSSL) |
| `tools/package.sh` | baut die Release-Pakete (zip, tar.gz, SHA256SUMS) in `dist/` |
| `docs/` | **Dokumentation**: Einstieg in `docs/README.md` |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen und Funde mit Risikobewertung |

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1; 2026-12-14). Pakete: `tools/package.sh 27.0.0` → `dist/`.

Stand: 2026-12-14, geprüft mit tsbNeoBasic 27.0.0 (Linux x64, Windows x64 unter Wine).
