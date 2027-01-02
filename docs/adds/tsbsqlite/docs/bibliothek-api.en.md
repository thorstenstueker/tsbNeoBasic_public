# Interface of the library

The library exports three classes: `TsbSQLite` (connection), `TsbStatement` (prepared
SQL statement) and `TsbCursor` (rows of a table without SQL). Every class is reachable in two ways:

- **In BASIC** as `TsbSQLite`, `TsbStatement` and `TsbCursor`: in the code release directly (the
  classes from `API/` are part of the program), with the DLL via the generated module
  `tsbDBsqliteLibrary` (file `build/<Ziel>/tsbDBsqliteLibrary.tsbnb`; there also reachable with the module name
  `tsbDBsqliteLibrary.TsbSQLite`). Written without module names, the code runs with
  both forms. Texts arrive through the DLL as a C string (item 68).
- **In C** via `tsbDBsqlite.h`. The functions are named `<Klasse>_<Methode>(self, …)`.

In addition there is the SQLite interface `sqlite3_*`, see [c-api.en.md](c-api.en.md).

## General rules

### Types

| BASIC (in the module) | C | Remark |
|---|---|---|
| `Int64` | `int64_t` | All integer results. Error codes come back as `Int64` in BASIC. |
| `Int32` | `int32_t` | Parameters `ms`, `v`, `point` and the indexes of `TsbStatement`. |
| `Boolean` | `uint8_t` (0/1) | |
| `String` | `const char *` (input) / `char *` (result) | Always UTF-8. |
| `MemoryBlock` | `const void *` + `int64_t size` / `void *` + `int64_t *size` | BLOBs. |
| `String()` | `char **` + `int64_t *count` | Lists of names. |
| Class | `TsbSQLiteRef`, `TsbStatementRef`, `TsbCursorRef` | Handles. |

### Errors

- The functions report errors through their return value: `False`, `""`, `Nil`/`NULL` or an
  error code. `ErrorCode` and `ErrorMessage` of the object then say what was wrong.
- A successful call resets `ErrorCode` to 0.
- A few functions raise an exception in the library, for example the column functions
  of a closed `TsbCursor`. In BASIC this exception arrives as a **`RuntimeException`**.
  `Message` then contains the text, `ErrorNumber` the number. In C the function returns 0/`NULL`,
  `tsbDBsqlite_LastError()` returns the text and `tsbDBsqlite_LastErrorNumber()` the number. Both
  apply per thread.

### Error codes

The codes are the same as in SQLite:

| Code | Name | Meaning |
|---|---|---|
| 0 | OK | no error |
| 1 | ERROR | SQL error, missing table, syntax error, limit exceeded |
| 2 | INTERNAL | internal error of the library (should not occur; please report) |
| 3 | PERM | no permission |
| 4 | ABORT | abort, e.g. an open cursor after a change (item 15) |
| 5 | BUSY | file locked, "database is locked" after the busy timeout has expired |
| 6 | LOCKED | table locked in the same connection |
| 7 | NOMEM | memory limit (`hard_heap_limit`) exceeded |
| 8 | READONLY | writing to a read-only connection |
| 10 | IOERR | input/output error |
| 11 | CORRUPT | file damaged ("database disk image is malformed") |
| 12 | NOTFOUND | not found |
| 13 | FULL | disk full |
| 14 | CANTOPEN | file cannot be opened |
| 15 | PROTOCOL | locking protocol disturbed |
| 17 | SCHEMA | schema has changed |
| 18 | TOOBIG | text or BLOB too large (over 1 000 000 000 bytes) |
| 19 | CONSTRAINT | `UNIQUE`, `NOT NULL`, `CHECK`, `FOREIGN KEY` violated |
| 20 | MISMATCH | data type does not fit (e.g. rowid not an integer) |
| 21 | MISUSE | misuse: connection not open, unusable after an error, wrong handle |
| 22 | NOLFS | |
| 23 | AUTH | |
| 25 | RANGE | parameter or column index out of range |
| 26 | NOTADB | not a database file or wrong password |
| 100 | ROW | `Step`: a row is ready |
| 101 | DONE | `Step`: the statement is finished |

### Column types

`ColumnType` returns these values: 1 integer, 2 floating point, 3 text, 4 BLOB, 5 NULL.

### Rules for C

- **Texts returned by the library** (`char *`) belong to the caller. The caller releases them with
  `tsbDBsqlite_FreeString`.
- Every text function has a variant `…Buf(…, char *buf, int64_t size)`. It writes at most
  `size - 1` bytes and a terminating NUL into the buffer and never splits a UTF-8 character. It
  returns the full length without the NUL, or -1 on an error. With `buf = NULL` and `size = 0`
  only the length is queried.
- **BLOBs** (`void *` + `size`) and arrays are released by the caller with `tsbDBsqlite_FreeArray`.
  Lists of texts (`char **` + `count`) are released with `tsbDBsqlite_FreeStringArray(p, count)`.
- **Handles**: `TsbSQLite_New()` creates a connection. `<Klasse>_Release` releases a handle,
  `<Klasse>_Retain` increases its counter. Handles returned by the library (`Prepare`,
  `OpenTable`) must also be released by the caller with `Release`.
- **Threads**: calls from any threads are allowed. Using one object from several
  threads at the same time has not been tested (unchecked); we recommend one connection per thread.
- `tsbDBsqlite_Poll(ms)` lets timers and threads of the library run between the calls. The
  database itself does not need it.

### Module `tsbDBsqliteLibrary` (BASIC)

- `Sub Poll(ms As Int32 = 0)` corresponds to `tsbDBsqlite_Poll`.
- The module also contains `Declare` wrappers for the `sqlite3_*` functions (`LibVersion`, `Open`,
  `OpenV2`, `PrepareV2`, `StepStmt`, `ResetStmt`, `Exec` …), with `Ptr` parameters as in C. For
  BASIC programs the classes are more convenient. The wrappers are mainly suited for tests.
- The library is searched for at runtime. It lies in the `Libs` folder next to the program or
  next to the executable file.

---

## Class `TsbSQLite` – a connection

A connection to a database file. Several connections and programs can use the same file
at the same time, including the original. The following applies to the locks:

- A connection waits up to the busy timeout (default 5000 ms) for the others. After that it
  reports code 5.
- Only one connection at a time may write.
- In WAL mode, reading runs in parallel with writing. In rollback mode it is locked
  during the commit.

### Construction and release

| BASIC | C | Description |
|---|---|---|
| `New tsbDBsqliteLibrary.TsbSQLite` | `TsbSQLiteRef TsbSQLite_New(void)` | New, not yet opened connection. |
| (automatic) | `TsbSQLite_Release(db)` | Releases the connection. An open file is closed in the process. |

### Library information (Shared)

| BASIC | C | Description |
|---|---|---|
| `Shared Function Version() As String` | `char *TsbSQLite_Version(void)` | Version of the library, e.g. `"1.0.0"`. |
| `Shared Function CipherSelfTest() As String` | `char *TsbSQLite_CipherSelfTest(void)` | Checks XChaCha20, HMAC-SHA256 and PBKDF2 against the published test vectors and the page format. Returns `""` if everything is correct, otherwise the errors, one per line. Useful once at program start. |
| `Shared Sub TestSetLockStrategy(mode As String)` | `void TsbSQLite_TestSetLockStrategy(const char *mode)` | **For tests only.** On 64-bit Linux, files opened from now on use the locking protocol of macOS (`"process"`) or Windows (`"windows"`) instead of that of Linux (`""`). A release build ignores the call. |

### Opening, creating, closing

| BASIC | C | Description |
|---|---|---|
| `Function Open(path As String) As Boolean` | `TsbSQLite_Open` | Opens an existing file for reading and writing. If the file is write-protected, it is opened read-only. A previously open file is closed. Errors: 14 (missing or cannot be opened), 26 (not a database or wrong password), 11 (damaged), 5 (locked). |
| `Function OpenReadOnly(path As String) As Boolean` | `TsbSQLite_OpenReadOnly` | Opens for reading only. Write attempts return code 8. |
| `Function Create(path As String) As Boolean` | `TsbSQLite_Create` | Opens the file. If it is missing, an empty database is created. With a password set (`SetKey`), a new file is created encrypted. |
| `Sub Close()` | `TsbSQLite_Close` | Closes the file. An open transaction is rolled back, and all statements and cursors of this connection become unusable. Calling it several times is allowed. |
| `Function IsOpen() As Boolean` | `TsbSQLite_IsOpen` | True if a file is open. |
| `Function IsReadOnly() As Boolean` | `TsbSQLite_IsReadOnly` | True if the connection may only read. |
| `Sub SetBusyTimeout(ms As Int32)` | `TsbSQLite_SetBusyTimeout` | Waiting time in milliseconds for locks of other connections, default 5000. Takes effect immediately and at the next `Open`. 0 means not to wait. |
| `Sub TestSetCrashPoint(point As Int32)` | `TsbSQLite_TestSetCrashPoint` | **For tests only.** The next commit stops as in a crash: 1 after the journal or the log frames, 2 after half of the pages. The connection is unusable afterwards. A release build ignores the call. |

### Encryption

See [verschluesselung.en.md](verschluesselung.en.md).

| BASIC | C | Description |
|---|---|---|
| `Sub SetKey(key As String)` | `TsbSQLite_SetKey` | The password for the **next** `Open`/`Create`. `""` means unencrypted. With a wrong password `Open` returns False, code 26. |
| `Function IsEncrypted() As Boolean` | `TsbSQLite_IsEncrypted` | True if the open database is encrypted. |
| `Function Encrypt(newKey As String) As Boolean` | `TsbSQLite_Encrypt` | Encrypts the open database with `newKey` or changes its password. `""` decrypts it. The database is rewritten into a second file, which then replaces the first. Afterwards the connection is open again with the new password. Conditions: no transaction open, other connections to the file closed (this is not checked). A temporary database cannot be encrypted. |
| `Function Decrypt() As Boolean` | `TsbSQLite_Decrypt` | Removes the encryption, like `Encrypt("")`. |

### Transactions

Without a transaction every change is committed on its own.

| BASIC | C | Description |
|---|---|---|
| `Function BeginTransaction() As Boolean` | `TsbSQLite_BeginTransaction` | Begins a transaction, like `BEGIN`. |
| `Function Commit() As Boolean` | `TsbSQLite_Commit` | Commits the transaction. With code 5 (locked) the transaction stays open: call `Commit` again or `Rollback`. |
| `Function Rollback() As Boolean` | `TsbSQLite_Rollback` | Discards the transaction. |
| `Function InTransaction() As Boolean` | `TsbSQLite_InTransaction` | True if a transaction is open. This also applies to one begun with SQL `BEGIN`. |

### Executing SQL

| BASIC | C | Description |
|---|---|---|
| `Function Prepare(sql As String) As TsbStatement` | `TsbStatementRef TsbSQLite_Prepare(db, sql)` | Prepares the **first** statement of the text. The rest is returned by `TsbStatement.Tail`. On an error `Nil`/`NULL` is returned and `ErrorCode`/`ErrorMessage` are set. A text without a statement (empty, only a comment) gives a statement that does nothing. Always bind values via parameters (`?`, `:name`), never insert them into the text. |
| `Function Execute(sql As String) As Boolean` | `TsbSQLite_Execute` | Executes **all** statements of the text one after another. The rows of a `SELECT` are discarded. Stops at the first error. Statements before it remain in effect if no transaction is open. Without parameters, therefore only for fixed SQL text. |
| `Function ExecuteSchema(sql As String) As Boolean` | `TsbSQLite_ExecuteSchema` | Executes a schema statement (`CREATE TABLE`, `CREATE [UNIQUE] INDEX`, `DROP TABLE`, `DROP INDEX` and further `CREATE`/`DROP`/`ALTER`). Dates from stage 2. Today `Execute` is the general way. |
| `Function TotalChanges() As Int64` | `TsbSQLite_TotalChanges` | Number of rows changed since opening, by SQL and by the row functions. |
| `Function LastInsertRowid() As Int64` | `TsbSQLite_LastInsertRowid` | rowid of the most recently inserted row of this connection. |
| `Function Changes() As Int64` | `TsbSQLite_Changes` | Rows changed by the last `InsertRow`/`UpdateRow`/`DeleteRow` (0 or 1). **Not** for SQL statements; use `SELECT changes()` for those. |

### Rows without SQL (stage 2)

`InsertRow`, `UpdateRow` and `DeleteRow` change a row without SQL text. The values come as
JSON:

- An object `{"spalte": wert, …}` sets the named columns.
- An array `[wert, …]` sets all columns in table order.
- Allowed values are `null`, `true`/`false` (as 1/0), numbers, texts and BLOBs as
  `{"$blob": "hex"}`.
- The key `"rowid"` sets the rowid.
- `{}` or `[]` inserts a row of default values (`DEFAULT VALUES`).

| BASIC | C | Description |
|---|---|---|
| `Function InsertRow(tableName As String, rowJSON As String) As Boolean` | `TsbSQLite_InsertRow` | Inserts a row. `CHECK`, `UNIQUE`, `NOT NULL`, computed columns and indexes are observed. |
| `Function UpdateRow(tableName As String, rowid As Int64, rowJSON As String) As Boolean` | `TsbSQLite_UpdateRow` | Changes the named columns of the row with this rowid. Also returns True if the row does not exist; then `Changes` = 0. |
| `Function DeleteRow(tableName As String, rowid As Int64) As Boolean` | `TsbSQLite_DeleteRow` | Deletes the row. Also returns True if it does not exist; then `Changes` = 0. |

### Database properties

| BASIC | C | Description |
|---|---|---|
| `Function PageSize() As Int64` | `TsbSQLite_PageSize` | Page size in bytes. |
| `Function PageCount() As Int64` | `TsbSQLite_PageCount` | Number of pages. |
| `Function TextEncoding() As String` | `TsbSQLite_TextEncoding` | `"UTF-8"`, `"UTF-16le"` or `"UTF-16be"`. |
| `Function UserVersion() As Int64` | `TsbSQLite_UserVersion` | Like `PRAGMA user_version`. |
| `Function SetUserVersion(v As Int32) As Boolean` | `TsbSQLite_SetUserVersion` | Like `PRAGMA user_version = v`. |
| `Function ApplicationID() As Int64` | `TsbSQLite_ApplicationID` | Like `PRAGMA application_id`. |
| `Function SetApplicationID(v As Int32) As Boolean` | `TsbSQLite_SetApplicationID` | Like `PRAGMA application_id = v`. |
| `Function SchemaVersion() As Int64` | `TsbSQLite_SchemaVersion` | Like `PRAGMA schema_version`. |
| `Function UsesWal() As Boolean` | `TsbSQLite_UsesWal` | True in WAL mode. Then there are `<Datei>-wal` and `<Datei>-shm` next to the file. |
| `Function IntegrityCheck() As String` | `TsbSQLite_IntegrityCheck` | Like `PRAGMA integrity_check`: `"ok"` or the problems found, one per line. |

If the file happens to be locked during the query, these functions return the last known state,
and `ErrorCode` is 5.

### Schema

| BASIC | C | Description |
|---|---|---|
| `Function ObjectNames(typeName As String) As String()` | `char **TsbSQLite_ObjectNames(db, type, &count)` | Names of the objects of a type: `"table"`, `"index"`, `"view"`, `"trigger"`. `""` returns all. |
| `Function ObjectType(name As String) As String` | `TsbSQLite_ObjectType` | Type of an object, or `""` if there is none with this name. |
| `Function ObjectSQL(name As String) As String` | `TsbSQLite_ObjectSQL` | The `CREATE` statement of the object, or `""`. |
| `Function ColumnNames(tableName As String) As String()` | `TsbSQLite_ColumnNames` | Column names of the table. For an unknown table an empty list and code 1 "no such table". |
| `Function ColumnTypes(tableName As String) As String()` | `TsbSQLite_ColumnTypes` | The declared types of the columns, as in `CREATE TABLE`. |
| `Function OpenTable(tableName As String) As TsbCursor` | `TsbSQLite_OpenTable` | Cursor over all rows of a table in rowid order, without SQL. On an error `Nil`/`NULL`. |

### Error state

| BASIC | C | Description |
|---|---|---|
| `Function ErrorCode() As Int64` | `TsbSQLite_ErrorCode` | Code of the last error, 0 = no error. |
| `Function ErrorMessage() As String` | `TsbSQLite_ErrorMessage` | Text of the last error, in the wording of the original. |

After certain errors a connection is **unusable**: an aborted commit after an
I/O error or a test crash point. Then all functions report code 21 "the connection is
unusable after an error; close it". The remedy is `Close` and reopen. On opening, the
library processes a left-over journal or log like the original.

---

## Class `TsbStatement` – prepared statement

Created by `TsbSQLite.Prepare`. **Parameters are numbered from 1, result columns from 0.**

```basic
Dim st As tsbDBsqliteLibrary.TsbStatement = db.Prepare("SELECT a, b FROM t WHERE c > ?")
Call st.BindInteger(1, 10)
While st.Step = 100
  … st.ColumnText(0) …
Wend
st.Close
```

### Executing

| BASIC | C | Description |
|---|---|---|
| `Function Step() As Int64` | `TsbStatement_Step` | Executes the statement up to the next row. Return value 100: a row is ready. 101: the statement is finished. Any other value is an error code (`ErrorCode`, `ErrorMessage`). After 101 every further `Step` returns 101 again. For a new run call `Reset` first. (`sqlite3_step`, by contrast, starts over by itself after `SQLITE_DONE`, like the original.) |
| `Function Reset() As Int64` | `TsbStatement_Reset` | Back to the beginning. Bound values remain. Returns the code of the last `Step` error, otherwise 0. Releases the read lock. |
| `Function ClearBindings() As Int64` | `TsbStatement_ClearBindings` | Sets all parameters to NULL. |
| `Sub Close()` | `TsbStatement_Close` | Ends the statement and releases its read lock. After that only `Release` makes sense. Statements should be closed as soon as they are finished, otherwise a read lock holds up other writers. |

### Parameters (from 1)

| BASIC | C | Description |
|---|---|---|
| `Function BindNull(index As Int32) As Int64` | `TsbStatement_BindNull` | Bind NULL. |
| `Function BindInteger(index As Int32, v As Int64) As Int64` | `TsbStatement_BindInteger` | Bind an integer. |
| `Function BindDouble(index As Int32, v As Double) As Int64` | `TsbStatement_BindDouble` | Bind a floating-point number. |
| `Function BindText(index As Int32, v As String) As Int64` | `TsbStatement_BindText` | Bind text. In BASIC it is converted to UTF-8. |
| `Function BindBlob(index As Int32, v As MemoryBlock) As Int64` | `TsbStatement_BindBlob(st, i, ptr, size)` | Bind a BLOB. `Nil` binds an empty BLOB (unchecked). |
| `Function BindParameterCount() As Int64` | `TsbStatement_BindParameterCount` | Largest parameter index. |
| `Function BindParameterIndex(name As String) As Int64` | `TsbStatement_BindParameterIndex` | Index of `":name"`, `"@name"`, `"$name"` or `"?NNN"`. Include the prefix. 0 if the name does not exist. |
| `Function BindParameterName(index As Int32) As String` | `TsbStatement_BindParameterName` | Name of a parameter with prefix. `""` for a plain `?` and for an index out of range. |

The `Bind…` functions return:

- 0 on success.
- 25 (RANGE) for an index out of range.
- 21 (MISUSE) while the statement is running, that is, after a `Step` with 100 and before `Reset`.

### Results (from 0)

| BASIC | C | Description |
|---|---|---|
| `Function ColumnCount() As Int64` | `TsbStatement_ColumnCount` | Number of result columns, 0 for statements without a result. |
| `Function DataCount() As Int64` | `TsbStatement_DataCount` | Number of values in the current row, 0 without a row. |
| `Function ColumnName(index As Int32) As String` | `TsbStatement_ColumnName` | Name of the column: the alias or, as in the original, the text of the expression. |
| `Function ColumnDeclaredType(index As Int32) As String` | `TsbStatement_ColumnDeclaredType` | Declared type if the column is directly a table column, otherwise `""`. |
| `Function ColumnType(index As Int32) As Int64` | `TsbStatement_ColumnType` | 1 integer, 2 floating point, 3 text, 4 BLOB, 5 NULL. |
| `Function ColumnIsNull(index As Int32) As Boolean` | `TsbStatement_ColumnIsNull` | True for NULL. |
| `Function ColumnInteger(index As Int32) As Int64` | `TsbStatement_ColumnInteger` | Value as an integer. Converts like the original: text with a number at the beginning becomes the number, otherwise 0. |
| `Function ColumnDouble(index As Int32) As Double` | `TsbStatement_ColumnDouble` | Value as a floating-point number. |
| `Function ColumnText(index As Int32) As String` | `TsbStatement_ColumnText` | Value as UTF-8 text. Numbers are formatted as in SQLite, NULL gives `""`. |
| `Function ColumnBlob(index As Int32) As MemoryBlock` | `void *TsbStatement_ColumnBlob(st, i, &size)` | Value as bytes. In C release with `tsbDBsqlite_FreeArray`. |

Without a current row the column functions return default values (0, `""`, empty BLOB). An index
out of range sets `ErrorCode` 25 and also returns default values.

### Information

| BASIC | C | Description |
|---|---|---|
| `Function SQL() As String` | `TsbStatement_SQL` | Text of this statement. |
| `Function Tail() As String` | `TsbStatement_Tail` | SQL text after this statement. In this way several statements in one text can be prepared one after another. |
| `Function IsReadOnly() As Boolean` | `TsbStatement_IsReadOnly` | True if the statement does not change the database. |
| `Function IsBusy() As Boolean` | `TsbStatement_IsBusy` | True between the first `Step` and the end or `Reset`. |
| `Function ErrorCode() As Int64` | `TsbStatement_ErrorCode` | Code of the last error of this statement. |
| `Function ErrorMessage() As String` | `TsbStatement_ErrorMessage` | Text of the last error. |

---

## Class `TsbCursor` – rows of a table

Created by `TsbSQLite.OpenTable`. It reads all rows of a table in rowid order,
without SQL. It is the read path of stage 1. For new programs `Prepare` with `SELECT` is usually
better.

```c
TsbCursorRef c = TsbSQLite_OpenTable(db, "kunde");
while (TsbCursor_MoveNext(c)) { … TsbCursor_ColumnText(c, 0) … }
TsbCursor_Release(c);
```

| BASIC | C | Description |
|---|---|---|
| `Function MoveNext() As Boolean` | `TsbCursor_MoveNext` | To the next row; on the first call to the first one. False at the end or on an error (then `ErrorCode` ≠ 0). |
| `Function ColumnCount() As Int64` | `TsbCursor_ColumnCount` | Number of columns of the table. |
| `Function ColumnName(index As Int64) As String` | `TsbCursor_ColumnName` | Column name. |
| `Function ColumnDeclaredType(index As Int64) As String` | `TsbCursor_ColumnDeclaredType` | Declared type. |
| `Function ColumnType(index As Int64) As Int64` | `TsbCursor_ColumnType` | 1–5 as above. |
| `Function ColumnIsNull(index As Int64) As Boolean` | `TsbCursor_ColumnIsNull` | True for NULL. |
| `Function ColumnInteger(index As Int64) As Int64` | `TsbCursor_ColumnInteger` | Value as an integer. |
| `Function ColumnDouble(index As Int64) As Double` | `TsbCursor_ColumnDouble` | Value as a floating-point number. |
| `Function ColumnText(index As Int64) As String` | `TsbCursor_ColumnText` | Value as text. |
| `Function ColumnBlob(index As Int64) As MemoryBlock` | `TsbCursor_ColumnBlob(c, i, &size)` | Value as bytes. |
| `Function Rowid() As Int64` | `TsbCursor_Rowid` | rowid of the current row. |
| `Function ErrorCode() As Int64` | `TsbCursor_ErrorCode` | Code of the last error. |
| `Function ErrorMessage() As String` | `TsbCursor_ErrorMessage` | Text of the last error. |

**Unlike `TsbStatement`:**

- The column functions without a current row or on an aborted cursor **raise an
  exception**. In BASIC this is a `RuntimeException`, in C a return value 0/`NULL` with
  `tsbDBsqlite_LastError`. The same presumably applies to an index out of range (unchecked).
- If the same or another connection changes the table, the cursor aborts at the next
  `MoveNext` with code 4 (item 15).
- Computed columns (`VIRTUAL`) are returned computed.
