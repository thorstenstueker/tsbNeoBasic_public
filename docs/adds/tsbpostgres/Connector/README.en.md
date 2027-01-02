# PostgreSQLDatabase – PostgreSQL in tsbNeoBasic programs

Short guide. The detailed documentation is in [`../docs/`](../docs/README.en.md).

Version 27.0.0 (since 2026-12-30, previously 1.1.1). Requirement: tsbNeoBasic 27.0.0 or newer, PostgreSQL 15 or newer, database
in the `UTF8` encoding.

The connector is pure tsbNeoBasic source code. It speaks the PostgreSQL protocol 3.0 directly over
`SSLSocket` (TLS via `SSLRequest`), without libpq and without a library next to the program. From
27.0.0 on, tsbNeoBasic has no PostgreSQL driver of its own: code for `PostgreSQLDatabase` compiles
unchanged with these files (up to 1.0.x the class was called `TsbPostgreSQLDatabase`).

## Adding it to a project

Copy these files from this folder into the program project (without `Test/`, `build/` and
`ConnectorTest.tsbnbproj`):

| File | Contents |
|---|---|
| `PostgreSQLDatabase.tsbnb` | the database class (`Inherits Database`) |
| `TsbPgRowSet.tsbnb` | result of a query (`Inherits RecordSet`) |
| `TsbPgPreparedStatement.tsbnb` | prepared statement (`Inherits PostgreSQLPreparedStatement`) |
| `TsbPgLargeObject.tsbnb` | large object (`Inherits PostgreSQLLargeObject`) |
| `TsbPgConnection.tsbnb` | the protocol: connection, login, statements, notifications |
| `TsbPgScram.tsbnb` | SCRAM-SHA-256 login |
| `TsbPgSupport.tsbnb` | conversion of values, names in SQL |
| `TsbPgResult.tsbnb`, `TsbPgParams.tsbnb`, `TsbPgSocket.tsbnb` | helper classes |

The connector runs in console, desktop, web and library projects (checked with
`tsbneobasic check`). It is compiled permanently into the program; there is no further file next
to the program.

## Switching over

```basic
' up to 1.0.x the class was called TsbPostgreSQLDatabase; code for PostgreSQLDatabase stays as it is
Dim db As New PostgreSQLDatabase

db.Host = "server"            ' "" = localhost
db.Port = 5432                ' 0 = 5432
db.DatabaseName = "firma"
db.UserName = "app"
db.Password = passwort
If Not db.Connect Then
  MsgBox db.ErrorMessage
  Return
End If
db.ExecuteSQL("INSERT INTO kunde (name, ort) VALUES ($1, $2)", name, ort)
Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE ort = $1", "Barntrup")
While Not rs.AfterLastRow
  System.DebugLog rs.Column("name").StringValue
  rs.MoveToNextRow
Wend
db.Close
```

Everything else stays: `Host`, `Port`, `DatabaseName`, `UserName`, `Password`, `AppName`, `Timeout`,
`SSLMode`, `Connect`, `Close`, `SelectSQL`/`ExecuteSQL` with `$1, $2, …`, `SQLSelect`/`SQLExecute`
with `Error`/`ErrorCode`/`ErrorMessage`, `Prepare` with `Bind`/`BindType` (index 0 is `$1`),
`AddRow`/`InsertRecord`, transactions, `TableSchema`/`FieldSchema`, `RowSet`/`RecordSet` with
cursor, `Column`/`Field`/`IdxField`, `EditRow`/`SaveRow`/`RemoveRow` (also
`Edit`/`Update`/`DeleteRecord`), `Listen`/`StopListening`/`Notify`/`CheckForNotifications` with the
event `ReceivedNotification`, `CreateLargeObject`/`OpenLargeObject`/`DeleteLargeObject`.
`PostgreSQLDatabase` inherits from `Database`: code that works with `Dim db As Database` runs
unchanged.

**Values** as with `PostgreSQLDatabase`: `bool` → Boolean, `int2`/`int4`/`int8`/`oid` → Integer
(exact up to ±9223372036854775807), `float4`/`float8` → Double (also NaN, ±Infinity), `bytea` → the
bytes, everything else (`numeric`, `date`, `timestamp`, `uuid`, `json`, arrays …) → text. Parameters
go to the server without a type, it takes the type from the statement (like the built-in class and
psql). `MemoryBlock` and texts that are not valid UTF-8 are sent as `bytea`. A `Double` is sent so
precisely that the same value arrives.

**In addition:** `SQLState` (e.g. `23505` for a duplicate key), `ErrorDetail`, `ErrorHint`,
`Notify(name, text)`, `ServerVersion`, `TransactionStatus` (`I`/`T`/`E`), `IsConnected`,
`Connection.ProcessID`, `TsbPgRowSet.ColumnTypeOid`.

**Login:** trust, password (cleartext), md5 and SCRAM-SHA-256. With SCRAM the connector also
checks the server's signature (a server that does not know the password is rejected).

## What is different

- **TLS** (from 1.1.0): `SSLPrefer`, `SSLRequire`, `SSLVerifyCA`, `SSLVerifyFull` as in
  `docs/sicherheit.en.md`; `SSLVerifyCA` also checks the host name (stricter than libpq). No
  client certificates. Outside your own machine use `SSLVerifyFull` with `SSLAuthority`; on the
  server `scram-sha-256` instead of `password`.
- `For Each row As DatabaseRow In rs` works from tsbNeoBasic 27.0.0 on (up to 0.43.0 only via
  `TsbPgRowSet(rs).Rows`).
- The whole result is read at `SelectSQL` and held in memory.
- **Names in `AddRow`, `Listen`, `Notify`:** as in SQL. A simple name (`Kunde`) is converted to
  lower case by the server (`kunde`). For a name with upper-case letters that was created with
  quotation marks, give the name in quotation marks: `row.Column("""Wert""") = 42`. Names with
  spaces or similar are put in quotation marks automatically.
- `EditRow`/`SaveRow`/`RemoveRow` work for queries on one table (`SELECT … FROM
  [schema.]tabelle [alias] [WHERE …] [ORDER BY …] [LIMIT …] [OFFSET …]`). The row is found by the
  values that were read (with several identical rows, the first one). If it has been changed or
  deleted in the meantime, a `DatabaseException` is raised – nothing is ever lost silently.
- Values that the built-in class shows differently: `timestamp` with a fraction arrives as from
  the server (`2024-02-29 13:14:15.5`, built-in `…15.500000`); `timestamptz` without a time zone
  indication in the session's time zone, but with the fraction (built-in without); `money` as from
  the server (`$12.34`, built-in `12.34`).
- The built-in class has bugs that the connector does not have (ROADMAP, items B3–B6): it stores a
  `MemoryBlock` parameter as the text „MemoryBlock“, `AddRow`/`InsertRecord` and `SaveRow` fail
  with a syntax error, `TableSchema`/`FieldSchema` return `Nil`.
- Large objects work via the server functions (`loread`, `lowrite` …), as always only within a
  transaction. `Position` is updated after every step; setting it does not move, use `Seek` for
  that.
- `COPY … FROM STDIN` is rejected with an error message, `COPY … TO STDOUT` discards the data.
- Not available: Unix domain sockets, Kerberos/GSSAPI/SSPI, cancelling a running query, time limit
  for queries (`Timeout` applies to connection and login, 0 = 30 s).
- A connection belongs to one thread. While a statement is running, the calling thread waits (as
  with the built-in class).

## Test

The test is in the repository (not in the release package). `tests/run-tests.sh` creates a separate
PostgreSQL server in a temporary folder (own port, own roles for all login methods; an installed
server remains untouched), builds `ConnectorTest.tsbnbproj`, runs the test and stops the server
again.

- Part A: a fixed sequence, the output is compared line by line with fixed expected values
  (`Test/Expected.tsbnb`, recorded from 1.0.0, whose output was identical to that of the former
  built-in `PostgreSQLDatabase`).
- Part B: checks with expected values, among others all login methods and wrong passwords, number
  limits, Unicode, all 256 byte values, `AddRow`, `SaveRow`/`RemoveRow` (also with a changed row),
  `TableSchema`/`FieldSchema`, prepared statements, SQLSTATE, LISTEN/NOTIFY, large objects, COPY,
  large results, connection loss.

```sh
tests/run-tests.sh        # -v shows every line
```
