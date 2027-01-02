# Reference

All classes of the connector with all public members. The first four classes are intended for
programs; the others are building blocks that you use directly only for special cases.

Error styles (details in [fehler.en.md](fehler.en.md)):
- **exception** – raises `DatabaseException` and sets `Error`/`ErrorMessage`/`SQLState`.
- **classic** – raises nothing, only sets `Error`/`ErrorMessage`/`SQLState`.

---

## `PostgreSQLDatabase` (Inherits `Database`)

The connection to a database.

### Constants

| Name | Value | Meaning |
|---|---|---|
| `SSLDisable` | 0 | without TLS |
| `SSLPrefer` | 1 | TLS if the server offers it (certificate not checked), otherwise without |
| `SSLAllow` | 2 | without TLS |
| `SSLRequire` | 3 | TLS or no connection; certificate checked only with `SSLAuthority` |
| `SSLVerifyCA` | 4 | TLS; certificate and host name checked |
| `SSLVerifyFull` | 5 | TLS; certificate and host name checked |
| `InvRead` | `&h40000` | open a large object for reading |
| `InvWrite` | `&h20000` | open a large object for writing |

The values are the same as with `PostgreSQLDatabase`.

### Event

| Event | When |
|---|---|
| `ReceivedNotification(name As String, id As Integer, extra As String)` | for every notification (`NOTIFY`) of a channel the connection listens to; raised only in `CheckForNotifications`. `name`: channel as the server calls it (simple names in lower case); `id`: process number of the sending session; `extra`: payload text ("" if none) |

It is handled in a subclass (`Handles Sub ReceivedNotification(…)`), see
[beispiele.en.md](beispiele.en.md#notifications-listennotify).

### Properties

| Property | Type | Meaning |
|---|---|---|
| `Host` | String | server; "" = `localhost` |
| `Port` | Integer | port; 0 = 5432 |
| `DatabaseName` | String | database; "" = same as the user |
| `UserName` | String | role |
| `Password` | String | password |
| `AppName` | String | `application_name` on the server |
| `Timeout` | Integer | seconds for connection and login; 0 or less = 30. Does **not** apply to queries |
| `SSLMode` | Integer | see constants and [sicherheit.en.md](sicherheit.en.md#tls) |
| `SSLAuthority` | FolderItem | root certificates (PEM) the server certificate is checked against; `Nil` = those of the system |
| `SSLKey`, `SSLCertificate` | FolderItem | there are no client certificates: if set, `Connect` fails as soon as `SSLMode` requires or prefers TLS |
| `SSLAuthorityDirectory` | FolderItem | no effect (compatibility) |
| `SSLCipher` | String | no effect |
| `MultiThreaded` | Boolean | no effect |
| `Error` | Boolean | (from `Database`) True after an error, False after every success |
| `ErrorCode` | Integer | (from `Database`) 1 for every error, 0 if none (like the built-in class) |
| `ErrorMessage` | String | (from `Database`) message from the server or the connector |
| `SQLState` | String | SQLSTATE of the last error, e.g. `23505`; "" without an error. Codes of the connector: `08001` (TLS required), `08003` (not connected), `08006` (connection lost) |
| `ErrorDetail` | String | server's detail for the last error, e.g. „Key (id)=(1) already exists.“ |
| `ErrorHint` | String | server's hint for the last error |

### Connection

| Member | Description |
|---|---|
| `Function Connect() As Boolean` | Closes an open connection, connects and logs in. False on error (classic, also `SQLState`). |
| `Sub Close()` | Logs off and closes. No effect without a connection. |
| `Function IsConnected() As Boolean` | True as long as the connection exists. Becomes False if it was lost (noticed at the next statement or at `CheckForNotifications`). |
| `Function ServerVersion() As String` | e.g. `18.3`; "" without a connection. |
| `Function TransactionStatus() As String` | `I` no transaction, `T` in a transaction, `E` in a failed transaction (only `ROLLBACK` possible); "" without a connection. State after the last statement. |
| `Function Connection() As TsbPgConnection` | The protocol object, e.g. for `ProcessID`, `ServerParameters`, `LastNotice`. Nil without a connection. |
| `Function Generation() As Integer` | Number of successful `Connect` calls. Internal, for prepared statements. |

### SQL

| Member | Error style | Description |
|---|---|---|
| `Function SelectSQL(sql As String, ParamArray values As Variant) As RowSet` | exception | One statement with `$1, $2, …`. Always returns a `TsbPgRowSet`, also for statements without rows (then 0 columns). Several statements → error „cannot insert multiple commands into a prepared statement“. |
| `Sub ExecuteSQL(sql As String, ParamArray values As Variant)` | exception | With values: one statement. Without values: also several, separated by `;`; they run one after another as in psql, an error aborts the rest. Result rows are discarded. |
| `Function SQLSelect(sql As String) As RecordSet` | classic | Like `SelectSQL` without values; Nil on error. |
| `Sub SQLExecute(sql As String)` | classic | Like `ExecuteSQL` without values. |
| `Function Prepare(sql As String) As SQLitePreparedStatement` | – | Returns a `TsbPgPreparedStatement`. Does not check the SQL yet; that happens at the first execution. |
| `Sub AddRow(table As String, row As DatabaseRow)` | exception | `INSERT INTO table (spalten) VALUES ($1, …)` with the columns of `row`; without columns `DEFAULT VALUES`. For names see [werte.en.md](werte.en.md#names-in-sql). |
| `Sub InsertRecord(table As String, row As DatabaseRow)` | classic | Like `AddRow`. |
| `Sub BeginTransaction()` / `CommitTransaction()` / `RollbackTransaction()` | exception | `BEGIN` / `COMMIT` / `ROLLBACK`. |
| `Sub Commit()` / `Rollback()` | classic | `COMMIT` / `ROLLBACK`. |

For PostgreSQL, `COMMIT` in a failed transaction (`TransactionStatus = "E"`) is a `ROLLBACK` and not
an error. If that matters, check `TransactionStatus` before the commit.

### Schema

| Member | Error style | Description |
|---|---|---|
| `Function TableSchema() As RecordSet` | classic (Nil) | One row per table and partitioned table visible via the `search_path` (without system schemas and without individual partitions), sorted. Column: `TableName`. |
| `Function FieldSchema(table As String) As RecordSet` | classic (Nil) | One row per column in the order of the table. `table`: the exact name (as `TableSchema` returns it), otherwise as in SQL, also `schema.tabelle`. Columns: `ColumnName`, `FieldType`, `IsPrimary` (1/0), `NotNull` (1/0), `Length`. Unknown table and names that are invalid in SQL (e.g. with spaces but not the exact name): 0 rows, without an error and without consequences for an open transaction. |

`FieldType` (codes as with the other database classes):

| Code | PostgreSQL type |
|---|---|
| 2 | `int2` (smallint) |
| 3 | `int4` (integer), `oid` |
| 19 | `int8` (bigint) |
| 4 | `char(n)` (`bpchar`), `"char"` |
| 5 | `text`, `varchar` and all other types (`uuid`, `json`, `jsonb`, arrays …) |
| 6 | `float4` (real) |
| 7 | `float8` (double precision) |
| 8 | `date` |
| 9 | `time`, `timetz` |
| 10 | `timestamp`, `timestamptz` |
| 11 | `money` |
| 12 | `bool` |
| 13 | `numeric` |
| 15 | `bytea` |

`Length`: n for `varchar(n)` and `char(n)`, otherwise the fixed size in bytes (`int4` 4, `date` 4,
`timestamp` 8 …), 0 for types of variable length.

### Notifications (LISTEN/NOTIFY)

| Member | Error style | Description |
|---|---|---|
| `Sub Listen(name As String)` | exception | `LISTEN name`. |
| `Sub StopListening(name As String)` | exception | `UNLISTEN name`. |
| `Sub Notify(name As String)` | exception | `NOTIFY name` (without text). |
| `Sub Notify(name As String, payload As String)` | exception | `pg_notify(kanal, text)`. In addition to the built-in class. Text at most approx. 8000 bytes (limit of the server). |
| `Sub CheckForNotifications()` | classic | Reads, without waiting, what the server has sent and raises `ReceivedNotification` for every notification – also for those that arrived during other statements. Call regularly (timer). A connection loss sets `Error` but raises nothing. |

A name in `Listen`, `StopListening`, `Notify` is treated as in SQL: `TestChannel` becomes
`testchannel`. The channel in `ReceivedNotification` is the name on the server. `Notify(name, text)`
uses the same rule, so that `Listen("TestChannel")` and `Notify("TestChannel", "x")` match.

### Large objects

In PostgreSQL, large objects work only **within a transaction**.

| Member | Error style | Description |
|---|---|---|
| `Function CreateLargeObject() As Integer` | exception | Creates an empty large object, returns its OID. |
| `Function OpenLargeObject(oid As Integer, mode As Integer = &h60000) As PostgreSQLLargeObject` | exception | Opens for reading (`InvRead`), writing (`InvWrite`) or both (default). Returns a `TsbPgLargeObject`. |
| `Sub DeleteLargeObject(oid As Integer)` | exception | Deletes the large object. |

### Internally used public methods

These methods are public because the connector's other classes need them. Programs can use them for
special cases:

| Member | Description |
|---|---|
| `Function RunSelect(sql, values() As Variant, types() As Integer, stmt As TsbPgPreparedStatement) As TsbPgRowSet` | Like `SelectSQL` with an array instead of `ParamArray`. `types`: per value a `SQLITE_*` type or `TsbPgSupport.kByValue`; empty array = all by value. `stmt` Nil = without a prepared statement. |
| `Sub RunExecute(sql, values(), types(), stmt)` | Like `ExecuteSQL` with an array. |
| `Function Run(sql, values(), types(), stmt, extended As Boolean) As TsbPgResult` | The common execution. `extended` False = simple protocol (only without values). Returns the raw result with `CommandTag` (e.g. „UPDATE 3“ – this is how you learn the number of changed rows). |
| `Sub ReleaseStatement(name As String, generation As Integer)` | Closes a prepared statement on the server (with the next statement). |
| `Function Fail(code As Integer, msg As String) As Boolean` | Sets `Error`, `ErrorCode`, `ErrorMessage`; returns False. |
| `Sub ClearError()` | Clears all error information. |

---

## `TsbPgRowSet` (Inherits `RecordSet`)

The result of a query. All rows are read at `SelectSQL`. The cursor is then on the first row.

### Columns

| Member | Description |
|---|---|
| `Function ColumnCount() As Integer` / `FieldCount()` | Number of columns. |
| `Function Column(name As String) As DatabaseColumn` / `Field(name)` | Column of the current row. The exact name is searched for first, then ignoring case; the first matching column applies. Unknown name: `InvalidArgumentException`. Without a current row: Nil. |
| `Function ColumnAt(index As Integer) As DatabaseColumn` | By index from 0. Invalid index: `OutOfBoundsException`. Without a current row: Nil. |
| `Function IdxField(index As Integer) As DatabaseColumn` | By index from 1 (classic). |
| `Function ColumnTypeOid(index As Integer) As Integer` | Type OID of the column (from 0) as PostgreSQL reports it: 16 bool, 17 bytea, 20 int8, 23 int4, 25 text, 1043 varchar, 1700 numeric, 1082 date, 1114 timestamp, 1184 timestamptz, 2950 uuid, 3802 jsonb … In addition to the built-in class. |
| `Function Rows() As DatabaseRow()` | All rows as new `DatabaseRow`, for `For Each`. With identical column names a `DatabaseRow` contains only one of them; use `ColumnAt` then. |

A `DatabaseColumn` of a row can be changed by itself (`.StringValue = …`) and is read by
`SaveRow`.

### Cursor

| Member | Description |
|---|---|
| `RowCount()` / `RecordCount()` | Number of rows. |
| `MoveToNextRow` / `MoveNext` | One row forward; after the last one, `AfterLastRow` applies. |
| `MoveToPreviousRow` / `MovePrevious` | One row back; before the first one, `BeforeFirstRow` applies. |
| `MoveToFirstRow` / `MoveFirst`, `MoveToLastRow` / `MoveLast` | First or last row. |
| `AfterLastRow()` / `EOF()` | True after the last row, so also immediately with 0 rows. |
| `BeforeFirstRow()` / `BOF()` | True before the first row. False with 0 rows (like the built-in class). |
| `Close()` | Releases the rows. |

### Changing rows

Only for a query on **one** table: `SELECT … FROM [schema.]tabelle [[AS] alias]
[WHERE …] [ORDER BY …] [LIMIT …] [OFFSET …]`. The columns must be columns of the table (no
expressions or renamed columns).

| Member | Error style | Description |
|---|---|---|
| `EditRow()` | exception | Starts changing the current row. Without a row: error. |
| `Edit()` | classic | Like `EditRow`. |
| `SaveRow()` | exception | Writes the changed columns into the table. Without `EditRow` before: error. If there is no longer a row with the values read (changed or deleted in the meantime): error „the row was not found …“, nothing is changed. |
| `Update()` | classic | Like `SaveRow`. |
| `RemoveRow()` | exception | Deletes the current row from the table and from the result; the cursor is then on the following row. Row no longer present: error. |
| `DeleteRecord()` | classic | Like `RemoveRow`. |

How the row is found: [architektur.en.md](architektur.en.md#changing-rows).

---

## `TsbPgPreparedStatement` (Inherits `PostgreSQLPreparedStatement`)

A prepared statement, from `db.Prepare(sql)`. It is prepared on the server at the first execution
(as the named statement `tsbpg_N`) and then reused. It is prepared anew if the connection has been
re-established or the kind of the values changes (bytes versus text). Once the object is released,
the statement on the server is closed with the next statement of the connection.

| Member | Description |
|---|---|
| `Bind(index As Integer, value As Variant)` | Value for `$(index+1)`: index 0 is `$1`. |
| `Bind(index As Integer, value As Variant, type As Integer)` | Value with type (`SQLitePreparedStatement.SQLITE_*`). |
| `BindType(index As Integer, type As Integer)` | Set only the type. |
| `SelectSQL(ParamArray values As Variant) As RowSet` | Execute; values given here replace all bound ones. Exception on error. |
| `ExecuteSQL(ParamArray values As Variant)` | Execute without rows. Exception on error. |
| `SQLSelect(ParamArray values As Variant) As RecordSet` | classic, Nil on error (error in `db.Error`). |
| `SQLExecute(ParamArray values As Variant)` | classic. |
| `ServerName()`, `ServerGeneration()`, `ServerSignature()`, `SetServerStatement(…)` | internal: name, connection and parameter types of the statement on the server. |

Types for `Bind`/`BindType`:

| Constant | sent as |
|---|---|
| `SQLITE_NULL` | NULL |
| `SQLITE_BLOB` | `bytea` (bytes of the value; `MemoryBlock` or String) |
| `SQLITE_BOOLEAN` | `true`/`false` |
| `SQLITE_DOUBLE` | number, exact |
| `SQLITE_INTEGER`, `SQLITE_INT64` | integer |
| `SQLITE_TEXT` | text |

A `Nil` value is NULL with every type.

---

## `TsbPgLargeObject` (Inherits `PostgreSQLLargeObject`)

An opened large object, from `db.OpenLargeObject`. Every call is a statement to the server
(`loread`, `lowrite`, `lo_lseek64`, `lo_tell64`, `lo_close`). All errors: exception.

| Member | Description |
|---|---|
| `Const SeekSet = 0`, `SeekCur = 1`, `SeekEnd = 2` | `whence` for `Seek` |
| `Function Read(count As Integer) As String` | Reads up to `count` bytes from the position; at the end fewer or "". |
| `Sub Write(data As String)` | Writes the bytes from the position. |
| `Sub Seek(offset As Integer, whence As Integer)` | Sets the position (relative to start, position or end). |
| `Function Tell() As Integer` | Current position. |
| `Computed Length As Integer` | Size in bytes; the position is retained (three statements). |
| `Position As Integer` | Current after every step. Setting it does **not** move; use `Seek` for that. |
| `Sub Close()` | Closes; a second `Close` has no effect. The end of the transaction closes as well. |
| `Sub Constructor(db As PostgreSQLDatabase, fd As Integer)` | internal (from `OpenLargeObject`). |

---

## `TsbPgConnection`

The protocol of a connection. Programs reach it via `db.Connection`.

| Member | Description |
|---|---|
| `ProcessID As Integer` | Process number of the session on the server (like `pg_backend_pid()`). |
| `SecretKey As Integer` | Key for cancel requests (not used yet). |
| `TransactionStatus As String` | `I`/`T`/`E`. |
| `ServerParameters As Dictionary` | What the server reports: `server_version`, `server_encoding`, `client_encoding`, `DateStyle`, `TimeZone`, `IntervalStyle`, `integer_datetimes`, `is_superuser`, `session_authorization`, `standard_conforming_strings`, `application_name` … Updated on change (`SET TimeZone …`). |
| `ErrSQLState`, `ErrMessage`, `ErrDetail`, `ErrHint`, `ErrPosition` | Fields of the last error; `ErrPosition` = character in the SQL (from 1), 0 if none. |
| `LastNotice As String` | Last `NOTICE`/`WARNING` message from the server (e.g. from `RAISE NOTICE`). |
| `LastParsed As Boolean` | internal. |
| `NoteNames()`, `NotePids()`, `NotePayloads()` | Notifications not yet delivered. |
| `Open(…)`, `Close()`, `IsOpen()`, `RunSimple(sql)`, `RunExtended(…)`, `PollAsync()`, `NewStatementName()`, `ReleaseStatement(name)` | Building blocks, used by `PostgreSQLDatabase`. See [architektur.en.md](architektur.en.md). |

---

## Building blocks

| Class | Contents |
|---|---|
| `TsbPgResult` | `Names()`, `Oids()`, `Values()` (rows one after another), `RowCount`, `CommandTag`, `Parsed`, `ColumnCount()` |
| `TsbPgParams` | `Texts()`, `IsNull()`, `Formats()` (0 text, 1 binary), `Oids()`; `Add(…)`, `Count()`, `Signature()` |
| `TsbPgScram` | `ClientFirst()`, `ClientFinal(serverFirst, password)`, `VerifyFinal(serverFinal)`, `Verified` |
| `TsbPgSocket` | `SSLSocket` with `Failed` and `ErrorText` from the `Error` event |
| `TsbPgSupport` | module: `ValueOf`, `AddParam`, `DoubleText`, `DoubleOf`, `ParseInt64`, `DecodeBytea`, `WithoutOffset`, `TextOf`, `BytesOf`, `IsUtf8`, `QuoteIdent`, `SqlName`, `IsSimpleName`, `IsQuotedName`, `IsRelationName`, `Int32BE`, `Int16BE`, `ParseInt32BE`, `CStr`, `Utf8`, `ReadCString`, `BoolText`; constants `kByValue` and type OIDs `kOid…` |

Useful for programs from `TsbPgSupport`:
- `QuoteIdent(name)` puts a name safely in quotation marks, for dynamic SQL with table or column
  names.
- `DoubleText(d)` returns a `Double` as text that yields exactly the same value.
- `ParseInt64(text)` reads an integer without loss (unlike `Val`).
