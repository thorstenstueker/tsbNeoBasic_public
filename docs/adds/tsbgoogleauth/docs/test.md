# Test

## Aufruf

```sh
tests/run-tests.sh          # Ergebnis: "all tests passed" und Exit-Code 0, sonst FAIL … und 1
tests/run-tests.sh -v       # zeigt jede einzelne Prüfung
CROSS=20000 tests/run-tests.sh   # mehr Codes im Gegencheck
```

Voraussetzungen: `tsbneobasic`, `python3` mit PIL/Pillow (für den QR-Decoder; sonst nur die
Standardbibliothek). Umgebung:

| Variable | Bedeutung | Standard |
|---|---|---|
| `TSBNEOBASIC` | Pfad des Compilers | `tsbneobasic` im PATH, sonst `~/Schreibtisch/tsbNeoBasic-linux-x64/tsbneobasic` |
| `CROSS` | Zahl der Codes im Gegencheck | 3000 |

Windows-Build unter Wine (von Hand):

```sh
tsbneobasic build --target windows-x64 Authenticator/AuthenticatorTest.tsbnbproj
wine Authenticator/build/windows-x64/AuthenticatorTest.exe
wine Authenticator/build/windows-x64/AuthenticatorTest.exe cross 500 | tr -d '\r' | python3 -I tests/totp_reference.py
```

## Was geprüft wird

Das Skript

1. baut `Authenticator/AuthenticatorTest.tsbnbproj` (ein Build mit **Warnung** gilt als Fehler),
2. führt das Testprogramm aus (Teil A und B),
3. lässt das Testprogramm Codes für zufällige Geheimnisse (16–64 Bytes), Zeiten (bis Jahr 3237)
   und Einstellungen (SHA1/SHA256/SHA512, 6/8 Ziffern, 30/60 s) ausgeben und vergleicht sie mit
   `tests/totp_reference.py`, einer unabhängigen Umsetzung von RFC 4226/6238 mit Pythons `hmac`,
4. lässt das Testprogramm 130 QR-Codes als PNG schreiben (`qrpng`: alle Versionen 1–40 bis zur
   Kapazitätsgrenze, Stufen L/M/Q/H, jede Maske 0–7 erzwungen und die automatische Wahl, Texte mit
   allen Byte-Werten, leerer Text, Umlaute) und prüft jedes mit `tests/qr_reference.py`, einem
   eigenen, vom Encoder unabhängig geschriebenen Decoder: jedes Pixel, Such-/Takt-/Ausrichtungsmuster
   (Positionen aus der Tabelle in Anhang E, nicht aus der Formel des Encoders), beide Formatkopien
   (BCH), beide Versionskopien (Golay), Zickzack, Blöcke nach Tabelle 9 (für L und M), alle
   Reed-Solomon-Syndrome null, Byte-Modus, Länge, Text, Ende und Füllbytes,
5. übersetzt die Moduldateien in einem neuen Konsolen-, Desktop- und Webprojekt
   (`tsbneobasic check`, ohne Fehler und Warnung) und das Beispiel `docs/beispiel/TwoFactor.tsbnb.txt`.

### Teil A: Testvektoren

| Quelle | Prüfungen |
|---|---|
| RFC 4226 Anhang D (HOTP, Zähler 0–9) | 10 |
| RFC 6238 Anhang B (TOTP, 8 Ziffern, SHA1/SHA256/SHA512, 6 Zeiten von 59 bis 20000000000) | 18 |
| RFC 4648 Abschnitt 10 (Base32, ohne und mit `=`) | 35 |
| Base32 darüber hinaus: Kleinschreibung, Leerzeichen, 13 ungültige Schreibweisen | 17 |

### Teil B: Regeln

| Gruppe | Inhalt |
|---|---|
| `TestHelpers` | Vergleich, Prozent-Kodierung, Base64url (nur kanonisch), Zeitschritt |
| `TestVerify` | richtiger Code, Fenster 0/1/2 an beiden Rändern, 8 Ziffern/60 s/SHA256, Zählen und Zurücksetzen der Fehlversuche |
| `TestReplay` | derselbe Code im selben und im nächsten Schritt, älterer nach neuerem, nach `Parse`, nach `Unblock` |
| `TestInput` | Leerzeichen erlaubt; 15 ungültige Eingaben (leer, kurz, lang, Buchstaben, Vorzeichen, Tabulator, Zeilenende, arabisch-indische und Vollbreiten-Ziffern, NUL, `0x`, `1e5000`, Dezimalpunkt) abgelehnt **und gezählt**; 1000 Ziffern; `state = Nil` |
| `TestLock` | Sperre nach 3, Verdopplung bis 900 s, richtiger Code während der Sperre abgelehnt und nicht gezählt, Blockade nach 10 (mit Sperre), Wiederherstellungscode während Blockade nur unter Sperre, `Unblock`, Sperre in der Zukunft |
| `TestBadSecretAndClock` | 6 ungültige Geheimnisse (leer, zu kurz, 10/15 Bytes, falsches Zeichen, nicht kanonisch), nicht gezählt; Grenzen 16/65 Bytes; Uhr vor 2020; `Verify` mit der echten Uhr |
| `TestState` | Text-Form, Rundreise, 13 beschädigte Zustände → Ausnahme |
| `TestSettings` | Standardwerte; 15 ungültige Einstellungen → Ausnahme, Einstellung unverändert |
| `TestSecretsAndURI` | Länge und Zufall der Geheimnisse; `otpauth`-Link mit Umlaut, `&`, Leerzeichen; eingeschleuste Parameter kodiert; 7 ungültige Eingaben → Ausnahme |
| `TestRecovery` | Form, Hashes ohne Code, Eingabe klein/ohne `-`/mit O und l, einmal benutzbar, Fehlversuche, Blockade aufgehoben, Sperre gilt, beschädigte Hashes |
| `TestQRCode` | Kapazität gegen ISO/IEC 18004 Tabelle 7 (Versionen 1–5, 10, 40 × L/M/Q/H, je Grenze und Grenze + 1 Byte), zu lang, falsches `ecc`/`mask`, Aufbau von Version 1 (Suchmuster, Trenner, dunkles Modul, Taktmuster), gleicher Text = gleiches Symbol, erzwungene Maske, SVG, Text, Bildgröße, ungültige Größen, `ProvisioningQR` |
| `TestVault` | Rundreise, Zufall, anderer Benutzer, anderer Schlüssel, veränderter Text, veränderter Tag, abgeschnitten, leer, anderes Präfix, 5 ungültige Master-Schlüssel, leerer Kontext |

## Prüfnachweis

| Datum | Plattform | Ergebnis |
|---|---|---|
| 2026-12-13 | Linux x64, tsbNeoBasic 27.0.0 (built 2026-12-12) | 362 Prüfungen, 0 Fehler; 3000 Codes gleich der Referenz; 130 QR-Codes vom unabhängigen Decoder gelesen; Konsole, Desktop, Web, Beispiel ohne Fehler und Warnung |
| 2026-12-13 | Windows x64 unter Wine | 362 Prüfungen, 0 Fehler; 500 Codes gleich der Referenz; QR-Code (PNG aus dem Windows-Programm) gelesen |

| 2026-12-13 | Telefon, Google Authenticator | QR-Code (Version 9-M, vom Bildschirm) gescannt, Eintrag „tsbGoogleAuth Test“ angelegt, Code der App gleich dem Code des Moduls im aktuellen Zeitschritt |

Nicht ausgeführt: macOS, ARM, echtes Windows. **Noch ausstehend:** Scan mit weiteren Apps
(Microsoft Authenticator, Aegis …), vom Ausdruck und aus `ToText` im Terminal (ROADMAP Punkt 1). Das Beispiel `TwoFactor` wurde nur übersetzt, nicht
gegen eine Datenbank ausgeführt.

## Tests ergänzen

Neue Prüfungen gehören in `Authenticator/Test/App.tsbnb`, in die passende `Test…`-Methode, mit
`Check`, `CheckEq` oder `CheckResult` (Rückgabe **und** `LastResult`). Jede Änderung am Modul
braucht eine Prüfung, die ohne die Änderung fehlschlägt. Zeiten in Tests immer über `VerifyAt` und
die feste Zeit `T0`, nie über die echte Uhr (außer der einen Prüfung „Verify now“).
