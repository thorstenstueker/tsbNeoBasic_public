# How the connector works

For everyone who wants to check, change or extend the connector.

## Layers

```
Program
  │  Database API: SelectSQL, ExecuteSQL, Prepare, AddRow, Listen …
  ▼
PostgreSQLDatabase ──► TsbPgRowSet, TsbPgPreparedStatement, TsbPgLargeObject
  │  Run(sql, values, types, statement, extended)
  │  values → TsbPgParams (TsbPgSupport.AddParam)
  ▼
TsbPgConnection           Protocol 3.0: build and read messages, login (TsbPgScram)
  │  values ← TsbPgSupport.ValueOf
  ▼
TsbPgSocket (SSLSocket)   bytes
```

- `PostgreSQLDatabase` knows the Database API and the error information. It decides which protocol
  a statement uses.
- `TsbPgConnection` knows only the protocol. On every error it raises `DatabaseException` and stores
  the fields of the error in `Err…`.
- `TsbPgSupport` has no state: conversions and names.

## Establishing the connection

1. `SSLSocket.Connect(host, port)`, then wait until `IsConnected` (at most `Timeout`).
2. **StartupMessage**: protocol 3.0 (196608), `user`, `database`, `application_name`,
   `client_encoding=UTF8`, `DateStyle=ISO, MDY`.
3. **Login** (`Authenticate`): messages `R` with code 0 (OK), 3 (cleartext), 5 (MD5 with salt),
   10/11/12 (SASL: mechanisms, continuation, end). Replies as `p` message.
4. Up to `ReadyForQuery` (`Z`): `BackendKeyData` (`K`, process number and key),
   `ParameterStatus` (`S`), `NegotiateProtocolVersion` (`v`, ignored).

Every error here closes the socket and raises an exception; `Connect` turns it into False.

## Two paths for statements

**Simple protocol** (`RunSimple`): one `Query` message (`Q`) with the SQL text. Allows several
statements, no parameters. Used by `ExecuteSQL` without values.

**Extended protocol** (`RunExtended`): in **one** transmission

```
[Close S tsbpg_old …]  Parse (P)  Bind (B)  Describe Portal (D)  Execute (E)  Sync (S)
```

- `Parse` with name ("" = unnamed statement) and the type OIDs of the parameters. Omitted if a
  named statement has already been prepared.
- `Bind` with the values: format 0 (text) or 1 (binary, only `bytea`); results always in text
  format.
- `Describe` returns the columns (`RowDescription`) or `NoData`.
- `Execute` without a row limit, then `Sync`.

One round trip per statement. On an error the server skips everything up to `Sync`; the connector
reads up to `ReadyForQuery`, then raises the exception. The connection is immediately usable again
afterwards.

`SelectSQL`, `ExecuteSQL` with values, prepared statements, `AddRow`, `SaveRow`, large objects and
all internal queries use the extended protocol.

## Reading replies (`ReadResults`)

| Message | Handling |
|---|---|
| `T` RowDescription | new result: names and type OIDs of the columns |
| `D` DataRow | convert values via `ValueOf(text, oid)` and append |
| `C` CommandComplete | command tag (e.g. `UPDATE 3`); this result becomes the result |
| `1` `2` `3` `n` `I` `s` `t` | acknowledged, without content |
| `E` ErrorResponse | remember the fields (only the first error), continue reading up to `Z` |
| `G` CopyInResponse | send `CopyFail` (with the extended protocol also `Sync`) |
| `H` `d` `c` | read COPY output and discard it |
| `W` CopyBoth | close the connection (replication not supported) |
| `Z` ReadyForQuery | remember the transaction status, done |
| anything else | protocol error, close the connection |

With the simple protocol and several statements, the result of the last one with `CommandComplete`
applies.

**Asynchronous messages** are sorted out on every read (`HandleAsync`): `A` (notification → queue
`Note…`), `N` (notice → `LastNotice`), `S` (parameter → `ServerParameters`).

## Waiting for the server

There is no event loop: the connector polls the socket itself (`Fill`).

```
Loop:
  Socket.Poll
  data there?          → append, return
  error/disconnected?  → close connection, exception
  time limit?          → (connection/login only) exception
  waited longer than 0.3 ms? → App.SleepCurrentThread(1)
```

Short replies thus arrive without a pause (one statement approx. 60 µs on the same machine); with
long queries the connector yields the processor. `App.SleepCurrentThread` exists in console,
desktop and library; `DoEvents` would be missing in desktop projects. In a `Thread`, the waiting
lets other threads run.

## Input buffer

Received data is held in a string `mBuf` with read pointer `mPos`. A message is read when its header
(type + length, 5 bytes) and its whole content are there; the content is cut out as a `MemoryBlock`
(big endian). If more than half of the buffer has been read, it is shortened at the next receive.
This keeps the effort linear even with 200 000 rows.

## Values

See [werte.en.md](werte.en.md). Implementation in `TsbPgSupport`:

- `ValueOf(text, oid)`: Boolean/Int64/Double/bytes/text according to type OID.
- `AddParam(params, wert, typ)`: text, format and OID of a parameter.
- `DoubleText(d)`: format with so many decimal places that 17 significant digits result (`Str`
  rounds to 7, `Format` cannot do exponential notation).
- `ParseInt64(text)`: digits one by one, built up negatively so that −2^63 fits too.
- `DecodeBytea`: hex format (`\x…`) and escape format.

## Prepared statements

`TsbPgPreparedStatement` remembers the name (`tsbpg_N`), the connection number (`Generation`) and
the „signature“ (the type OIDs of the parameters, e.g. `0,17`).

- First execution: `Parse` with a new name.
- Further executions: only `Bind/Describe/Execute/Sync`.
- Different signature (e.g. now `bytea` instead of text) or new connection: mark the old statement
  for closing, prepare anew.
- If the statement fails after a successful `Parse` (`ParseComplete` arrived), it still counts as
  prepared (`LastParsed`).
- Destructor: mark the name for closing. The `Close` messages go along with the next statement of
  the connection (no round trip of their own, no input/output in the destructor).

## Changing rows

`SaveRow` and `RemoveRow` need the table and the row.

1. **Table:** from the query's SQL with a regular expression:
   `SELECT … FROM [schema.]tabelle [[AS] alias] [WHERE|ORDER|LIMIT|OFFSET …]`. If it does not match
   (join, subquery, `GROUP BY` …), error.
2. **Row:** via its physical address. A subquery looks for the first row with the values read:

   ```sql
   SELECT tableoid AS o, ctid AS c FROM tabelle
    WHERE "a" IS NOT DISTINCT FROM $3 AND "b" IS NOT DISTINCT FROM $4 … LIMIT 1
   ```

   `IS NOT DISTINCT FROM` also compares NULL correctly. Types without `=` (`json`, `xml`, geometric
   types) are compared as text.
3. **Change:**

   ```sql
   UPDATE tabelle AS tsbpg_t SET "b" = $1 FROM (…) AS tsbpg_row
    WHERE tsbpg_t.tableoid = tsbpg_row.o AND tsbpg_t.ctid = tsbpg_row.c
   ```

   or `DELETE FROM tabelle AS tsbpg_t USING (…) …`. `tableoid` makes the address unique for
   partitioned tables too.
4. **Check:** the command tag must report one row (`UPDATE 1`). With `UPDATE 0` the row has changed
   since it was read: error, nothing changed.

Only changed columns are written (compared with the value read, texts byte-exact). The comparison
in step 2 uses the values read, which are sent back exactly (Double exact, `bytea` binary,
`timestamptz` in the session's time zone).

## Schema

`TableSchema` and `FieldSchema` read the system tables (`pg_class`, `pg_attribute`, `pg_type`,
`pg_index`). `FieldSchema` first looks for the exact name of the table, otherwise for the name as in
SQL via `to_regclass` (also `schema.tabelle`). `to_regclass` is given only names that
`TsbPgSupport.IsRelationName` recognises as valid; NULL for all others. Reason: before
PostgreSQL 16, `to_regclass` reports an error for invalid names, and the planner evaluates the
function even when the exact name already matches. An error would also abort an open transaction
of the program (ROADMAP item 11).

## Notifications

PostgreSQL sends `NotificationResponse` at any time, also between statements. During a statement
they go into the queue. `CheckForNotifications` reads without waiting what is in the socket, takes
only complete asynchronous messages from the buffer and then raises the event for every
notification.

## Large objects

Instead of libpq's fastpath interface, the connector uses the server's SQL functions (`lo_creat`,
`lo_open`, `loread`, `lowrite`, `lo_lseek64`, `lo_tell64`, `lo_close`, `lo_unlink`). Every call is
a statement via the extended protocol; data is sent as `bytea` in binary.

## What is deliberately missing

- Binary format for results: the text format can be read the same way for all types and corresponds
  to what the built-in class returns. The speed gain would be small.
- Row-by-row reading (server-side cursor): the Database API expects `RowCount` and free movement.
  For very large sets, work in SQL with `LIMIT/OFFSET` or `DECLARE CURSOR`/`FETCH`.
- Cancelling (`CancelRequest`): would need a second connection during a running statement, which
  the connector itself blocks. `ProcessID` and `SecretKey` are already stored for this.
