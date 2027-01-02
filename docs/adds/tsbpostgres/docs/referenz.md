# Referenz

Alle Klassen des Connectors mit allen öffentlichen Membern. Für Programme sind die ersten vier
Klassen gedacht; die übrigen sind Bausteine, die man nur für Sonderfälle direkt benutzt.

Fehlerarten (Einzelheiten in [fehler.md](fehler.md)):
- **Ausnahme** – löst `DatabaseException` aus und setzt `Error`/`ErrorMessage`/`SQLState`.
- **klassisch** – löst nichts aus, setzt nur `Error`/`ErrorMessage`/`SQLState`.

---

## `PostgreSQLDatabase` (Inherits `Database`)

Die Verbindung zu einer Datenbank.

### Konstanten

| Name | Wert | Bedeutung |
|---|---|---|
| `SSLDisable` | 0 | ohne TLS |
| `SSLPrefer` | 1 | TLS, wenn der Server es anbietet (Zertifikat nicht geprüft), sonst ohne |
| `SSLAllow` | 2 | ohne TLS |
| `SSLRequire` | 3 | TLS oder keine Verbindung; Zertifikat nur mit `SSLAuthority` geprüft |
| `SSLVerifyCA` | 4 | TLS; Zertifikat und Hostname geprüft |
| `SSLVerifyFull` | 5 | TLS; Zertifikat und Hostname geprüft |
| `InvRead` | `&h40000` | Large Object zum Lesen öffnen |
| `InvWrite` | `&h20000` | Large Object zum Schreiben öffnen |

Die Werte sind dieselben wie bei `PostgreSQLDatabase`.

### Ereignis

| Ereignis | Wann |
|---|---|
| `ReceivedNotification(name As String, id As Integer, extra As String)` | für jede Benachrichtigung (`NOTIFY`) eines Kanals, auf den die Verbindung hört; ausgelöst nur in `CheckForNotifications`. `name`: Kanal, wie der Server ihn nennt (einfache Namen klein geschrieben); `id`: Prozessnummer der sendenden Sitzung; `extra`: Nutztext ("" ohne) |

Behandelt wird es in einer Unterklasse (`Handles Sub ReceivedNotification(…)`), siehe
[beispiele.md](beispiele.md#benachrichtigungen-listennotify).

### Eigenschaften

| Eigenschaft | Typ | Bedeutung |
|---|---|---|
| `Host` | String | Server; "" = `localhost` |
| `Port` | Integer | Port; 0 = 5432 |
| `DatabaseName` | String | Datenbank; "" = wie der Benutzer |
| `UserName` | String | Rolle |
| `Password` | String | Passwort |
| `AppName` | String | `application_name` beim Server |
| `Timeout` | Integer | Sekunden für Verbindung und Anmeldung; 0 oder weniger = 30. Gilt **nicht** für Abfragen |
| `SSLMode` | Integer | siehe Konstanten und [sicherheit.md](sicherheit.md#tls) |
| `SSLAuthority` | FolderItem | Stammzertifikate (PEM), gegen die das Zertifikat des Servers geprüft wird; `Nil` = die des Systems |
| `SSLKey`, `SSLCertificate` | FolderItem | Client-Zertifikate gibt es nicht: gesetzt scheitert `Connect`, sobald `SSLMode` TLS verlangt oder bevorzugt |
| `SSLAuthorityDirectory` | FolderItem | ohne Wirkung (Verträglichkeit) |
| `SSLCipher` | String | ohne Wirkung |
| `MultiThreaded` | Boolean | ohne Wirkung |
| `Error` | Boolean | (von `Database`) True nach einem Fehler, False nach jedem Erfolg |
| `ErrorCode` | Integer | (von `Database`) 1 bei jedem Fehler, 0 ohne (wie die eingebaute Klasse) |
| `ErrorMessage` | String | (von `Database`) Meldung des Servers oder des Connectors |
| `SQLState` | String | SQLSTATE des letzten Fehlers, z. B. `23505`; "" ohne Fehler. Codes des Connectors: `08001` (TLS verlangt), `08003` (nicht verbunden), `08006` (Verbindung verloren) |
| `ErrorDetail` | String | Detail des Servers zum letzten Fehler, z. B. „Key (id)=(1) already exists.“ |
| `ErrorHint` | String | Hinweis des Servers zum letzten Fehler |

### Verbindung

| Member | Beschreibung |
|---|---|
| `Function Connect() As Boolean` | Schließt eine offene Verbindung, verbindet und meldet an. False bei Fehler (klassisch, auch `SQLState`). |
| `Sub Close()` | Meldet ab und schließt. Ohne Verbindung ohne Wirkung. |
| `Function IsConnected() As Boolean` | True, solange die Verbindung besteht. Wird False, wenn sie verloren ging (bemerkt bei der nächsten Anweisung oder bei `CheckForNotifications`). |
| `Function ServerVersion() As String` | z. B. `18.3`; "" ohne Verbindung. |
| `Function TransactionStatus() As String` | `I` keine Transaktion, `T` in einer Transaktion, `E` in einer gescheiterten Transaktion (nur noch `ROLLBACK` möglich); "" ohne Verbindung. Stand nach der letzten Anweisung. |
| `Function Connection() As TsbPgConnection` | Das Protokoll-Objekt, z. B. für `ProcessID`, `ServerParameters`, `LastNotice`. Nil ohne Verbindung. |
| `Function Generation() As Integer` | Zahl der erfolgreichen `Connect`. Intern für vorbereitete Anweisungen. |

### SQL

| Member | Fehlerart | Beschreibung |
|---|---|---|
| `Function SelectSQL(sql As String, ParamArray values As Variant) As RowSet` | Ausnahme | Eine Anweisung mit `$1, $2, …`. Gibt immer ein `TsbPgRowSet` zurück, auch bei Anweisungen ohne Zeilen (dann 0 Spalten). Mehrere Anweisungen → Fehler „cannot insert multiple commands into a prepared statement“. |
| `Sub ExecuteSQL(sql As String, ParamArray values As Variant)` | Ausnahme | Mit Werten: eine Anweisung. Ohne Werte: auch mehrere, durch `;` getrennt; sie laufen wie bei psql nacheinander, ein Fehler bricht den Rest ab. Ergebnis-Zeilen werden verworfen. |
| `Function SQLSelect(sql As String) As RecordSet` | klassisch | Wie `SelectSQL` ohne Werte; Nil bei Fehler. |
| `Sub SQLExecute(sql As String)` | klassisch | Wie `ExecuteSQL` ohne Werte. |
| `Function Prepare(sql As String) As SQLitePreparedStatement` | – | Gibt ein `TsbPgPreparedStatement` zurück. Prüft das SQL noch nicht; das geschieht beim ersten Ausführen. |
| `Sub AddRow(table As String, row As DatabaseRow)` | Ausnahme | `INSERT INTO table (spalten) VALUES ($1, …)` mit den Spalten von `row`; ohne Spalten `DEFAULT VALUES`. Namen siehe [werte.md](werte.md#namen-in-sql). |
| `Sub InsertRecord(table As String, row As DatabaseRow)` | klassisch | Wie `AddRow`. |
| `Sub BeginTransaction()` / `CommitTransaction()` / `RollbackTransaction()` | Ausnahme | `BEGIN` / `COMMIT` / `ROLLBACK`. |
| `Sub Commit()` / `Rollback()` | klassisch | `COMMIT` / `ROLLBACK`. |

`COMMIT` in einer gescheiterten Transaktion (`TransactionStatus = "E"`) ist für PostgreSQL ein
`ROLLBACK` und kein Fehler. Wenn das wichtig ist, vor dem Commit `TransactionStatus` prüfen.

### Schema

| Member | Fehlerart | Beschreibung |
|---|---|---|
| `Function TableSchema() As RecordSet` | klassisch (Nil) | Eine Zeile je Tabelle und partitionierter Tabelle, die über den `search_path` sichtbar ist (ohne Systemschemas und ohne einzelne Partitionen), sortiert. Spalte: `TableName`. |
| `Function FieldSchema(table As String) As RecordSet` | klassisch (Nil) | Eine Zeile je Spalte in der Reihenfolge der Tabelle. `table`: der genaue Name (wie `TableSchema` ihn liefert), sonst wie in SQL, auch `schema.tabelle`. Spalten: `ColumnName`, `FieldType`, `IsPrimary` (1/0), `NotNull` (1/0), `Length`. Unbekannte Tabelle und Namen, die in SQL ungültig sind (z. B. mit Leerzeichen, aber nicht der genaue Name): 0 Zeilen, ohne Fehler und ohne Folgen für eine offene Transaktion. |

`FieldType` (Codes wie bei den anderen Datenbank-Klassen):

| Code | PostgreSQL-Typ |
|---|---|
| 2 | `int2` (smallint) |
| 3 | `int4` (integer), `oid` |
| 19 | `int8` (bigint) |
| 4 | `char(n)` (`bpchar`), `"char"` |
| 5 | `text`, `varchar` und alle übrigen Typen (`uuid`, `json`, `jsonb`, Arrays …) |
| 6 | `float4` (real) |
| 7 | `float8` (double precision) |
| 8 | `date` |
| 9 | `time`, `timetz` |
| 10 | `timestamp`, `timestamptz` |
| 11 | `money` |
| 12 | `bool` |
| 13 | `numeric` |
| 15 | `bytea` |

`Length`: n bei `varchar(n)` und `char(n)`, sonst die feste Größe in Bytes (`int4` 4, `date` 4,
`timestamp` 8 …), 0 für Typen variabler Länge.

### Benachrichtigungen (LISTEN/NOTIFY)

| Member | Fehlerart | Beschreibung |
|---|---|---|
| `Sub Listen(name As String)` | Ausnahme | `LISTEN name`. |
| `Sub StopListening(name As String)` | Ausnahme | `UNLISTEN name`. |
| `Sub Notify(name As String)` | Ausnahme | `NOTIFY name` (ohne Text). |
| `Sub Notify(name As String, payload As String)` | Ausnahme | `pg_notify(kanal, text)`. Zusätzlich zur eingebauten Klasse. Text höchstens ca. 8000 Bytes (Grenze des Servers). |
| `Sub CheckForNotifications()` | klassisch | Liest, ohne zu warten, was der Server geschickt hat, und löst für jede Benachrichtigung `ReceivedNotification` aus – auch für die, die während anderer Anweisungen ankamen. Regelmäßig aufrufen (Timer). Ein Verbindungsverlust setzt `Error`, löst aber nichts aus. |

Ein Name in `Listen`, `StopListening`, `Notify` wird wie in SQL behandelt: `TestChannel` wird zu
`testchannel`. Der Kanal in `ReceivedNotification` ist der Name beim Server. `Notify(name, text)`
benutzt dieselbe Regel, sodass `Listen("TestChannel")` und `Notify("TestChannel", "x")`
zusammenpassen.

### Large Objects

Large Objects gehen bei PostgreSQL nur **innerhalb einer Transaktion**.

| Member | Fehlerart | Beschreibung |
|---|---|---|
| `Function CreateLargeObject() As Integer` | Ausnahme | Legt ein leeres Large Object an, gibt seine OID zurück. |
| `Function OpenLargeObject(oid As Integer, mode As Integer = &h60000) As PostgreSQLLargeObject` | Ausnahme | Öffnet zum Lesen (`InvRead`), Schreiben (`InvWrite`) oder beidem (Standard). Gibt ein `TsbPgLargeObject` zurück. |
| `Sub DeleteLargeObject(oid As Integer)` | Ausnahme | Löscht das Large Object. |

### Intern benutzte, öffentliche Methoden

Diese Methoden sind öffentlich, weil die anderen Klassen des Connectors sie brauchen. Programme
können sie für Sonderfälle benutzen:

| Member | Beschreibung |
|---|---|
| `Function RunSelect(sql, values() As Variant, types() As Integer, stmt As TsbPgPreparedStatement) As TsbPgRowSet` | Wie `SelectSQL` mit einem Array statt `ParamArray`. `types`: je Wert ein `SQLITE_*`-Typ oder `TsbPgSupport.kByValue`; leeres Array = alle nach Wert. `stmt` Nil = ohne vorbereitete Anweisung. |
| `Sub RunExecute(sql, values(), types(), stmt)` | Wie `ExecuteSQL` mit Array. |
| `Function Run(sql, values(), types(), stmt, extended As Boolean) As TsbPgResult` | Die gemeinsame Ausführung. `extended` False = einfaches Protokoll (nur ohne Werte). Gibt das rohe Ergebnis mit `CommandTag` zurück (z. B. „UPDATE 3“ – so erfährt man die Zahl der geänderten Zeilen). |
| `Sub ReleaseStatement(name As String, generation As Integer)` | Schließt eine vorbereitete Anweisung auf dem Server (mit der nächsten Anweisung). |
| `Function Fail(code As Integer, msg As String) As Boolean` | Setzt `Error`, `ErrorCode`, `ErrorMessage`; gibt False zurück. |
| `Sub ClearError()` | Löscht alle Fehlerangaben. |

---

## `TsbPgRowSet` (Inherits `RecordSet`)

Das Ergebnis einer Abfrage. Alle Zeilen werden beim `SelectSQL` gelesen. Der Cursor steht danach
auf der ersten Zeile.

### Spalten

| Member | Beschreibung |
|---|---|
| `Function ColumnCount() As Integer` / `FieldCount()` | Zahl der Spalten. |
| `Function Column(name As String) As DatabaseColumn` / `Field(name)` | Spalte der aktuellen Zeile. Zuerst wird der genaue Name gesucht, dann ohne Beachtung der Groß-/Kleinschreibung; die erste passende Spalte gilt. Unbekannter Name: `InvalidArgumentException`. Ohne aktuelle Zeile: Nil. |
| `Function ColumnAt(index As Integer) As DatabaseColumn` | Nach Index ab 0. Ungültiger Index: `OutOfBoundsException`. Ohne aktuelle Zeile: Nil. |
| `Function IdxField(index As Integer) As DatabaseColumn` | Nach Index ab 1 (klassisch). |
| `Function ColumnTypeOid(index As Integer) As Integer` | Typ-OID der Spalte (ab 0), wie PostgreSQL sie meldet: 16 bool, 17 bytea, 20 int8, 23 int4, 25 text, 1043 varchar, 1700 numeric, 1082 date, 1114 timestamp, 1184 timestamptz, 2950 uuid, 3802 jsonb … Zusätzlich zur eingebauten Klasse. |
| `Function Rows() As DatabaseRow()` | Alle Zeilen als neue `DatabaseRow`, für `For Each`. Bei gleichen Spaltennamen enthält eine `DatabaseRow` nur eine davon; dann `ColumnAt` benutzen. |

Ein `DatabaseColumn` einer Zeile ist für sich änderbar (`.StringValue = …`) und wird von
`SaveRow` gelesen.

### Cursor

| Member | Beschreibung |
|---|---|
| `RowCount()` / `RecordCount()` | Zahl der Zeilen. |
| `MoveToNextRow` / `MoveNext` | Eine Zeile weiter; hinter der letzten steht `AfterLastRow`. |
| `MoveToPreviousRow` / `MovePrevious` | Eine Zeile zurück; vor der ersten steht `BeforeFirstRow`. |
| `MoveToFirstRow` / `MoveFirst`, `MoveToLastRow` / `MoveLast` | Erste bzw. letzte Zeile. |
| `AfterLastRow()` / `EOF()` | True hinter der letzten Zeile, also auch bei 0 Zeilen sofort. |
| `BeforeFirstRow()` / `BOF()` | True vor der ersten Zeile. Bei 0 Zeilen False (wie die eingebaute Klasse). |
| `Close()` | Gibt die Zeilen frei. |

### Zeilen ändern

Nur bei einer Abfrage auf **eine** Tabelle: `SELECT … FROM [schema.]tabelle [[AS] alias]
[WHERE …] [ORDER BY …] [LIMIT …] [OFFSET …]`. Die Spalten müssen Spalten der Tabelle sein (keine
Ausdrücke oder umbenannten Spalten).

| Member | Fehlerart | Beschreibung |
|---|---|---|
| `EditRow()` | Ausnahme | Beginnt das Ändern der aktuellen Zeile. Ohne Zeile: Fehler. |
| `Edit()` | klassisch | Wie `EditRow`. |
| `SaveRow()` | Ausnahme | Schreibt die geänderten Spalten in die Tabelle. Ohne `EditRow` vorher: Fehler. Gibt es keine Zeile mehr mit den gelesenen Werten (inzwischen geändert oder gelöscht): Fehler „the row was not found …“, nichts wird geändert. |
| `Update()` | klassisch | Wie `SaveRow`. |
| `RemoveRow()` | Ausnahme | Löscht die aktuelle Zeile aus der Tabelle und aus dem Ergebnis; der Cursor steht dann auf der folgenden Zeile. Zeile nicht mehr vorhanden: Fehler. |
| `DeleteRecord()` | klassisch | Wie `RemoveRow`. |

Wie die Zeile gefunden wird: [architektur.md](architektur.md#zeilen-ändern).

---

## `TsbPgPreparedStatement` (Inherits `PostgreSQLPreparedStatement`)

Eine vorbereitete Anweisung, von `db.Prepare(sql)`. Sie wird auf dem Server beim ersten Ausführen
vorbereitet (als benannte Anweisung `tsbpg_N`) und danach wiederverwendet. Sie wird neu
vorbereitet, wenn die Verbindung neu aufgebaut wurde oder sich die Art der Werte ändert (Bytes
gegen Text). Ist das Objekt freigegeben, wird die Anweisung auf dem Server mit der nächsten
Anweisung der Verbindung geschlossen.

| Member | Beschreibung |
|---|---|
| `Bind(index As Integer, value As Variant)` | Wert für `$(index+1)`: Index 0 ist `$1`. |
| `Bind(index As Integer, value As Variant, type As Integer)` | Wert mit Typ (`SQLitePreparedStatement.SQLITE_*`). |
| `BindType(index As Integer, type As Integer)` | Nur den Typ setzen. |
| `SelectSQL(ParamArray values As Variant) As RowSet` | Ausführen; Werte hier ersetzen alle gebundenen. Ausnahme bei Fehler. |
| `ExecuteSQL(ParamArray values As Variant)` | Ausführen ohne Zeilen. Ausnahme bei Fehler. |
| `SQLSelect(ParamArray values As Variant) As RecordSet` | klassisch, Nil bei Fehler (Fehler in `db.Error`). |
| `SQLExecute(ParamArray values As Variant)` | klassisch. |
| `ServerName()`, `ServerGeneration()`, `ServerSignature()`, `SetServerStatement(…)` | intern: Name, Verbindung und Parametertypen der Anweisung auf dem Server. |

Typen für `Bind`/`BindType`:

| Konstante | gesendet als |
|---|---|
| `SQLITE_NULL` | NULL |
| `SQLITE_BLOB` | `bytea` (Bytes des Werts; `MemoryBlock` oder String) |
| `SQLITE_BOOLEAN` | `true`/`false` |
| `SQLITE_DOUBLE` | Zahl, exakt |
| `SQLITE_INTEGER`, `SQLITE_INT64` | ganze Zahl |
| `SQLITE_TEXT` | Text |

Ein `Nil`-Wert ist bei jedem Typ NULL.

---

## `TsbPgLargeObject` (Inherits `PostgreSQLLargeObject`)

Ein geöffnetes Large Object, von `db.OpenLargeObject`. Jeder Aufruf ist eine Anweisung an den
Server (`loread`, `lowrite`, `lo_lseek64`, `lo_tell64`, `lo_close`). Alle Fehler: Ausnahme.

| Member | Beschreibung |
|---|---|
| `Const SeekSet = 0`, `SeekCur = 1`, `SeekEnd = 2` | `whence` für `Seek` |
| `Function Read(count As Integer) As String` | Liest bis zu `count` Bytes ab der Position; am Ende weniger oder "". |
| `Sub Write(data As String)` | Schreibt die Bytes ab der Position. |
| `Sub Seek(offset As Integer, whence As Integer)` | Setzt die Position (relativ zu Anfang, Position oder Ende). |
| `Function Tell() As Integer` | Aktuelle Position. |
| `Computed Length As Integer` | Größe in Bytes; die Position bleibt (drei Anweisungen). |
| `Position As Integer` | Nach jedem Schritt aktuell. Setzen bewegt **nicht**; dafür `Seek`. |
| `Sub Close()` | Schließt; ein zweites `Close` wirkt nicht. Ende der Transaktion schließt ebenfalls. |
| `Sub Constructor(db As PostgreSQLDatabase, fd As Integer)` | intern (von `OpenLargeObject`). |

---

## `TsbPgConnection`

Das Protokoll einer Verbindung. Programme erreichen sie über `db.Connection`.

| Member | Beschreibung |
|---|---|
| `ProcessID As Integer` | Prozessnummer der Sitzung beim Server (wie `pg_backend_pid()`). |
| `SecretKey As Integer` | Schlüssel für Abbruch-Anfragen (wird noch nicht benutzt). |
| `TransactionStatus As String` | `I`/`T`/`E`. |
| `ServerParameters As Dictionary` | Was der Server meldet: `server_version`, `server_encoding`, `client_encoding`, `DateStyle`, `TimeZone`, `IntervalStyle`, `integer_datetimes`, `is_superuser`, `session_authorization`, `standard_conforming_strings`, `application_name` … Wird bei Änderung (`SET TimeZone …`) aktualisiert. |
| `ErrSQLState`, `ErrMessage`, `ErrDetail`, `ErrHint`, `ErrPosition` | Felder des letzten Fehlers; `ErrPosition` = Zeichen im SQL (ab 1), 0 ohne. |
| `LastNotice As String` | Letzte Meldung `NOTICE`/`WARNING` des Servers (z. B. aus `RAISE NOTICE`). |
| `LastParsed As Boolean` | intern. |
| `NoteNames()`, `NotePids()`, `NotePayloads()` | Noch nicht ausgelieferte Benachrichtigungen. |
| `Open(…)`, `Close()`, `IsOpen()`, `RunSimple(sql)`, `RunExtended(…)`, `PollAsync()`, `NewStatementName()`, `ReleaseStatement(name)` | Bausteine, von `PostgreSQLDatabase` benutzt. Siehe [architektur.md](architektur.md). |

---

## Bausteine

| Klasse | Inhalt |
|---|---|
| `TsbPgResult` | `Names()`, `Oids()`, `Values()` (Zeilen hintereinander), `RowCount`, `CommandTag`, `Parsed`, `ColumnCount()` |
| `TsbPgParams` | `Texts()`, `IsNull()`, `Formats()` (0 Text, 1 binär), `Oids()`; `Add(…)`, `Count()`, `Signature()` |
| `TsbPgScram` | `ClientFirst()`, `ClientFinal(serverFirst, password)`, `VerifyFinal(serverFinal)`, `Verified` |
| `TsbPgSocket` | `SSLSocket` mit `Failed` und `ErrorText` aus dem Ereignis `Error` |
| `TsbPgSupport` | Modul: `ValueOf`, `AddParam`, `DoubleText`, `DoubleOf`, `ParseInt64`, `DecodeBytea`, `WithoutOffset`, `TextOf`, `BytesOf`, `IsUtf8`, `QuoteIdent`, `SqlName`, `IsSimpleName`, `IsQuotedName`, `IsRelationName`, `Int32BE`, `Int16BE`, `ParseInt32BE`, `CStr`, `Utf8`, `ReadCString`, `BoolText`; Konstanten `kByValue` und Typ-OIDs `kOid…` |

Nützlich für Programme aus `TsbPgSupport`:
- `QuoteIdent(name)` setzt einen Namen sicher in Anführungszeichen, für dynamisches SQL mit
  Tabellen- oder Spaltennamen.
- `DoubleText(d)` gibt einen `Double` als Text, der genau denselben Wert ergibt.
- `ParseInt64(text)` liest eine ganze Zahl ohne Verlust (anders als `Val`).
