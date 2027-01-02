# tsbDBsqlite in tsbNeoBasic programs

The adapter is the SQLite driver for tsbNeoBasic programs: from 27.0.0 on, tsbNeoBasic has no driver
of its own. With the folder in the project, code written for `SQLiteDatabase` compiles unchanged (up to 1.0.x
the class was called `TsbSQLiteDatabase`).

## Adding it to a project

The easiest way is the code release: copy the folder `coderelease/tsbDBsqlite/` (in the repository) into the
project folder (engine, interface and adapter; no DLL needed). Description:
`docs/coderelease.en.md`.

With the DLL:

1. Add to the program project:
   - `tsbDBsqliteLibrary.tsbnb` (from the build folder of the library, `build/<Ziel>/`)
   - `SQLiteDatabase.tsbnb`, `TsbRowSet.tsbnb`, `TsbPreparedStatement.tsbnb`,
     `TsbDatabaseSupport.tsbnb`, `SQLiteBlob.tsbnb` (from this folder, without `Test/` and `AdapterTest.tsbnbproj`)
2. Put the library into the `Libs` folder next to the program: `libtsbDBsqlite.so` (Linux),
   `tsbDBsqlite.dll` (Windows) or `libtsbDBsqlite.dylib` (macOS).

## Switching over

Code for `SQLiteDatabase` stays as it is. Only if you used the adapter in a version up to 1.0.x,
replace the class name `TsbSQLiteDatabase` with `SQLiteDatabase`.

Available are: `DatabaseFile`, `Connect`, `CreateDatabaseFile`, `CreateDatabase`,
`SelectSQL`/`ExecuteSQL` with `?` values, `SQLSelect`/`SQLExecute` with `Error`, `Prepare` with
`Bind`/`BindType`, `AddRow`/`InsertRecord`, transactions, `TableSchema`/`FieldSchema`,
`LastRowID`, `BackUp`, `RowSet`/`RecordSet` with cursor, `Column`/`Field`/`IdxField`,
`EditRow`/`SaveRow`/`RemoveRow` (also `Edit`/`Update`/`DeleteRecord`).
`SQLiteDatabase` inherits from `Database`: code that works with `Dim db As Database` runs
unchanged.

## What is different

- `For Each row As DatabaseRow In rs` works directly from tsbNeoBasic 27.0.0 on. With 0.43.0 use `For Each row As DatabaseRow In TsbRowSet(rs).Rows` or
  `While Not rs.AfterLastRow … rs.MoveToNextRow … Wend` instead.
- **Do not open the same file with `SQLiteDatabase` and another SQLite at the same time** (e.g.
  `libsqlite3` through `Declare`). The two are different database programs; on macOS, within the same program, they do not see each
  other's locks, and the file can then be damaged. In one program, always use only one of the two
  for a file. Several `SQLiteDatabase` connections and
  several programs with `SQLiteDatabase`, on the other hand, lock each other on all systems like SQLite.
- Encryption as with the former built-in class: `EncryptionKey` before `Connect`/`CreateDatabaseFile`,
  `Encrypt(key)` (also to change the password), `Decrypt`. Its own file format (XChaCha20, HMAC-SHA256,
  PBKDF2): encrypted files can only be opened with this library, not with
  other SQLite programs or the former built-in class. `BackUp` of an encrypted database is encrypted with
  the same password.
- `CreateBlob`/`OpenBlob` return an `SQLiteBlob` (from 1.1.0). `BackUp` replaces an earlier
  backup only when the new one is complete (from 1.1.0).
- `DatabaseFile = Nil` gives a private database in a temporary file, which `Close`
  deletes.
- `EditRow`/`SaveRow`/`RemoveRow` work for queries on one table (`SELECT … FROM t [WHERE …]
  [ORDER BY …] [LIMIT …]`); the row is found by the values that were read (with several
  identical rows it hits the first one).
- Deviating from the former built-in class, but like SQLite itself: `Date`/`DateTime` values are stored
  as `YYYY-MM-DD HH:MM:SS`, constraint errors have code 19, `ColumnAt` with an
  invalid index raises `OutOfBoundsException`, after `RemoveRow` the row is also removed from
  the result.

## Test

`AdapterTest.tsbnbproj` runs a fixed sequence and compares the output line by line
with fixed expected values (`Test/Expected.tsbnb`, see `docs/adapter.en.md`):

```sh
tsbneobasic run Adapter/AdapterTest.tsbnbproj -- Adapter/Test/data
```

Before that, copy `libtsbDBsqlite.so` to `Adapter/build/<Ziel>/` and `tsbDBsqliteLibrary.tsbnb` to
`Adapter/Test/`.
