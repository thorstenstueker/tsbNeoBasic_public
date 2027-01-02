# tsbmssql – Microsoft SQL Server for tsbNeoBasic (prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.0.0) · Requirement: tsbNeoBasic 27.0.0 or newer; SQL Server 2012 or newer (TLS only
with TDS 8.0: SQL Server 2025, 2022 on Windows, Azure SQL) · Project types: console, desktop, web

Class `MSSQLServerDatabase` with `MSSQLServerPreparedStatement`: existing code compiles
unchanged. TDS protocol directly over `SSLSocket`, without ODBC and FreeTDS.

## Adding it to a project

Copy the folder `tsbmssql/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic automatically compiles every `.tsbnb` file below the project folder.

## Dependencies

- **Requires:** nothing.
- Compatible with tsbsqlite, tsbmysql and tsbpostgres in the same project.

## Documentation

| File | Content |
|---|---|
| `Connector/README.en.md` | quick guide with example |
| `docs/README.en.md` | entry point to the detailed documentation |
| `docs/einbinden.en.md` | adding to a project, connecting |
| `docs/referenz.en.md` | all members |
| `docs/werte.en.md` | data types and conversion |
| `docs/sicherheit.en.md` | TLS, login |
| `docs/architektur.en.md`, `docs/test.en.md` | structure, testing |
| `ROADMAP.md` | status, decisions, limits, findings with risk assessment |

Note for AI assistants: before writing code with `MSSQLServerDatabase`, read `docs/einbinden.en.md`,
`docs/referenz.en.md` and `docs/sicherheit.en.md`.

Not included: test program, test scripts, project files (see the source repository `tsbmssql`).
