# Referenz

## MSSQLServerDatabase (`Inherits Database`)

### Verbindung

| Member | Beschreibung |
|---|---|
| `Host As String` | Server; `""`, `"."`, `"(local)"` = localhost. Auch `server\INSTANZ` (Port nötig) und `server,port`. |
| `Port As Integer` | Port, 0 = 1433. |
| `DatabaseName As String` | Datenbank; `""` = Standard-Datenbank des Logins. Gibt es sie nicht, scheitert `Connect` (Fehler 4060). |
| `UserName`, `Password As String` | SQL-Server-Login. Andere Anmeldearten gibt es nicht. |
| `AppName As String` | Programmname für den Server (`sys.dm_exec_sessions.program_name`). |
| `Timeout As Integer` | Sekunden für Verbindung, TLS und Anmeldung; 0 = 30. Abfragen haben kein Zeitlimit. |
| `SSLMode As Integer = 1` | `SSLDisable` 0, `SSLPrefer` 1, `SSLAllow` 2, `SSLRequire` 3, `SSLVerifyCA` 4, `SSLVerifyFull` 5, siehe [sicherheit.md](sicherheit.md). |
| `SSLAuthority As FolderItem` | PEM-Datei mit den vertrauten Wurzelzertifikaten. |
| `Function Connect() As Boolean` | Verbindet und meldet an. `False` mit `ErrorCode`/`ErrorMessage` bei Fehler (18456 Anmeldung abgelehnt, 4060 Datenbank unbekannt). |
| `Sub Close()` | Trennt (auch im Destruktor). |
| `Function IsConnected() As Boolean` | Verbindung offen. |
| `Function IsEncrypted() As Boolean` | Verbindung mit TLS. |
| `Function ServerVersion() As String` | z. B. `16.0.4325`. |
| `Function Connection() As TsbMsConnection` | die Protokoll-Verbindung (`CurrentDatabase`, `ServerProgram` …). |

### SQL

| Member | Beschreibung |
|---|---|
| `SelectSQL(sql, ParamArray values) As RowSet` | Abfrage; `?` wird an die Werte gebunden. Von mehreren Ergebnismengen gilt die erste mit Spalten. Fehler: `DatabaseException`. |
| `ExecuteSQL(sql, ParamArray values)` | Anweisungen ohne Ergebnis; mehrere Anweisungen erlaubt (`GO` nicht). |
| `SQLSelect(sql) As RecordSet`, `SQLExecute(sql)` | klassisch: bei Fehler `Nil` bzw. `Error = True`. |
| `Prepare(sql) As SQLitePreparedStatement` | vorbereitete Anweisung (`MSSQLServerPreparedStatement`). |
| `LastInsertedID() As Int64` | `@@IDENTITY` der Verbindung (0, wenn keine). |
| `RowsAffected As Int64` | Zeilen der letzten Anweisung, die eine Anzahl gemeldet hat (-1 sonst; nicht mit `SET NOCOUNT ON`). |
| `LastServerMessage() As String` | letzte Meldung, die kein Fehler ist (`PRINT`, `RAISERROR` mit Schwere ≤ 10). |
| `AddRow(table, row)`, `InsertRecord(table, row)` | `INSERT` der Spalten von `row`. Namen wie in SQL (`kunde`, `dbo.kunde`, `[Mein Name]`); andere Namen kommen in `[…]`. |

**Platzhalter.** `?` außerhalb von `'…'`, `"…"`, `[…]`, `--` und `/* */` wird zu `@P1`, `@P2` …
Ein `?` mit dem Wert `Nil` wird zu `NULL` (ein Parameter ohne Typ passt nicht zu jeder
Spalte). Die Anzahl der `?` muss zur Anzahl der Werte passen. SQL ohne `?` kann `@P1`, `@P2` …
selbst benutzen; die Werte gehen dann der Reihe nach an `@P1`, `@P2` …

### Transaktionen

`BeginTransaction`, `CommitTransaction`, `RollbackTransaction` (Ausnahme bei Fehler), `Commit`,
`Rollback` (klassisch), `InTransaction() As Boolean`. Auch `BEGIN TRANSACTION` im eigenen SQL wird
erkannt (der Server meldet die Transaktion, der Connector schickt sie bei jeder Anfrage mit).

### Fehler

| Member | Beschreibung |
|---|---|
| `Error`, `ErrorCode`, `ErrorMessage` | wie `Database`; `ErrorCode` ist die Nummer des Server-Fehlers (208, 2627, 547 …), 1 für Fehler des Connectors. |
| `ErrorState`, `ErrorSeverity` | Zustand und Schwere (11–16 Fehler in der Anweisung, ab 17 Fehler des Servers; ab 20 trennt der Server die Verbindung). |
| `ErrorProcedure`, `ErrorLine` | Prozedur und Zeile des Fehlers. |
| `DatabaseException.ErrorNumber` | dieselbe Nummer wie `ErrorCode`. |

Meldet der Server mehrere Fehler, gilt der erste. Nach einem Fehler ist die Verbindung sofort
wieder benutzbar (außer bei Schwere ≥ 20 oder Verbindungsabbruch: dann `IsConnected = False`,
erneut `Connect`).

### Schema

- `TableSchema() As RecordSet`: Spalte `TableName`, alle Tabellen der Datenbank.
- `FieldSchema(table) As RecordSet`: `ColumnName`, `FieldType`, `IsPrimary`, `NotNull`, `Length`.
  `table` wie in `TableSchema` oder wie in SQL (`dbo.kunde`, `[Mein Name]`).
  `FieldType`: 2 tinyint/smallint, 3 int, 19 bigint, 4 char/nchar, 5 varchar/nvarchar/text/andere,
  6 real, 7 float, 8 date, 9 time, 10 datetime/datetime2/smalldatetime/datetimeoffset, 11 money,
  12 bit, 13 decimal/numeric, 15 binary/varbinary/image. `Length`: Zeichen bei Texttypen, Bytes
  bei Binär- und festen Typen, 0 bei `…(MAX)`.

## MSSQLServerPreparedStatement (`Inherits SQLitePreparedStatement`)

`Bind(index, value[, type])`, `BindType(index, type)` mit Index ab 0 (0 = erstes `?`);
`SelectSQL`/`ExecuteSQL`/`SQLSelect`/`SQLExecute` mit oder ohne Werte (ohne: die gebundenen).
Jede Ausführung geht über `sp_executesql`; der Server hält einen Plan für Text und Parametertypen.

Typen: die `SQLITE_*`-Konstanten und `MSSQLSERVER_TYPE_NULL`, `…_TINYINT`, `…_SMALLINT`, `…_INT`,
`…_BIGINT` (→ bigint), `…_FLOAT`, `…_REAL` (→ float), `…_BIT` (→ bit), `…_BINARY`, `…_VARBINARY`,
`…_IMAGE` (→ varbinary), `…_CHAR`, `…_VARCHAR`, `…_NCHAR`, `…_NVARCHAR`, `…_TEXT`, `…_NTEXT`,
`…_DECIMAL`, `…_MONEY`, `…_DATE`, `…_TIME`, `…_DATETIME`, `…_SMALLDATETIME`, `…_GUID` (→ Text).
Die Namen sind die der früheren Klasse, die Zahlenwerte eigene (100–123).

## TsbMsRowSet (`Inherits RecordSet`)

Alle Member von `RowSet`/`RecordSet`: `Column`/`Field` (Name, erst genau, dann ohne Groß-/
Kleinschreibung), `ColumnAt` (ab 0), `IdxField` (ab 1), `ColumnCount`, `RowCount`,
`MoveToNextRow`/`…Previous…`/`…First…`/`…Last…`, `AfterLastRow`/`BeforeFirstRow` (`EOF`/`BOF`),
`Close`, `For Each row As DatabaseRow In rs`, `Rows()`. Dazu `ColumnTypeName(index)` (`int`,
`nvarchar`, `datetime2` …).

**Zeilen ändern** (`EditRow`/`SaveRow`, `RemoveRow`; klassisch `Edit`/`Update`/`DeleteRecord`):
für Abfragen der Form `SELECT [TOP (n)] … FROM [schema.]tabelle [alias] [WHERE …] [ORDER BY …]`.
Die Zeile wird über die gelesenen Werte gefunden (`UPDATE TOP (1)`/`DELETE TOP (1)`):

- Texte binär (`COLLATE Latin1_General_100_BIN2`), Datum/Zeit über `CONVERT(…, 121)` (unabhängig
  von Sprache und `DATEFORMAT`), `NULL` mit `IS NULL`.
- `text`, `ntext`, `image`, `xml`, `sql_variant` und CLR-Typen werden nicht verglichen.
- Bei mehreren gleichen Zeilen wird die erste geändert. Mit Primärschlüssel in der Abfrage ist
  die Zeile eindeutig.
- Wurde die Zeile seit dem Lesen geändert oder gelöscht, kommt eine `DatabaseException`; es geht
  nie still verloren.
- `SaveRow` schreibt nur geänderte Spalten.

## TsbMsConnection

Wird normalerweise nicht direkt benutzt. Lesbar: `ServerVersion`, `ServerProgram`,
`CurrentDatabase` (folgt `USE`), `IsTLS`, `LastMessage`, `Err…` des letzten Fehlers.
