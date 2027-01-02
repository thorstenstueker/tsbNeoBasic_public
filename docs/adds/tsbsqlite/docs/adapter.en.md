# The BASIC project connector (adapter)

The adapter in the folder `Adapter/` is the SQLite driver for tsbNeoBasic programs. From 27.0.0 on,
tsbNeoBasic no longer has its own SQLite driver: with this folder in the project, code written for
`SQLiteDatabase` compiles unchanged. Up to 1.0.x the class was called `TsbSQLiteDatabase`; from
1.1.0 on it is called `SQLiteDatabase` (existing code with `TsbSQLiteDatabase` replaces the name). It
consists of five files:

| File | Content |
|---|---|
| `SQLiteDatabase.tsbnb` | `Class SQLiteDatabase Inherits Database`: the connection |
| `SQLiteBlob.tsbnb` | `Class SQLiteBlob`: a BLOB as a data stream (`CreateBlob`, `OpenBlob`) |
| `TsbRowSet.tsbnb` | `Class TsbRowSet Inherits RecordSet`: the result of a query, also as `RowSet` |
| `TsbPreparedStatement.tsbnb` | `Class TsbPreparedStatement Inherits SQLitePreparedStatement`: from `Prepare` |
| `TsbDatabaseSupport.tsbnb` | `Module TsbDatabaseSupport`: binding and reading values (internal) |

The adapter works with both forms of the library (see [README.en.md](README.en.md)): in the
code release it is included (`tsbDBsqlite/Adapter/`); with the DLL the module
`tsbDBsqliteLibrary.tsbnb` from `build/<Ziel>/` is added (the same for all targets).

The test project `Adapter/AdapterTest.tsbnbproj` runs a fixed sequence with the adapter and
compares the output line by line with fixed expected values (`Adapter/Test/Expected.tsbnb`). The
expected values were recorded on 2026-12-11 from adapter 1.0.0; up to then its output was line
for line identical to that of the built-in `SQLiteDatabase` of tsbNeoBasic up to 0.43.0 (against which it was compared
up to 1.0.0). Changing rows with BLOBs, `CreateBlob`/`OpenBlob` and `BackUp`
are checked against fixed expected values. Status 27.0.0: 97 checks, 0 errors.

### SQLiteBlob

As with SQLite the length is fixed: `Write` changes bytes in place and immediately stores the whole
value (`UPDATE … WHERE rowid = ?`, stored as a BLOB). The value is read completely when opened,
so large values reside entirely in memory.

| Member | Description |
|---|---|
| `Length`, `Position`, `EOF`, `EndOfFile` | length, read/write position (limited to 0 … `Length`), end reached |
| `Function Read(count As Integer, enc As TextEncoding = Nil) As String` | Reads up to `count` bytes from `Position` |
| `Sub Write(data As String)` | Writes from `Position`. `IOException` if opened for reading only or beyond the end |
| `Sub Close()` | Releases the value |

## Adding it to a project

**With the code release (recommended):** copy the folder `coderelease/tsbDBsqlite/` into the project
folder. No DLL, no module; when changing to a new version, replace the folder.
Details: [coderelease.en.md](coderelease.en.md).

**With the DLL:**

1. Copy into the program project:
   - `tsbDBsqliteLibrary.tsbnb`
   - `SQLiteDatabase.tsbnb`, `TsbRowSet.tsbnb`, `TsbPreparedStatement.tsbnb`,
     `TsbDatabaseSupport.tsbnb`, `SQLiteBlob.tsbnb`

   Do not copy: `Adapter/Test/` and `AdapterTest.tsbnbproj`.
2. Put the library into the `Libs` folder next to the finished program:
   - Linux: `libtsbDBsqlite.so`
   - Windows: `tsbDBsqlite.dll`
   - macOS: `libtsbDBsqlite.dylib`

   The library must match the target of the program, for example `linux-arm64` for `linux-arm64`.
3. From the next version of the library on, replace both parts together: the module and the
   library.

## Switching over

- Code for `SQLiteDatabase` stays as it is. Only if you used a version up to 1.0.x, replace
  `TsbSQLiteDatabase` with `SQLiteDatabase`.
- Code that works with `Database`, `RowSet`, `RecordSet` or `SQLitePreparedStatement` remains
  unchanged.
- `For Each row In rs` works unchanged from tsbNeoBasic 27.0.0 on, see `TsbRowSet`.
- Do **not** open the same file with `SQLiteDatabase` and another
  SQLite (e.g. `libsqlite3` through `Declare`) at the same time in one program. They are two different database programs. On macOS,
  within the same process, they do not see each other's locks, and the file can then be damaged.
- Between several `SQLiteDatabase` connections and several programs with tsbDBsqlite the
  locks work on all systems as in SQLite.

## Error handling

As with `Database` there are two kinds:

- **With exceptions** (the newer names): `SelectSQL`, `ExecuteSQL`, `AddRow`, `CreateDatabase`,
  `BeginTransaction`, `CommitTransaction`, `RollbackTransaction`, `EditRow`, `SaveRow`,
  `RemoveRow`, `Encrypt`, `Decrypt` and `BackUp` without a handler. They raise `DatabaseException`,
  with `Message` = text and `ErrorNumber` = SQLite code.
- **Classic** (`Error`, `ErrorCode`, `ErrorMessage`): `SQLSelect` (returns `Nil`),
  `SQLExecute`, `InsertRecord`, `Commit`, `Rollback`, `Edit`, `Update`, `DeleteRecord`,
  `TableSchema` and `FieldSchema` (return `Nil`). `Connect` and `CreateDatabaseFile` return
  False.

The functions with exceptions also set `Error`/`ErrorCode`/`ErrorMessage`. Every successful
call clears these values.

The error codes are those of SQLite, see [bibliothek-api.en.md](bibliothek-api.en.md#error-codes).
The important ones are:
- 1: SQL error
- 5: locked
- 14: file is missing or cannot be opened
- 19: constraint violated
- 21: not connected
- 26: not a database or wrong password

---

## Class `SQLiteDatabase` (`Inherits Database`)

### Properties

| Member | Description |
|---|---|
| `Property DatabaseFile As FolderItem` | The database file. `Nil` means a private database in a temporary file (`tsbdbsqlite-db-….sqlite` in the temp folder), which `Close` deletes together with `-journal`, `-wal` and `-shm`. |
| `Property BusyTimeout As Integer = 5000` | Milliseconds to wait for locks of other connections before "database is locked" (5) is returned. Takes effect at the next `Connect`. This property exists only here, not in `SQLiteDatabase`. |
| `Computed EncryptionKey As String` | The password for the next `Connect`/`CreateDatabaseFile`. `""` means unencrypted. A new file with a password is created encrypted. With a wrong password `Connect` returns False, `ErrorCode` 26. |
| `Computed LibraryVersion As String` (read only) | `"3.56.0"`, the SQLite version with which the library is compatible. The version of tsbDBsqlite itself is returned by `tsbDBsqliteLibrary.TsbSQLite.Version`. |
| `Error As Boolean`, `ErrorCode As Integer`, `ErrorMessage As String` | Inherited from `Database`. See "Error handling". |

### Connecting

| Member | Description |
|---|---|
| `Function Connect() As Boolean` | Opens the existing file. If it is missing, False is returned with code 14 "unable to open database file". With `DatabaseFile = Nil` a new private database is created. A previously open connection is closed. |
| `Function CreateDatabaseFile() As Boolean` | Creates the file if it is missing and opens it. An existing file is only opened. |
| `Sub CreateDatabase()` | Like `CreateDatabaseFile`, but raises `DatabaseException` on an error. |
| `Sub Close()` | Closes the connection. An open transaction is rolled back, a private temporary file deleted. Calling it several times is allowed. The `Destructor` calls `Close`. |
| `Function IsConnected() As Boolean` | True if connected. |
| `Function Library() As tsbDBsqliteLibrary.TsbSQLite` | The connection of the library, for functions that `Database` does not have, e.g. `db.Library.IntegrityCheck`, `UsesWal` or `PageCount`. `Nil` if not connected. Use only briefly and do not close. |
| `Function LastRowID() As Integer` | rowid of the most recently inserted row, 0 without a connection. |

### SQL

**Always** pass values as parameters (`?`, `?NNN`, `:name`). They are bound in order,
never inserted into the SQL text.

| Member | Description |
|---|---|
| `Function SelectSQL(sql As String, ParamArray values As Variant) As RowSet` | Executes a query and returns all rows as a `TsbRowSet`. The cursor is on the first row. Error: `DatabaseException`. |
| `Sub ExecuteSQL(sql As String, ParamArray values As Variant)` | Executes a statement without a result. **Without values** the text may contain several statements, separated by `;`. They run one after another up to the first error; statements before it remain in effect without a transaction. **With values** only the first statement is executed; the rest of the text is skipped without a message. If the statement returns rows, they are discarded. |
| `Function SQLSelect(sql As String) As RecordSet` | Classic: like `SelectSQL` without values. On an error `Nil` and `Error` = True. |
| `Sub SQLExecute(sql As String)` | Classic: like `ExecuteSQL` without values. On an error `Error` is set. |
| `Function Prepare(sql As String) As SQLitePreparedStatement` | Returns a `TsbPreparedStatement`. The SQL text is only prepared at the first execution, so a syntax error only shows up there. |

**Value types when binding** (parameters and `AddRow`), according to `TsbDatabaseSupport.BindOne`:

| Value in BASIC | stored as |
|---|---|
| `Nil` | NULL |
| `Boolean` | INTEGER 1/0 |
| `Integer`, `Int32`, `Int64`, `Color` | INTEGER |
| `Single`, `Double`, `Currency` | REAL. Currency loses exactness in the process. |
| `String` with valid UTF-8 | TEXT |
| `String` with invalid UTF-8 (bytes; strictly according to RFC 3629, so also surrogates and overlong forms) | BLOB |
| `MemoryBlock` | BLOB |
| `Date`, `DateTime` (also in a `Variant`) | TEXT `"YYYY-MM-DD HH:MM:SS"` (`SQLDateTime`) |
| other objects | TEXT (their `StringValue`) |

**Value types when reading** (`DatabaseColumn.Value`):

| SQLite type | Value in the `Variant` |
|---|---|
| INTEGER | `Int64` |
| REAL | `Double` |
| TEXT | `String` (UTF-8) |
| BLOB | `String` with the bytes, without an encoding. `NativeValue`/`StringValue` return the bytes. |
| NULL | `Nil` (`Value.IsNull`) |

`DateValue`, `DateTimeValue`, `BooleanValue`, `IntegerValue` etc. convert as with the built-in
class. This is done by `DatabaseColumn` of the framework.

### Rows from code

| Member | Description |
|---|---|
| `Sub AddRow(table As String, row As DatabaseRow)` | `INSERT INTO "table" ("spalte", …) VALUES (?, …)` with the columns of the `DatabaseRow`. Without columns, `DEFAULT VALUES` is inserted. Table and column names are quoted. Error: `DatabaseException`. |
| `Sub InsertRecord(table As String, row As DatabaseRow)` | Classic: like `AddRow`, errors in `Error`. |

### Transactions

| Member | Description |
|---|---|
| `Sub BeginTransaction()` | `BEGIN TRANSACTION`. An already open transaction results in `DatabaseException` "cannot start a transaction within a transaction". |
| `Sub CommitTransaction()` | `COMMIT`. With code 5 (locked) the transaction stays open. |
| `Sub RollbackTransaction()` | `ROLLBACK`. |
| `Sub Commit()`, `Sub Rollback()` | Classic: the same, errors in `Error`. Without an open transaction `Commit` sets the error "cannot commit - no transaction is active" and `Rollback` the error "cannot rollback - no transaction is active", like SQLite. |

### Schema

| Member | Description |
|---|---|
| `Function TableSchema() As RecordSet` | One row per table with the column `TableName`, sorted by name, without `sqlite_*` tables. Views are not included. On an error `Nil`. |
| `Function FieldSchema(table As String) As RecordSet` | One row per column: `ColumnName`, `FieldType`, `IsPrimary` (0/1), `NotNull` (0/1), `Length` (always 0). For `FieldType` the declared type is checked in order: if it contains `INT`, it is 19; `BOOL` 12; `DATE`/`TIME` 10; `REAL`/`FLOA`/`DOUB` 7; empty or `BLOB` 15; otherwise 5 (text). An unknown table gives an empty result. |

### Encryption and backup

Format and security: [verschluesselung.en.md](verschluesselung.en.md).

| Member | Description |
|---|---|
| `Sub Encrypt(key As String)` | Encrypts the connected database with `key` or changes the password. `""` decrypts. Other connections to the file must be closed; this is not checked. Not within a transaction. Without a connection `DatabaseException` 21 is raised, for a private database (`DatabaseFile = Nil`) `DatabaseException` 1. Afterwards `EncryptionKey = key` applies. |
| `Sub Decrypt()` | Removes the encryption. Afterwards `EncryptionKey = ""`. |
| `Sub BackUp(dest As SQLiteDatabase, handler As SQLiteBackupInterface = Nil, period As Integer = 0)` | Writes a copy to `dest.DatabaseFile` and connects `dest` to it. See the list below the table. |
| `Function CreateBlob(table As String, column As String, row As Integer, length As Integer, databaseName As String = "") As SQLiteBlob` | Sets the column of the row (`rowid`) to `length` zero bytes and opens it for writing. `Nil` if the row does not exist. |
| `Function OpenBlob(table As String, column As String, row As Integer, readWrite As Boolean, databaseName As String = "") As SQLiteBlob` | Opens the value of the column of the row. `Nil` if the row does not exist. |

`BackUp` in detail:

- The copy is created with `VACUUM INTO` in a temporary file next to the destination
  (`<Name>.backup-<Zahl>`). Only when it is complete does it replace the destination (renaming).
  If the backup fails, an earlier backup is preserved and the temporary file is
  deleted (from 1.1.0; up to 1.0.x the destination was deleted first). `dest` is closed beforehand.
- The copy of an encrypted database is encrypted with the same password, and `dest`
  gets the `EncryptionKey`.
- The backup runs **synchronously** and in one go. `period` is ignored.
- With `handler`, `handler.Complete` is called at the end, and on an error
  `handler.Error(code)` instead of an exception. `Progress` is not called (not checked against
  the built-in class).
- Without a handler an error raises `DatabaseException`.

### For the adapter itself (public, but meant to be internal)

| Member | Description |
|---|---|
| `Function RunSelect(sql, values(), types(), stmt) As TsbRowSet` | Executes a query and collects all rows. `stmt` is an already prepared statement or `Nil`. |
| `Sub RunExecute(sql, values(), types(), stmt)` | Executes a statement without a result. Without values and without `stmt` the text may contain several statements. |
| `Function NewStatement(sql As String) As tsbDBsqliteLibrary.TsbStatement` | Prepares `sql`. Error: `DatabaseException`. |
| `Function Fail(code As Integer, msg As String) As Boolean` | Sets `Error`/`ErrorCode`/`ErrorMessage`, returns False. |
| `Sub ClearError()` | Clears the error state. |

### Not available

- Classic `SQLiteDatabase` properties such as `MultiUser`, `ThreadYieldInterval`,
  `ShortColumnNames` and `LoadExtensions` do not exist in the built-in class in tsbNeoBasic either.
  SQL counterparts: `PRAGMA journal_mode = WAL` and `ATTACH DATABASE ? AS x`.

---

## Class `TsbRowSet` (`Inherits RecordSet`)

The result of `SelectSQL`, `SQLSelect`, `TableSchema`, `FieldSchema` and
`TsbPreparedStatement.SelectSQL`. It has the members of `RowSet` and `RecordSet`.

- **All rows are read at execution** and held in memory. After that the result no longer holds
  a lock, and the connection may write. Very large results need a
  correspondingly large amount of memory. Then read page by page with `LIMIT`/`OFFSET` or work directly with
  `db.Library.Prepare`.
- After the query the cursor is on the first row.

### Columns

| Member | Description |
|---|---|
| `Function ColumnCount() As Integer` / `FieldCount` | Number of columns. |
| `Function Column(name As String) As DatabaseColumn` / `Field` | Column of the current row by name. Upper and lower case does not matter. With identical names the first one counts. An unknown name results in `InvalidArgumentException`. Before the first or after the last row `Nil` is returned. |
| `Function ColumnAt(index As Integer) As DatabaseColumn` | By index from **0**. An index out of range results in `OutOfBoundsException`. |
| `Function IdxField(index As Integer) As DatabaseColumn` | Classic: index from **1**. |
| `Function Rows() As DatabaseRow()` | All rows as an array, for `For Each row As DatabaseRow In TsbRowSet(rs).Rows`. Every row is a copy; changes to it do not affect the database. |

### Cursor

| Member | Description |
|---|---|
| `Function RowCount() As Integer` / `RecordCount` | Number of rows. |
| `Sub MoveToNextRow()` / `MoveNext` | To the next row. At the end the cursor is behind the last one. |
| `Sub MoveToPreviousRow()` / `MovePrevious` | To the previous row. At the beginning the cursor is before the first one. |
| `Sub MoveToFirstRow()` / `MoveFirst` | To the first row. |
| `Sub MoveToLastRow()` / `MoveLast` | To the last row. |
| `Function AfterLastRow() As Boolean` / `EOF` | True behind the last row, and with an empty result. |
| `Function BeforeFirstRow() As Boolean` / `BOF` | True before the first row, and with an empty result. |
| `Sub Close()` | Releases the rows. Afterwards `RowCount` is 0. |

**Iterating:**

```basic
Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde")
While Not rs.AfterLastRow
  … rs.Column("name").StringValue …
  rs.MoveToNextRow
Wend
' or
For Each row As DatabaseRow In TsbRowSet(rs).Rows
  … row.Column("name").StringValue …
Next
```

`For Each row As DatabaseRow In rs` directly over the result works from tsbNeoBasic 27.0.0 on. With
0.43.0 the program ended without a message (cause in the framework, item 51); use `Rows` there.

### Changing the current row

| Member | Description |
|---|---|
| `Sub EditRow()` / `Edit` | Starts editing the current row. Without a row `DatabaseException` 1 is raised. Then set values via `rs.Column("x").Value = …`. |
| `Sub SaveRow()` / `Update` | Writes the changed columns back: `UPDATE "t" SET "x" = ? … WHERE rowid = (SELECT rowid FROM "t" WHERE "a" IS ? AND "b" IS ? … LIMIT 1)`. Without a preceding `EditRow`, `DatabaseException` 1 is raised. |
| `Sub RemoveRow()` / `DeleteRecord` | Deletes the current row in the same way. It is also removed from the result, and the cursor is on the following one. |

**Conditions and limits** (see also [anomalien.en.md](anomalien.en.md)):

- The query must have the form `SELECT … FROM tabelle [alias] [WHERE …] [ORDER BY …] [LIMIT …]`.
  Without `JOIN`, subquery, `GROUP BY` or `UNION`. Otherwise `DatabaseException` "the
  row can only be changed for a query on one table" is raised.
- All result columns must be columns of this table with their real names, without an alias and
  without an expression. Otherwise the `UPDATE` fails ("no such column").
- The row is searched for using **all values that were read**, not the primary key. With
  several identical rows it hits the first one.
- `WITHOUT ROWID` tables have no rowid; changing does not work there.
- Every value is searched for with the type with which it was read: a BLOB as a BLOB, a text as
  TEXT. A text whose stored bytes are not valid UTF-8 arrives with U+FFFD
  in their place when read; it is searched for using its stored bytes.
  If such a column is changed, the value that was read is written with U+FFFD.
- If the row has changed since it was read or has been deleted, `DatabaseException`
  "the row was not found in table … (changed or deleted since it was read)" is raised (code 1; with
  `Update`/`DeleteRecord`, `Error` instead). The result then remains unchanged. Up to 0.7.1
  nothing happened here, silently (item 66).

---

## Class `TsbPreparedStatement` (`Inherits SQLitePreparedStatement`)

Comes from `db.Prepare(sql)`. It has the members of `SQLitePreparedStatement`.

| Member | Description |
|---|---|
| `Sub Bind(index As Integer, value As Variant)` | Value for the `?` with index from **0**. |
| `Sub Bind(index As Integer, value As Variant, type As Integer)` | Value and type, see `BindType`. |
| `Sub BindType(index As Integer, type As Integer)` | Storage type: `SQLITE_NULL`, `SQLITE_BLOB`, `SQLITE_BOOLEAN` (0/1), `SQLITE_DOUBLE`, `SQLITE_INTEGER`/`SQLITE_INT64`, `SQLITE_TEXT`. Without a type the value counts (table above). A value `Nil` is always NULL. |
| `Function SelectSQL(ParamArray values As Variant) As RowSet` | Executes the query. With `values` these are used instead of the bound values; the types from `BindType` still apply. Error: `DatabaseException`. |
| `Sub ExecuteSQL(ParamArray values As Variant)` | Executes the statement. |
| `Function SQLSelect(ParamArray values As Variant) As RecordSet` | Classic: on an error `Nil`, the error is in `db.Error`. |
| `Sub SQLExecute(ParamArray values As Variant)` | Classic: the error is in `db.Error`. |

- The statement is prepared at the first execution and reused afterwards.
- Every execution resets it and binds all values again.
- A negative index results in `OutOfBoundsException`.
- The `Destructor` closes the statement.
- A `TsbPreparedStatement` holds a prepared statement of the connection. If the connection
  is closed, it is unusable.

---

## Module `TsbDatabaseSupport`

Helper functions of the adapter. Normal programs do not need them.

| Member | Description |
|---|---|
| `Const kByValue As Integer = -1` | "Type according to the value" for `types()`. |
| `Function BindAll(st, values() As Variant, types() As Integer) As Integer` | Binds `values(i)` to parameter `i + 1`, with `types(i)` if it exists. Returns the first error code, otherwise 0. |
| `Function BindOne(st, index As Integer, v As Variant, type As Integer) As Integer` | Binds a value according to the tables above. |
| `Function TextOf(v As Variant) As String` | Text of a value as it is stored. Date as `SQLDateTime`, `MemoryBlock` as UTF-8. |
| `Function BlobOf(v As Variant) As MemoryBlock` | Bytes of a value. |
| `Function IsUtf8(s As String) As Boolean` | True if the bytes are valid UTF-8. Lead bytes (`C2`–`DF`, `E0`–`EF`, `F0`–`F4`) and continuation bytes are checked. Strict according to RFC 3629 since 1.0.0: overlong forms, surrogates and values above U+10FFFF count as invalid; such values are stored as BLOB. |
| `Function ValueOf(st, i As Integer) As Variant` | Value of column `i` of the current row: `Int64`, `Double`, `String` or `Nil`. |
| `Sub RunToEnd(st, names() As String, rows() As Variant, collect As Boolean)` | Executes the statement to the end. With `collect`, column names and values are collected. Error: `DatabaseException`. |
| `Function QuoteName(name As String) As String` | Puts a name in `"…"` and doubles inner `"`. |
