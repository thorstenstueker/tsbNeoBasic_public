# How the connector works

For anyone who wants to review, change or extend the connector. It is based on Microsoft's
protocol description [MS-TDS].

## Layers

```
Program
  │  Database-API: SelectSQL, ExecuteSQL, Prepare, AddRow, SaveRow …
  ▼
MSSQLServerDatabase ──► TsbMsRowSet, MSSQLServerPreparedStatement
  │  Run(sql, values, types): ? → @P1 …, values → TsbMsParams
  ▼
TsbMsConnection        TDS 7.4: packets, PRELOGIN, LOGIN7, SQLBatch, RPC, token stream, values
  │  conversion ← TsbMsSupport (decimal, date, GUID, code pages, UTF-16)
  ▼
TsbMsSocket (SSLSocket) bytes, TLS (TDS 8.0)
```

`TsbMsConnection` raises `DatabaseException` on every error and stores the fields of the
server error in `Err…`. `MSSQLServerDatabase` copies them into `ErrorCode`, `ErrorState` …

## Establishing the connection

1. `Connect(host, port)`, wait until connected (at most `Timeout`).
2. With TLS (TDS 8.0): `Secure = True` with ALPN `tds/8.0`, wait for the handshake. If it fails with
   `SSLPrefer`, `MSSQLServerDatabase` opens a new connection without TLS.
3. **PRELOGIN** (packet 0x12): version, encryption `ENCRYPT_NOT_SUP`, instance, thread, MARS off.
   If the server answers without TLS with `ENCRYPT_ON`/`ENCRYPT_REQ`, abort with a hint.
4. **LOGIN7** (packet 0x10): TDS 7.4, packet size 4096, `ODBC_ON` (ANSI_NULLS, QUOTED_IDENTIFIER …
   like ODBC/JDBC), user, obfuscated password, program, server, database.
5. Response: `LOGINACK` (version), `ENVCHANGE` (database, collation, packet size), `INFO`, `DONE`.
   An `ERROR` (18456, 4060 …) ends the connection.

## Requests

- **Without values: SQLBatch** (packet 0x01): `ALL_HEADERS` with transaction descriptor, then the SQL in
  UTF-16.
- **With values: RPC** (packet 0x03) to `sp_executesql` (procedure number 10): SQL, declaration
  (`@P1 bigint, @P2 nvarchar(4000)`), then the values. Values up to 8000 bytes with length, larger ones as
  PLP (`…(MAX)`, one chunk).
- Messages larger than the packet size are split into packets. With TLS **each packet goes in a
  separate `Write`** (its own TLS record): otherwise SQL Server 2025 drops the connection (finding F3).
- The server's packet size is adopted only if it is smaller than the requested one
  (SQL Server 2025 reports 4266 instead of 4096 with TLS).

**Transactions:** `ENVCHANGE` 8 delivers the descriptor of a started transaction, 9/10/17 its
end. The descriptor is included in `ALL_HEADERS` of every further request.

## Reading responses

All packets of a response (up to "end of message") are collected, then the token stream is
read:

| Token | Handling |
|---|---|
| `COLMETADATA` 0x81 | columns of a result set; the first one with columns becomes the result, later ones are read and discarded |
| `ROW` 0xD1, `NBCROW` 0xD2 | values (NBCROW: with a bit mask of the NULL columns) |
| `DONE`/`DONEPROC`/`DONEINPROC` | row count (`RowsAffected`), end of a result set |
| `ERROR` 0xAA, `INFO` 0xAB | the first error is remembered; messages → `LastServerMessage` |
| `ENVCHANGE` 0xE3 | database, packet size, collation, transaction |
| `RETURNSTATUS`, `RETURNVALUE` | read; output parameters discarded |
| `ORDER`, `COLINFO`, `TABNAME`, `SESSIONSTATE`, `FEATUREEXTACK` | skipped |
| anything else | protocol error, close the connection |

After an `ERROR` the response is read to the end, then the exception is raised: the connection
remains usable. With severity ≥ 20 it is closed.

## Reading values

`ReadTypeInfo` reads the type of every column (fixed types, types with a 1-byte length, with a 2-byte length
and collation, `…(MAX)` as PLP, `text`/`ntext`/`image` with text pointer, `xml`, CLR types,
`sql_variant`). `ReadValue` reads the length or NULL, `FixedValue` converts:

- `decimal`: the magnitude (up to 16 bytes) is split into digits by repeated division by 10.
- `money`: 64-bit number (upper half first) / 10 000, via the text of `Str` (exact).
- Date: days since 0001-01-01 → calendar date (proleptic Gregorian, integer arithmetic);
  `datetime`: days since 1900 + 1/300 s; `datetimeoffset`: UTC + offset.
- UTF-16 → UTF-8 via `DefineEncoding`; a prepended byte order mark ensures that a
  value which itself begins with U+FEFF keeps it.

## Waiting and input

No event loop is needed: `Fill` calls `Socket.Poll`, takes what has been received, and after 0.3 ms
without data yields the processor (`App.SleepCurrentThread(1)`). `TsbMsSocket` accepts the data already in the
`DataAvailable` event (`Received`): if the server drops the connection, the runtime empties the
receive buffer (ROADMAP F1, runtime behaviour). This way its last message still arrives, e.g. that
of a rejected login.

## What is deliberately missing

- Row-by-row reading: the Database API expects `RowCount` and free movement.
- `sp_prepare`/`sp_execute`: `sp_executesql` uses the server's plan cache just as well and needs
  no management of handles across connections.
- Cancelling (ATTENTION): would need a second program event during a running
  statement that the connector itself is blocking.
