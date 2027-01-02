# tsbpostgres – PostgreSQL for tsbNeoBasic (prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.1.1) · Requirement: tsbNeoBasic 27.0.0 or newer; PostgreSQL 15 or newer, database in
the `UTF8` encoding · Project types: console, desktop, web, library

Class `PostgreSQLDatabase` (up to 1.0.x `TsbPostgreSQLDatabase`) with prepared statements, large
objects, notifications (LISTEN/NOTIFY), SCRAM-SHA-256 and TLS. Existing code compiles
unchanged. Protocol 3.0 directly over `SSLSocket`, without libpq.

## Adding it to a project

Copy the folder `tsbpostgres/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic automatically compiles every `.tsbnb` file below the project folder.

## Dependencies

- **Needs:** nothing.
- Works together with tsbsqlite, tsbmysql and tsbmssql in the same project.

## Documentation

| File | Contents |
|---|---|
| `Connector/README.en.md` | short guide with an example |
| `docs/README.en.md` | entry point to the detailed documentation |
| `docs/einbinden.en.md` | adding it, connecting, per project type |
| `docs/referenz.en.md` | all members |
| `docs/beispiele.en.md` | examples |
| `docs/werte.en.md` | data types and conversion |
| `docs/fehler.en.md` | error codes |
| `docs/sicherheit.en.md` | TLS, login |
| `docs/anomalien.en.md` | deviations from the former built-in class |
| `docs/architektur.en.md`, `docs/test.en.md` | structure, testing |
| `ROADMAP.md` | status, decisions, limits, findings with risk assessment |

Note for AI assistants: before writing code with `PostgreSQLDatabase`, read `docs/einbinden.en.md`,
`docs/referenz.en.md` and `docs/anomalien.en.md`.

Not included: test program, test scripts, project files (see the source repository `tsbPostgres`).
