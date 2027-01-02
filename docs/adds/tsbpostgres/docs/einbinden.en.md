# Adding and switching over

## 1. Adding the files to the project

Copy all ten `.tsbnb` files from `Connector/` (in the release package `tsbPostgres-27.0.0.zip` or in
the repository) into the folder of the program project, or into a subfolder of it. tsbNeoBasic
includes every `.tsbnb` under the project folder.

| File | Kind | Task |
|---|---|---|
| `PostgreSQLDatabase.tsbnb` | `Class … Inherits Database` | the database the program uses |
| `TsbPgRowSet.tsbnb` | `Class … Inherits RecordSet` | result of a query |
| `TsbPgPreparedStatement.tsbnb` | `Class … Inherits PostgreSQLPreparedStatement` | prepared statement |
| `TsbPgLargeObject.tsbnb` | `Class … Inherits PostgreSQLLargeObject` | opened large object |
| `TsbPgConnection.tsbnb` | `Class` | the protocol: connection, login, statements |
| `TsbPgScram.tsbnb` | `Class` | SCRAM-SHA-256 login |
| `TsbPgSupport.tsbnb` | `Module` | conversion of values, names in SQL, bytes |
| `TsbPgResult.tsbnb` | `Class` | result of a statement (internal) |
| `TsbPgParams.tsbnb` | `Class` | parameters of a statement (internal) |
| `TsbPgSocket.tsbnb` | `Class … Inherits SSLSocket` | the TCP connection, with TLS if desired (internal) |

Do **not** copy: `Connector/Test/`, `Connector/ConnectorTest.tsbnbproj`, `Connector/build/`.
Otherwise the program has two `App` classes.

**No** further file is needed next to the finished program: no `.so`/`.dll`/`.dylib`, no libpq. The
connector is compiled permanently into the program when building. It works in console, desktop, web
and library projects.

The internal classes begin with `TsbPg`; the database is called `PostgreSQLDatabase`. If the program
already has a class with one of these names, one of them must be renamed.

### Updating

A new version of the connector replaces all ten files together. Do not mix individual files of
different versions.

## 2. Switching from `PostgreSQLDatabase`

From tsbNeoBasic 27.0.0 on there is no built-in `PostgreSQLDatabase` any more. With the connector's
files in the project, code for `PostgreSQLDatabase` compiles unchanged. If you used 1.0.x: replace
`TsbPostgreSQLDatabase` with `PostgreSQLDatabase`.
- Code with `Database`, `RowSet`, `RecordSet`, `DatabaseRow`, `DatabaseColumn`,
  `SQLitePreparedStatement`, `PostgreSQLPreparedStatement` and `PostgreSQLLargeObject` remains
  unchanged. The connector's classes inherit from them.
- A subclass of `PostgreSQLDatabase` (e.g. for `ReceivedNotification`) remains unchanged; it now
  inherits from the connector's class.
- `For Each row As DatabaseRow In rs` works directly from tsbNeoBasic 27.0.0 on (with 0.43.0 see
  below).
- TLS via `SSLMode`, see [sicherheit.en.md](sicherheit.en.md).

### `For Each` over a result

From tsbNeoBasic 27.0.0 on, `For Each row As DatabaseRow In rs` works directly. With 0.43.0 the
framework read its own internal rows; there use one of these forms (they keep working):

```basic
' 1. with the cursor
While Not rs.AfterLastRow
  System.DebugLog rs.Column("name").StringValue
  rs.MoveToNextRow
Wend

' 2. via the connector's rows
For Each row As DatabaseRow In TsbPgRowSet(rs).Rows
  System.DebugLog row.Column("name").StringValue
Next
```

### What else may change

- A `MemoryBlock` as parameter is now correctly stored as bytes. The built-in class stores the text
  „MemoryBlock“ (B6). If you already have such data, you must write it again.
- `AddRow`, `SaveRow`, `TableSchema`, `FieldSchema` now work. Code that had its own workarounds
  because of the bugs of the built-in class can keep them or remove them.
- `timestamp`, `timestamptz` and `money` look slightly different as text, see
  [werte.en.md](werte.en.md#date-and-time).

## 3. Configuring the connection

| Property | Meaning | If not specified |
|---|---|---|
| `Host` | host name or IP address of the server | `localhost` |
| `Port` | TCP port | 5432 |
| `DatabaseName` | database | same as the user |
| `UserName` | role used to log in | – (required) |
| `Password` | password (only if the server requires one) | empty |
| `AppName` | appears on the server as `application_name`, e.g. in `pg_stat_activity` | empty |
| `Timeout` | seconds for connecting and logging in | 30 |
| `SSLMode` | `SSLDisable`, `SSLAllow`: without TLS; `SSLPrefer`: TLS if offered; `SSLRequire`: TLS; `SSLVerifyCA`/`SSLVerifyFull`: TLS with certificate and host name check (see [sicherheit.en.md](sicherheit.en.md)) | `SSLDisable` |

With `SSLAuthority` (PEM file) the program sets the root certificates the server certificate is checked
against; without it those of the system apply. There are no client certificates (`SSLKey`,
`SSLCertificate`): if set, `Connect` fails with TLS. `SSLAuthorityDirectory`, `SSLCipher` and
`MultiThreaded` exist only so that existing code compiles; they have no effect.

At login the connector also sets `client_encoding = UTF8` and `DateStyle = ISO, MDY`. Do not change
either in the session (see [werte.en.md](werte.en.md)).

`Connect` returns `True` or `False`. With `False` the reason is in `ErrorMessage` and, if the server
refused, the code is in `SQLState` (e.g. `28P01` wrong password, `3D000` unknown database).
`Connect` on an open connection closes it first.

`Close` logs the session off from the server. The destructor calls `Close`; still, close explicitly
when the connection is no longer needed.

## 4. Preparing the server

**Requirement:** PostgreSQL 15 or newer, and the database in the `UTF8` encoding. Older versions and
other encodings are not supported (with versions before 15 it may work, but it is not checked). New
database:

```sql
CREATE DATABASE meine_db ENCODING 'UTF8' TEMPLATE template0 OWNER mein_benutzer;
```

The server must accept TCP connections (`listen_addresses` in `postgresql.conf`) and have a
matching line in `pg_hba.conf`: with TLS `hostssl`, without TLS `host`. Recommended:

```
# pg_hba.conf
host    firma   app   192.168.10.0/24   scram-sha-256
```

```sql
-- postgresql.conf: password_encryption = 'scram-sha-256' (default since PostgreSQL 14)
CREATE ROLE app LOGIN PASSWORD '…';
GRANT CONNECT ON DATABASE firma TO app;
```

- Use `scram-sha-256`. `md5` works but is outdated. `password` sends the password over the network
  in cleartext – do not use it.
- `trust` only for machines you trust completely.
- Kerberos (`gss`), `sspi` and `cert` do not work; `Connect` reports this clearly.
- `ldap`, `radius` and `pam` work because they require a cleartext password from the client. The
  password then travels over the network unencrypted, however – do not use without TLS.

## 5. Platforms

The connector is compiled together with the program for its target; there is nothing of its own to
build. It only uses `SSLSocket`, `Crypto`, `MemoryBlock` and `RegEx`, which exist on all targets.

| Target | compiled | test run |
|---|---|---|
| `linux-x64` | yes | yes: all checks passed |
| `windows-x64` | yes | under Wine: all checks passed; real Windows not yet |
| `linux-arm64`, `linux-armhf` | yes | no (no ARM device) |
| `macos-x64`, `macos-arm64` | yes | no (no Mac) |
| Android, iOS, ESP32 | not checked | no |

```sh
tsbneobasic build --release --target windows-x64 MeinProgramm.tsbnbproj
```

Under Windows, command-line arguments with umlauts arrive wrongly with tsbNeoBasic 0.43.0 (B8).
Therefore do not pass a password with an umlaut via the command line.

## 6. Program type

- **Console:** nothing special.
- **Desktop:** every statement waits until the server has replied. During this time the user
  interface does not respond (as with the built-in class). Run long queries in a `Thread`, with its
  own connection for that thread.
- **Library:** nothing special.
- **Web:** every session needs its own connection or access that happens one after another. A
  connection must never be used by two threads at the same time.
