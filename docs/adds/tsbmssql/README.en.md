# tsbMSSQL

Microsoft SQL Server driver for tsbNeoBasic (from 27.0.0, which no longer has its own): the class
`MSSQLServerDatabase` as BASIC files to add to a project. Code written for
`MSSQLServerDatabase` compiles unchanged. Pure tsbNeoBasic source code (TDS 7.4 over
`SSLSocket`, TLS via TDS 8.0), without ODBC, FreeTDS or a shared library.

| Folder/file | Content |
|---|---|
| `Connector/` | the files for the program project, instructions in `Connector/README.en.md` |
| `Connector/ConnectorTest.tsbnbproj`, `Connector/Test/` | test program (does not belong in the program project) |
| `tests/run-tests.sh` | starts two test servers in containers and runs the test |
| `docs/` | **Documentation**: start at `docs/README.en.md` |
| `tools/package.sh` | builds the release packages (zip, tar.gz, SHA256SUMS) in `dist/` |
| `ROADMAP.md` | status, decisions, limits and findings with risk assessment |

Version 27.0.0 (since 2026-12-30, previously 1.0.0; 2026-12-12). Packages: `tools/package.sh 27.0.0` → `dist/`.

Requirement: tsbNeoBasic 27.0.0, SQL Server 2012 or newer (tested: 2022 and 2025). **Encrypted only with TDS 8.0**
(SQL Server 2025, SQL Server 2022 on Windows, Azure SQL); older servers only unencrypted,
see `docs/sicherheit.en.md`.

Status: 2026-12-12, tested with tsbNeoBasic 27.0.0 against SQL Server 2022 (16.0.4325, without TLS) and
SQL Server 2025 (17.0, with TLS) on Linux x64 and Windows x64 under Wine: 158 checks
passed.
