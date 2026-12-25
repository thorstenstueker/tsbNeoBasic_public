# Verschlüsselung

tsbDBsqlite verschlüsselt Datenbankdateien seitenweise in einem **eigenen Format**. Verschlüsselte
Dateien lassen sich **nur mit dieser Bibliothek** öffnen. Andere SQLite-Programme, die eingebaute
`SQLiteDatabase` und SQLCipher melden „file is not a database“. So hat es der Nutzer entschieden.
Unverschlüsselte Dateien sind normale SQLite-Dateien.

## Verfahren

| Teil | Verfahren |
|---|---|
| Inhalt | **XChaCha20**: 256-Bit-Schlüssel, 192-Bit-Zufallsnonce bei jedem Schreiben einer Seite |
| Echtheit | **HMAC-SHA256** über die Seitennummer (4 Bytes, Big-Endian), den Seiteninhalt und die Nonce |
| Schlüssel aus dem Passwort | **PBKDF2-HMAC-SHA256**, 600 000 Runden, 16 Bytes Salz je Datei. Daraus entstehen zwei Schlüssel (Verschlüsselung, HMAC). |
| Vergleich der HMAC | in konstanter Zeit |

Die Funktionen kommen aus zwei Quellen:

- XChaCha20 (ChaCha20 nach RFC 8439 und HChaCha20) ist in BASIC umgesetzt (`Engine/SqlCipher.tsbnb`).
- HMAC-SHA256, PBKDF2 und die Zufallszahlen kommen aus dem `Crypto`-Modul des Frameworks.

`TsbSQLite.CipherSelfTest` prüft alles gegen veröffentlichte RFC-Testvektoren und das Seitenformat.

## Dateiformat

- Jede Seite endet mit **56 reservierten Bytes**: 24 Bytes Nonce und 32 Bytes HMAC. Das ist der
  „reservierte Bereich“ des SQLite-Dateiformats (Kopf-Byte 20 = 56). Nutzbar sind also
  Seitengröße − 56 Bytes je Seite.
- **Seite 1:** Die Bytes 0–15 enthalten das Salz statt „SQLite format 3“. Die Bytes 16–23 bleiben
  lesbar und liegen außerhalb der HMAC: Seitengröße, Formatversionen (Journal-Modus), reservierte
  Bytes und Nutzlast-Anteile. Sie werden gebraucht, bevor der Schlüssel geprüft werden kann. Ab
  Byte 24 ist alles verschlüsselt.
- Verschlüsselt werden die Datei, das Rollback-Journal und das WAL-Log. Im Speicher hält die
  Bibliothek die Seiten entschlüsselt.
- TEMP-Datenbanken und `ATTACH ''` einer verschlüsselten Verbindung werden mit Zufallsschlüsseln
  verschlüsselt.
- Wird eine Seite geändert, vertauscht oder mit falschem Schlüssel gelesen, erkennt die HMAC das.
  Die Bibliothek meldet dann Code 26 („file is not a database“ oder „wrong encryption key“) bzw.
  beim Lesen einer einzelnen Seite Code 11.

## Benutzung

**Adapter (BASIC):**

```basic
db.DatabaseFile = f
db.EncryptionKey = passwort        ' vor Connect / CreateDatabaseFile
If Not db.CreateDatabaseFile Then …  ' neue Datei: verschlüsselt; falsches Passwort: ErrorCode 26
db.Encrypt(neuesPasswort)          ' Passwort wechseln oder eine unverschlüsselte Datei verschlüsseln
db.Decrypt                         ' Verschlüsselung entfernen
```

**Bibliothek (BASIC/C):** `SetKey(passwort)` vor `Open`/`Create`, dann `IsEncrypted`,
`Encrypt(neu)` und `Decrypt`. Siehe [bibliothek-api.md](bibliothek-api.md#verschlüsselung).

**C-API:** `sqlite3_key(db, pw, n)` direkt nach `sqlite3_open`, `sqlite3_rekey(db, pw, n)` zum
Wechseln. Ein leerer Schlüssel entschlüsselt. Siehe [c-api.md](c-api.md).

**Passwort wechseln, verschlüsseln, entschlüsseln** (`Encrypt`, `Decrypt`, `sqlite3_rekey`):

1. Die Datenbank wird vollständig in eine Hilfsdatei geschrieben (`<Datei>-tsbkey-…`).
2. Die alte Datei wird umbenannt (`<Datei>-tsbold-…`).
3. Die Hilfsdatei wird umbenannt in den alten Namen.
4. Die alte Datei wird gelöscht.

Dabei gilt:
- Bricht der Vorgang zwischen den Umbenennungen ab, liegen beide Dateien da. Es geht nichts
  verloren, aber man muss die richtige Datei von Hand zurückbenennen.
- Andere Verbindungen zur Datei müssen geschlossen sein. Das wird **nicht** geprüft, wie bei der
  eingebauten `SQLiteDatabase`.
- Innerhalb einer Transaktion geht es nicht.
- Eine temporäre Datenbank kann nicht verschlüsselt werden.

**Dauer:** Das Ableiten der Schlüssel (600 000 Runden PBKDF2) dauert beim Öffnen spürbar, je nach
Rechner etwa eine Zehntelsekunde bis eine Sekunde (Größenordnung, nicht gemessen). Danach wird nur
noch je Seite verschlüsselt.

## Übernahme vorhandener Daten

- Eine **unverschlüsselte** SQLite-Datei lässt sich direkt öffnen und mit `Encrypt` verschlüsseln.
- Eine Datei, die mit der eingebauten `SQLiteDatabase` oder SQLCipher **verschlüsselt** ist, muss
  zuerst mit jenem Programm entschlüsselt werden. Danach mit tsbDBsqlite verschlüsseln.

## Sicherheitseigenschaften und Grenzen

Ausführlich in Punkt 56 der ROADMAP.

- **Sichtbar bleiben** die Seitengröße, der Journal-Modus (Bytes 18/19), die Dateigröße und damit
  die Zahl der Seiten.
- **Zurückspielen alter Seiten** erkennt die HMAC nicht: Wer eine ältere, echte Fassung derselben
  Seite an dieselbe Stelle kopiert, fällt nicht auf. Das ist wie bei SQLCipher; dagegen bräuchte es
  einen Zähler außerhalb der Datei.
- **Passwort im Speicher:** Die abgeleiteten Schlüssel werden beim Schließen überschrieben. Das
  Passwort selbst und der HMAC-Schlüssel gehen als `String` an das `Crypto`-Modul und lassen sich
  dort nicht sicher löschen. Das ist nur für jemanden von Belang, der den Speicher des laufenden
  Programms lesen kann.
- **Kein `PRAGMA key`/`PRAGMA rekey`.** Der Schlüssel kommt nur über die API, also nie in einen
  SQL-Text.
- **`ATTACH` einer verschlüsselten Datei geht nicht** (kein `KEY` bei `ATTACH`).
- **Schwache Passwörter** schützt PBKDF2 nur begrenzt. Die Stärke hängt vom Passwort ab.
- Fuzz-Test: 1000 + 600 zufällig beschädigte verschlüsselte Dateien. Jede Änderung wurde erkannt
  oder ergab genau die Originaldaten; kein Absturz.
- **Geprüft:**
  - Linux x64.
  - Windows: `tests/wine.sh` enthält den CipherTest. Für 1.0.0 ist er noch nicht gelaufen.
  - macOS und ARM nicht auf echter Hardware.
