# Test

```sh
tests/run-tests.sh          # Linux build
tests/run-tests.sh -v       # show every check
WINE=1 tests/run-tests.sh   # Windows build under Wine
KEEP=1 tests/run-tests.sh   # keep the containers running afterwards
```

Requires: podman (or `ENGINE=docker`), openssl, tsbneobasic 27.0.0
(`TSBNEOBASIC=/pfad/tsbneobasic`), the images `mcr.microsoft.com/mssql/server:2022-latest` and
`:2025-latest`.

The script

1. creates a test CA and a server certificate for `localhost` (not for `127.0.0.1`: this way
   a wrong host name can also be checked),
2. starts SQL Server 2022 (port 14339) and SQL Server 2025 (port 14340), both only on
   127.0.0.1, and sets up TLS on the 2025 one,
3. builds `Connector/ConnectorTest.tsbnbproj`, runs it, removes the containers.

The `sa` password applies only to these containers.

## Part A – same output as the built-in class

The sequence of the test of the former built-in `MSSQLServerDatabase` (RCompiler
`tests/db_server/03_mssql`): table with all common types, `?` parameters, `LastInsertedID`,
date as `Date`, prepared statement, transactions, errors. The output is compared line by line
with the output of the built-in class at that time (`Connector/Test/Expected.tsbnb`):
all 11 lines identical.

## Part B – checks with expected values

Login (wrong password → 18456, no server, instance without port, `host\instanz,port`,
unknown database → 4060, `SSLPrefer` without TDS 8.0), all data types with boundary values (`bigint`
min, `decimal(38,10)`, `money` min, `date` 0001-01-01, `datetime2` 9999-12-31, `datetimeoffset`
with negative offset, `varchar` in Latin1/Cyrillic/UTF-8, `sql_variant`, NULL in every type),
parameters (Int64 limits, Double exact, all 256 byte values, 20,000 characters, 40,000 bytes,
`Date` also in a German session, `Currency`), placeholders in string literals/names/comments, `@P1`,
errors (208, 102, 8134, `RAISERROR`, `PRINT`), transactions, `AddRow`/`InsertRecord`,
`SaveRow`/`RemoveRow` (also a changed row, join), `For Each`, `TableSchema`/`FieldSchema`,
prepared statements, multiple result sets, 100,000 rows, connection dropped by the
server (severity 20).

TLS (against SQL Server 2025): `SSLPrefer` and `SSLRequire` encrypted (confirmed by the server),
large values over TLS, `SSLDisable`, `SSLVerifyFull` without CA (rejected), with CA (connected), with
wrong host name (rejected), wrong password over TLS.

## Result 2026-12-12

| Target | Server | Result |
|---|---|---|
| Linux x64 | 2022 (16.0.4325) + 2025 with TLS | 158 passed |
| Linux x64 | 2025 without TLS (part A + B) | 143 passed |
| Windows x64 under Wine | 2022 + 2025 with TLS | 158 passed |

Repeated on 2026-12-30 with tsbNeoBasic 27.1.1: Linux x64 and Windows x64 under Wine, 2022 and 2025 with TLS, 158
passed each.

Speed (Linux x64, release build, server on the same machine): 200,000 rows in about
0.4 s, 1000 queries with a parameter in about 0.13 s.
