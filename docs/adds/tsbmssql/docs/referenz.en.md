# Reference

## MSSQLServerDatabase (`Inherits Database`)

### Connection

| Member | Description |
|---|---|
| `Host As String` | server; `""`, `"."`, `"(local)"` = localhost. Also `server\INSTANZ` (port required) and `server,port`. |
| `Port As Integer` | port, 0 = 1433. |
| `DatabaseName As String` | database; `""` = default database of the login. If it does not exist, `Connect` fails (error 4060). |
| `UserName`, `Password As String` | SQL Server login. There are no other authentication methods. |
| `AppName As String` | program name for the server (`sys.dm_exec_sessions.program_name`). |
| `Timeout As Integer` | seconds for connection, TLS and login; 0 = 30. Queries have no time limit. |
| `SSLMode As Integer = 1` | `SSLDisable` 0, `SSLPrefer` 1, `SSLAllow` 2, `SSLRequire` 3, `SSLVerifyCA` 4, `SSLVerifyFull` 5, see [sicherheit.en.md](sicherheit.en.md). |
| `SSLAuthority As FolderItem` | PEM file with the trusted root certificates. |
| `Function Connect() As Boolean` | connects and logs in. `False` with `ErrorCode`/`ErrorMessage` on error (18456 login rejected, 4060 unknown database). |
| `Sub Close()` | disconnects (also in the destructor). |
| `Function IsConnected() As Boolean` | connection open. |
| `Function IsEncrypted() As Boolean` | connection with TLS. |
| `Function ServerVersion() As String` | e.g. `16.0.4325`. |
| `Function Connection() As TsbMsConnection` | the protocol connection (`CurrentDatabase`, `ServerProgram` …). |

### SQL

| Member | Description |
|---|---|
| `SelectSQL(sql, ParamArray values) As RowSet` | query; `?` is bound to the values. Of several result sets, the first one with columns applies. Errors: `DatabaseException`. |
| `ExecuteSQL(sql, ParamArray values)` | statements without a result; several statements allowed (`GO` not). |
| `SQLSelect(sql) As RecordSet`, `SQLExecute(sql)` | classic: on error `Nil` or `Error = True`. |
| `Prepare(sql) As SQLitePreparedStatement` | prepared statement (`MSSQLServerPreparedStatement`). |
| `LastInsertedID() As Int64` | `@@IDENTITY` of the connection (0 if none). |
| `RowsAffected As Int64` | rows of the last statement that reported a count (-1 otherwise; not with `SET NOCOUNT ON`). |
| `LastServerMessage() As String` | last message that is not an error (`PRINT`, `RAISERROR` with severity ≤ 10). |
| `AddRow(table, row)`, `InsertRecord(table, row)` | `INSERT` of the columns of `row`. Names as in SQL (`kunde`, `dbo.kunde`, `[Mein Name]`); other names are put in `[…]`. |

**Placeholders.** `?` outside `'…'`, `"…"`, `[…]`, `--` and `/* */` becomes `@P1`, `@P2` …
A `?` with the value `Nil` becomes `NULL` (a parameter without a type does not fit every
column). The number of `?` must match the number of values. SQL without `?` can use `@P1`, `@P2` …
itself; the values then go to `@P1`, `@P2` … in order.

### Transactions

`BeginTransaction`, `CommitTransaction`, `RollbackTransaction` (exception on error), `Commit`,
`Rollback` (classic), `InTransaction() As Boolean`. `BEGIN TRANSACTION` in your own SQL is also
recognised (the server reports the transaction, the connector sends it with every request).

### Errors

| Member | Description |
|---|---|
| `Error`, `ErrorCode`, `ErrorMessage` | like `Database`; `ErrorCode` is the number of the server error (208, 2627, 547 …), 1 for errors of the connector. |
| `ErrorState`, `ErrorSeverity` | state and severity (11–16 errors in the statement, from 17 errors of the server; from 20 the server drops the connection). |
| `ErrorProcedure`, `ErrorLine` | procedure and line of the error. |
| `DatabaseException.ErrorNumber` | the same number as `ErrorCode`. |

If the server reports several errors, the first one applies. After an error the connection is
immediately usable again (except with severity ≥ 20 or a dropped connection: then `IsConnected = False`,
call `Connect` again).

### Schema

- `TableSchema() As RecordSet`: column `TableName`, all tables of the database.
- `FieldSchema(table) As RecordSet`: `ColumnName`, `FieldType`, `IsPrimary`, `NotNull`, `Length`.
  `table` as in `TableSchema` or as in SQL (`dbo.kunde`, `[Mein Name]`).
  `FieldType`: 2 tinyint/smallint, 3 int, 19 bigint, 4 char/nchar, 5 varchar/nvarchar/text/other,
  6 real, 7 float, 8 date, 9 time, 10 datetime/datetime2/smalldatetime/datetimeoffset, 11 money,
  12 bit, 13 decimal/numeric, 15 binary/varbinary/image. `Length`: characters for text types, bytes
  for binary and fixed types, 0 for `…(MAX)`.

## MSSQLServerPreparedStatement (`Inherits SQLitePreparedStatement`)

`Bind(index, value[, type])`, `BindType(index, type)` with the index starting at 0 (0 = first `?`);
`SelectSQL`/`ExecuteSQL`/`SQLSelect`/`SQLExecute` with or without values (without: the bound ones).
Every execution goes through `sp_executesql`; the server keeps a plan for the text and parameter types.

Types: the `SQLITE_*` constants and `MSSQLSERVER_TYPE_NULL`, `…_TINYINT`, `…_SMALLINT`, `…_INT`,
`…_BIGINT` (→ bigint), `…_FLOAT`, `…_REAL` (→ float), `…_BIT` (→ bit), `…_BINARY`, `…_VARBINARY`,
`…_IMAGE` (→ varbinary), `…_CHAR`, `…_VARCHAR`, `…_NCHAR`, `…_NVARCHAR`, `…_TEXT`, `…_NTEXT`,
`…_DECIMAL`, `…_MONEY`, `…_DATE`, `…_TIME`, `…_DATETIME`, `…_SMALLDATETIME`, `…_GUID` (→ text).
The names are those of the former class, the numeric values are its own (100–123).

## TsbMsRowSet (`Inherits RecordSet`)

All members of `RowSet`/`RecordSet`: `Column`/`Field` (name, first exact, then case-insensitive),
`ColumnAt` (from 0), `IdxField` (from 1), `ColumnCount`, `RowCount`,
`MoveToNextRow`/`…Previous…`/`…First…`/`…Last…`, `AfterLastRow`/`BeforeFirstRow` (`EOF`/`BOF`),
`Close`, `For Each row As DatabaseRow In rs`, `Rows()`. In addition `ColumnTypeName(index)` (`int`,
`nvarchar`, `datetime2` …).

**Changing rows** (`EditRow`/`SaveRow`, `RemoveRow`; classic `Edit`/`Update`/`DeleteRecord`):
for queries of the form `SELECT [TOP (n)] … FROM [schema.]tabelle [alias] [WHERE …] [ORDER BY …]`.
The row is located by the values read (`UPDATE TOP (1)`/`DELETE TOP (1)`):

- Texts binary (`COLLATE Latin1_General_100_BIN2`), date/time via `CONVERT(…, 121)` (independent
  of language and `DATEFORMAT`), `NULL` with `IS NULL`.
- `text`, `ntext`, `image`, `xml`, `sql_variant` and CLR types are not compared.
- With several identical rows, the first one is changed. With the primary key in the query the
  row is unique.
- If the row has been changed or deleted since it was read, a `DatabaseException` is raised; nothing
  is ever lost silently.
- `SaveRow` writes only changed columns.

## TsbMsConnection

Is normally not used directly. Readable: `ServerVersion`, `ServerProgram`,
`CurrentDatabase` (follows `USE`), `IsTLS`, `LastMessage`, `Err…` of the last error.
