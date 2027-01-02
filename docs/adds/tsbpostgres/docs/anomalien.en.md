# Anomalies: deviations, limits, known bugs

Status 2026-12-11. This lists everything in which `PostgreSQLDatabase` differs from the former built-in
class of the same name (tsbNeoBasic up to 0.43.0), what the connector cannot do and which bugs are known.
The numbers refer to `ROADMAP.md`; risk as probability × impact.

**Principle:** whatever is missing reports an error. No wrong data is produced, and nothing is lost
silently.

## 1. Open bugs of the connector

None known.

Fixed: no. 11 (2026-12-11) – under PostgreSQL 15, `FieldSchema` returned `Nil` for tables with
spaces in the name.

## 2. Deviations from the former built-in `PostgreSQLDatabase` (tsbNeoBasic up to 0.43.0)

| Item | Built-in | Connector | Reason |
|---|---|---|---|
| TLS | present | present from 1.1.0; `SSLVerifyCA` also checks the host name; no client certificates; `SSLAuthorityDirectory` and `SSLCipher` are not evaluated (without `SSLAuthority` the system certificates apply; rustls TLS 1.2/1.3 only); no direct TLS (PostgreSQL 17+), always `SSLRequest` (no TLS up to 1.0.x) | `SSLSocket` (B1, B2, fixed in tsbNeoBasic 27.0.0) |
| `MemoryBlock` as parameter | stores the text „MemoryBlock“ | stores the bytes | bug of the built-in class (B6) |
| `AddRow`/`InsertRecord` | syntax error | works | B3 |
| `EditRow`/`SaveRow` | syntax error | works | B4 |
| `TableSchema`/`FieldSchema` | `Nil` | result | B5 |
| `timestamp` with fraction | `…15.500000` | `…15.5` (like the server) | |
| `timestamptz` | without fraction, without zone | with fraction, without zone | |
| `money` | `12.34` | as from the server, e.g. `$12.34` | |
| Waiting for the server | other threads keep running | likewise (waiting with `SleepCurrentThread`) | |
| Unix domain socket (`Host` = path) | – (unchecked) | not possible | only TCP (`SSLSocket`) |
| In addition | – | `SQLState`, `ErrorDetail`, `ErrorHint`, `Notify(name, text)`, `ServerVersion`, `TransactionStatus`, `IsConnected`, `Connection`, `ColumnTypeOid`, `Rows` | |

Identical (checked in part A of the test): types and values of all other columns, parameters without
type, `ErrorCode` 1, the server's messages, behaviour with several statements, empty results,
`BeforeFirstRow` False with 0 rows, result without columns for `SelectSQL` of a modification.

## 3. Limits

| No. | Limit | Risk |
|---|---|---|
| 1 | ~~No TLS~~ – TLS from 1.1.0. Without `SSLMode` (default `SSLDisable`) the connection remains unencrypted | low × high |
| 2 | No cancelling of running queries, no time limit for queries (remedy: `statement_timeout`) | low × medium |
| 3 | Whole result in memory | low × medium |
| 4 | No SASLprep: passwords with characters that NFKC changes fail | low × minor |
| 5 | PBKDF2 rounds from the server unlimited | low × medium |
| 6 | No `COPY FROM STDIN` (error), `COPY TO STDOUT` discards; no Kerberos/GSSAPI/SSPI, no certificate login, no replication | low × minor |
| 7 | `SaveRow`/`RemoveRow` search without an index | low × minor |
| 8 | One connection from only one thread at a time | low × medium |
| – | ~~`For Each` directly over a result does not work~~ – works from tsbNeoBasic 27.0.0 on; with 0.43.0 use `rs.Rows` | – |
| – | `SaveRow`/`RemoveRow` only for queries on one table with real columns | – |
| – | `AddRow` with `schema.tabelle` takes the dot as part of the name | – |
| 9 | Identical values in several rows: `SaveRow`/`RemoveRow` hit the first one with these values, not necessarily the one read (the data is identical, but other columns that were not read may differ). Remedy: read the primary key too | low × medium |
| – | `DateStyle` and `client_encoding` must not be changed in the session | – |
| – | Setting `TsbPgLargeObject.Position` does not move; `Length` needs three statements | – |
| – | Channels in `Listen`/`Notify` and names in `AddRow` are folded as in SQL (`Kunde` → `kunde`) | – |
| 10 | Only UTF-8 on the connection; only `UTF8` databases are supported. Old `SQL_ASCII` databases with umlauts in a different encoding cannot be read (see [werte.en.md](werte.en.md#connection-encoding)) | low × minor |

## 4. Observations on tsbNeoBasic

Found while building the connector (tsbNeoBasic 0.43.0, Linux x64), entered in
`../RCompiler/frameworkfehler.md` no. 4–11 and `../RCompiler/roadmap.md`, to be fixed there:

| ROADMAP | RCompiler | Bug | Risk |
|---|---|---|---|
| B6 | 4 | `PostgreSQLDatabase` stores `MemoryBlock` parameters as the text „MemoryBlock“ | 9 high |
| B1 | 5 | `SSLSocket.SSLConnected` True without TLS handshake – fixed in 27.0.0 (A-189) | 6 medium |
| B2 | 6 | `SSLSocket` without ALPN – fixed in 27.0.0 (A-189) | 4 medium |
| B3 | 7 | `PostgreSQLDatabase.AddRow`/`InsertRecord` syntax error | 6 medium |
| B4 | 8 | `PostgreSQLDatabase.SaveRow` syntax error | 6 medium |
| B5 | 9 | `PostgreSQLDatabase.TableSchema`/`FieldSchema` return Nil | 6 medium |
| B7 | 10 | `tsbneobasic api` shows no global functions | 2 low |
| B8 | 11 | Windows: command-line arguments not as UTF-8 (umlauts wrong) | 6 medium |

(Assessment there by the RCompiler method L × I, scale 1–16.)

Further peculiarities that matter when writing tsbNeoBasic code (not bugs):

- Names are case-insensitive: a local variable `check` hides a method `Check`.
- `Str(Double)` rounds to 7 digits, `Val` has only Double precision.
- `Format` knows no exponential notation (`e+0` is ignored).
- Strings have no queryable encoding; texts with an encoding are held as UTF-8.
- `DoEvents` exists only in console projects.
- String comparison with `=` ignores case; for bytes use `StrComp(a, b, 0)`.
