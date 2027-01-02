# Anomalies: deviations, limits, known bugs

Status 1.1.0 (2026-12-11). This lists everything in which tsbDBsqlite differs from the original (SQLite 3.56.0) or
the adapter from the former built-in `SQLiteDatabase` (tsbNeoBasic up to 0.43.0).
In addition, the known open bugs. From tsbNeoBasic 27.0.0 on, the adapter is the SQLite driver.

The numbers refer to the items in `ROADMAP.md`, where evidence and history are recorded. The risk
is assessed there as probability × impact, each low, medium or high.

**Principle:** What is missing reports an error. No wrong data is produced. Exceptions to this are
marked in **bold** in this document.

## 1. Open bugs

None. The last open bugs are fixed in 1.0.0:

| No. | What | Fix |
|---|---|---|
| 63 | `LIKE`, `GLOB` and `trim`/`ltrim`/`rtrim` with a character list took quadratic time for long text (100 000 characters: 10.8 s). | The text is split in one pass over the bytes. 1 000 000 characters now take well under 1 s. Invalid UTF-8 is read as in the original. |
| 66 | Adapter: `SaveRow`/`Update` and `RemoveRow`/`DeleteRecord` **silently changed nothing** for rows with a BLOB of valid UTF-8 (also an empty BLOB) or with text of invalid UTF-8. | The row is searched for with the type that was read. If it is not found (for instance because it was changed since it was read), an error is raised. |
| 67 | Adapter: `IsUtf8` did not check strictly. Surrogates, overlong forms and values above U+10FFFF were stored as TEXT and came back as U+FFFD when read (68). | Strict check according to RFC 3629; such bytes are stored as a BLOB. |

## 2. The library's own interface (`TsbSQLite`, `TsbStatement`, `TsbCursor`)

| Item | Behaviour |
|---|---|
| `TsbStatement.Step` after 101 | Stays at 101 until `Reset`. `sqlite3_step`, by contrast, restarts by itself, like the original. |
| `TsbSQLite.Changes` | Counts only `InsertRow`/`UpdateRow`/`DeleteRow`. For SQL use `SELECT changes()`. |
| `TsbSQLite.ExecuteSchema` | Older path from stage 2. `CREATE TEMP TABLE` there results in "temporary tables are not supported yet". It works via `Execute` or `Prepare`. |
| `TsbCursor` | The column functions without a row or after an abort raise an exception. In BASIC this is a `RuntimeException`. `TsbStatement` returns default values instead. |
| Open cursors and statements after a change (15, 28) | If a connection changes a table that an open `TsbCursor` or a running `SELECT` is reading, the latter aborts at the next step with code 4 "abort". The original continues reading. Risk medium × minor. Remedy: read the whole result first, then change. The adapter always does it this way. |
| Unusable connection | After an aborted commit (I/O error) all functions report code 21 until `Close`. At the next open the journal or log is processed. |
| `Fresh` | If the file is locked when properties are queried (`PageCount`, `ObjectNames` …), the last known state is returned with `ErrorCode` 5. |
| Empty row (18) | `InsertRow` with `{}`/`[]` inserts `DEFAULT VALUES`. This is a deliberate decision. |

## 3. C interface `sqlite3_*` (8, 11, 49, 64)

| Item | Behaviour | Risk |
|---|---|---|
| Scope | 75 functions. All others are missing, e.g. `create_function`, `value_*`, `result_*`, `backup_*`, `blob_*`, `*16`, `mprintf`, `config`, hooks. A program that needs one of them does not start (missing symbol). | medium × medium (for "every program runs without changes") |
| Variadic functions (8) | `sqlite3_mprintf`, `sqlite3_config`, `sqlite3_db_config` cannot be declared in tsbNeoBasic. They are missing. | medium × medium |
| **Busy timeout default (64)** | Without `sqlite3_busy_timeout` a connection waits **5000 ms** for locks. The original does not wait at all and reports `SQLITE_BUSY` immediately. Programs with their own retry loop therefore wait longer. With `sqlite3_busy_timeout(db, 0)` the library behaves like the original. | low × minor |
| `sqlite3_extended_errcode` | Returns the primary code (19 instead of 2067 etc.). | low × minor |
| `sqlite3_busy_handler` | The function is not called. `NULL` means not to wait, otherwise it waits 5000 ms. | low × minor |
| `sqlite3_interrupt` | Does nothing. | low × minor |
| `sqlite3_sourceid` | Its own text instead of date and checksum. | low × minor |
| `sqlite3_prepare_v3` | `prepFlags` is ignored. | low × minor |
| `sqlite3_open_v2` | `zVfs` and most flags and URI parameters are ignored (see [c-api.en.md](c-api.en.md)). | low × minor |
| `:memory:`, `""`, `mode=memory` | A temporary file instead of main memory. It is deleted on closing, but remains after a crash. | low × minor |
| libffi | Callbacks (`exec`) and destructors need libffi. If it is missing, `exec` with a callback reports an error and destructors are not called (memory leak in the caller). | low × medium |
| Replacing `libsqlite3.so.0` (11) | Not checked with a third-party program. The library is about 13 MB in size. | low × minor |
| Handles | Are checked numbers, not pointers. A wrong handle results in `MISUSE` instead of a crash. This is an improvement. | – |

## 4. SQL

### What is missing (error message, no wrong data)

| No. | What |
|---|---|
| 65 | Math functions (`sqrt`, `pow`, `floor`, `ceil`, `ln`, `log`, `exp`, `pi`, `mod`, `trunc`, `sin` … – present in the usual builds of the original); `unhex`; `sqlite_source_id`; `sqlite_compileoption_used/get`; `sqlite_offset` |
| 65 | `UPDATE … FROM`; `ORDER BY` in aggregates (`group_concat(x ORDER BY y)`); parenthesised joins `FROM (a JOIN b)` |
| 23 | `EXPLAIN` without `QUERY PLAN`; custom collations; `REGEXP`/`MATCH` |
| 39 | `ALTER TABLE … ADD/DROP CONSTRAINT`, `ALTER COLUMN` |
| Stage 7 | virtual tables: FTS5, R-Tree, `CREATE VIRTUAL TABLE`. Such tables in existing files cannot be read. |
| 47 | `journal_mode` `truncate`/`persist`/`memory`/`off`; `locking_mode = exclusive`; `secure_delete = 1` |
| 43 | `RETURNING` on a view with `INSTEAD OF` |
| 48 | TEMP triggers on tables of another database |
| 34 | Arguments of `json_each`/`json_tree` that use a later table in the `FROM` |
| – | `INTERSECT`/`EXCEPT` in the first part of a recursive CTE |

### Writing is rejected (14)

The following targets cannot be written to:

- files with `auto_vacuum`
- files with a schema format below 4
- direct changes to `sqlite_schema`
- virtual tables

Reading works for the first two. The message is clear. (Tables with triggers and views have been
writable since stage 5d.)

### Result differs from the original

| No. | Deviation | Risk |
|---|---|---|
| 44 | **`OR REPLACE` (also upsert with `REPLACE`) does not check displaced rows against foreign keys and triggers no `ON DELETE` action.** Child rows can afterwards point to a deleted row. | low × medium |
| 43 | **`OR REPLACE` deletes displaced rows without a `DELETE` trigger**, even with `recursive_triggers = ON`. The conflict rule of the triggering statement does not apply to the statements in the trigger. | low × minor |
| 44 | When searching for child rows, the affinity of the child column applies instead of that of the parent column. This only has an effect with mixed types. | low × minor |
| 48 | **`COMMIT` across several files (`ATTACH`) is not atomic.** There is no super-journal. A crash in the middle of the commit can leave one file committed and the other not. | low × medium |
| 48 | Foreign keys search for tables without a schema in all databases. Qualified names in views and triggers are allowed (the original rejects them). `REINDEX schema.x` does not affect attached databases. | low × minor |
| 33 | With `ON CONFLICT (…) WHERE …` it is not checked whether the `WHERE` includes that of the partial index. Targets via expression indexes are not recognised. | low × minor |
| 35 | `SELECT *` over sources with the same name without an alias returns columns instead of "ambiguous column name". | low × minor |
| 36 | A JSON value remains JSON even through a materialised subquery. | low × minor |
| 37 | With wrongly used window functions a different, more precise error message is returned. | low × minor |
| 38 | Sliding window frames are recalculated for every row. With `REAL` sums the last digit can differ. With equal sort values the sort is stable. | low × minor |
| 39, 41 | A few special cases with `ALTER TABLE … RENAME` (quotes in `DEFAULT`/indexes, message texts). | low × minor |
| 44 | "foreign key mismatch" and a missing parent table are only reported at the first `Step`, not already when preparing. | low × minor |
| 47 | `EXPLAIN QUERY PLAN` shows the library's own plan. `wal_checkpoint` always works like `PASSIVE`; the number of log frames differs. `optimize` does nothing. `cache_size`, `temp_store` and `journal_size_limit` have no effect. `table_info` without a schema searches only in `main`. | low × minor |
| 58 | The depth limit of 1000 already takes effect at about 999 for parentheses and functions. With very deep expressions the error path takes up to 1 s. | low × minor |
| 62 | Joins over more than 64 tables are executed (the original rejects them). 100 000 `UNION ALL` parts result in "out of memory" instead of "too many terms". | low × minor |
| 25 | Without `ORDER BY` the row order can differ. Bare columns in aggregates come from the last row of the group. SQL defines neither. | – |
| 32 | Where 3.54 and 3.56 differ (`printf('%#05x')`, modifier `'+24:00'`, `ALTER TABLE` special cases), 3.56 applies. | – |

### Running time and memory

| No. | Behaviour | Risk |
|---|---|---|
| 24 | Indexes are not used for `ORDER BY`, `OR` and expressions. | low × minor |
| 16 | All changed pages of a transaction are held in memory until the commit. | low × medium |
| 26 | `UPDATE`/`DELETE` first collect all affected rowids. `INSERT … SELECT` first reads all source rows. | low × minor |
| 40 | `DROP COLUMN` and `VACUUM` hold the data in memory. `VACUUM` keeps the page size, but carries over neither reserved bytes nor `auto_vacuum`. | low × minor |
| 17 | The file only shrinks through `VACUUM`. There is no `auto_vacuum`. | low × minor |
| 43 | Trigger programs are prepared again on every run. | – |
| 12 | Memory errors are ruled out, logic errors remain possible (wrong result, endless loop, high memory demand). Countermeasures: the limits from [sql.en.md](sql.en.md#limits) and fuzz tests. | – |

## 5. Files, locks, multiple processes

| No. | Behaviour | Risk |
|---|---|---|
| 5 | The locks and `fsync` for Windows and macOS are implemented, from 1.1.0 also for Android (Linux branches, `errno` via `__errno`) and iOS (macOS branches). Checked: simulated on Linux and under Wine. **Not** checked: real Windows and macOS computers, Android and iOS devices, ARM hardware, power failure. Up to 1.0.x Android and iOS ran without locks and without `fsync` (substitute via `BinaryStream`). | low × high |
| 20 | Busy timeout default 5000 ms. There is no custom busy handler (callback). | low × minor |
| 21 | Network file systems (NFS, SMB) are not checked. There the locks depend on the file system, as with the original. | low × medium |
| 22 | A WAL commit that aborts after writing the frames counts, as in the original. | – |
| 48 | TEMP databases and `ATTACH ''`/`':memory:'` are temporary files (`tsbdbsqlite-temp-…`, `tsbdbsqlite-attach-…`). They remain after a crash. That they are deleted on closing is not proven by a test. | low × minor |
| Adapter | (up to tsbNeoBasic 0.43.0) Do not open the same file in the same program with the built-in `SQLiteDatabase` and with this adapter at the same time. From 27.0.0 on the built-in class no longer exists. | low × high |

## 6. Encryption (56)

In detail in [verschluesselung.en.md](verschluesselung.en.md).

| Behaviour | Risk |
|---|---|
| Own format, readable only with this library (intended). Not compatible with files of the built-in class or of SQLCipher. | – |
| Page size, journal mode and file size remain visible. | low × minor |
| Replaying old, genuine page versions is not detected. | low × medium |
| The password and the HMAC key are held as `String` in the framework and cannot be securely erased. | low × medium |
| No `PRAGMA key`/`rekey`. No `ATTACH` of an encrypted file. | low × minor |
| `Encrypt`/`Decrypt`/`rekey` do not check whether other connections are open. If the process aborts between the renames, there are two files. | low × medium |

## 7. Adapter (`SQLiteDatabase` and co.) compared with the built-in class

| Item | Behaviour | Risk |
|---|---|---|
| 51 | **`For Each row In rs`** did not work up to tsbNeoBasic 0.43.0 (the program ended without a message, cause in the framework). **Fixed in tsbNeoBasic 27.0.0** (anomaly A-188 there); with 0.43.0: `TsbRowSet(rs).Rows` or `While Not rs.AfterLastRow`. | low × medium |
| `EditRow`/`SaveRow`/`RemoveRow` | Only for `SELECT … FROM tabelle [WHERE/ORDER BY/LIMIT]`, and only with real column names without an alias. The row is found by all values that were read, each with the type that was read: with identical rows the first one. If the row has changed in the meantime or has been deleted, `DatabaseException` "the row was not found …" is raised (up to 0.7.1: silently nothing, item 66). It does not work with `WITHOUT ROWID`. | low × minor |
| Changing a BLOB column with a `String` (66) | A new value of valid UTF-8 is stored as TEXT (rule "according to the value"), also in a column that previously held a BLOB. | low × minor |
| Reading text with invalid UTF-8 or NUL bytes (68), only with the DLL | Arrives with U+FFFD in place of the invalid bytes and ends at the first NUL byte. With the source package the bytes arrive unchanged. If the column is changed, U+FFFD is in the file afterwards. The real bytes are returned by `TsbStatement.ColumnBlob`. The row is found by its real bytes. | low × minor |
| Result in memory | `SelectSQL` reads **all** rows at once. With very large results the memory demand is high. In return the result holds no lock. | low × medium |
| BLOB when reading | Comes back as a `String` with bytes, not as a `MemoryBlock`. `StringValue` and `NativeValue` return the bytes. | low × minor |
| Writing a `String` with invalid UTF-8 | Is stored as a **BLOB**. | – |
| `IsUtf8` (67) | Since 1.0.0 strict according to RFC 3629: overlong forms, surrogates and values above U+10FFFF count as invalid and are stored as a BLOB (up to 0.7.1 as TEXT). | – |
| `Date`/`DateTime` | Are stored as `YYYY-MM-DD HH:MM:SS`, as is usual in SQLite. | – |
| `Currency` | Is stored as REAL and loses exactness in the process. | low × minor |
| Error codes | SQLite codes. Constraint errors are 19, not 1. | – |
| `ColumnAt` out of range | `OutOfBoundsException`. | – |
| `RemoveRow` | Also removes the row from the result (`RowCount` decreases). | – |
| `ExecuteSQL` with values | Executes only the **first** statement of the text. The rest is skipped without a message. Without values all of them run. | low × medium |
| `Prepare` | The text is only prepared at the first execution. A syntax error therefore shows up there. | – |
| `BackUp` | Runs synchronously and in one go via `VACUUM INTO`. `period` is ignored, `Progress` is not called. Up to 1.0.x the destination file was deleted first; **fixed in 1.1.0**: the copy is created in a temporary file and replaces the destination only when it is complete. | – |
| `CreateBlob`/`OpenBlob` | Did not exist up to 1.0.x; present **from 1.1.0** (`SQLiteBlob`). The value is held entirely in memory when opened; `Write` stores the whole value every time. | low × minor |
| `LibraryVersion` | `"3.56.0"`, the compatible SQLite version, not the version of tsbDBsqlite. | – |
| `BusyTimeout` | Property only in the adapter, default 5000 ms. | – |
| `FieldSchema` | `Length` is always 0. `FieldType` is derived from the declared type (see [adapter.en.md](adapter.en.md#schema)). | low × minor |
| `DatabaseFile = Nil` | Private database in a temporary file. `Encrypt` does not work there. | – |

## 8. Platforms

| Platform | Status 1.0.0 |
|---|---|
| Linux x64 | all tests passed (see [README.en.md](README.en.md#test-evidence-100)) |
| Linux arm64, armhf | built, **not** tested on hardware |
| Windows x64 | built. Passed under Wine up to 0.6.1. **0.7.1 and 1.0.0 not yet run under Wine** (`tests/wine.sh`). Real Windows not tested. |
| macOS x64, arm64 | built. The locking logic is simulated on Linux. **Not** tested on real hardware. |
