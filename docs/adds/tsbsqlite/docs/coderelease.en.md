# Code release: tsbDBsqlite as source code in your own project

Status: version **1.0.0** (2026-12-11).

For tsbNeoBasic programs, tsbDBsqlite is **put into the project as source code**. The program
then contains the database engine itself. It needs **no** `.so`, `.dll` or `.dylib`, no
module `tsbDBsqliteLibrary.tsbnb` and no `Libs` folder.

The library as a DLL still exists, but only for programs in C and other languages
and as a replacement for `libsqlite3` (see [README.en.md](README.en.md), section "Two forms").

## Where the files are

In the repository, folder `coderelease/`:

```
coderelease/
  tsbDBsqlite/              ← copy THIS folder into your own project
    Engine/                 the SQLite engine (71 files)
    API/                    TsbSQLite, TsbStatement, TsbCursor
    Adapter/                SQLiteDatabase, TsbRowSet, TsbPreparedStatement, TsbDatabaseSupport
    LIESMICH.txt            short instructions with version number
  Pruefung.tsbnbproj        check project (do not copy)
  Pruefung/App.tsbnb        check program (do not copy)
```

The same as a zip: `build/package/tsbDBsqlite-<Version>-source.zip` (contains only the folder
`tsbDBsqlite/`).

`coderelease/tsbDBsqlite/` is a **copy** that `tools/package.sh` generates from `Engine/`, `API/` and
`Adapter/`. Do not change anything in it by hand: changes belong in the source folders, then run
`tools/package.sh`. `tests/run.sh source` does this itself on every run.

## Adding it to a project

1. Copy the folder `coderelease/tsbDBsqlite/` **unchanged** into the folder of your own project,
   next to the `.tsbnbproj`:

   ```
   MeinProgramm/
     MeinProgramm.tsbnbproj
     App.tsbnb
     …
     tsbDBsqlite/
       Engine/
       API/
       Adapter/
       LIESMICH.txt
   ```

   The compiler automatically includes all `.tsbnb` files below the project folder; there is no list of
   files. The folder may also be deeper or have a different name, but it must **not contain its own
   `.tsbnbproj`** (otherwise the compiler skips it).

2. Do not additionally put into the project:
   - `tsbDBsqliteLibrary.tsbnb` (the module of the DLL) – otherwise the classes would exist twice.
   - the files from `Adapter/Test/` or `coderelease/Pruefung/` – they contain their own `App`.

3. Build like any other program, for every target:

   ```sh
   tsbneobasic build --release --target windows-x64 MeinProgramm.tsbnbproj
   ```

   The engine is compiled along with it (about 3 seconds).

4. Shipping: only the finished program. No DLL, no `Libs` folder.

## Using it

Write class names **without** module names.

With the adapter (like `SQLiteDatabase`, details in [adapter.en.md](adapter.en.md)):

```basic
Dim db As New SQLiteDatabase
db.DatabaseFile = SpecialFolder.Documents.Child("kunden.sqlite")
db.EncryptionKey = passwort            ' only for an encrypted file
If Not db.CreateDatabaseFile Then
  MsgBox db.ErrorMessage
  Return
End If
db.ExecuteSQL("CREATE TABLE IF NOT EXISTS kunde (id INTEGER PRIMARY KEY, name TEXT)")
db.ExecuteSQL("INSERT INTO kunde (name) VALUES (?)", eingabe)
Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE name LIKE ?", "M%")
While Not rs.AfterLastRow
  System.DebugLog rs.Column("name").StringValue
  rs.MoveToNextRow
Wend
db.Close
```

Directly with the classes of the library ([bibliothek-api.en.md](bibliothek-api.en.md)):

```basic
Dim db As New TsbSQLite
If Not db.Create("/pfad/daten.sqlite") Then
  System.DebugLog db.ErrorMessage
  Return
End If
Dim st As TsbStatement = db.Prepare("SELECT name FROM kunde WHERE id > ?")
Call st.BindInteger(1, 10)
While st.Step = 100
  System.DebugLog st.ColumnText(0)
Wend
st.Close
db.Close
```

## Taking over a new version

1. Delete the folder `tsbDBsqlite/` in your own project.
2. Copy the new folder from `coderelease/` into it (the version is given in `LIESMICH.txt` and in
   `TsbSQLite.Version`).
3. Rebuild.

## Checking that the code release builds and runs

```sh
tsbneobasic run coderelease/Pruefung.tsbnbproj
```

The check project builds `coderelease/tsbDBsqlite/` exactly like a project of your own and performs a few
steps through the adapter and the classes (creating, inserting, querying, text with a NUL byte).
At the end it prints `code release ok`. Its project file also ensures that the build of the DLL
does not compile the copy in `coderelease/` as well – so do not delete `Pruefung.tsbnbproj`.

The complete tests with the code release: `tests/run.sh source` (see
[README.en.md](README.en.md), test evidence).

## Differences from the DLL

| | Code release | DLL |
|---|---|---|
| Shipping | only the program | program + `.so`/`.dll`/`.dylib` matching the target |
| In the project | folder `tsbDBsqlite/` | module `tsbDBsqliteLibrary.tsbnb` + 5 adapter files |
| Text with NUL bytes or invalid UTF-8 | arrives unchanged | cut off at the NUL or U+FFFD respectively (item 68) |
| Errors | return values, `ErrorCode`/`ErrorMessage`, in the adapter `DatabaseException` | likewise |
| C interface `sqlite3_*` | not included | included |
| Runtime | that of the program | its own runtime in the DLL |

## What is not included

- `CApi/` (the `sqlite3_*` functions for C programs) – only in the DLL.
- Tests, documentation, `tools/`.
