# tsbDBsqlite – documentation

Status: version **27.0.0** (2026-12-30), compatible with the file format and the SQL language of SQLite 3.56.0.

tsbDBsqlite is a complete implementation of SQLite in tsbNeoBasic. It is **memory safe**:
there are no buffer overflows and no access to freed memory, because the whole engine
is written in a language with checked bounds and reference counting. The library reads
and writes normal SQLite files. It works on the same file at the same time as other programs,
including the original. For this it uses the same locks, the same rollback journal and
the same WAL log.

**Several users at the same time:** use **tsbpostgres** or **tsbmysql** for this. Only one connection at a time writes to
an SQLite file; if several write at the same time, "database is locked" (code 5) can occur.

## Two forms

| Form | For | Content |
|---|---|---|
| **Code release** (recommended for tsbNeoBasic programs) | tsbNeoBasic programs | Folder `tsbDBsqlite/` with `Engine/`, `API/` and `Adapter/`, is copied into the project. The program contains the engine itself: no DLL, no generated module, no library boundary. |
| **Library (DLL)** | C and other languages; replacement for `libsqlite3` | `libtsbDBsqlite.so` / `tsbDBsqlite.dll` / `libtsbDBsqlite.dylib` with header, `sqlite3_*` interface |

Both forms have the same engine and the same classes (`TsbSQLite`, `TsbStatement`, `TsbCursor`,
adapter `SQLiteDatabase`). BASIC code writes the class names without module names and thus runs with
both forms. Difference: through the DLL, text arrives as a C string, that is, with U+FFFD instead of
invalid UTF-8 bytes and cut off at the first NUL byte (item 68); in the code release the
bytes arrive unchanged. The `sqlite3_*` interface exists only in the DLL.

**Code release:** ready to use in the folder `coderelease/tsbDBsqlite/` of the repository (regenerated with
`tools/package.sh`, as a zip in `build/package/tsbDBsqlite-<Version>-source.zip`). How to put it into a
project: [coderelease.en.md](coderelease.en.md).

## The documents

| File | Content |
|---|---|
| [coderelease.en.md](coderelease.en.md) | **For tsbNeoBasic programs:** putting tsbDBsqlite into your own project as source code (folder `coderelease/`), without a DLL. Where the files are, adding them, updating, checking. |
| [bibliothek-api.en.md](bibliothek-api.en.md) | The exported interface of the library: `TsbSQLite`, `TsbStatement`, `TsbCursor`. Every function with BASIC and C names. Plus error codes and memory rules for C. |
| [c-api.en.md](c-api.en.md) | The 75 `sqlite3_*` functions with which a C program uses the library like `libsqlite3`. |
| [adapter.en.md](adapter.en.md) | The BASIC project connector (`Adapter/`): `SQLiteDatabase`, `TsbRowSet`, `TsbPreparedStatement`, `TsbDatabaseSupport`, `SQLiteBlob`. It replaces the former built-in `SQLiteDatabase`. |
| [sql.en.md](sql.en.md) | Supported SQL statements, functions, PRAGMAs and limits. |
| [verschluesselung.en.md](verschluesselung.en.md) | The encryption format, its use and its security properties. |
| [anomalien.en.md](anomalien.en.md) | All known deviations from the original, limits and open bugs, with risk and roadmap number. |

`ROADMAP.md` in the project folder is the work log with all decisions and findings. The
"item NN" numbers in these documents refer to it.

## Files of the library

A build produces the following files per target in `build/<Ziel>/`:

| Target | Library | Other files |
|---|---|---|
| `linux-x64`, `linux-arm64`, `linux-armhf` | `libtsbDBsqlite.so` | `tsbDBsqlite.h`, `tsbDBsqliteLibrary.tsbnb`, `libtsbDBsqlite.cdx.json` |
| `windows-x64` | `tsbDBsqlite.dll` (+ import library `tsbDBsqlite.lib`) | as above, `tsbDBsqlite.cdx.json` |
| `macos-x64`, `macos-arm64` | `libtsbDBsqlite.dylib` | as above |

- `tsbDBsqlite.h` is the C header. It contains the class functions and the `sqlite3_*` functions.
- `tsbDBsqliteLibrary.tsbnb` is the BASIC module that the compiler generates for the library. A
  BASIC program adds it to its project.
- `*.cdx.json` is the bill of materials (SBOM) of the library.
- The library is about 13 MB in size because it contains its own runtime.

**Building:**

```sh
tsbneobasic build --release --target linux-x64 tsbDBsqlite.tsbnbproj
```

A build without `--release` is a test build. `TestSetCrashPoint` and
`TestSetLockStrategy` take effect in it. A release build ignores them.

**Part of the project** are all `*.tsbnb` files below the project folder (`API/`, `Engine/`, `CApi/`). Folders
with their own project file are not part of it: `Adapter/` and the tests under `tests/`.

## Quick start in BASIC (with the adapter)

1. Copy the folder `coderelease/tsbDBsqlite/` into the project folder. Nothing more is needed
   (details: [coderelease.en.md](coderelease.en.md)).

   Alternatively with the DLL: copy `build/<Ziel>/tsbDBsqliteLibrary.tsbnb` and the five files from
   `Adapter/` (without `Test/`) into the project and put the library into the `Libs` folder next
   to the finished program.
2. Use the class `SQLiteDatabase`:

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

Details: [adapter.en.md](adapter.en.md).

## Quick start in BASIC (directly with the library)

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

## Quick start in C

With the library's own interface:

```c
#include "tsbDBsqlite.h"
TsbSQLiteRef db = TsbSQLite_New();
if (!TsbSQLite_Open(db, "daten.sqlite")) { /* TsbSQLite_ErrorMessage(db) */ }
TsbStatementRef st = TsbSQLite_Prepare(db, "SELECT name FROM kunde");
while (TsbStatement_Step(st) == 100) {
    char *name = TsbStatement_ColumnText(st, 0);
    puts(name);
    tsbDBsqlite_FreeString(name);
}
TsbStatement_Release(st);
TsbSQLite_Release(db);
```

For the SQLite interface (`sqlite3_open`, `sqlite3_prepare_v2` …) see [c-api.en.md](c-api.en.md).

## Test evidence 1.0.0

All runs took place on Linux x64, each with 0 errors (test build):

| Test | Checks |
|---|---|
| SQL comparison with the original | 1557 |
| WriterTest | 4468 |
| ReaderTest | 89 |
| InteropTest | 3893 |
| CApiTest | 58 |
| LockTest, with the locking protocols of Linux, macOS (simulated) and Windows (simulated) | 48 each |
| AdapterTest | 65 |
| CipherTest | 230 |

Fuzz tests: 6000 SQL cases (seeds 1 to 3), 1000 damaged files, 600 damaged
encrypted files and all forms of nesting up to depth 100 000 in a thread, without a finding.

Retest of the release build (`--release`): SQL comparison 1557, CipherTest 223 (without the
crash test, which needs the test build), ReaderTest 89, AdapterTest 65, fuzz SQL seed 3 with 2000
cases. All without errors. Built for all six targets (`build/release-100.log`).

**Code release** (after 1.0.0, 2026-12-11): `tests/run.sh source` and `tests/run.sh dll` –
SQL comparison 1557, WriterTest 4468, ReaderTest 89, InteropTest 3893, LockTest 3 × 48, AdapterTest 65,
fuzz SQL seed 1 with 300 cases in both forms without errors; CipherTest 230 (DLL) or 214 (source,
without the C part); CApiTest 58 (DLL only).

Not yet run for 1.0.0:
- Windows under Wine (the user does this with `tests/wine.sh`).
- real computers with Windows or macOS as well as ARM.
