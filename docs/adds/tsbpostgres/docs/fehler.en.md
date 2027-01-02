# Error handling

## Two styles, as with `Database`

**With exceptions** – `DatabaseException` with `Message` = message and `ErrorNumber` = 1:
`SelectSQL`, `ExecuteSQL`, `AddRow`, `BeginTransaction`, `CommitTransaction`,
`RollbackTransaction`, `Listen`, `StopListening`, `Notify`, `CreateLargeObject`,
`OpenLargeObject`, `DeleteLargeObject`, all methods of `TsbPgLargeObject`, `EditRow`,
`SaveRow`, `RemoveRow` and, for prepared statements, `SelectSQL`/`ExecuteSQL`.

**Classic** – nothing is raised, the result is in `Error`, `ErrorCode`, `ErrorMessage`:
`Connect` (returns False), `SQLSelect` (returns Nil), `SQLExecute`, `InsertRecord`,
`Commit`, `Rollback`, `Edit`, `Update`, `DeleteRecord`, `TableSchema` and `FieldSchema` (return
Nil), `CheckForNotifications`, and for prepared statements `SQLSelect`/`SQLExecute`.

The methods with exceptions also set `Error`, `ErrorCode`, `ErrorMessage`, `SQLState`,
`ErrorDetail` and `ErrorHint`. Every successful statement clears them.

`ErrorCode` and `ErrorNumber` are **always 1** (as with the built-in class). The kind of error is
in `SQLState`.

```basic
Try
  db.ExecuteSQL("INSERT INTO kunde (id, name) VALUES ($1, $2)", id, name)
Catch e As DatabaseException
  Select Case db.SQLState
  Case "23505"
    MsgBox "Diese Nummer gibt es schon. " + db.ErrorDetail
  Case "23502"
    MsgBox "Pflichtfeld fehlt: " + e.Message
  Case Else
    MsgBox "Datenbankfehler " + db.SQLState + ": " + e.Message
  End Select
End Try
```

## SQLSTATE

The code has five characters; the first two give the class. Common codes:

| Code | Meaning |
|---|---|
| `08001` | (connector) TLS required but not offered by the server, or client certificate set |
| `08003` | (connector) not connected |
| `08006` | (connector) connection lost, server does not reply, protocol error, login not possible |
| `0A000` | feature not supported |
| `22001` | text too long for `varchar(n)` |
| `22003` | number out of range |
| `22007`, `22008` | invalid date / date out of range |
| `22012` | division by zero |
| `22P02` | invalid text for the type (e.g. `'abc'` for `int`) |
| `23502` | NOT NULL violated |
| `23503` | foreign key violated |
| `23505` | UNIQUE / PRIMARY KEY violated |
| `23514` | CHECK violated |
| `25P02` | transaction failed, commands ignored until the end |
| `28000` | login not allowed (`pg_hba.conf`) |
| `28P01` | wrong password |
| `3D000` | unknown database |
| `40001` | serialisation failure (with `SERIALIZABLE`: repeat the transaction) |
| `40P01` | deadlock detected (repeat the transaction) |
| `42501` | no permission |
| `42601` | syntax error |
| `42703` | unknown column |
| `42704` | unknown object (e.g. large object) |
| `42P01` | unknown table |
| `53300` | too many connections |
| `57014` | statement cancelled (`statement_timeout`) |
| `57P01` | server is shutting down / session terminated |

Complete list: appendix „PostgreSQL Error Codes“ of the PostgreSQL documentation.

With a syntax error, `db.Connection.ErrPosition` gives the place in the SQL (character, from 1).

## Errors within a transaction

After an error within a transaction, PostgreSQL rejects every further statement („current
transaction is aborted …“, `25P02`) until the `ROLLBACK`. `db.TransactionStatus` is then `E`.

```basic
db.BeginTransaction
Try
  db.ExecuteSQL("UPDATE konto SET stand = stand - $1 WHERE id = $2", betrag, von)
  db.ExecuteSQL("UPDATE konto SET stand = stand + $1 WHERE id = $2", betrag, nach)
  db.CommitTransaction
Catch e As DatabaseException
  If db.IsConnected Then db.RollbackTransaction
  Raise e
End Try
```

For PostgreSQL, `COMMIT` in a failed transaction is a `ROLLBACK` without an error. The code above
avoids this because the error raises an exception beforehand.

## Connection loss

If the connection breaks off (server restarted, network gone, session terminated by the
administrator), then:

1. the next statement raises a `DatabaseException` (e.g. „the server closed the
   connection“ or the server's message „terminating connection due to administrator command“),
2. `db.IsConnected` is False afterwards,
3. all further statements raise „the database is not connected“ (`08003`),
4. `db.Connect` re-establishes the connection. An open transaction is lost; prepared statements are
   automatically prepared anew at the next execution.

`CheckForNotifications` notices the loss without an exception: afterwards `db.Error` is True and
`db.IsConnected` is False.

```basic
Function SicherAbfragen(db As PostgreSQLDatabase, sql As String) As RowSet
  For versuch As Integer = 1 To 2
    Try
      If Not db.IsConnected And Not db.Connect Then Raise New DatabaseException(db.ErrorMessage, 1)
      Return db.SelectSQL(sql)
    Catch e As DatabaseException
      If db.IsConnected Or versuch = 2 Then Raise e
    End Try
  Next
End Function
```

Repeat only **reading** statements this way: for a modifying statement it is unknown after an abort
whether the server still executed it.

## Time limits

- `Timeout` applies to connecting and logging in (default 30 s).
- The connector has no time limit for queries. Set it on the server:
  `db.ExecuteSQL("SET statement_timeout = '30s'")`. The server then aborts statements that take too
  long with `57014` and the connection remains usable.
- If the server stops replying altogether (network hangs without breaking off), a statement waits
  until the operating system gives up the TCP connection.

## Messages of the connector

| Message | Cause |
|---|---|
| `the server does not offer TLS (SSLMode …)` | `SSLMode` Require/VerifyCA/VerifyFull, the server has `ssl = off` |
| `TLS handshake with … failed: … certificate verify failed (…)` | certificate not trusted or host name not in the certificate: set `SSLAuthority`, `Host` as in the certificate |
| `client certificates (SSLCertificate, SSLKey) are not supported …` | `SSLCertificate`/`SSLKey` set |
| `could not connect to server host:port: …` | server not reachable, port closed, unknown name |
| `timeout: could not connect …` / `timeout: the server does not answer` | `Timeout` expired |
| `the server requires a password, but none was given` | `Password` empty |
| `the server requires the login …; this connector supports SCRAM-SHA-256 without channel binding …` | the server requires e.g. only `SCRAM-SHA-256-PLUS` |
| `the server requires a Kerberos/GSSAPI/SSPI login …` | `gss`/`sspi` in `pg_hba.conf` |
| `the SCRAM signature of the server is wrong …` / `… without proving that it knows the password` | the remote end is not the real server (or does not know the password) |
| `the database is not connected` | no `Connect` or connection lost |
| `the server closed the connection` / `the connection to the server was lost: …` | connection broken off |
| `COPY FROM STDIN is not supported by this connector` | `COPY … FROM STDIN` |
| `the row can only be changed for a query on one table` | `SaveRow`/`RemoveRow` on a query with a join, subquery or similar |
| `the row was not found in the table (changed or deleted since it was read)` | `SaveRow`/`RemoveRow`: row changed in the meantime |
| `call EditRow first` / `there is no current row` | order of `SaveRow`/`EditRow` |
| `protocol error: …` | the remote end does not speak a valid PostgreSQL protocol; the connection is closed |
| `too many parameters (at most 65535)` | more than 65535 values |
