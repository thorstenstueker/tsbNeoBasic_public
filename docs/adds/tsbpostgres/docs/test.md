# Test

## Aufruf

```sh
tests/run-tests.sh          # Ergebnis: "OK" und Exit-Code 0, sonst "FAILED: n" und 1
tests/run-tests.sh -v       # zeigt jede Zeile von Teil A und jede Prüfung von Teil B
KEEP=1 tests/run-tests.sh   # lässt den Test-Server danach laufen (gibt den Befehl zum Anhalten aus)
WINE=1 tests/run-tests.sh   # baut für windows-x64 und führt den Test unter Wine aus
```

Voraussetzungen: PostgreSQL-Server-Programme (`initdb`, `pg_ctl`, `psql`), `openssl`,
`tsbneobasic`, für `WINE=1` auch `wine`. Gegen eine andere PostgreSQL-Version testen: deren
Programme im `PATH` voranstellen, z. B. `PATH=/opt/pg15/bin:$PATH tests/run-tests.sh`. Umgebung:

| Variable | Bedeutung | Standard |
|---|---|---|
| `TSBNEOBASIC` | Pfad des Compilers | `tsbneobasic` im PATH, sonst `~/Schreibtisch/tsbNeoBasic-linux-x64/tsbneobasic` |
| `PGTEST_PORT` | Port des Test-Servers | 55433 |
| `KEEP` | 1 = Server nicht anhalten | 0 |
| `WINE` | 1 = Windows-Build unter Wine (SCRAM-Passwort dann nur ASCII, wegen B8) | 0 |

## Der Test-Server

Das Skript legt in einem neuen temporären Ordner einen eigenen Server an. Ein installierter Server
wird nicht berührt.

- `initdb` mit Verwalter `pgadmin`, UTF-8, `C.UTF-8`.
- Nur `127.0.0.1`, eigener Port, Unix-Socket im temporären Ordner.
- TLS eingeschaltet (selbst erzeugtes Zertifikat), damit eine `hostssl`-Rolle geprüft werden kann.
- Rollen und `pg_hba.conf`:

| Rolle | Anmeldung | Zweck |
|---|---|---|
| `scram_user` | `scram-sha-256`, Passwort mit `ä` und `€` | Eigentümer der Datenbank `testdb`, fast alle Prüfungen |
| `md5_user` | `md5` | Anmeldung md5 |
| `pw_user` | `password` | Anmeldung Klartext |
| `trust_user` | `trust` | Anmeldung ohne Passwort |
| `tls_user` | nur `hostssl` | muss ohne TLS abgewiesen werden |

Am Ende hält das Skript den Server an und löscht den Ordner, auch bei einem Fehler.

## Das Testprogramm

`Connector/ConnectorTest.tsbnbproj` (Konsole) nimmt alle `.tsbnb` unter `Connector/` auf, also den
Connector und `Connector/Test/`:

- `Test/App.tsbnb` – der Test
- `Test/NotificationCatcher.tsbnb` – Unterklasse von `PostgreSQLDatabase`, sammelt
  Benachrichtigungen

Aufruf ohne Skript: `ConnectorTest <host> <port> <datenbank> <scram-pw> <md5-pw> <klartext-pw> [-v]`.

### Teil A: fester Ablauf gegen Sollwerte

Der Ablauf (`Scenario`) läuft mit `PostgreSQLDatabase`; jede Zeile muss gleich der Sollwerte in
`Connector/Test/Expected.tsbnb` sein. Die Sollwerte sind am 2026-12-11 aus 1.0.0 aufgenommen
(`tests/run-tests.sh record`); bis dahin lief derselbe Ablauf auch mit der eingebauten Klasse von
tsbNeoBasic 0.43.0, Zeile für Zeile gleich. Enthalten: 31 Typen
in einer Abfrage (Wert, `VarType`, `StringValue`, `Int64Value`, `DoubleValue`, `BooleanValue`,
`IsNull`), Parameter aller Arten, Einfügen und Lesen, Cursor-Bewegungen, Vergleiche in `WHERE`
(auch exakter `Double`), Fehlermeldungen, klassische Fehler, Transaktionen samt gescheiterter
Transaktion, vorbereitete Anweisungen, `RETURNING`, leere Ergebnisse, unbekannte Spalte.

Nicht in Teil A, weil die frühere eingebaute Klasse dort fehlerhaft war: `MemoryBlock`-Parameter, `AddRow`,
`SaveRow`, `TableSchema`, `FieldSchema` (B3–B6). Diese stehen mit erwarteten Werten in Teil B.
Ebenfalls nicht: `timestamp` mit Bruchteil, `timestamptz`, `money` (andere Darstellung, siehe
[werte.md](werte.md)).

### Teil B: Prüfungen mit erwarteten Werten

| Bereich | Methode | Inhalt |
|---|---|---|
| Anmeldung | `TestLogins` | SCRAM, md5, Klartext, trust; falsches Passwort (`28P01`), fehlendes Passwort, `hostssl`-Rolle, `SSLRequire` abgelehnt, `SSLPrefer`, unbekannte Datenbank (`3D000`), geschlossener Port mit Zeitlimit, Anweisung ohne Verbindung; `application_name`, `client_encoding` |
| Werte | `TestValues` | `Double` exakt hin und zurück (6 Werte bis 5e-324), NaN/−Infinity, `int8` Grenzen, Unicode mit Emoji, alle 256 Byte-Werte als `bytea` (hex und escape), `MemoryBlock`-Parameter, Bytes ohne UTF-8, `timestamptz` in der Sitzungszeitzone (Winter und Sommer), `DateTime`-Parameter, `DateTimeValue`, Boolean-Parameter, 1000 Parameter, `NOTICE` |
| Zeilen in Code | `TestRowsInCode` | `AddRow` mit gefalteten und gequoteten Namen, `DEFAULT VALUES`, `InsertRecord` mit Fehler |
| Zeilen ändern | `TestEditRows` | `SaveRow` mit `json`, `bytea`, `float8`, `timestamptz` und doppelten Zeilen; `RemoveRow`; Join abgelehnt; `schema.tabelle alias`; geänderte Zeile → Fehler bei `SaveRow`, `Update`, `RemoveRow`, Zeile bleibt |
| Schema | `TestSchema` | `TableSchema` mit gequotetem Namen, `FieldSchema` für 15 Typen (Typ, Primärschlüssel, NOT NULL, Länge), genauer Name, `schema.tabelle` (auch gequotet), Großschreibung, unbekannte Tabelle, ungültige Namen (Leerzeichen, drei Teile, offene/leere Anführungszeichen) ohne Fehler, in einer Transaktion |
| Vorbereitete Anweisungen | `TestPrepared` | `BindType` Blob/Text, neue Vorbereitung bei Typwechsel, alte geschlossen (`pg_prepared_statements`), nach `Connect` neu, Syntaxfehler (`42601`), klassisch, Freigabe schließt auf dem Server |
| Fehler | `TestErrors` | SQLSTATE und Detail bei UNIQUE, CHECK, unbekannter Spalte; Löschen nach Erfolg; `TransactionStatus` I/T/E; `COMMIT` nach Fehler; `CommandTag`; `ErrPosition`; geänderte `ServerParameters` |
| Benachrichtigungen | `TestNotifications` | zwei Verbindungen, gefaltete und gequotete Kanäle, Nutztext mit Umlaut, Prozessnummer, Benachrichtigung während einer Anweisung, `StopListening` |
| Large Objects | `TestLargeObjects` | anlegen, schreiben, `Tell`, `Length`, `Seek` vom Anfang und vom Ende, lesen, nur lesend öffnen, löschen, gelöschtes öffnen (`42704`) |
| COPY | `TestCopy` | `FROM STDIN` abgelehnt (beide Protokolle), `TO STDOUT` verworfen, Verbindung danach benutzbar |
| Menge | `TestBigResult` | 200 000 Zeilen (letzte Zeile geprüft), 1000 kleine Abfragen (Zeit), Parameter und Wert mit 1 MB |
| Verbindungsverlust | `TestConnectionLoss` | Sitzung mit `pg_terminate_backend` beendet: Ausnahme, `IsConnected` False, folgende Anweisung „not connected“, neu verbinden; Verlust in `CheckForNotifications` ohne Ausnahme |

## Prüfnachweis

| Datum | tsbNeoBasic | PostgreSQL | System | Teil A | Teil B |
|---|---|---|---|---|---|
| 2026-12-11 | 0.43.0 | 18.3 | Linux x64 (Fedora), Test- und Release-Build | 60 Zeilen, 0 Unterschiede | 120 Prüfungen, 0 Fehler |
| 2026-12-11 | 0.43.0 | 18.3 | Windows x64 unter Wine, Test-Build | 60 Zeilen, 0 Unterschiede | 120 Prüfungen, 0 Fehler |
| 2026-12-11 | 0.43.0 | 15.20 (aus dem Quelltext gebaut) | Linux x64 (Fedora) | 60 Zeilen, 0 Unterschiede | 120 Prüfungen, 0 Fehler (erster Lauf: 110 von 111, Fehler Nr. 11, behoben) |

Übersetzt (Release-Build, nicht ausgeführt): `linux-arm64`, `linux-armhf`, `macos-x64`,
`macos-arm64`.

Zusätzlich: Der Connector übersetzt ohne Fehler und Warnung in einem Konsolen-, Desktop-, Web- und
Bibliotheksprojekt, und alle Codebeispiele der Dokumentation übersetzen (`tsbneobasic check`).

Nicht ausgeführt: echtes Windows, macOS, ARM; **PostgreSQL 16 und 17**; Server über ein echtes
Netz; Last mit vielen gleichzeitigen Verbindungen; Fuzz-Test einer bösartigen Gegenstelle.

## Tests ergänzen

- Neue Prüfung in Teil B: in der passenden `Test…`-Methode `Check(name, bedingung, detail)` oder
  `CheckEq(name, ist, soll)`.
- Teil A bleibt so, wie er gegen die eingebaute Klasse geprüft wurde. Ändert sich eine Ausgabe
  absichtlich, die Sollwerte mit `tests/run-tests.sh record` neu aufnehmen und die Änderung im
  Commit begründen; neue Prüfungen gehören nach Teil B.
- Jede Tabelle wird in der Methode angelegt und am Ende gelöscht.
