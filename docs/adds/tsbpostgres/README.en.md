# tsbPostgres

PostgreSQL driver for tsbNeoBasic (from 27.0.0 on, which no longer has one of its own): the class
`PostgreSQLDatabase`, as BASIC files to add to a project – code for `PostgreSQLDatabase`
compiles unchanged. Pure tsbNeoBasic source code (protocol 3.0 over `SSLSocket`, with TLS),
without libpq. Up to 1.0.x the class was called `TsbPostgreSQLDatabase`.

| Folder/file | Contents |
|---|---|
| `Connector/` | the files for the program project, instructions in `Connector/README.en.md` |
| `Connector/ConnectorTest.tsbnbproj`, `Connector/Test/` | test program (does not belong in the program project) |
| `tests/run-tests.sh` | sets up a separate test server and runs the test |
| `docs/` | **Documentation**: start at `docs/README.en.md` |
| `tools/package.sh` | builds the release packages (zip, tar.gz, SHA256SUMS) in `dist/` |
| `ROADMAP.md` | status, decisions, limits and findings with risk assessment |

Version 27.0.0 (since 2026-12-30, previously 1.0.0; 2026-12-11). Packages: `tools/package.sh 27.0.0` → `dist/`.

Requirement: PostgreSQL 15 or newer, databases in the `UTF8` encoding.

Status: 2026-12-11, checked with tsbNeoBasic 0.43.0 against PostgreSQL 15.20 and 18.3 (Linux x64,
Windows x64 under Wine).

The connector needs no further file: no shared library, no libpq. It is compiled permanently into
the program when building.
