# Sicherheit

## Passwörter und Verfahren

| Verfahren | Einstellung | Stärke | Öffnen mit |
|---|---|---|---|
| WinZip-AES-256 | `kEncryptAES256` (Standard) | stark | 7-Zip, WinZip, PeaZip, bsdtar/libarchive, tsbzip; **nicht** Windows-Explorer, nicht Info-ZIP `unzip`, nicht macOS-Archivprogramm |
| WinZip-AES-192/-128 | `kEncryptAES192`/`kEncryptAES128` | stark | wie oben |
| ZipCrypto | `kEncryptZipCrypto` | **gebrochen** | alle, auch Windows-Explorer |

- **AES (AE-2):** Schlüssel aus dem Passwort mit PBKDF2-HMAC-SHA1 und 1000 Runden (so legt es das
  Format fest), zufälliges Salz je Eintrag, AES-CTR, HMAC-SHA1 über die verschlüsselten Daten. Der
  MAC erkennt jede Veränderung (`kDamaged`). Weil das Format nur 1000 Runden vorsieht, hängt die
  Sicherheit vor allem an der **Länge des Passworts**: mindestens 12 Zeichen, besser eine
  Passphrase; ein kurzes Passwort lässt sich offline durchprobieren.
- **ZipCrypto** ist mit bekanntem Klartext (z. B. 12 Bytes einer bekannten Datei im Archiv) in
  Minuten zu brechen (Werkzeug bkcrack). Nur für Empfänger, die nichts anderes öffnen können, und
  nie für vertrauliche Daten.
- **Was nicht verschlüsselt ist:** Dateinamen, Größen, Datum, Anzahl der Einträge und der
  Archiv-Kommentar stehen bei ZIP immer offen im Archiv. Wer auch Namen verbergen muss: das Archiv
  ohne Passwort bauen und als Ganzes noch einmal verschlüsselt verpacken (inneres Archiv als ein
  Eintrag).
- **Zeichen im Passwort:** tsbzip nimmt das Passwort als UTF-8. 7-Zip lehnt bei ZIP Passwörter mit
  Zeichen außerhalb ASCII ab; für den Austausch nur ASCII verwenden.
- **Passwort im Programm:** Ein Passwort als Text im Quelltext findet man mit `strings` im Programm
  (der Compiler warnt). Passwörter vom Benutzer abfragen oder aus einem Schlüsselspeicher holen.

## Fremde Archive

- **Zip-Slip:** `ExtractAll` prüft alle Namen, bevor es etwas schreibt (`..`, absolute Pfade,
  Laufwerksbuchstaben, `:`, NUL → `kUnsafeName`). Bei `Extract` wählt das Programm die Zieldatei
  selbst. Symbolische Links im Archiv werden als normale Dateien mit dem Linkziel als Inhalt
  geschrieben, nie als Link.
- **Zip-Bomben:** Ein Eintrag wird nie größer entpackt als `Size(i)` angibt (sonst `kDamaged`).
  `Size` und `Count` vor dem Entpacken fremder Archive prüfen (Beispiel in `beispiele.md`); der
  Speicher wird höchstens bis `Size` belegt.
- **Beschädigte Daten:** Jeder Zugriff auf die Archivdaten ist gegen ihr Ende geprüft; alle Fehler
  enden als `TsbZipException`. Geprüft mit 2500 veränderten Archiven und Deflate-Strömen (Fuzz,
  siehe `test.md`).
- Das ganze Archiv liegt im Speicher: Ein sehr großes fremdes Archiv kann den Speicher füllen. Vor
  `Open` die Dateigröße prüfen.

## Grenzen

- AES aus tsbaes arbeitet mit Tabellen (Cache-Seitenkanal, siehe tsbaes `docs/sicherheit.md`); für
  Archive auf dem eigenen Rechner ohne Bedeutung.
- Strings mit Passwort und Klartext bleiben im Speicher, bis er wiederverwendet wird.
