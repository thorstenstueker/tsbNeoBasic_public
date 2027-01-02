# MSSQLServerDatabase – Microsoft SQL Server in tsbNeoBasic programs

Quick guide. The detailed documentation is in [`../docs/`](../docs/README.en.md).

Version 27.0.0 (since 2026-12-30, previously 1.0.0). Requirement: tsbNeoBasic 27.0.0 or newer. SQL Server 2012 or newer (TDS 7.4;
tested with 2022 and 2025, older versions untested);
encrypted (TLS) only with TDS 8.0: SQL Server 2025, SQL Server 2022 on Windows, Azure SQL.

The connector is pure tsbNeoBasic source code. It speaks the TDS protocol directly over
`SSLSocket`, without ODBC, without FreeTDS and without a library next to the program. From
27.0.0 on, tsbNeoBasic has no SQL Server driver of its own: code written for `MSSQLServerDatabase`
compiles unchanged with these files.

## Adding it to a project

Copy these files from this folder into the program project (without `Test/`, `build/` and
`ConnectorTest.tsbnbproj`):

| File | Content |
|---|---|
| `MSSQLServerDatabase.tsbnb` | the database class (`Inherits Database`) |
| `MSSQLServerPreparedStatement.tsbnb` | prepared statement (`Inherits SQLitePreparedStatement`) |
| `TsbMsRowSet.tsbnb` | result of a query (`Inherits RecordSet`) |
| `TsbMsConnection.tsbnb` | the protocol: connection, TLS, login, statements, reading values |
| `TsbMsParams.tsbnb` | parameters for `sp_executesql` |
| `TsbMsSupport.tsbnb` | bytes, value conversion, placeholders, names |
| `TsbMsColumn.tsbnb`, `TsbMsResult.tsbnb`, `TsbMsSocket.tsbnb` | helper classes |

The connector runs in console, desktop and web projects. It is compiled into the program;
there is no additional file next to the program.

## Using it

```basic
Dim db As New MSSQLServerDatabase
db.Host = "server"            ' "" = localhost; also "server\INSTANZ" (with port) or "server,1433"
db.Port = 1433                ' 0 = 1433
db.DatabaseName = "firma"     ' "" = default database of the login
db.UserName = "app"
db.Password = passwort
db.SSLMode = MSSQLServerDatabase.SSLRequire
If Not db.Connect Then
  MsgBox db.ErrorMessage
  Return
End If
db.ExecuteSQL("INSERT INTO kunde (name, ort) VALUES (?, ?)", name, ort)
Print "neue ID: " + Str(db.LastInsertedID)
Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE ort = ?", "Barntrup")
While Not rs.AfterLastRow
  System.DebugLog rs.Column("name").StringValue
  rs.MoveToNextRow
Wend
db.Close
```

Available: `Host`, `Port`, `DatabaseName`, `UserName`, `Password`, `AppName`, `Timeout`, `SSLMode`,
`SSLAuthority`, `Connect`, `Close`, `SelectSQL`/`ExecuteSQL` with `?`, `SQLSelect`/`SQLExecute` with
`Error`/`ErrorCode`/`ErrorMessage`, `Prepare` with `Bind`/`BindType`, `AddRow`/`InsertRecord`,
`LastInsertedID`, transactions, `TableSchema`/`FieldSchema`, `RowSet`/`RecordSet` with cursor,
`For Each`, `Column`/`Field`/`IdxField`, `EditRow`/`SaveRow`/`RemoveRow` (also
`Edit`/`Update`/`DeleteRecord`). `MSSQLServerDatabase` inherits from `Database`: code with
`Dim db As Database` runs unchanged.

**In addition:** `ErrorCode` is the error number of the server (e.g. 208 "Invalid object name",
2627 duplicate key), plus `ErrorState`, `ErrorSeverity`, `ErrorProcedure`, `ErrorLine`;
`RowsAffected`, `InTransaction`, `IsEncrypted`, `ServerVersion`, `LastServerMessage` (`PRINT`),
`TsbMsRowSet.ColumnTypeName`.

**Placeholders:** `?` outside string literals, `[names]` and comments becomes `@P1`, `@P2` …; SQL
that already uses `@P1` … stays as it is. With values, statements run via `sp_executesql`
(the server caches the plan), without values as a batch (several statements allowed, `GO` not).

**Values:** integers → Integer, `REAL`/`FLOAT` → Double, `BIT` → Boolean, binary types → the bytes,
`DECIMAL`/`NUMERIC`/`MONEY` → text with all digits, `UNIQUEIDENTIFIER` in upper case,
date/time as `JJJJ-MM-TT HH:MM:SS[.Bruchteil]` (year-month-day, optional fraction), `DATETIMEOFFSET` with offset (`… +01:00`),
`VARCHAR` from the code page of the collation, `NVARCHAR`/`XML` as UTF-8 text. Details in
[`docs/werte.en.md`](../docs/werte.en.md).

## Encryption – please read

| `SSLMode` | Behaviour |
|---|---|
| `SSLDisable` (0), `SSLAllow` (2) | without TLS |
| `SSLPrefer` (1, **default**) | TLS if the server supports TDS 8.0 (certificate not verified), otherwise without |
| `SSLRequire` (3) | TLS or no connection; certificate verified only with `SSLAuthority` |
| `SSLVerifyCA` (4), `SSLVerifyFull` (5) | TLS, certificate and host name verified (`SSLAuthority` or the root certificates of the system) |

TLS works only via **TDS 8.0** ("strict"): SQL Server 2025, SQL Server 2022 on Windows, Azure
SQL. For this the server needs a certificate that is **not self-signed**. SQL Server up to
2019 and SQL Server 2022 on Linux/Docker can only be addressed **unencrypted**:
the password then crosses the network only obfuscated. This is acceptable only in a trusted
network. If the server demands encryption (Force Encryption), a clear
error message is returned. Background and setup: [`docs/sicherheit.en.md`](../docs/sicherheit.en.md).

## Differences from the former built-in class

- `SSLMode` 0–2 previously encrypted only the login (TLS inside the TDS packet). `SSLSocket`
  cannot do that; here 0 and 2 mean "without TLS", the default is 1 (TLS if possible).
- Not available: Windows authentication/Kerberos/Entra ID, SQL Server Browser (an instance needs
  the port), MARS, cancelling a running query, a time limit for queries (`Timeout` applies to
  connection and login, 0 = 30 s), output parameters, bulk copy.
- The whole result is read during `SelectSQL` and held in memory. With several
  result sets, the first one with columns applies.
- A connection belongs to one thread. While a statement is running, the calling
  thread waits.

## Test

`tests/run-tests.sh` starts two SQL Servers in containers (2022 without TLS, 2025 with a certificate
from a test CA created for this purpose, only on 127.0.0.1), builds `ConnectorTest.tsbnbproj`, runs the test
and removes the containers. Part A compares line by line with the output of the former
built-in class, part B checks individually against expected values (158 checks).

```sh
tests/run-tests.sh        # -v shows every check;  WINE=1 for the Windows build
```
