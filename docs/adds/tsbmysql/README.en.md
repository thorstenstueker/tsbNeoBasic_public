# tsbMySQL – MySQL and MariaDB in tsbNeoBasic programs

Version 27.0.1 (2027-01-01, previously 27.0.0)

Requirements:

- tsbNeoBasic 27.0.0 or newer
- MySQL 8.0 or newer, or MariaDB 10.6 or newer

Tested with MariaDB 12.3.4 and MySQL 8.4.13 on Linux x64.

The files here are pure tsbNeoBasic source code. They provide the classes
`MySQLCommunityServer` and `MySQLPreparedStatement`, which tsbNeoBasic no longer has built in since
27.0.0. Code written for the built-in classes compiles unchanged
with them. There is no additional file next to the program: no DLL/`.so` and no libmysqlclient.
Everything is compiled into the program.

## Adding it to a project

Put the eight `.tsbnb` files into the project. They can also be together in a
subfolder. There are two ways:

- copy the files from this folder, or
- unpack `tsbMySQL-27.0.1.zip` in the project folder. This produces the subfolder `tsbMySQL/`.

| File | Content |
|---|---|
| `MySQLCommunityServer.tsbnb` | the database class (`Inherits Database`) |
| `MySQLPreparedStatement.tsbnb` | prepared statement, constants `MYSQL_TYPE_…` |
| `TsbMyRowSet.tsbnb` | result of a query (`Inherits RecordSet`) |
| `TsbMyConnection.tsbnb` | the protocol: connection, TLS, login |
| `TsbMySupport.tsbnb` | value conversion, helper functions |
| `TsbMyResult.tsbnb`, `TsbMyParams.tsbnb`, `TsbMySocket.tsbnb` | helper classes |

All eight files must always be in the project. The connector works in console,
desktop, web and library projects. It can be in the same project as tsbPostgres and tsbDBsqlite,
because the names do not overlap.

## Connecting and querying

```basic
Dim db As New MySQLCommunityServer
db.Host = "server"            ' "" = localhost
db.Port = 3306                ' 0 = 3306
db.DatabaseName = "firma"
db.UserName = "app"
db.Password = passwort
db.SSLMode = MySQLCommunityServer.SSLRequire   ' encrypted; or db.SSLEnabled = True
If Not db.Connect Then
  MsgBox db.ErrorMessage
  Return
End If

' Always pass values as ?, never insert them into the SQL text
db.ExecuteSQL("INSERT INTO kunde (name, ort) VALUES (?, ?)", name, ort)
Dim neueId As Int64 = db.LastInsertedID

Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE ort = ?", "Barntrup")
For Each row As DatabaseRow In rs
  System.DebugLog row.Column("name").StringValue
Next
db.Close
```

Errors arrive as `DatabaseException`. With `SQLSelect`/`SQLExecute` they are instead in
`db.Error`, `db.ErrorCode` and `db.ErrorMessage`:

```basic
Try
  db.ExecuteSQL("INSERT INTO kunde (id, name) VALUES (?, ?)", 1, "Meier")
Catch e As DatabaseException
  If e.ErrorNumber = 1062 Then MsgBox "Gibt es schon"   ' db.SQLState = "23000"
End Try
```

`ErrorCode` is the MySQL error number:

| Number | Meaning |
|---|---|
| 1045 | login rejected |
| 1062 | duplicate key |
| 1064 | syntax error |
| 1146 | table missing |
| 2003 | no connection |
| 2006 | not connected |
| 2013 | connection lost |
| 2026 | TLS error |

## Further features

**Transactions:**

```basic
db.BeginTransaction
db.ExecuteSQL("UPDATE konto SET stand = stand - ? WHERE id = ?", betrag, von)
db.ExecuteSQL("UPDATE konto SET stand = stand + ? WHERE id = ?", betrag, nach)
db.CommitTransaction        ' on error: db.RollbackTransaction
```

**Prepared statement**, for many identical commands. Index 0 is the first `?`:

```basic
Dim ps As MySQLPreparedStatement = MySQLPreparedStatement(db.Prepare("INSERT INTO log (zeit, text) VALUES (?, ?)"))
For Each t As String In texte
  ps.Bind(0, DateTime.Now)
  ps.Bind(1, t)
  ps.ExecuteSQL
Next
```

**Changing rows through the result:**

```basic
Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE id = ?", 7)
rs.EditRow
rs.Column("name").StringValue = "Neu"
rs.SaveRow      ' error if the row has been changed or deleted in the meantime
```

**New row without SQL:**

```basic
Dim row As New DatabaseRow
row.Column("name") = "Müller"
db.AddRow("kunde", row)
```

There are also:

- reading the structure of the database: `db.TableSchema` and `db.FieldSchema("kunde")`
- `db.Ping`, `db.IsConnected`, `db.ServerVersion`, `db.AffectedRowCount`

## Values

| MySQL | in tsbNeoBasic |
|---|---|
| integers, `YEAR`, `BIT` | `Int64` |
| `FLOAT`, `DOUBLE` | `Double` |
| `DECIMAL` | text with all digits (`CurrencyValue` reads exactly) |
| `DATE`, `DATETIME`, `TIMESTAMP`, `TIME` | text `YYYY-MM-DD HH:MM:SS[.ffffff]` |
| `CHAR`, `VARCHAR`, `TEXT`, `ENUM`, `SET`, `JSON` | text (UTF-8) |
| `BINARY`, `VARBINARY`, `BLOB` | the bytes (`MemoryBlock`) |
| `NULL` | `Nil` (`IsNull` = True) |

Parameters go to the server with their type:

- `Integer`, `Double`, `Boolean`, `Currency` and `Date`/`DateTime` with their own type
- text as UTF-8
- `MemoryBlock` as bytes
- `Nil` as `NULL`

Anyone who specifies a type with `BindType` uses the constants `MySQLPreparedStatement.MYSQL_TYPE_…`.
The `SQLITE_…` constants must not be used here: they have the same numbers as other
MySQL types. For example, `SQLITE_TEXT` means `NULL` here.

## Security

- **Without `SSLMode` the connection is unencrypted.** This is the default `SSLDisable`, as with
  the former built-in class. On your own machine or in your own network this is all right,
  otherwise set `SSLRequire`.
- **Only `SSLVerifyFull` protects against a false server.** It goes together with
  `db.SSLAuthority = FolderItem` with the CA certificate (PEM) of the server. This setting is necessary on the
  Internet and in foreign networks.
- **Without TLS the connector sends the password using the server's RSA key.** This concerns
  the authentication methods `caching_sha2_password` and `sha256_password`. It fetches the key without verification.
  Whoever controls the line could read the password this way. With TLS this does not occur.
- `LOAD DATA LOCAL INFILE` is rejected: the server cannot request any files from the program's
  computer.

## Limits

- **Authentication methods:**
  - supported: `mysql_native_password`, `caching_sha2_password`, `sha256_password`,
    `mysql_clear_password` (only with TLS)
  - not supported: MariaDB `ed25519`/`parsec`, Kerberos, LDAP and PAM. `Connect` then fails
    with error 2059.
- **Client certificates:** there are none.
- **Without effect:** `SSLCipher`, `SSLAuthorityDirectory`, `CompressionMode` and `MultiThreaded`
  exist only so that old code compiles.
- **Memory:** the whole result of a query is held in memory. Read large tables preferably with
  `LIMIT`.
- **Running queries:** they cannot be cancelled and have no time limit. `Timeout` applies
  only to connection and login, the default is 30 s.
- **Threads:** a connection belongs to one thread. For several threads at the same time, each needs
  its own connection.
- **Multiple statements:** multiple statements with `;` work only without `?` values.
