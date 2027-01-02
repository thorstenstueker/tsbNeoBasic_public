# SQL language

The library follows the source tree of SQLite 3.56.0. It is compared with 1557 cases (`tests/SqlTest/cases.sql`)
against the installed original 3.54.1: the same rows, the same error codes,
the same messages. Where 3.54 and 3.56 differ, 3.56 applies (item 32).

What does not exist reports a clear error: "… is not supported yet" or "no such function: …"
(code 1). No wrong data is produced.

## Statements

| Statement | Status |
|---|---|
| `SELECT` | complete: `DISTINCT`, all joins (`INNER`, `LEFT`, `RIGHT`, `FULL [OUTER]`, `CROSS`, `NATURAL`, `USING`), subqueries, row values, `GROUP BY`/`HAVING`, `ORDER BY … NULLS FIRST/LAST`, `LIMIT`/`OFFSET`, `UNION [ALL]`/`INTERSECT`/`EXCEPT`, `VALUES`, `INDEXED BY`/`NOT INDEXED`. **Missing:** parenthesised joins `FROM (a JOIN b) JOIN c`. |
| `WITH` / `WITH RECURSIVE` | yes, also before `INSERT`/`UPDATE`/`DELETE`, also `MATERIALIZED`/`NOT MATERIALIZED`. Recursive CTEs are produced row by row. **Missing:** `INTERSECT`/`EXCEPT` in the first part of a recursive CTE. |
| Window functions | `OVER (PARTITION BY … ORDER BY … Rahmen)`, `ROWS`/`RANGE`/`GROUPS`, `EXCLUDE`, named windows (`WINDOW`), `FILTER (WHERE …)`. |
| `INSERT` | `INSERT [OR ROLLBACK/ABORT/FAIL/IGNORE/REPLACE]`, `REPLACE`, `VALUES`, `SELECT`, `DEFAULT VALUES`, upsert (`ON CONFLICT … DO NOTHING/DO UPDATE`, several clauses, `excluded.`), `RETURNING`. |
| `UPDATE` | `UPDATE [OR …]`, `SET (a, b) = …`, `RETURNING`. **Missing:** `UPDATE … FROM`. `UPDATE … ORDER BY/LIMIT` is also missing; the original has it only with a compile option. |
| `DELETE` | with `RETURNING`. `DELETE … ORDER BY/LIMIT` not, as with `UPDATE`. |
| `CREATE TABLE` | columns, types, `PRIMARY KEY` (also `AUTOINCREMENT`, composite), `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT` (also an expression), `COLLATE`, `REFERENCES`/`FOREIGN KEY`, computed columns (`VIRTUAL`/`STORED`), `WITHOUT ROWID`, `STRICT`, `AS SELECT`, `IF NOT EXISTS`, `TEMP`. |
| `CREATE INDEX` | `UNIQUE`, on expressions, partial (`WHERE`), `IF NOT EXISTS`. |
| `CREATE VIEW` | yes, also `TEMP`, writable through `INSTEAD OF` triggers. |
| `CREATE TRIGGER` | `BEFORE`/`AFTER`/`INSTEAD OF`, `FOR EACH ROW`, `WHEN`, `UPDATE OF`, `RAISE()`, `TEMP`. |
| `CREATE VIRTUAL TABLE` | **no**. FTS5 and R-Tree are missing (stage 7, open). A file with virtual tables can be opened, but these tables cannot be read ("virtual tables are not supported yet"). |
| `DROP TABLE/INDEX/VIEW/TRIGGER` | yes, `IF EXISTS`. |
| `ALTER TABLE` | `RENAME TO`, `RENAME COLUMN`, `ADD COLUMN`, `DROP COLUMN`. **Missing:** `ADD/DROP CONSTRAINT` and `ALTER COLUMN` (new in 3.56). |
| Transactions | `BEGIN [DEFERRED/IMMEDIATE/EXCLUSIVE]`, `COMMIT`/`END`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO` (nested). |
| `ATTACH` / `DETACH` | yes, also `ATTACH ''` and `':memory:'`. These two are temporary files. No `KEY` with `ATTACH`. |
| `VACUUM`, `VACUUM INTO 'datei'` | yes. |
| `ANALYZE` | writes `sqlite_stat1`. The planner of this library does not use the statistics. |
| `REINDEX` | yes. |
| `EXPLAIN QUERY PLAN` | yes, with the plan of this library. |
| `EXPLAIN` | **no**: there is no bytecode program. |
| `PRAGMA` | see below. |

## Expressions and operators

Supported are:

- arithmetic and comparisons like SQLite, with affinity and collation
- `||`, `->`, `->>`
- `IS [NOT]`, `IS [NOT] DISTINCT FROM`
- `[NOT] BETWEEN`, `[NOT] IN` (list, subquery, table)
- `[NOT] LIKE … [ESCAPE …]`, `[NOT] GLOB`
- `CASE`, `CAST`, `EXISTS`, subqueries as a value, row values
- parameters `?`, `?NNN`, `:name`, `@name`, `$name`
- collations `BINARY`, `NOCASE`, `RTRIM`

Not supported:

- `REGEXP` and `MATCH`. In the original they need a function of their own or a virtual
  table anyway.
- custom collations
- `ORDER BY` inside aggregates, e.g. `group_concat(x ORDER BY y)` (since 3.44). Message:
  "ORDER BY inside aggregate functions is not supported yet".

## Functions

**Scalar:** `abs`, `char`, `coalesce`, `concat`, `concat_ws`, `format`, `glob`, `hex`, `if`,
`ifnull`, `iif`, `instr`, `last_insert_rowid`, `changes`, `total_changes`, `length`, `like`,
`likelihood`, `likely`, `unlikely`, `lower`, `upper`, `ltrim`, `rtrim`, `trim`, `max`, `min` (with
several arguments), `nullif`, `octet_length`, `printf`, `quote`, `random`, `randomblob`, `replace`,
`round`, `sign`, `sqlite_version`, `substr`, `substring`, `typeof`, `unicode`, `zeroblob`.

**Date and time:** `date`, `time`, `datetime`, `julianday`, `unixepoch`, `strftime`, `timediff`,
`current_date`, `current_time`, `current_timestamp`, all modifiers.

**Aggregates:** `avg`, `count`, `group_concat`, `string_agg`, `max`, `min`, `sum`, `total`. Plus
`json_group_array` and `json_group_object`. All with `DISTINCT` and `FILTER`.

**Window:** `row_number`, `rank`, `dense_rank`, `percent_rank`, `cume_dist`, `ntile`, `lag`,
`lead`, `first_value`, `last_value`, `nth_value`, as well as every aggregate with `OVER`.

**JSON:** all `json_*` and `jsonb_*` functions of 3.56, plus the table-valued functions
`json_each` and `json_tree`. The JSON depth is limited to 1000.

**Table-valued functions:** `json_each`, `json_tree`, `pragma_*()` (e.g. `pragma_table_info('t')`).

**Missing** (item 65). A call reports "no such function: …":

- **Math functions**: `acos`, `acosh`, `asin`, `asinh`, `atan`, `atan2`, `atanh`, `ceil`/`ceiling`,
  `cos`, `cosh`, `degrees`, `exp`, `floor`, `ln`, `log`, `log10`, `log2`, `mod`, `pi`, `pow`/`power`,
  `radians`, `sin`, `sinh`, `sqrt`, `tan`, `tanh`, `trunc`. They are enabled in the usual builds of the
  original.
- `unhex` (core since 3.41)
- `sqlite_source_id`, `sqlite_compileoption_used`, `sqlite_compileoption_get`, `sqlite_offset`
- optional in the original: `soundex`, `load_extension`

## PRAGMAs

| PRAGMA | Status |
|---|---|
| `application_id`, `user_version`, `schema_version` | read and write |
| `auto_vacuum` | read only. Files with `auto_vacuum` can be read but not written. |
| `busy_timeout` | read and write |
| `cache_size`, `temp_store`, `journal_size_limit` | are remembered and reported, without effect |
| `database_list` | yes |
| `encoding` | read; setting before the first table is created |
| `foreign_keys`, `defer_foreign_keys` | yes |
| `foreign_key_check`, `foreign_key_list` | yes |
| `freelist_count`, `page_count`, `page_size` | yes. `page_size` takes effect for new files and on `VACUUM`. |
| `hard_heap_limit` | yes. The default is half of the main memory. The memory of the process is checked every 4096 rows; if exceeded, code 7 is returned. |
| `index_info`, `index_list`, `index_xinfo` | yes |
| `integrity_check`, `quick_check` | yes, at most 100 messages |
| `journal_mode` | `delete` and `wal`. `truncate`, `persist`, `memory`, `off`: "not supported yet". |
| `locking_mode` | `normal`. `exclusive`: "not supported yet". |
| `optimize` | does nothing |
| `query_only` | yes |
| `recursive_triggers` | yes |
| `secure_delete` | read only (0). Switching it on: "not supported yet". |
| `synchronous` | yes |
| `table_info`, `table_xinfo`, `table_list` | yes. Without a schema, `table_info` searches only in `main`. |
| `wal_autocheckpoint`, `wal_checkpoint` | yes. All modes work like `PASSIVE`. |

There is no `PRAGMA key` and no `PRAGMA rekey`; encryption works only through the API.
Unknown PRAGMAs are ignored without an error, as in the original.

## Limits

| Limit | Value | When exceeded |
|---|---|---|
| Length of a text or BLOB | 1 000 000 000 bytes | code 18 "string or blob too big" |
| Depth of an expression | 1000 | code 1 "Expression tree is too large (maximum depth 1000)". For parentheses and functions it already takes effect at about 999 levels (item 58). |
| Depth of JSON | 1000 | error as in the original |
| Nesting of views/subqueries | 64 | error |
| Recursion of triggers | 999 | error |
| Length of a `LIKE`/`GLOB` pattern | below 50 000 characters | code 18 "LIKE or GLOB pattern too complex" |
| Memory (`hard_heap_limit`) | half of the RAM | code 7 |
| Depth of a B-tree | 40 | code 11 (corrupt) |
| Busy timeout | 5000 ms (default) | code 5 |
| Tables in a join | **no limit** (original: 64) | – (item 62) |
| Parts of a compound `SELECT` | **no limit** (original: 500) | with very many parts code 7 (item 62) |

## Query planner

Read through an index are:

- `=`, `IN` and ranges on index columns
- rowid ranges
- joins via an index

Not read through an index are `ORDER BY` (the result is sorted), `OR` terms and indexes on
expressions (item 24). This affects only the running time, not the result.

Without `ORDER BY` the order of the rows can differ from the original. SQL does not define it then
(item 25).
