# Test

```sh
tests/run-tests.sh          # -v zeigt jede Prüfung
RELEASE=1 tests/run-tests.sh
WINE=1 tests/run-tests.sh   # Windows-Build unter Wine
```

Das Skript prüft zuerst, ob `Aes/Test/Vectors.tsbnb` noch dem entspricht, was
`tools/make-vectors.py` mit Python `cryptography` (OpenSSL) erzeugt (fester Startwert, also immer
dieselben Werte), baut dann `Aes/AesTest.tsbnbproj` und startet es. Exitcode 0 = alle Prüfungen
bestanden.

| Teil | Inhalt |
|---|---|
| `SelfTest` | FIPS-197 C.1–C.3, SP 800-38A F.2.1, F.5.1 |
| Sollwerte | 126 Fälle aus OpenSSL: ECB, CBC mit und ohne Auffüllung, CTR Big und Little Endian; je 128/192/256 Bit; Längen 0, 1, 15, 16, 17, 31, 32, 33, 100, 255, 1000; Zähler-Überlauf; jede Richtung |
| NIST | SP 800-38A F.1.1/F.1.3/F.1.5 (ECB) mit allen drei Schlüssellängen, Rundenzahl |
| Fehler | falsche Schlüssellängen, ungültige Auffüllung (0, 17, uneinheitlich), kurzer IV, ECB-Länge, leeres CBC, kurzer Block, `CTRAt` außerhalb |
| Strom | `CTRAt` in Stücken = `CTR` am Stück, Rundreisen |
| Geschwindigkeit | AES-256-CTR, Schlüsselaufbau (nur Ausgabe) |

## Stand 2026-12-14

tsbNeoBasic 27.0.0, Linux x64 (Test- und Release-Build) und Windows x64 unter Wine: je 272
Prüfungen, 0 Fehler.
Geschwindigkeit (Release-Build): AES-256-CTR ca. 30 MB/s, Schlüsselaufbau ca. 50 µs.
`tsbneobasic check` in Desktop-, Web- und Bibliotheksprojekt: fehlerfrei.
