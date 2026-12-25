# Einbinden

## 1. Dateien ins Projekt

Diese Dateien aus `Authenticator/` in den Ordner des Programm-Projekts kopieren (ohne `Test/`,
`build/` und `AuthenticatorTest.tsbnbproj`):

| Datei | Inhalt |
|---|---|
| `TsbAuthenticator.tsbnb` | die Klasse für Programme: Einstellungen, Geheimnis, `otpauth`-Link, Prüfen, Wiederherstellungscodes |
| `TsbOtpState.tsbnb` | Zustand pro Benutzer (zuletzt benutzter Code, Fehlversuche, Sperre, Blockade) |
| `TsbSecretVault.tsbnb` | Tresor: Geheimnisse verschlüsselt und an den Benutzer gebunden |
| `TsbRecoveryCode.tsbnb` | Wiederherstellungscodes erzeugen, hashen, finden |
| `TsbQRCode.tsbnb` | QR-Code für den Einrichtungs-Link (ISO/IEC 18004), als Bild, SVG oder Text |
| `TsbOtp.tsbnb` | Bausteine: HOTP, Base32, Vergleich, Kodierungen |

Das Modul wird fest in das Programm übersetzt. Neben dem Programm liegt keine weitere Datei. Es
übersetzt ohne Warnung in Konsolen-, Desktop- und Webprojekten.

Alle sechs Dateien gehören zusammen und haben dieselbe Version. Nicht einzeln austauschen oder
ändern: Änderungen an diesen Dateien gehören in dieses Repository, mit Test (siehe [test.md](test.md)).

## 2. Speicher pro Benutzer

Pro Benutzer werden gespeichert:

| Wert | Inhalt | Länge |
|---|---|---|
| Geheimnis | versiegelt mit `TsbSecretVault.Seal`, Text `tsv1.…` | ca. 120 Zeichen |
| Zustand | `TsbOtpState.ToString`, Text `otps1:…` | höchstens 60 Zeichen |
| Wiederherstellungscodes | je ein Hash `rc1$…$…`, z. B. durch Leerzeichen getrennt | 70 Zeichen je Code |

Vorschlag für PostgreSQL (so im Beispiel):

```sql
CREATE TABLE user_totp (
  user_id   text PRIMARY KEY,
  secret    text NOT NULL DEFAULT '',   -- versiegeltes Geheimnis, '' = 2FA aus
  pending   text NOT NULL DEFAULT '',   -- versiegeltes Geheimnis während der Einrichtung
  state     text NOT NULL DEFAULT '',   -- TsbOtpState
  recovery  text NOT NULL DEFAULT ''    -- Hashes der Wiederherstellungscodes
);
```

Der Speicher muss eine Zeile für die Dauer einer Prüfung **sperren** können (PostgreSQL:
`SELECT … FOR UPDATE` in einer Transaktion; SQLite: `BEGIN IMMEDIATE`). Ohne Sperre könnten zwei
gleichzeitige Anfragen mit demselben Code beide durchgehen (siehe
[sicherheit.md](sicherheit.md#gleichzeitige-prüfungen)).

## 3. Master-Schlüssel

Der Tresor braucht einen Master-Schlüssel: 32 zufällige Bytes als Base64url (43 Zeichen). Einmal
erzeugen:

```basic
Print TsbSecretVault.NewMasterKey
```

Den Schlüssel **nicht** in die Datenbank, nicht in den Quelltext und nicht ins Repository legen,
sondern in die Umgebung des Servers (`TOTP_MASTER_KEY`), in eine Konfigurationsdatei nur für den
Dienst-Benutzer (Rechte 600) oder in den Schlüsselbund des Systems. Wer Datenbank **und** Schlüssel
hat, hat alle Geheimnisse. Ohne den Schlüssel sind sie nicht mehr lesbar: den Schlüssel sichern
(z. B. ausgedruckt im Tresor), sonst müssen alle Benutzer neu einrichten.

## 4. Einstellungen

Ein `TsbAuthenticator` hält nur Einstellungen. Eines für das ganze Programm reicht, auch für alle
Threads und Web-Sitzungen.

```basic
Dim auth As New TsbAuthenticator
auth.Issuer = "Firma GmbH"      ' Name in der App
' alles andere bleibt am besten beim Standard:
' Digits 6, Period 30, Algorithm SHA1, Window 1, LockAfter 3, LockSeconds 30,
' MaxLockSeconds 900, BlockAfter 10
```

`Digits`, `Period` und `Algorithm` nach der ersten Einrichtung **nicht mehr ändern**: Die Apps der
Benutzer zeigen sonst falsche Codes. SHA1 ist kein Sicherheitsproblem (HMAC-SHA1 ist nicht
gebrochen) und die einzige Einstellung, die jede App beherrscht; einige Versionen von Google
Authenticator übergehen `algorithm`, `digits` und `period` im Link stillschweigend.

Ein Wert außerhalb des Erlaubten ist eine `InvalidArgumentException`, die Einstellung bleibt dann
unverändert (siehe [referenz.md](referenz.md#tsbauthenticator)).

## 5. Die vier Abläufe

### Einrichten

1. Der Benutzer ist angemeldet und hat **das Passwort gerade noch einmal eingegeben**.
2. `secret = auth.NewSecret`, versiegelt als „ausstehend“ speichern.
3. `auth.ProvisioningQR(konto, secret).ToPicture` (oder `ToSVG`, `ToText`) zeigen und das Geheimnis
   zum Abtippen (in Vierergruppen). Weder Link, Bild noch Geheimnis protokollieren oder speichern.
4. Der Benutzer gibt den ersten Code aus der App ein. Erst wenn `auth.Verify` ihn annimmt, wird das
   Geheimnis aktiv. So ist bewiesen, dass die App es richtig hat.
5. `auth.NewRecoveryCodes(10, hashes)`: Codes **einmal** zeigen, nur `hashes` speichern.

Den QR-Code erzeugt das Modul selbst (`TsbQRCode`), im Programm. Der Link enthält das Geheimnis:
nie einen fremden QR-Dienst oder eine fremde Bibliothek im Browser benutzen, die den Text
weitergeben könnte.

### Anmelden

1. Passwort prüfen wie bisher. Hat der Benutzer 2FA an, ist er danach **noch nicht** angemeldet:
   Die Sitzung merkt sich nur „Passwort bestanden für Benutzer X“, mit kurzer Gültigkeit (z. B. 5 min).
2. Code abfragen. Zeile sperren, Zustand laden, `auth.Verify`, Zustand speichern, Transaktion
   abschließen.
3. Nur bei `ResultOK` ist der Benutzer angemeldet. Danach eine neue Sitzungs-ID vergeben.

### Wiederherstellen

Statt des Codes ein Wiederherstellungscode: `auth.UseRecoveryCode(code, hashes, state)`. Er gilt
einmal, entfernt sich selbst aus `hashes` und hebt eine Blockade auf. Danach `hashes` und Zustand
speichern. Dem Benutzer anbieten, neue Codes zu erzeugen oder neu einzurichten.

### Abschalten und neu einrichten

Nur mit einem gültigen Code (oder Wiederherstellungscode) und mit erneut eingegebenem Passwort.
Passwort allein oder eine bestehende Sitzung allein reichen nicht (CVE-2025-8850, CVE-2026-45749).
Dasselbe gilt für „neue Wiederherstellungscodes erzeugen“ und „Gerät wechseln“.

## 6. Plattformen

Das Modul benutzt nur Funktionen, die es auf allen Zielen gibt. Ausgeführt wurde der Test unter
Linux x64 und als Windows-Programm unter Wine; übersetzt in Konsolen-, Desktop- und Webprojekten.
Nicht ausgeführt: macOS, ARM, echtes Windows.
