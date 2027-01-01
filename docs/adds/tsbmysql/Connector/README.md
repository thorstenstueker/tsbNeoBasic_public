# MySQLCommunityServer – MySQL und MariaDB in tsbNeoBasic-Programmen

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1; 2026-12-12). Voraussetzung: tsbNeoBasic 27.0.0 oder neuer,
MySQL 8.0 oder neuer bzw. MariaDB 10.6 oder neuer (geprüft: MariaDB 12.3.4 und MySQL 8.4.13,
siehe `../ROADMAP.md`).

Der Connector ist reiner tsbNeoBasic-Quelltext. Er spricht das MySQL-Client/Server-Protokoll 4.1
direkt über `SSLSocket` (TLS über `SSLRequest`), ohne libmysqlclient/Connector-C und ohne
Bibliothek neben dem Programm. tsbNeoBasic hat ab 27.0.0 keinen eigenen MySQL-Treiber mehr: Code
für `MySQLCommunityServer` und `MySQLPreparedStatement` kompiliert mit diesen Dateien unverändert.

## Einbinden

Fertig zum Einbinden liegen die Dateien in `../out/` (auch als ZIP, mit Anleitung); `../tools/package.sh`
erzeugt den Ordner nach Änderungen neu.

Diese Dateien aus diesem Ordner in das Programm-Projekt kopieren (ohne `Test/`, `build/` und
`ConnectorTest.tsbnbproj`):

| Datei | Inhalt |
|---|---|
| `MySQLCommunityServer.tsbnb` | die Datenbank-Klasse (`Inherits Database`) |
| `MySQLPreparedStatement.tsbnb` | vorbereitete Anweisung (`Inherits SQLitePreparedStatement`), Konstanten `MYSQL_TYPE_…` |
| `TsbMyRowSet.tsbnb` | Ergebnis einer Abfrage (`Inherits RecordSet`) |
| `TsbMyConnection.tsbnb` | das Protokoll: Verbindung, TLS, Anmeldung, Text- und Binärprotokoll |
| `TsbMySupport.tsbnb` | Bytes des Protokolls, Umwandlung der Werte, Namen in SQL |
| `TsbMyResult.tsbnb`, `TsbMyParams.tsbnb`, `TsbMySocket.tsbnb` | Hilfsklassen |

Der Connector übersetzt in Konsolen-, Desktop-, Web- und Bibliotheksprojekten (geprüft mit
`tsbneobasic check`). Er wird fest in das Programm übersetzt; neben dem Programm liegt keine
weitere Datei. Nicht zusammen mit tsbPostgres-Dateien gleichen Namens nötig – die Namen
überschneiden sich nicht (`TsbMy…` / `TsbPg…`), beide Connectoren können in einem Projekt liegen.

## Benutzen

```basic
Dim db As New MySQLCommunityServer
db.Host = "server"            ' "" = localhost
db.Port = 3306                ' 0 = 3306
db.DatabaseName = "firma"
db.UserName = "app"
db.Password = passwort
db.SSLMode = MySQLCommunityServer.SSLRequire   ' oder db.SSLEnabled = True
If Not db.Connect Then
  MsgBox db.ErrorMessage
  Return
End If
db.ExecuteSQL("INSERT INTO kunde (name, ort) VALUES (?, ?)", name, ort)
Dim neueId As Int64 = db.LastInsertedID
Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE ort = ?", "Barntrup")
While Not rs.AfterLastRow
  System.DebugLog rs.Column("name").StringValue
  rs.MoveToNextRow
Wend
db.Close
```

Vorhanden: `Host`, `Port`, `DatabaseName`, `UserName`, `Password`, `AppName`, `Timeout`,
`SSLMode`/`SSLEnabled`, `SSLAuthority`, `Connect`, `Close`, `SelectSQL`/`ExecuteSQL` mit `?`,
`SQLSelect`/`SQLExecute` mit `Error`/`ErrorCode`/`ErrorMessage`, `Prepare` mit
`Bind`/`BindType` (Index 0 ist das erste `?`), `AddRow`/`InsertRecord`, Transaktionen,
`TableSchema`/`FieldSchema`, `RowSet`/`RecordSet` mit Cursor und `For Each`,
`Column`/`Field`/`IdxField`, `EditRow`/`SaveRow`/`RemoveRow` (auch `Edit`/`Update`/`DeleteRecord`),
`LastInsertedID` (auch `LastInsertedRowID`, `GetInsertID`).
`MySQLCommunityServer` erbt von `Database`: Code mit `Dim db As Database` läuft unverändert.

**Zusätzlich:** `SQLState` (z. B. `23000` bei doppeltem Schlüssel), `ServerVersion`,
`InTransaction`, `AffectedRowCount`, `Ping`, `IsConnected`, `Connection.ConnectionID`,
`Connection.IsTLS`, `Connection.AuthPlugin`, `TsbMyRowSet.ColumnType`/`ColumnTable`.

**Fehler:** `ErrorCode` bzw. `DatabaseException.ErrorNumber` ist die MySQL-Fehlernummer
(1045 Anmeldung, 1062 doppelter Schlüssel, 1064 Syntax, 1146 Tabelle fehlt …); Fehler des Clients
wie bei libmysql (2003 keine Verbindung, 2006 nicht verbunden, 2013 Verbindung verloren,
2026 TLS, 2031 falsche Zahl Werte, 2059 Anmeldeart nicht unterstützt).

**Anmeldung:** `mysql_native_password`, `caching_sha2_password` (Standard ab MySQL 8),
`sha256_password`, `mysql_clear_password` (nur mit TLS), Benutzer ohne Passwort. Ohne TLS holt
der Connector für `caching_sha2_password`/`sha256_password` den öffentlichen RSA-Schlüssel des
Servers und schickt das Passwort damit verschlüsselt (wie `--get-server-public-key`).
Nicht unterstützt (klare Fehlermeldung, Fehler 2059): MariaDB `client_ed25519` und `parsec`,
Kerberos/GSSAPI, LDAP, PAM.

## Werte

| MySQL | tsbNeoBasic |
|---|---|
| `TINYINT` … `BIGINT`, `YEAR` (auch `UNSIGNED`) | `Int64`, exakt. `BIGINT UNSIGNED` über 9223372036854775807 als Text |
| `FLOAT`, `DOUBLE` | `Double` (`FLOAT` wie vom Server gezeigt: 1.1, nicht 1.100000023841858) |
| `DECIMAL` | Text mit allen Stellen (`CurrencyValue` liest exakt) |
| `DATE`, `DATETIME`, `TIMESTAMP`, `TIME` | Text `YYYY-MM-DD[ HH:MM:SS[.ffffff]]`, Bruchteil mit so vielen Stellen wie die Spalte hat; `TIME` auch negativ und über 24 h |
| `BIT(n)` | `Int64` (Bits als Zahl; `BooleanValue` geht) |
| `CHAR`, `VARCHAR`, `TEXT`, `ENUM`, `SET`, `JSON` | Text (UTF-8) |
| `BINARY`, `VARBINARY`, `BLOB`, `GEOMETRY` | die Bytes |

Beide Wege – `SelectSQL` ohne Werte (Textprotokoll) und mit Werten (Binärprotokoll) – liefern
dieselben Werte und Typen (im Test für jeden Typ geprüft).

**Parameter** gehen im Binärprotokoll mit Typ: `Integer` als `BIGINT`, `Double` exakt als
`DOUBLE`, `Boolean` als 1/0, `Currency` als `DECIMAL`, Text als UTF-8, `MemoryBlock` und Texte,
die kein gültiges UTF-8 sind, als Bytes (`BLOB`), `Date`/`DateTime` als `YYYY-MM-DD HH:MM:SS`,
`Nil` als `NULL`.

`BindType`/`Bind(index, wert, typ)` nehmen die `MYSQL_TYPE_…`-Konstanten von
`MySQLPreparedStatement`. **Achtung:** Die `SQLITE_…`-Konstanten haben dieselben Zahlen wie
`MYSQL_TYPE_…`-Konstanten und werden als diese gelesen (`SQLITE_TEXT` = 6 = `MYSQL_TYPE_NULL`,
`SQLITE_BLOB` = 1 = `MYSQL_TYPE_TINY`) – wie bei der früheren eingebauten Klasse. Bei MySQL
immer `MYSQL_TYPE_…` verwenden.

## Was anders ist / Grenzen

- **Zeichensatz:** die Verbindung ist immer `utf8mb4` (MySQL 8+: `utf8mb4_0900_ai_ci`, sonst
  `utf8mb4_general_ci`). Der Server wandelt aus dem Zeichensatz der Tabellen um.
- `SelectSQL` ohne Werte und `ExecuteSQL` ohne Werte gehen über das Textprotokoll: mehrere
  Anweisungen mit `;` sind erlaubt. Mit Werten wird die Anweisung auf dem Server vorbereitet,
  ausgeführt und wieder freigegeben. `SelectSQL` liefert das erste Ergebnis mit Zeilen (auch bei
  `CALL` einer Prozedur).
- `LastInsertedID` ist der Wert der letzten Anweisung, die einen `AUTO_INCREMENT`-Wert erzeugt
  hat; ein `SELECT` dazwischen ändert ihn nicht (wie `LAST_INSERT_ID()`).
- `EditRow`/`SaveRow`/`RemoveRow`: die Tabelle und die echten Spaltennamen kommen aus den
  Metadaten des Servers (Aliasse gehen). Alle Spalten aus einer Tabelle; berechnete Spalten
  können nicht geändert werden. Die Zeile wird über alle gelesenen Werte gesucht (Text
  byte-genau, nicht nach Sortierfolge), ist der ganze Primärschlüssel dabei, ohne
  `FLOAT`-Spalten. Wurde sie inzwischen geändert oder gelöscht, kommt eine
  `DatabaseException` – es geht nie still verloren.
- `TableSchema`/`FieldSchema` lesen `information_schema` der aktuellen Datenbank;
  `FieldSchema` nimmt auch `datenbank.tabelle` und Namen in Backticks.
- **TLS:** `SSLPrefer`, `SSLRequire`, `SSLVerifyCA`, `SSLVerifyFull` wie bei tsbPostgres;
  `SSLVerifyCA` prüft auch den Hostnamen. Keine Client-Zertifikate (`SSLCertificate`/`SSLKey`
  mit TLS → `Connect` scheitert); `SSLAuthorityDirectory`, `SSLCipher`, `CompressionMode` und
  `MultiThreaded` sind nur zum Kompilieren vorhanden und wirken nicht.
- Ohne TLS ist die Verbindung unverschlüsselt (Standard `SSLDisable`, wie im Original). Den
  RSA-Schlüssel des Servers holt der Connector ungeprüft: Ein Angreifer *in* der Leitung könnte
  das Passwort abgreifen. Außerhalb des eigenen Rechners `SSLVerifyFull` mit `SSLAuthority`.
- `LOAD DATA LOCAL INFILE` wird abgelehnt (der Connector schickt keine Dateien).
- Das ganze Ergebnis liegt nach `SelectSQL` im Speicher. Kein Abbrechen laufender Abfragen,
  kein Zeitlimit für Abfragen (`Timeout` gilt für Verbindung und Anmeldung, 0 = 30 s). Keine
  Unix-Domain-Sockets/Named Pipes, keine Komprimierung.
- Eine Verbindung gehört zu einem Thread. Während eine Anweisung läuft, wartet der aufrufende
  Thread.

## Test

`../tests/run-tests.sh` legt einen eigenen MariaDB-Server in einem temporären Ordner an (eigener
Port 53306, eigene Benutzer für alle Anmeldearten, Zertifikat für TLS; ein installierter Server
bleibt unberührt), baut `ConnectorTest.tsbnbproj`, führt den Test aus und hält den Server an.
220 Prüfungen: Anmeldearten und falsche Passwörter, TLS-Modi, jeder Datentyp in beiden
Protokollen, alle 256 Byte-Werte, Unicode, exakte Doubles, `AddRow`, `SaveRow`/`RemoveRow` (auch
bei geänderter Zeile, Tabelle ohne Schlüssel, Join), Schema, vorbereitete Anweisungen,
Fehlernummern und SQLSTATE, mehrere Ergebnisse und Prozeduren, Transaktionen, 100 000 Zeilen,
17 MiB in einem Wert (Pakete über 16 MiB), Verbindungsabbruch.

```sh
tests/run-tests.sh        # -v zeigt jede Prüfung
```

`../tests/run-tests-mysql.sh` macht dasselbe gegen Oracle MySQL in einem podman-Container
(Image `mysql:8.4`, anderes mit `MYTEST_IMAGE`; Port 53307; der Container wird danach entfernt).
Dort 221 Prüfungen: zusätzlich `sha256_password`, ohne den MariaDB-Fall ed25519.
