# Architektur

## Aufbau

| Datei | Art | Aufgabe | Zustand |
|---|---|---|---|
| `TsbOtp.tsbnb` | Modul | HOTP, Zeitschritt, Base32, Crockford, Vergleich, Kodierungen | keiner |
| `TsbAuthenticator.tsbnb` | Klasse | Einstellungen, Ablauf der Prüfung, Sperre, Blockade | nur Einstellungen |
| `TsbOtpState.tsbnb` | Klasse | Zustand eines Benutzers, Text-Form | pro Benutzer |
| `TsbRecoveryCode.tsbnb` | Modul | Wiederherstellungscodes | keiner |
| `TsbSecretVault.tsbnb` | Klasse | Tresor | abgeleitete Schlüssel |
| `TsbQRCode.tsbnb` | Klasse | QR-Code (ISO/IEC 18004) | die Module eines Symbols |

Benutzte Funktionen von tsbNeoBasic: `Crypto.HMAC` (SHA1, SHA256, SHA512), `Crypto.SHA256`,
`Crypto.GenerateRandomBytes`, `MemoryBlock`, `Bitwise`, `DateTime.Now.SecondsFrom1970`,
`EncodeBase64`/`DecodeBase64`. Kein Netz, keine Dateien, keine Ereignisse, keine Threads:
Das Modul läuft deshalb in jeder Projektart und auf jedem Ziel gleich.

Texte werden durchweg **byteweise** behandelt (`LenB`, `MidB`, `AscB`, `ChrB`). Ein Code oder
Geheimnis mit Nicht-ASCII-Zeichen wird so nie zeichenweise umgedeutet, sondern abgelehnt.

## HOTP und TOTP

`TsbOtp.HOTP` folgt RFC 4226 Abschnitt 5.3 wörtlich:

1. `HS = HMAC(K, C)` mit dem Zähler `C` als 8 Bytes, höchstwertiges zuerst.
2. Dynamische Kürzung: `offset` = untere 4 Bits des letzten Bytes; 4 Bytes ab `offset`, das oberste
   Bit gelöscht (31 Bit).
3. `Code = Wert mod 10^Digits`, links mit Nullen aufgefüllt.

TOTP (RFC 6238): `C = floor(Unix-Zeit / Period)`, `T0 = 0`. Mit SHA256 und SHA512 ist `HS` 32 bzw.
64 Bytes lang; die Kürzung bleibt gleich (RFC 6238 Abschnitt 1.2). Der Zähler wird als `Int64`
gerechnet; die Zeit 20000000000 (Jahr 2603) aus dem RFC-Testvektor geht.

## Prüfung

```
Verify(secret, code, state, t)
  ├─ state.Blocked?             → ResultBlocked            (nichts gezählt)
  ├─ t < 2020?                  → ResultClockInvalid       (nichts gezählt)
  ├─ t < state.LockedUntil?     → ResultLockedOut          (nichts gezählt, Code nicht angesehen)
  ├─ Geheimnis ungültig?        → ResultBadSecret          (nichts gezählt)
  ├─ Code nicht N Ziffern?      → ResultBadFormat          (Fehlversuch)
  ├─ für jeden Schritt s in [C−W, C+W]: HOTP(s) = Code?   (alle berechnet, konstante Zeit)
  │    höchstes s > LastStep    → LastStep = s, Fehlversuche = 0 → ResultOK
  │    nur s ≤ LastStep         → ResultReplayed           (Fehlversuch)
  └─ sonst                      → ResultWrongCode          (Fehlversuch)
```

Fehlversuch: `Failures + 1`; ab `LockAfter` gesperrt für `LockSeconds · 2^(Failures − LockAfter)`,
höchstens `MaxLockSeconds`; ab `BlockAfter` zusätzlich blockiert.

Was nicht gezählt wird, ist kein Rateversuch: Während einer Sperre wird der Code nicht angesehen,
ein Angreifer erfährt also nichts. Ein ungültiges Geheimnis und eine falsche Uhr sind Fehler des
Betriebs. Sie würden sonst die Benutzer blockieren, ohne dass jemand geraten hat.

Warum der **höchste** passende Schritt: Passen zwei Schritte des Fensters zugleich (Zufall,
Wahrscheinlichkeit etwa 2·10⁻⁶), werden so alle Codes bis zum späteren als benutzt markiert. Das ist
die strengere Wahl.

## Zustand

```
otps1:<LastStep>:<Failures>:<LockedUntil>:<Blocked 0|1>
```

`Parse` nimmt nur genau diese Form an: Präfix `otps1`, fünf Teile, Zahlen nur aus ASCII-Ziffern
(1–15 Stellen, keine Vorzeichen, kein Leerraum), `Blocked` genau `0` oder `1`. `""` ist ein neuer
Zustand (für Benutzer ohne gespeicherten Zustand). Alles andere ist eine Ausnahme: Ein beschädigter
Zustand darf eine Sperre nicht aufheben.

## Base32

Geheimnisse: Alphabet RFC 4648 (`A–Z`, `2–7`). Kodieren: groß, ohne `=`. Dekodieren nimmt
Klein- und Großbuchstaben, Leerzeichen (werden übergangen) und richtiges `=` am Ende. Abgelehnt
werden:

- jedes andere Zeichen (`0`, `1`, `8`, `-`, Zeilenende …),
- Längen, die kein Kodierer erzeugt (1, 3 oder 6 Zeichen in der letzten Achtergruppe),
- gesetzte Bits nach dem letzten Byte (so hat jedes Geheimnis genau eine Schreibweise),
- falsche Zahl von `=`, Daten nach `=`.

Danach muss das Geheimnis 16 bis 64 Bytes haben.

## Wiederherstellungscodes

10 Zufallsbytes = 80 Bit, als 16 Zeichen Crockford Base32 (`0–9`, `A–Z` ohne `I L O U`) in
Vierergruppen. Bei der Eingabe: groß, ohne `-` und Leerzeichen, `O → 0`, `I/L → 1`.

Gespeichert: `rc1$<salz>$<hash>`, Salz 16 Zufallsbytes, Hash
`SHA-256("tsbGoogleAuth recovery code v1" ‖ 0x00 ‖ salz ‖ code)`, beides Base64url. Ein langsamer
Hash (PBKDF2) ist nicht nötig: Bei 80 Bit Zufall sind 2⁸⁰ Versuche nicht zu leisten, auch nicht mit
einer gestohlenen Datenbank. `Find` vergleicht jeden Eintrag, auch nach einem Treffer.

## Tresor

```
kEnc = HMAC-SHA256(master, "tsbGoogleAuth vault v1 enc")
kMac = HMAC-SHA256(master, "tsbGoogleAuth vault v1 mac")
nonce = 16 Zufallsbytes
Schlüsselstrom Block i = HMAC-SHA256(kEnc, nonce ‖ i als 8 Bytes)
c   = geheimnis XOR Schlüsselstrom
tag = HMAC-SHA256(kMac, "tsv1" ‖ Länge(kontext) als 4 Bytes ‖ kontext ‖ nonce ‖ c)
Siegel = "tsv1." ‖ b64url(nonce) ‖ "." ‖ b64url(c) ‖ "." ‖ b64url(tag)
```

`Open` prüft zuerst Form und Längen, dann den Tag in konstanter Zeit, erst danach wird entschlüsselt.
Die Länge des Kontexts steht vor dem Kontext, damit `("ab", "c…")` und `("a", "bc…")` verschiedene
Tags ergeben. Zwei getrennte Schlüssel für Verschlüsseln und Prüfen; der Master-Schlüssel selbst wird
nur zum Ableiten benutzt.

## QR-Code

`TsbQRCode.Encode` arbeitet in den Schritten der Norm (ISO/IEC 18004:2015):

1. **Modus und Version:** Ziffern, alphanumerisch oder Byte für den ganzen Text (ein `otpauth`-Link
   braucht immer Byte, weil er Kleinbuchstaben enthält); dazu die kleinste Version von 1–40, deren
   Datenkapazität (Tabelle 9) Modus (4 Bit), Länge (Byte: 8 Bit bis Version 9, sonst 16) und Daten fasst.
2. **Daten:** Modus (Byte: `0100`), Länge, Daten (Ziffern in Dreiergruppen zu 10 Bit, Zeichenpaare zu
   11 Bit, Bytes zu 8 Bit), bis zu 4 Null-Bits als Ende, auf ganze Bytes aufgefüllt, dann abwechselnd `0xEC` und `0x11` bis zur Kapazität.
3. **Fehlerkorrektur:** Aufteilen in Blöcke (kurze und um ein Byte längere), je Block
   Reed-Solomon über GF(2⁸) mit dem Polynom x⁸+x⁴+x³+x²+1 (0x11D), Generator mit den Nullstellen
   α⁰ … α^(n−1); dann Bytes der Blöcke verschränkt, erst die Daten, dann die Korrektur.
4. **Funktionsmuster:** Suchmuster mit Trennern, Taktmuster, Ausrichtungsmuster (Abstand nach
   Anhang E; Version 32 mit Sonderabstand 26), Platz für Format, Versionsinformation ab Version 7
   (Golay-Code, Polynom 0x1F25), das dunkle Modul.
5. **Platzieren:** im Zickzack von rechts unten, je zwei Spalten, Spalte 6 übersprungen.
6. **Maske:** alle acht Masken werden ausprobiert, jeweils mit den passenden Formatbits
   (BCH-Code, Polynom 0x537, XOR `101010000010010`), und nach den Strafpunkten bewertet: Folgen ab 5
   gleichen Modulen (3 + Überlänge), 2×2-Blöcke (3), Muster 1:1:3:1:1 mit 4 hellen Modulen an einer
   Seite (40; außerhalb des Symbols gilt als hell), Abweichung vom Gleichgewicht hell/dunkel (10 je
   5 %). Die Maske mit den wenigsten Punkten gilt, bei Gleichstand die kleinere Nummer.

Das Ergebnis hängt nur vom Text, der Fehlerkorrektur und der Maske ab: derselbe Text gibt immer
dasselbe Symbol. Ein `otpauth`-Link mit 32 Zeichen Geheimnis ist etwa 120–160 Bytes lang und ergibt
Version 7–9 bei Fehlerkorrektur M (45–53 Module je Seite).

## Was nicht im Modul ist

- Kein Speicher, keine Datenbank: Das Programm entscheidet, wo Zustand und Siegel liegen, und sorgt
  für die Sperre der Zeile.
- Keine Benutzeroberfläche (der QR-Code kommt als `Picture`, SVG oder Text; anzeigen tut ihn das
  Programm).
- Kein HOTP mit Zähler (Ereignis-Codes), kein Push, kein WebAuthn.
