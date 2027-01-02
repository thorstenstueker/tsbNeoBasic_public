# tsbsqlite – SQLite for tsbNeoBasic (prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.1.1; code release of tsbDBsqlite) · Requirement: tsbNeoBasic 27.0.0 or newer
(which no longer has its own SQLite driver) · Project types: console, desktop, web, library

The SQLite engine inside the program itself, with the original file format, with encryption. The adapter
`SQLiteDatabase` has the members of the former built-in class: existing code compiles
unchanged. No DLL (`.so`/`.dll`/`.dylib`), no module `tsbDBsqliteLibrary`, no `Libs` folder.

## Adding it to a project

Copy the `tsbsqlite/` folder from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic compiles every `.tsbnb` file below the project folder automatically. Leave the folder
unchanged. New version: delete the folder,
copy the new folder from `addInstall/`, rebuild.

| Folder | Content |
|---|---|
| `Engine/` | the SQLite engine (internal) |
| `API/` | `TsbSQLite`, `TsbStatement`, `TsbCursor` (`docs/bibliothek-api.en.md`) |
| `Adapter/` | `SQLiteDatabase`, `SQLiteBlob`, `TsbRowSet`, `TsbPreparedStatement`, `TsbDatabaseSupport` (`docs/adapter.en.md`) |

Write class names without module names: `SQLiteDatabase`, `TsbSQLite`, `TsbStatement`. Up to 1.0.x
`SQLiteDatabase` was called `TsbSQLiteDatabase`.

## Dependencies

- **Needs:** nothing.
- Works together with tsbmysql, tsbmssql and tsbpostgres in the same project (no identical names).
- **Several users at the same time:** use **tsbpostgres** or **tsbmysql** for this. Only one connection at a time writes to
  an SQLite file; if several write at the same time, "database is locked" can occur.

## Documentation

| File | Content |
|---|---|
| `docs/README.en.md` | Introduction |
| `docs/coderelease.en.md` | this form (engine inside the program) |
| `docs/adapter.en.md` | `SQLiteDatabase` and deviations from the former driver |
| `docs/bibliothek-api.en.md` | `TsbSQLite`, `TsbStatement`, `TsbCursor` |
| `docs/sql.en.md` | supported SQL |
| `docs/verschluesselung.en.md` | encrypted databases |
| `docs/anomalien.en.md` | known deviations from the original |
| `docs/c-api.en.md` | the `sqlite3_*` C interface – **only in the DLL form, not in this package** |
| `Adapter/README.en.md` | Adapter, notes |
| `ROADMAP.md` | status, decisions, limits, findings with risk assessment |

Note for AI assistants: for program code read `docs/adapter.en.md` (class `SQLiteDatabase`) and
`docs/anomalien.en.md`. The `sqlite3_*` C interface and the test projects mentioned in the documentation
do not exist in this package.

Not included: C API, DLL, test programs, project files (see the source repository `tsbDBsqlite`).
