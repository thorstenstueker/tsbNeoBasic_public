# MySQLCommunityServer – MySQL and MariaDB in tsbNeoBasic programs

Version 27.0.1 (2027-01-01, previously 27.0.0). Requirement: tsbNeoBasic 27.0.0 or newer,
MySQL 8.0 or newer or MariaDB 10.6 or newer (tested: MariaDB 12.3.4 and MySQL 8.4.13,
see `../../ROADMAP.md`).

The connector is pure tsbNeoBasic source code. It speaks the MySQL client/server protocol 4.1
directly over `SSLSocket` (TLS via `SSLRequest`), without libmysqlclient/Connector-C and without a
library next to the program. From 27.0.0 on, tsbNeoBasic has no MySQL driver of its own: code
written for `MySQLCommunityServer` and `MySQLPreparedStatement` compiles unchanged with these files.

## Adding it to a project

The files are ready to be added in `../../out/` (also as a ZIP, with instructions); `../../tools/package.sh`
regenerates the folder after changes.

Copy these files from this folder into the program project (without `Test/`, `build/` and
`ConnectorTest.tsbnbproj`):

| File | Content |
|---|---|
| `MySQLCommunityServer.tsbnb` | the database class (`Inherits Database`) |
| `MySQLPreparedStatement.tsbnb` | prepared statement (`Inherits SQLitePreparedStatement`), constants `MYSQL_TYPE_…` |
| `TsbMyRowSet.tsbnb` | result of a query (`Inherits RecordSet`) |
| `TsbMyConnection.tsbnb` | the protocol: connection, TLS, login, text and binary protocol |
| `TsbMySupport.tsbnb` | bytes of the protocol, value conversion, names in SQL |
| `TsbMyResult.tsbnb`, `TsbMyParams.tsbnb`, `TsbMySocket.tsbnb` | helper classes |

The connector compiles in console, desktop, web and library projects (tested with
`tsbneobasic check`). It is compiled into the program; there is no additional file next to
the program. No tsbPostgres files of the same name are needed alongside it – the names
do not overlap (`TsbMy…` / `TsbPg…`), both connectors can be in one project.

## Using it

```basic
Dim db As New MySQLCommunityServer
db.Host = "server"            ' "" = localhost
db.Port = 3306                ' 0 = 3306
db.DatabaseName = "firma"
db.UserName = "app"
db.Password = passwort
db.SSLMode = MySQLCommunityServer.SSLRequire   ' or db.SSLEnabled = True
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

Available: `Host`, `Port`, `DatabaseName`, `UserName`, `Password`, `AppName`, `Timeout`,
`SSLMode`/`SSLEnabled`, `SSLAuthority`, `Connect`, `Close`, `SelectSQL`/`ExecuteSQL` with `?`,
`SQLSelect`/`SQLExecute` with `Error`/`ErrorCode`/`ErrorMessage`, `Prepare` with
`Bind`/`BindType` (index 0 is the first `?`), `AddRow`/`InsertRecord`, transactions,
`TableSchema`/`FieldSchema`, `RowSet`/`RecordSet` with cursor and `For Each`,
`Column`/`Field`/`IdxField`, `EditRow`/`SaveRow`/`RemoveRow` (also `Edit`/`Update`/`DeleteRecord`),
`LastInsertedID` (also `LastInsertedRowID`, `GetInsertID`).
`MySQLCommunityServer` inherits from `Database`: code with `Dim db As Database` runs unchanged.

**In addition:** `SQLState` (e.g. `23000` for a duplicate key), `ServerVersion`,
`InTransaction`, `AffectedRowCount`, `Ping`, `IsConnected`, `Connection.ConnectionID`,
`Connection.IsTLS`, `Connection.AuthPlugin`, `TsbMyRowSet.ColumnType`/`ColumnTable`.

**Errors:** `ErrorCode` or `DatabaseException.ErrorNumber` is the MySQL error number
(1045 login, 1062 duplicate key, 1064 syntax, 1146 table missing …); client errors
as with libmysql (2003 no connection, 2006 not connected, 2013 connection lost,
2026 TLS, 2031 wrong number of values, 2059 authentication method not supported).

**Authentication:** `mysql_native_password`, `caching_sha2_password` (default from MySQL 8),
`sha256_password`, `mysql_clear_password` (only with TLS), users without a password. Without TLS
the connector fetches the server's public RSA key for `caching_sha2_password`/`sha256_password`
and sends the password encrypted with it (like `--get-server-public-key`).
Not supported (clear error message, error 2059): MariaDB `client_ed25519` and `parsec`,
Kerberos/GSSAPI, LDAP, PAM.

## Values

| MySQL | tsbNeoBasic |
|---|---|
| `TINYINT` … `BIGINT`, `YEAR` (also `UNSIGNED`) | `Int64`, exact. `BIGINT UNSIGNED` above 9223372036854775807 as text |
| `FLOAT`, `DOUBLE` | `Double` (`FLOAT` as shown by the server: 1.1, not 1.100000023841858) |
| `DECIMAL` | text with all digits (`CurrencyValue` reads exactly) |
| `DATE`, `DATETIME`, `TIMESTAMP`, `TIME` | text `YYYY-MM-DD[ HH:MM:SS[.ffffff]]`, fraction with as many digits as the column has; `TIME` also negative and over 24 h |
| `BIT(n)` | `Int64` (bits as a number; `BooleanValue` works) |
| `CHAR`, `VARCHAR`, `TEXT`, `ENUM`, `SET`, `JSON` | text (UTF-8) |
| `BINARY`, `VARBINARY`, `BLOB`, `GEOMETRY` | the bytes |

Both paths – `SelectSQL` without values (text protocol) and with values (binary protocol) – deliver
the same values and types (checked for every type in the test).

**Parameters** are sent in the binary protocol with a type: `Integer` as `BIGINT`, `Double` exactly as
`DOUBLE`, `Boolean` as 1/0, `Currency` as `DECIMAL`, text as UTF-8, `MemoryBlock` and strings
that are not valid UTF-8 as bytes (`BLOB`), `Date`/`DateTime` as `YYYY-MM-DD HH:MM:SS`,
`Nil` as `NULL`.

`BindType`/`Bind(index, wert, typ)` take the `MYSQL_TYPE_…` constants of
`MySQLPreparedStatement`. **Caution:** the `SQLITE_…` constants have the same numbers as
`MYSQL_TYPE_…` constants and are read as these (`SQLITE_TEXT` = 6 = `MYSQL_TYPE_NULL`,
`SQLITE_BLOB` = 1 = `MYSQL_TYPE_TINY`) – as with the former built-in class. With MySQL
always use `MYSQL_TYPE_…`.

## Differences / limits

- **Character set:** the connection is always `utf8mb4` (MySQL 8+: `utf8mb4_0900_ai_ci`, otherwise
  `utf8mb4_general_ci`). The server converts from the character set of the tables.
- `SelectSQL` without values and `ExecuteSQL` without values use the text protocol: several
  statements with `;` are allowed. With values the statement is prepared on the server,
  executed and released again. `SelectSQL` returns the first result with rows (also for a
  `CALL` of a procedure).
- `LastInsertedID` is the value of the last statement that generated an `AUTO_INCREMENT` value;
  a `SELECT` in between does not change it (like `LAST_INSERT_ID()`).
- `EditRow`/`SaveRow`/`RemoveRow`: the table and the real column names come from the
  server's metadata (aliases work). All columns from one table; calculated columns
  cannot be changed. The row is located by all values read (text
  byte-exact, not by collation), if the whole primary key is included, without
  `FLOAT` columns. If it has been changed or deleted in the meantime, a
  `DatabaseException` is raised – nothing is ever lost silently.
- `TableSchema`/`FieldSchema` read `information_schema` of the current database;
  `FieldSchema` also accepts `datenbank.tabelle` and names in backticks.
- **TLS:** `SSLPrefer`, `SSLRequire`, `SSLVerifyCA`, `SSLVerifyFull` as with tsbPostgres;
  `SSLVerifyCA` also checks the host name. No client certificates (`SSLCertificate`/`SSLKey`
  with TLS → `Connect` fails); `SSLAuthorityDirectory`, `SSLCipher`, `CompressionMode` and
  `MultiThreaded` exist only so that code compiles and have no effect.
- Without TLS the connection is unencrypted (default `SSLDisable`, as in the original). The
  connector fetches the server's RSA key without verification: an attacker *in* the line could
  capture the password. Beyond your own machine use `SSLVerifyFull` with `SSLAuthority`.
- `LOAD DATA LOCAL INFILE` is rejected (the connector sends no files).
- After `SelectSQL` the whole result is in memory. No cancelling of running queries,
  no time limit for queries (`Timeout` applies to connection and login, 0 = 30 s). No
  Unix domain sockets/named pipes, no compression.
- A connection belongs to one thread. While a statement is running, the calling
  thread waits.

## Test

`../../tests/run-tests.sh` creates its own MariaDB server in a temporary folder (its own
port 53306, its own users for all authentication methods, a certificate for TLS; an installed server
remains untouched), builds `ConnectorTest.tsbnbproj`, runs the test and stops the server.
220 checks: authentication methods and wrong passwords, TLS modes, every data type in both
protocols, all 256 byte values, Unicode, exact doubles, `AddRow`, `SaveRow`/`RemoveRow` (also
with a changed row, a table without a key, a join), schema, prepared statements,
error numbers and SQLSTATE, multiple results and procedures, transactions, 100,000 rows,
17 MiB in one value (packets over 16 MiB), dropped connection.

```sh
tests/run-tests.sh        # -v shows every check
```

`../../tests/run-tests-mysql.sh` does the same against Oracle MySQL in a podman container
(image `mysql:8.4`, a different one with `MYTEST_IMAGE`; port 53307; the container is removed afterwards).
221 checks there: additionally `sha256_password`, without the MariaDB case ed25519.
