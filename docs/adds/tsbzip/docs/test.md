# Test

```sh
tests/run-tests.sh          # -v zeigt jede Prüfung
RELEASE=1 tests/run-tests.sh
WINE=1 tests/run-tests.sh   # Windows-Build unter Wine
KEEP=1 tests/run-tests.sh   # temporären Ordner behalten
```

Ablauf:

1. `Zip/TsbAes.tsbnb` muss gleich `../tsbaes/Aes/TsbAes.tsbnb` sein.
2. `tools/make-refs.py` erzeugt **Referenzarchive** mit unabhängigen Werkzeugen: Python `zipfile`
   (gespeichert, Deflate 1/6/9, Kommentar, ZIP64-Extra-Felder, 70 000 Einträge mit
   ZIP64-Verzeichnis, Namen in Codepage 437, vorangestellte Daten, bzip2, LZMA), Info-ZIP `zip`
   (rekursiv, ZipCrypto, aus einer Pipe mit Datendeskriptor), 7-Zip (gespeichert, Deflate,
   AES-128/192/256, ZipCrypto, Deflate64), rohe Deflate-Ströme von zlib (alle Stufen und
   Strategien, Sync-Flush) sowie absichtlich kaputte Archive (kein ZIP, leer, abgeschnitten,
   CRC, Inhaltsverzeichnis außerhalb, Zip-Bombe, Zip-Slip, veränderte AES-Daten).
3. `Zip/ZipTest.tsbnbproj` prüft:
   - Einheiten: CRC-32, PBKDF2/HMAC-SHA1 (RFC 6070/2202), `TsbAes.SelfTest`, Deflate/Inflate in
     allen Stufen mit verschiedenen Daten und allen Längen 0–300, AES- und ZipCrypto-Rundreisen,
     falsche Passwörter, veränderte Daten, von Hand gebaute kaputte Deflate-Ströme;
   - die Schnittstelle (wie der Test des eingebauten `ZIPArchive`, dazu Passwörter, Kommentar,
     Fehlernummern, Zip-Slip-Varianten);
   - den **Vergleich mit dem eingebauten `ZIPArchive`**: derselbe Ablauf mit beiden Klassen ergibt
     dasselbe Protokoll; jede liest die Archive der anderen;
   - jede Zeile der Referenzarchive;
   - **Fuzz**: 1500 veränderte Archive (zufällige Bytes, abgeschnitten) und 1000 veränderte
     Deflate-Ströme – nur `TsbZipException` ist erlaubt;
   - schreibt Archive aller Arten (Stufen, AES-128/192/256, AES mit UTF-8-Passwort, ZipCrypto,
     gemischt, geänderte Archive von 7-Zip und Info-ZIP, Codepage-437-Namen, 70 000 Einträge).
4. `tools/verify-out.py` prüft diese Archive mit **7-Zip** (`7z t`, `7z x` und Vergleich),
   **Info-ZIP** (`unzip -t`, ohne AES), **Python** `zipfile` und einer eigenen, von tsbzip
   unabhängigen AES-Entschlüsselung (Python `hashlib`, `hmac`, `cryptography`).

Fehlende Werkzeuge werden gemeldet und ihre Prüfungen übersprungen. Exitcode 0 und „ALL PASSED“ =
alles bestanden.

## Stand 2026-12-14

tsbNeoBasic 27.0.0, Python 3.15, 7-Zip 26.06, Info-ZIP zip/unzip:

| Build | Testprogramm | Gegenprüfung |
|---|---|---|
| Linux x64, Test-Build | 465 Prüfungen, 0 Fehler | 221, 0 Fehler |
| Linux x64, Release-Build | 465, 0 | 221, 0 |
| Windows x64 unter Wine | 465, 0 | 221, 0 |

Geschwindigkeit (Release-Build, Linux x64, Text 4,1 MB): Deflate Stufe 6 ca. 5 MB/s (19,5 %),
Stufe 1 ca. 15 MB/s (21,9 %), Inflate ca. 20 MB/s; 2 MB Zufallsdaten mit AES-256: hinzufügen ca.
270 ms, lesen ca. 60 ms; 70 000 Einträge schreiben ca. 0,7 s. `tsbneobasic check` in Desktop-,
Web- und Bibliotheksprojekt: fehlerfrei.
