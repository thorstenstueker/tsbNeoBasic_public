# The SQLite C interface (`sqlite3_*`)

The library exports 75 functions with the names, parameters, return codes and
lifetimes of `sqlite3.h`. They are in `tsbDBsqlite.h`, lines 45–119, and are implemented in
`CApi/SqliteCApi.tsbnb`. A C program that uses only these functions runs with tsbDBsqlite without
changes.

## Using it

- **Recompiling:** link the program against `libtsbDBsqlite.so` / `tsbDBsqlite.dll` (`tsbDBsqlite.lib`)
  / `libtsbDBsqlite.dylib` instead of `libsqlite3`. Include `tsbDBsqlite.h` instead of `sqlite3.h`.
  The handles there are `void *`, that is, not `sqlite3 *` and `sqlite3_stmt *`. Your own
  `typedef`s or casts are needed.
- **Replacing without recompiling (Linux):** put a copy or a link
  `libsqlite3.so.0 → libtsbDBsqlite.so` into a folder from `LD_LIBRARY_PATH`. This has not been
  checked with a third-party program (item 11). If the program calls a function that is missing here,
  it does not start (missing symbol).
- **Requirement for callbacks and destructors:** libffi (`libffi.so.8`) must be on the computer.
  See "Callbacks" below.

## Safety of the handles

`sqlite3 *` and `sqlite3_stmt *` are not memory addresses but **numbers** that the
library checks. A wrong, foreign or already released handle results in `SQLITE_MISUSE` (21)
instead of a crash. The library uses pointers to the caller's memory (SQL text, bound values,
output parameters) like the original. It cannot detect wrong pointers there.

## Library

| Function | Behaviour |
|---|---|
| `const char *sqlite3_libversion(void)` | `"3.56.0"`. |
| `int sqlite3_libversion_number(void)` | `3056000`. |
| `const char *sqlite3_sourceid(void)` | `"tsbDBsqlite 1.0.0 (SQLite 3.56.0 compatible, memory safe)"`. **Unlike the original**, which returns date and checksum here. |
| `int sqlite3_threadsafe(void)` | `1` (serialised: calls run one after another under the lock of the runtime). |
| `int sqlite3_initialize(void)`, `int sqlite3_shutdown(void)` | Do nothing, `SQLITE_OK`. |
| `void *sqlite3_malloc(int n)`, `sqlite3_malloc64(sqlite3_uint64 n)` | `malloc` of the C library. `NULL` for n ≤ 0. |
| `void *sqlite3_realloc(void *p, int n)`, `sqlite3_realloc64` | `realloc`. For n ≤ 0, `p` is released and `NULL` returned. |
| `void sqlite3_free(void *p)` | `free`. `NULL` is allowed. Also releases the error message of `sqlite3_exec`. |
| `const char *sqlite3_errstr(int rc)` | English text for the code, as in the original. |
| `int sqlite3_complete(const char *sql)` | 1 if the text ends with a complete statement (`;` outside of texts, comments and trigger bodies). |

## Connections

| Function | Behaviour |
|---|---|
| `int sqlite3_open(const char *filename, sqlite3 **ppDb)` | Like `sqlite3_open_v2(filename, ppDb, READWRITE \| CREATE, NULL)`. |
| `int sqlite3_open_v2(const char *filename, sqlite3 **ppDb, int flags, const char *zVfs)` | See the list below the table. |
| `int sqlite3_close(sqlite3 *)` | Closes the connection. If statements are still open, `SQLITE_BUSY` "unable to close due to unfinalized statements …" is returned, as in the original. `NULL` is allowed. |
| `int sqlite3_close_v2(sqlite3 *)` | Like `close`. Open statements keep the connection as a "zombie" until the last one has been ended with `finalize`. |
| `int sqlite3_key(sqlite3 *, const void *pKey, int nKey)` | Sets the password, directly after `sqlite3_open`. The file is reopened with the key, a new file is encrypted. With a wrong key the first statement reports `SQLITE_NOTADB` (26). With open statements `SQLITE_MISUSE` is returned. |
| `int sqlite3_key_v2(sqlite3 *, const char *zDbName, const void *pKey, int nKey)` | Like `key`, but only for the main database (`zDbName` `NULL` or `"main"`). |
| `int sqlite3_rekey(sqlite3 *, const void *pKey, int nKey)` | Changes the password. An empty key decrypts. The file is rewritten and replaced. With open statements `SQLITE_BUSY` is returned, on a temporary database an error. Other connections must be closed. |
| `int sqlite3_rekey_v2(…, const char *zDbName, …)` | Like `rekey`, only `"main"`. |

`sqlite3_open_v2` in detail:

- **Flags:** `READONLY` (1), `READWRITE` (2), `CREATE` (4), `URI` (0x40), `MEMORY` (0x80).
  Exactly one of `READONLY` and `READWRITE` must be set, otherwise `SQLITE_MISUSE` is returned.
  Other flags (`NOMUTEX`, `FULLMUTEX`, `SHAREDCACHE` …) are ignored.
- **URI:** with `SQLITE_OPEN_URI` and a name `file:…`, the path and `mode=ro`, `mode=rw` and
  `mode=memory` are evaluated. Other parameters are ignored, for example `cache`, `immutable`
  and `vfs`.
- **Temporary database:** `""`, `":memory:"`, `mode=memory` and `SQLITE_OPEN_MEMORY` open a
  private database in a **temporary file** (`tsbdbsqlite-mem-…`). `close` deletes it.
- **`zVfs`** is ignored.
- **File damaged or not a database:** opening succeeds, as in the original. The first
  statement reports the error (11 or 26).
- `*ppDb` is also set on an error and must be released with `sqlite3_close`, as in the
  original.

## Errors and state

| Function | Behaviour |
|---|---|
| `const char *sqlite3_errmsg(sqlite3 *)` | Text of the last error, valid until the next call on the connection. A wrong handle gives "bad parameter or other API misuse", `NULL` gives "out of memory". |
| `int sqlite3_errcode(sqlite3 *)` | Code of the last error. |
| `int sqlite3_extended_errcode(sqlite3 *)` | **Deviation:** returns the primary code, e.g. 19 instead of 2067 for `UNIQUE` (item 49). |
| `int sqlite3_extended_result_codes(sqlite3 *, int onoff)` | Is accepted, without effect. |
| `int sqlite3_busy_timeout(sqlite3 *, int ms)` | Waiting time for locks. 0 means not to wait. **Deviation:** without a call the connection waits 5000 ms, the original not at all (item 64). |
| `int sqlite3_busy_handler(sqlite3 *, int (*)(void *, int), void *)` | **Deviation:** the function is remembered but not called. `NULL` means not to wait. Any other function means waiting as with `busy_timeout(5000)` (item 49). |
| `int sqlite3_changes(sqlite3 *)`, `sqlite3_int64 sqlite3_changes64(sqlite3 *)` | Rows changed by the last `INSERT`/`UPDATE`/`DELETE` statement. |
| `int sqlite3_total_changes(sqlite3 *)`, `sqlite3_total_changes64` | Rows since opening. The 32-bit form returns the lower 31 bits. |
| `sqlite3_int64 sqlite3_last_insert_rowid(sqlite3 *)` | rowid of the most recently inserted row. |
| `void sqlite3_set_last_insert_rowid(sqlite3 *, sqlite3_int64)` | Sets this value. |
| `int sqlite3_get_autocommit(sqlite3 *)` | 1 without an open transaction, otherwise 0. |
| `const char *sqlite3_db_filename(sqlite3 *, const char *zDbName)` | Path of the database `"main"`, `"temp"` or an attached one. `""` for a temporary one, `NULL` if there is none with this name. |
| `int sqlite3_db_readonly(sqlite3 *, const char *zDbName)` | 1 read-only, 0 writable, -1 no such database. |
| `void sqlite3_interrupt(sqlite3 *)` | **Deviation:** does nothing. A running statement runs to the end (item 49). |
| `int sqlite3_is_interrupted(sqlite3 *)` | Always 0. |

## Statements

| Function | Behaviour |
|---|---|
| `int sqlite3_prepare_v2(sqlite3 *, const char *sql, int nByte, sqlite3_stmt **, const char **pzTail)` | Prepares the first statement. `nByte < 0` means up to the NUL. `*pzTail` points behind the statement into the caller's text. A text without a statement gives `*ppStmt = NULL` and `SQLITE_OK`, as in the original. |
| `sqlite3_prepare_v3(…, unsigned prepFlags, …)` | Like `v2`. `prepFlags` is ignored. |
| `sqlite3_prepare(…)` | Like `v2`. |
| `int sqlite3_step(sqlite3_stmt *)` | `SQLITE_ROW` (100), `SQLITE_DONE` (101) or an error code. After `SQLITE_DONE` a further call starts over, as in the original. |
| `int sqlite3_reset(sqlite3_stmt *)` | Back to the beginning. Returns the code of the last failed `step`, otherwise 0. Bindings remain. |
| `int sqlite3_finalize(sqlite3_stmt *)` | Releases the statement. `NULL` is allowed. Afterwards the handle is invalid, any further use results in `MISUSE`. |
| `int sqlite3_clear_bindings(sqlite3_stmt *)` | All parameters to NULL. |
| `const char *sqlite3_sql(sqlite3_stmt *)` | Text of the statement. |
| `sqlite3 *sqlite3_db_handle(sqlite3_stmt *)` | The connection. |
| `int sqlite3_stmt_readonly(sqlite3_stmt *)` | 1 if the statement changes nothing. |
| `int sqlite3_stmt_busy(sqlite3_stmt *)` | 1 between the first `step` and the end. |
| `sqlite3_stmt *sqlite3_next_stmt(sqlite3 *, sqlite3_stmt *)` | The next open statement of the connection, in the order of preparation. `NULL` returns the first. |

## Binding parameters (from 1)

| Function | Behaviour |
|---|---|
| `sqlite3_bind_null(st, i)` | NULL. |
| `sqlite3_bind_int(st, i, int)`, `sqlite3_bind_int64(st, i, sqlite3_int64)` | Integer. |
| `sqlite3_bind_double(st, i, double)` | Floating-point number. |
| `sqlite3_bind_text(st, i, const char *, int n, void(*)(void *))` | UTF-8 text. `n < 0` means up to the NUL. |
| `sqlite3_bind_text64(st, i, const char *, sqlite3_uint64 n, destructor, unsigned char encoding)` | Like `bind_text`. `encoding` 1 = UTF-8, 2 = UTF-16LE, 3 = UTF-16BE; UTF-16 is converted. |
| `sqlite3_bind_blob(st, i, const void *, int n, destructor)`, `sqlite3_bind_blob64` | BLOB. |
| `sqlite3_bind_zeroblob(st, i, int n)`, `sqlite3_bind_zeroblob64` | BLOB of n zero bytes. |
| `int sqlite3_bind_parameter_count(st)` | Largest parameter index. |
| `int sqlite3_bind_parameter_index(st, const char *name)` | Index of `:name`, `@name`, `$name` or `?NNN`, otherwise 0. |
| `const char *sqlite3_bind_parameter_name(st, int i)` | Name with prefix. `NULL` for `?` and for an index out of range. |

Return values of the bind functions:

- `SQLITE_OK` on success.
- `SQLITE_RANGE` (25) for an index out of range.
- `SQLITE_MISUSE` while the statement is running.

**Destructors:** the library always copies the value. `SQLITE_STATIC` (0) and
`SQLITE_TRANSIENT` (-1) therefore have the same effect. Any other destructor function is called via libffi
immediately after copying, even if the binding fails. This corresponds to the contract of the
original.

## Results (from 0)

| Function | Behaviour |
|---|---|
| `int sqlite3_column_count(st)` | Number of result columns. |
| `int sqlite3_data_count(st)` | Values of the current row, 0 without a row or after `DONE`. |
| `const char *sqlite3_column_name(st, i)` | Column name. `NULL` for an index out of range. |
| `const char *sqlite3_column_decltype(st, i)` | Declared type, `NULL` for expressions. |
| `int sqlite3_column_type(st, i)` | 1–5. `SQLITE_NULL` (5) also without a row. |
| `sqlite3_int64 sqlite3_column_int64(st, i)` | Integer, with conversion as in the original. |
| `int sqlite3_column_int(st, i)` | The lower 32 bits of `column_int64`, as in the original. |
| `double sqlite3_column_double(st, i)` | Floating-point number. |
| `const unsigned char *sqlite3_column_text(st, i)` | UTF-8 text with NUL. `NULL` for SQL NULL. |
| `const void *sqlite3_column_blob(st, i)` | Bytes. `NULL` for SQL NULL. |
| `int sqlite3_column_bytes(st, i)` | Length in bytes of the text or BLOB. |

**Lifetime:** the pointers of `column_text`, `column_blob`, `column_name` etc. are valid, as in the
original, until the next `step`, `reset` or `finalize`. `column_text` and `column_blob` on
the same column convert the value as in the original.

## `sqlite3_exec`

```c
int sqlite3_exec(sqlite3 *, const char *sql,
                 int (*callback)(void *, int, char **, char **), void *arg, char **errmsg);
```

- Executes all statements of the text.
- For every row it calls `callback(arg, n, werte, namen)`. A NULL value is a `NULL` pointer.
- If the callback returns a value other than 0, `exec` ends with `SQLITE_ABORT`.
- On an error `*errmsg` receives a copy of the message. The caller releases it with
  `sqlite3_free`.
- The callback is called via libffi. If libffi is missing, `exec` with a callback reports an error.
  Without a callback (`NULL`), `exec` does not need libffi.

## Callbacks and libffi

The library calls the caller's function pointers (the `exec` callback and the bind destructors)
via libffi. libffi is loaded at runtime (`Soft Declare`):

- Linux: `libffi.so.8`.
- Windows and macOS: via the name of the system library (unchecked on real hardware).

If libffi is missing, `exec` with a callback reports an error. Destructors are then not called,
the caller's memory remains allocated.

## Missing functions

All other functions of `sqlite3.h` do not exist, among them:

- custom functions and collations: `sqlite3_create_function*`, `sqlite3_create_collation*`,
  `sqlite3_value_*`, `sqlite3_result_*`
- `sqlite3_backup_*` and `sqlite3_blob_*`
- UTF-16 functions: `sqlite3_column_text16`, `sqlite3_open16`, `sqlite3_prepare16*`
- variadic functions: `sqlite3_mprintf`, `sqlite3_config`, `sqlite3_db_config`. They cannot be
  declared in tsbNeoBasic (item 8).
- `sqlite3_column_value`, `sqlite3_expanded_sql`, `sqlite3_table_column_metadata`,
  `sqlite3_wal_checkpoint_v2`, `sqlite3_update_hook`, `sqlite3_commit_hook`, `sqlite3_trace_v2`,
  `sqlite3_progress_handler`, `sqlite3_load_extension`, `sqlite3_enable_load_extension`

A program that needs one of them does not start with the library (missing symbol).
Related functions often exist as SQL, for example `PRAGMA wal_checkpoint`.
