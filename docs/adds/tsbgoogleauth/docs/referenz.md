# Referenz

Zeiten sind immer **Sekunden seit 1970-01-01 00:00:00 UTC** (Unix-Zeit). Geheimnisse sind
Base32-Text (RFC 4648), wie ihn die App erwartet.

## TsbAuthenticator

Hält nur Einstellungen; ein Objekt kann allen Benutzern und Threads dienen. Alles, was zu einem
Benutzer gehört, steht in einem `TsbOtpState`.

### Einstellungen

Ein Wert außerhalb des Erlaubten ist eine `InvalidArgumentException`; die Einstellung bleibt dann
unverändert.

| Eigenschaft | Erlaubt | Standard | Bedeutung |
|---|---|---|---|
| `Issuer As String` | 1–100 Bytes, kein `:`, keine Steuerzeichen | `""` | Name des Dienstes in der App; Pflicht für `ProvisioningURI` |
| `Digits As Integer` | 6, 8 | 6 | Ziffern eines Codes |
| `Period As Integer` | 30, 60 | 30 | Sekunden, die ein Code gilt |
| `Algorithm As Integer` | `AlgorithmSHA1`, `AlgorithmSHA256`, `AlgorithmSHA512` | SHA1 | HMAC-Verfahren |
| `Window As Integer` | 0, 1, 2 | 1 | Zeitschritte vor und nach dem aktuellen, die auch gelten (1 = ±30 s) |
| `LockAfter As Integer` | 1–10 | 3 | Fehlversuche in Folge bis zur ersten Sperre |
| `LockSeconds As Integer` | 5–3600 | 30 | erste Sperre in Sekunden, verdoppelt sich mit jedem weiteren Fehlversuch |
| `MaxLockSeconds As Integer` | `LockSeconds`–86400 | 900 | längste Sperre |
| `BlockAfter As Integer` | `LockAfter`–100 | 10 | Fehlversuche in Folge bis zur Blockade |

Mit den Standardwerten: Fehlversuch 1–2 ohne Folge, 3 → 30 s Sperre, 4 → 60 s, 5 → 120 s,
6 → 240 s, 7 → 480 s, 8 und 9 → 900 s, 10 → blockiert und 900 s gesperrt.

### Konstanten

| Konstante | Wert | Bedeutung | zählt als Fehlversuch |
|---|---|---|---|
| `ResultOK` | 0 | Code angenommen | – |
| `ResultWrongCode` | 1 | falscher Code | ja |
| `ResultBadFormat` | 2 | nicht genau `Digits` Ziffern | ja |
| `ResultReplayed` | 3 | Code war schon benutzt | ja |
| `ResultLockedOut` | 4 | gesperrt für `RetryAfter` Sekunden; Code nicht angesehen | nein |
| `ResultBlocked` | 5 | blockiert bis `TsbOtpState.Unblock` | nein (beim Fehlversuch, der blockiert: ja) |
| `ResultBadSecret` | 6 | gespeichertes Geheimnis ungültig (Fehler des Programms) | nein |
| `ResultClockInvalid` | 7 | Uhr des Rechners vor 2020 | nein |
| `AlgorithmSHA1`, `AlgorithmSHA256`, `AlgorithmSHA512` | 1, 2, 3 | für `Algorithm` | |

### Methoden

| Methode | Beschreibung |
|---|---|
| `NewSecret() As String` | neues Geheimnis aus dem Zufallsgenerator des Betriebssystems, so viele Bytes wie der HMAC liefert (SHA1: 20 Bytes = 32 Zeichen, SHA256: 52, SHA512: 103 Zeichen) |
| `IsValidSecret(secret) As Boolean` | gültiges Base32 mit 16 bis 64 Bytes |
| `ProvisioningURI(account, secret) As String` | Link für die App: `otpauth://totp/<Issuer>:<account>?secret=…&issuer=…&algorithm=…&digits=…&period=…`. `account`: 1–100 Bytes, kein `:`, keine Steuerzeichen. Alle Teile prozent-kodiert (RFC 3986), das Geheimnis in seiner einen Schreibweise (groß, ohne `=`). Ungültige Werte: `InvalidArgumentException`. **Enthält das Geheimnis.** |
| `ProvisioningQR(account, secret) As TsbQRCode` | der Link von `ProvisioningURI` als QR-Code (Fehlerkorrektur M), im Programm erzeugt. Bild nur diesem Benutzer zeigen, nicht speichern oder zwischenspeichern |
| `CodeAt(secret, unixTime) As String` | Code zu einer Zeit; für Tests und für die Anzeige beim Administrator. Eine Anmeldung prüft man mit `Verify` |
| `Verify(secret, code, state) As Boolean` | prüft `code` jetzt. `True` nur, wenn der Code stimmt, noch nicht benutzt ist und der Benutzer weder gesperrt noch blockiert ist. Setzt `state`; **`state` danach immer speichern**. `state = Nil`: `InvalidArgumentException` |
| `VerifyAt(secret, code, state, unixTime) As Boolean` | `Verify` zu einer gegebenen Zeit (für Tests) |
| `NewRecoveryCodes(count, hashes()) As String()` | `count` (1–20) neue Wiederherstellungscodes `XXXX-XXXX-XXXX-XXXX`; `hashes()` wird geleert und bekommt je Code den Hash zum Speichern |
| `UseRecoveryCode(code, hashes(), state) As Boolean` | prüft einen Wiederherstellungscode unter derselben Sperre wie `Verify`. Bei Erfolg wird sein Hash aus `hashes()` entfernt und eine Blockade aufgehoben (`state.Unblock`). **`hashes()` und `state` danach speichern** |
| `UseRecoveryCodeAt(code, hashes(), state, unixTime) As Boolean` | dasselbe zu einer gegebenen Zeit |

Ablauf von `Verify` (in dieser Reihenfolge):

1. `state.Blocked` → `ResultBlocked`.
2. Uhr vor 2020-01-01 → `ResultClockInvalid`.
3. Zeit vor `state.LockedUntil` → `ResultLockedOut`, `state.RetryAfter` = verbleibende Sekunden.
4. Geheimnis ungültig oder kürzer als 16 / länger als 64 Bytes → `ResultBadSecret`.
5. Code nicht genau `Digits` ASCII-Ziffern (Leerzeichen entfernt) → `ResultBadFormat`, Fehlversuch.
6. Codes aller Zeitschritte `aktuell − Window … aktuell + Window` berechnen und mit konstanter Zeit
   vergleichen. Trifft einer mit Schritt > `state.LastStep`: angenommen, `LastStep` = der höchste
   solche Schritt, Fehlversuche und Sperre gelöscht → `ResultOK`.
7. Trifft nur ein Schritt ≤ `LastStep` → `ResultReplayed`, Fehlversuch; sonst `ResultWrongCode`,
   Fehlversuch.

Ein Fehlversuch erhöht `Failures`. Bei `Failures ≥ LockAfter` wird gesperrt, bei
`Failures ≥ BlockAfter` zusätzlich blockiert (`ResultBlocked`). Die Sperre gilt auch während der
Blockade, damit auch Wiederherstellungscodes nur gebremst probiert werden können.

`UseRecoveryCode` macht 2., 3. (eine Blockade gilt hier nicht, dafür sind die Codes da), prüft dann
die Form (`ResultBadFormat`) und die Hashes (`ResultWrongCode`).

## TsbQRCode

QR-Code nach ISO/IEC 18004 (Model 2), reiner tsbNeoBasic-Code. Die Datei stammt seit 2026-12-14
aus **tsbQrCode** (dort gepflegt, gleiche Datei; Entscheidung des Nutzers 2026-12-14): Ziffern-,
Alphanumerik- oder Byte-Modus (UTF-8) für den ganzen Text, Versionen 1–40, Fehlerkorrektur L/M/Q/H,
Maske nach den Strafpunkt-Regeln der Norm, Farben. Der `otpauth`-Link (Kleinbuchstaben) wird im
Byte-Modus kodiert. Wer tsbQrCode zusätzlich nutzt, behält nur eine `TsbQRCode.tsbnb`.
Vollständige Beschreibung: `docs/referenz.md` von tsbQrCode.

| Mitglied | Beschreibung |
|---|---|
| `Shared Encode(text, eccLevel = ECCMedium, maskPattern = -1) As TsbQRCode` | QR-Code in der kleinsten Version, die den Text fasst. `maskPattern` −1: Maske mit den wenigsten Strafpunkten; 0–7: diese Maske (für Tests). Zu lang (über 2953 Bytes bei L, 2331 bei M), falsches `ecc` oder `mask`: `InvalidArgumentException` |
| `ECCLow`, `ECCMedium`, `ECCQuartile`, `ECCHigh` | 0–3: Fehlerkorrektur ca. 7, 15, 25, 30 % |
| `Version`, `Size`, `ECC`, `Mode`, `Mask` | Version (1–40), Module je Seite (21–177, ohne Ruhezone), Fehlerkorrektur, Modus (`ModeNumeric` 1, `ModeAlphanumeric` 2, `ModeByte` 4), Maske; nur lesen |
| `IsDark(x, y) As Boolean` | Modul in Spalte `x`, Zeile `y` dunkel; außerhalb `False` |
| `ToPicture(moduleSize = 6, border = 4, foreground, background) As Picture` | Bild, schwarz auf weiß oder in den Farben; `moduleSize` 1–64 Pixel je Modul, `border` 2–20 Module Ruhezone (Norm: 4) |
| `ToSVG(moduleSize = 6, border = 4, foreground, background) As String` | SVG-Dokument mit einem Pfad, `shape-rendering="crispEdges"` |
| `ToText(border = 2, dark = True) As String` | Text mit `█ ▀ ▄` und Leerzeichen, zwei Zeilen je Textzeile, für die Konsole. `dark = False` für dunkle Konsolen (dann werden die hellen Module als Zeichen gezeichnet) |

## TsbOtpState

Was pro Benutzer zwischen zwei Prüfungen gespeichert werden muss.

| Mitglied | Beschreibung |
|---|---|
| `LastStep As Int64` | Zeitschritt des zuletzt angenommenen Codes; nur spätere werden angenommen |
| `Failures As Integer` | Fehlversuche in Folge |
| `LockedUntil As Int64` | bis zu dieser Zeit wird jede Prüfung abgelehnt |
| `Blocked As Boolean` | blockiert bis `Unblock` |
| `LastResult As Integer` | Ergebnis der letzten Prüfung (`TsbAuthenticator.Result…`); wird nicht gespeichert |
| `RetryAfter As Integer` | Sekunden bis zur nächsten möglichen Prüfung (bei Sperre); wird nicht gespeichert |
| `ToString() As String` | der Zustand als Text, z. B. `otps1:59906080:0:0:0` |
| `Shared Parse(text) As TsbOtpState` | Zustand aus Text; `""` ergibt einen neuen Zustand. Alles andere, was nicht genau die Form von `ToString` hat, ist eine `UnsupportedFormatException`: Ein beschädigter Zustand gilt nie als neuer |
| `Unblock()` | hebt Blockade und Sperre auf, löscht die Fehlversuche. `LastStep` bleibt: ein benutzter Code bleibt benutzt |

`Unblock` ist für den Administrator gedacht (nach Prüfung der Person) und wird von
`UseRecoveryCode` aufgerufen.

## TsbSecretVault

Hält Geheimnisse verschlüsselt und an einen Kontext (die Benutzer-ID) gebunden.

| Mitglied | Beschreibung |
|---|---|
| `Constructor(master As String)` | Master-Schlüssel als Base64url von genau 32 Bytes, sonst `InvalidArgumentException` |
| `Shared NewMasterKey() As String` | neuer Master-Schlüssel (43 Zeichen) |
| `Seal(secret, context) As String` | versiegelt; `context` darf nicht leer sein. Jedes Mal ein anderes Ergebnis (zufällige Nonce) |
| `Open(sealed, context) As String` | das Geheimnis. Falscher Schlüssel, anderer Kontext, verändertes oder beschädigtes Siegel: `UnsupportedFormatException`, nie ein falsches oder leeres Geheimnis |

Format und Verfahren: [architektur.md](architektur.md#tresor).

## TsbRecoveryCode (Modul)

| Methode | Beschreibung |
|---|---|
| `NewCode() As String` | neuer Code, 80 Bit, `XXXX-XXXX-XXXX-XXXX` (Crockford Base32: Ziffern und Großbuchstaben ohne I, L, O, U) |
| `Hash(code) As String` | Hash zum Speichern, `rc1$<salz>$<sha256>`, Salz zufällig. Kein Code: `InvalidArgumentException` |
| `Find(code, hashes()) As Integer` | Index des passenden Hashes; −1 keiner, −2 keine gültige Schreibweise. Vergleicht alle Einträge; beschädigte passen nie |

Eingabe: Groß-/Kleinschreibung egal, `-` und Leerzeichen werden übergangen, `O` gilt als `0`,
`I` und `L` als `1`.

## TsbOtp (Modul)

Bausteine, ohne Zustand. Programme brauchen sie normalerweise nicht direkt.

| Methode | Beschreibung |
|---|---|
| `HOTP(key, counter, digits, algorithm) As String` | HOTP nach RFC 4226 (Schlüssel als Bytes) |
| `TimeStep(unixTime, period) As Int64` | Zeitschritt nach RFC 6238 (T0 = 0); −1 vor 1970 |
| `NormalizeCode(code, digits) As String` | Code ohne Leerzeichen; `""` wenn nicht genau `digits` ASCII-Ziffern |
| `ConstantTimeEquals(a, b) As Boolean` | Vergleich, dessen Dauer nur von den Längen abhängt |
| `Base32Encode(data)`, `Base32Decode(text, ByRef ok)` | RFC 4648; Dekodieren streng (siehe [architektur.md](architektur.md#base32)) |
| `CrockfordEncode`, `NormalizeCrockford` | für Wiederherstellungscodes |
| `PercentEncode(text)` | RFC 3986, alles außer `A–Z a–z 0–9 - . _ ~` |
| `Base64UrlEncode`, `Base64UrlDecode(text, ByRef ok)` | RFC 4648 Abschnitt 5, ohne `=`; Dekodieren nur in der einen Schreibweise |
| `HashOf`, `AlgorithmName`, `HashLength` | zu den Algorithmus-Konstanten; unbekannte Werte: `InvalidArgumentException` |
| `Int64BE`, `Int32BE`, `XorBytes`, `UnixNow` | Hilfen |
| Konstanten | `MinSecretBytes` 16, `MaxSecretBytes` 64, `MinPlausibleTime` 1577836800 (2020-01-01) |
