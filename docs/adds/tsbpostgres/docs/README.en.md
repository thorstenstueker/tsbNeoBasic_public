# tsbPostgres – Documentation

Version 27.0.0 (since 2026-12-30, previously 1.1.1). Status: 2026-12-11, checked with tsbNeoBasic 27.0.0 (development build) against
PostgreSQL 18.3. Needs tsbNeoBasic 27.0.0 or newer (TLS, `For Each`).

tsbPostgres is a PostgreSQL connector for tsbNeoBasic. It consists of ten source files that are
copied into a program project. From 27.0.0 on, tsbNeoBasic no longer has a PostgreSQL driver of
its own: with these files in the project, code written for `PostgreSQLDatabase` compiles unchanged
(up to 1.0.x the class was called `TsbPostgreSQLDatabase`).

The connector is **pure tsbNeoBasic code**. It speaks PostgreSQL's frontend/backend protocol 3.0
itself over `SSLSocket` (TLS via `SSLRequest`). There is no libpq, no library next to the program
and no Rust or C code. What it does is contained entirely in the `.tsbnb` files and can be read and
checked there.

## Requirements

| What | Requirement |
|---|---|
| Server | **PostgreSQL 15 or newer** (all currently maintained versions). Tested with 15.20 and 18.3, everything passed; 16 and 17 not checked separately |
| Database | **`UTF8` encoding**. Check: `SELECT datname, pg_encoding_to_char(encoding) FROM pg_database;` (see [werte.en.md](werte.en.md#connection-encoding)) |
| Login | `scram-sha-256` recommended, with TLS via a `hostssl` line (see [sicherheit.en.md](sicherheit.en.md)) |
| tsbNeoBasic | 27.0.0 or newer |

## The documents

| File | Contents |
|---|---|
| [einbinden.en.md](einbinden.en.md) | Adding the files to the project, switching from `PostgreSQLDatabase`, configuring the connection, preparing the server |
| [referenz.en.md](referenz.en.md) | All classes with all properties, methods, constants and events |
| [werte.en.md](werte.en.md) | How values are converted between tsbNeoBasic and PostgreSQL (both directions), names in SQL |
| [fehler.en.md](fehler.en.md) | Error handling with exceptions and classic style, SQLSTATE, connection loss |
| [beispiele.en.md](beispiele.en.md) | Ready-made examples: queries, transactions, prepared statements, binary data, notifications, large objects, changing rows |
| [sicherheit.en.md](sicherheit.en.md) | Login, TLS, recommendations for server and program |
| [architektur.en.md](architektur.en.md) | How the connector works inside: structure, protocol, waiting, buffers, prepared statements, `SaveRow` |
| [test.en.md](test.en.md) | The test program, the test server, the test evidence, how to add tests |
| [anomalien.en.md](anomalien.en.md) | All deviations from the former built-in class (tsbNeoBasic up to 0.43.0), all limits |

`ROADMAP.md` in the project folder is the work log with decisions and the assessment of all open
items. The numbers „item N“ and „B N“ in these documents refer to it.

## In one minute

```basic
Dim db As New PostgreSQLDatabase
db.Host = "server.firma.lan"
db.DatabaseName = "firma"
db.UserName = "app"
db.Password = passwort
If Not db.Connect Then
  MsgBox db.ErrorMessage
  Return
End If

db.ExecuteSQL("INSERT INTO kunde (name, ort) VALUES ($1, $2)", "Müller", "Barntrup")

Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE ort = $1 ORDER BY name", "Barntrup")
While Not rs.AfterLastRow
  System.DebugLog rs.Column("id").StringValue + " " + rs.Column("name").StringValue
  rs.MoveToNextRow
Wend
db.Close
```

## What the connector can do

- Login with **trust**, **password**, **md5** and **SCRAM-SHA-256**. With SCRAM it also checks that
  the server knows the password.
- `SelectSQL`/`ExecuteSQL` with parameters `$1, $2, …` (up to 65535), several statements in one
  `ExecuteSQL` without parameters.
- Prepared statements that are prepared once on the server and then reused.
- Transactions, transaction status (`TransactionStatus`).
- `AddRow`/`InsertRecord`, `EditRow`/`SaveRow`/`RemoveRow` – defective in the former built-in class.
- `TableSchema`/`FieldSchema` – without result in the former built-in class.
- LISTEN/NOTIFY with the event `ReceivedNotification`, also with payload text.
- Large objects.
- Errors with the server's SQLSTATE, detail and hint.
- Exact values: `int8` over the full range, `Double` without rounding, binary data byte-exact, Unicode.

## What it cannot do

- Client certificates, `SCRAM-SHA-256-PLUS` (channel binding). See [sicherheit.en.md](sicherheit.en.md).
- `COPY … FROM STDIN`, Unix domain sockets, Kerberos/GSSAPI/SSPI, cancelling running queries.
- Databases in an encoding other than `UTF8` are not part of the supported scope.

In full: [anomalien.en.md](anomalien.en.md).

## Test evidence

| Test | Result |
|---|---|
| Part A: the same steps with the former built-in class (0.43.0) and the connector | 60 lines, 0 differences |
| Part B: checks with expected values | 120 checks, 0 errors (PostgreSQL 15.20 and 18.3) |
| Compiling in console, desktop, web and library projects | without errors and without warnings |
| Speed (Linux x64, server on the same machine) | 200 000 rows with 3 columns in approx. 0.25 s; 1000 small queries in approx. 0.05 s |

Platforms: compiled for all six desktop targets; run under Linux x64 and as a Windows program under
Wine, both with all checks passed. Not run: real Windows, macOS, ARM; PostgreSQL 16 and 17; server
on the network instead of on the same machine. See
[einbinden.en.md](einbinden.en.md#5-platforms). Details: [test.en.md](test.en.md).
