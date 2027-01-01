# tsbMySQL – MySQL und MariaDB in tsbNeoBasic-Programmen

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1; 2026-12-12)

Voraussetzungen:

- tsbNeoBasic 27.0.0 oder neuer
- MySQL 8.0 oder neuer, oder MariaDB 10.6 oder neuer

Geprüft mit MariaDB 12.3.4 und MySQL 8.4.13 unter Linux x64.

Die Dateien hier sind reiner tsbNeoBasic-Quelltext. Sie stellen die Klassen
`MySQLCommunityServer` und `MySQLPreparedStatement` bereit, die tsbNeoBasic seit 27.0.0 nicht mehr
eingebaut hat. Code, der für die eingebauten Klassen geschrieben wurde, kompiliert damit
unverändert. Neben dem Programm liegt keine weitere Datei: keine DLL/`.so` und kein libmysqlclient.
Alles wird fest in das Programm übersetzt.

## Einbinden

Die acht `.tsbnb`-Dateien in das Projekt legen. Sie können auch zusammen in einem Unterordner
liegen. Es gibt zwei Wege:

- die Dateien aus diesem Ordner kopieren, oder
- `tsbMySQL-27.0.0.zip` im Projektordner entpacken. Das ergibt den Unterordner `tsbMySQL/`.

| Datei | Inhalt |
|---|---|
| `MySQLCommunityServer.tsbnb` | die Datenbank-Klasse (`Inherits Database`) |
| `MySQLPreparedStatement.tsbnb` | vorbereitete Anweisung, Konstanten `MYSQL_TYPE_…` |
| `TsbMyRowSet.tsbnb` | Ergebnis einer Abfrage (`Inherits RecordSet`) |
| `TsbMyConnection.tsbnb` | das Protokoll: Verbindung, TLS, Anmeldung |
| `TsbMySupport.tsbnb` | Umwandlung der Werte, Hilfsfunktionen |
| `TsbMyResult.tsbnb`, `TsbMyParams.tsbnb`, `TsbMySocket.tsbnb` | Hilfsklassen |

Es müssen immer alle acht Dateien im Projekt sein. Der Connector funktioniert in Konsolen-,
Desktop-, Web- und Bibliotheksprojekten. Er kann mit tsbPostgres und tsbDBsqlite im selben Projekt
liegen, weil sich die Namen nicht überschneiden.

## Verbinden und abfragen

```basic
Dim db As New MySQLCommunityServer
db.Host = "server"            ' "" = localhost
db.Port = 3306                ' 0 = 3306
db.DatabaseName = "firma"
db.UserName = "app"
db.Password = passwort
db.SSLMode = MySQLCommunityServer.SSLRequire   ' verschlüsselt; oder db.SSLEnabled = True
If Not db.Connect Then
  MsgBox db.ErrorMessage
  Return
End If

' Werte immer als ? übergeben, nie in den SQL-Text einsetzen
db.ExecuteSQL("INSERT INTO kunde (name, ort) VALUES (?, ?)", name, ort)
Dim neueId As Int64 = db.LastInsertedID

Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE ort = ?", "Barntrup")
For Each row As DatabaseRow In rs
  System.DebugLog row.Column("name").StringValue
Next
db.Close
```

Fehler kommen als `DatabaseException`. Bei `SQLSelect`/`SQLExecute` stehen sie stattdessen in
`db.Error`, `db.ErrorCode` und `db.ErrorMessage`:

```basic
Try
  db.ExecuteSQL("INSERT INTO kunde (id, name) VALUES (?, ?)", 1, "Meier")
Catch e As DatabaseException
  If e.ErrorNumber = 1062 Then MsgBox "Gibt es schon"   ' db.SQLState = "23000"
End Try
```

`ErrorCode` ist die MySQL-Fehlernummer:

| Nummer | Bedeutung |
|---|---|
| 1045 | Anmeldung abgelehnt |
| 1062 | doppelter Schlüssel |
| 1064 | Syntaxfehler |
| 1146 | Tabelle fehlt |
| 2003 | keine Verbindung |
| 2006 | nicht verbunden |
| 2013 | Verbindung verloren |
| 2026 | TLS-Fehler |

## Weitere Möglichkeiten

**Transaktionen:**

```basic
db.BeginTransaction
db.ExecuteSQL("UPDATE konto SET stand = stand - ? WHERE id = ?", betrag, von)
db.ExecuteSQL("UPDATE konto SET stand = stand + ? WHERE id = ?", betrag, nach)
db.CommitTransaction        ' bei Fehler: db.RollbackTransaction
```

**Vorbereitete Anweisung**, für viele gleiche Befehle. Index 0 ist das erste `?`:

```basic
Dim ps As MySQLPreparedStatement = MySQLPreparedStatement(db.Prepare("INSERT INTO log (zeit, text) VALUES (?, ?)"))
For Each t As String In texte
  ps.Bind(0, DateTime.Now)
  ps.Bind(1, t)
  ps.ExecuteSQL
Next
```

**Zeilen ändern über das Ergebnis:**

```basic
Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE id = ?", 7)
rs.EditRow
rs.Column("name").StringValue = "Neu"
rs.SaveRow      ' Fehler, falls die Zeile inzwischen geändert oder gelöscht wurde
```

**Neue Zeile ohne SQL:**

```basic
Dim row As New DatabaseRow
row.Column("name") = "Müller"
db.AddRow("kunde", row)
```

Außerdem gibt es:

- Aufbau der Datenbank lesen: `db.TableSchema` und `db.FieldSchema("kunde")`
- `db.Ping`, `db.IsConnected`, `db.ServerVersion`, `db.AffectedRowCount`

## Werte

| MySQL | in tsbNeoBasic |
|---|---|
| Ganzzahlen, `YEAR`, `BIT` | `Int64` |
| `FLOAT`, `DOUBLE` | `Double` |
| `DECIMAL` | Text mit allen Stellen (`CurrencyValue` liest exakt) |
| `DATE`, `DATETIME`, `TIMESTAMP`, `TIME` | Text `YYYY-MM-DD HH:MM:SS[.ffffff]` |
| `CHAR`, `VARCHAR`, `TEXT`, `ENUM`, `SET`, `JSON` | Text (UTF-8) |
| `BINARY`, `VARBINARY`, `BLOB` | die Bytes (`MemoryBlock`) |
| `NULL` | `Nil` (`IsNull` = True) |

Parameter gehen mit ihrem Typ an den Server:

- `Integer`, `Double`, `Boolean`, `Currency` und `Date`/`DateTime` mit ihrem eigenen Typ
- Text als UTF-8
- `MemoryBlock` als Bytes
- `Nil` als `NULL`

Wer bei `BindType` einen Typ angibt, nimmt die Konstanten `MySQLPreparedStatement.MYSQL_TYPE_…`.
Die Konstanten `SQLITE_…` dürfen hier nicht verwendet werden: Sie haben dieselben Zahlen wie andere
MySQL-Typen. So bedeutet `SQLITE_TEXT` hier `NULL`.

## Sicherheit

- **Ohne `SSLMode` ist die Verbindung unverschlüsselt.** Das ist der Standard `SSLDisable`, wie bei
  der früheren eingebauten Klasse. Im eigenen Rechner oder im eigenen Netz ist das in Ordnung,
  sonst `SSLRequire` setzen.
- **Gegen einen falschen Server schützt erst `SSLVerifyFull`.** Dazu kommt
  `db.SSLAuthority = FolderItem` mit dem CA-Zertifikat (PEM) des Servers. Diese Einstellung ist im
  Internet und in fremden Netzen nötig.
- **Ohne TLS schickt der Connector das Passwort mit dem RSA-Schlüssel des Servers.** Das betrifft
  die Anmeldearten `caching_sha2_password` und `sha256_password`. Den Schlüssel holt er ungeprüft.
  Wer die Leitung kontrolliert, könnte so das Passwort lesen. Mit TLS tritt das nicht auf.
- `LOAD DATA LOCAL INFILE` wird abgelehnt: Der Server kann keine Dateien vom Rechner des Programms
  anfordern.

## Grenzen

- **Anmeldearten:**
  - unterstützt: `mysql_native_password`, `caching_sha2_password`, `sha256_password`,
    `mysql_clear_password` (nur mit TLS)
  - nicht unterstützt: MariaDB `ed25519`/`parsec`, Kerberos, LDAP und PAM. `Connect` scheitert dann
    mit Fehler 2059.
- **Client-Zertifikate:** gibt es nicht.
- **Ohne Wirkung:** `SSLCipher`, `SSLAuthorityDirectory`, `CompressionMode` und `MultiThreaded`
  sind nur vorhanden, damit alter Code kompiliert.
- **Speicher:** Das ganze Ergebnis einer Abfrage liegt im Speicher. Große Tabellen besser mit
  `LIMIT` lesen.
- **Laufende Abfragen:** Sie lassen sich nicht abbrechen und haben kein Zeitlimit. `Timeout` gilt
  nur für Verbindung und Anmeldung, der Standard sind 30 s.
- **Threads:** Eine Verbindung gehört einem Thread. Für mehrere Threads gleichzeitig braucht jeder
  seine eigene Verbindung.
- **Mehrere Anweisungen:** Mehrere Anweisungen mit `;` gehen nur ohne `?`-Werte.
