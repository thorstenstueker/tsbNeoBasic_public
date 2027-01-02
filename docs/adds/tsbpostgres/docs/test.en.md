# Test

## Invocation

```sh
tests/run-tests.sh          # result: "OK" and exit code 0, otherwise "FAILED: n" and 1
tests/run-tests.sh -v       # shows every line of part A and every check of part B
KEEP=1 tests/run-tests.sh   # leaves the test server running afterwards (prints the command to stop it)
WINE=1 tests/run-tests.sh   # builds for windows-x64 and runs the test under Wine
```

Requirements: PostgreSQL server programs (`initdb`, `pg_ctl`, `psql`), `openssl`, `tsbneobasic`,
for `WINE=1` also `wine`. To test against another PostgreSQL version: put its programs first in the
`PATH`, e.g. `PATH=/opt/pg15/bin:$PATH tests/run-tests.sh`. Environment:

| Variable | Meaning | Default |
|---|---|---|
| `TSBNEOBASIC` | path of the compiler | `tsbneobasic` in PATH, otherwise `~/Schreibtisch/tsbNeoBasic-linux-x64/tsbneobasic` |
| `PGTEST_PORT` | port of the test server | 55433 |
| `KEEP` | 1 = do not stop the server | 0 |
| `WINE` | 1 = Windows build under Wine (SCRAM password then ASCII only, because of B8) | 0 |

## The test server

The script creates a separate server in a new temporary folder. An installed server is not touched.

- `initdb` with administrator `pgadmin`, UTF-8, `C.UTF-8`.
- Only `127.0.0.1`, own port, Unix socket in the temporary folder.
- TLS enabled (self-generated certificate) so that a `hostssl` role can be checked.
- Roles and `pg_hba.conf`:

| Role | Login | Purpose |
|---|---|---|
| `scram_user` | `scram-sha-256`, password with `ä` and `€` | owner of the database `testdb`, almost all checks |
| `md5_user` | `md5` | md5 login |
| `pw_user` | `password` | cleartext login |
| `trust_user` | `trust` | login without password |
| `tls_user` | only `hostssl` | must be rejected without TLS |

At the end the script stops the server and deletes the folder, also after an error.

## The test program

`Connector/ConnectorTest.tsbnbproj` (console) includes all `.tsbnb` under `Connector/`, that is the
connector and `Connector/Test/`:

- `Test/App.tsbnb` – the test
- `Test/NotificationCatcher.tsbnb` – subclass of `PostgreSQLDatabase`, collects notifications

Invocation without the script: `ConnectorTest <host> <port> <datenbank> <scram-pw> <md5-pw> <klartext-pw> [-v]`.

### Part A: fixed sequence against expected values

The sequence (`Scenario`) runs with `PostgreSQLDatabase`; every line must be equal to the expected
values in `Connector/Test/Expected.tsbnb`. The expected values were recorded from 1.0.0 on
2026-12-11 (`tests/run-tests.sh record`); until then the same sequence also ran with the built-in
class of tsbNeoBasic 0.43.0, identical line by line. Included: 31 types in one query (value,
`VarType`, `StringValue`, `Int64Value`, `DoubleValue`, `BooleanValue`, `IsNull`), parameters of all
kinds, inserting and reading, cursor movements, comparisons in `WHERE` (also exact `Double`), error
messages, classic errors, transactions including a failed transaction, prepared statements,
`RETURNING`, empty results, unknown column.

Not in part A, because the former built-in class was faulty there: `MemoryBlock` parameters,
`AddRow`, `SaveRow`, `TableSchema`, `FieldSchema` (B3–B6). These are in part B with expected
values. Also not: `timestamp` with fraction, `timestamptz`, `money` (different representation, see
[werte.en.md](werte.en.md)).

### Part B: checks with expected values

| Area | Method | Contents |
|---|---|---|
| Login | `TestLogins` | SCRAM, md5, cleartext, trust; wrong password (`28P01`), missing password, `hostssl` role, `SSLRequire` rejected, `SSLPrefer`, unknown database (`3D000`), closed port with time limit, statement without connection; `application_name`, `client_encoding` |
| Values | `TestValues` | `Double` exact there and back (6 values down to 5e-324), NaN/−Infinity, `int8` limits, Unicode with emoji, all 256 byte values as `bytea` (hex and escape), `MemoryBlock` parameters, bytes without UTF-8, `timestamptz` in the session time zone (winter and summer), `DateTime` parameters, `DateTimeValue`, Boolean parameters, 1000 parameters, `NOTICE` |
| Rows in code | `TestRowsInCode` | `AddRow` with folded and quoted names, `DEFAULT VALUES`, `InsertRecord` with error |
| Changing rows | `TestEditRows` | `SaveRow` with `json`, `bytea`, `float8`, `timestamptz` and duplicate rows; `RemoveRow`; join rejected; `schema.tabelle alias`; changed row → error on `SaveRow`, `Update`, `RemoveRow`, row remains |
| Schema | `TestSchema` | `TableSchema` with quoted name, `FieldSchema` for 15 types (type, primary key, NOT NULL, length), exact name, `schema.tabelle` (also quoted), upper case, unknown table, invalid names (spaces, three parts, open/empty quotation marks) without error, within a transaction |
| Prepared statements | `TestPrepared` | `BindType` Blob/Text, new preparation on type change, old one closed (`pg_prepared_statements`), anew after `Connect`, syntax error (`42601`), classic, release closes on the server |
| Errors | `TestErrors` | SQLSTATE and detail for UNIQUE, CHECK, unknown column; cleared after success; `TransactionStatus` I/T/E; `COMMIT` after an error; `CommandTag`; `ErrPosition`; changed `ServerParameters` |
| Notifications | `TestNotifications` | two connections, folded and quoted channels, payload with umlaut, process number, notification during a statement, `StopListening` |
| Large objects | `TestLargeObjects` | create, write, `Tell`, `Length`, `Seek` from the start and from the end, read, open read-only, delete, open a deleted one (`42704`) |
| COPY | `TestCopy` | `FROM STDIN` rejected (both protocols), `TO STDOUT` discarded, connection usable afterwards |
| Volume | `TestBigResult` | 200 000 rows (last row checked), 1000 small queries (time), parameter and value with 1 MB |
| Connection loss | `TestConnectionLoss` | session terminated with `pg_terminate_backend`: exception, `IsConnected` False, following statement „not connected“, reconnect; loss in `CheckForNotifications` without exception |

## Test evidence

| Date | tsbNeoBasic | PostgreSQL | System | Part A | Part B |
|---|---|---|---|---|---|
| 2026-12-11 | 0.43.0 | 18.3 | Linux x64 (Fedora), test and release build | 60 lines, 0 differences | 120 checks, 0 errors |
| 2026-12-11 | 0.43.0 | 18.3 | Windows x64 under Wine, test build | 60 lines, 0 differences | 120 checks, 0 errors |
| 2026-12-11 | 0.43.0 | 15.20 (built from source) | Linux x64 (Fedora) | 60 lines, 0 differences | 120 checks, 0 errors (first run: 110 of 111, bug no. 11, fixed) |

Compiled (release build, not run): `linux-arm64`, `linux-armhf`, `macos-x64`, `macos-arm64`.

In addition: the connector compiles without errors and warnings in a console, desktop, web and
library project, and all code examples of the documentation compile (`tsbneobasic check`).

Not run: real Windows, macOS, ARM; **PostgreSQL 16 and 17**; server over a real network; load with
many simultaneous connections; fuzz test of a malicious remote end.

## Adding tests

- New check in part B: in the matching `Test…` method `Check(name, bedingung, detail)` or
  `CheckEq(name, ist, soll)`.
- Part A stays as it was checked against the built-in class. If an output changes intentionally,
  record the expected values anew with `tests/run-tests.sh record` and justify the change in the
  commit; new checks belong in part B.
- Every table is created in the method and deleted at the end.
