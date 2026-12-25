# SQL-Sprache

Die Bibliothek folgt dem Quellbaum von SQLite 3.56.0. Sie wird mit 1547 Fällen (`tests/SqlTest/cases.sql`)
gegen das installierte Original 3.54.1 verglichen: dieselben Zeilen, dieselben Fehlercodes,
dieselben Meldungen. Wo sich 3.54 und 3.56 unterscheiden, gilt 3.56 (Punkt 32).

Was es nicht gibt, meldet einen klaren Fehler: „… is not supported yet“ oder „no such function: …“
(Code 1). Es entstehen keine falschen Daten.

## Anweisungen

| Anweisung | Stand |
|---|---|
| `SELECT` | vollständig: `DISTINCT`, alle Joins (`INNER`, `LEFT`, `RIGHT`, `FULL [OUTER]`, `CROSS`, `NATURAL`, `USING`), Unterabfragen, Zeilenwerte, `GROUP BY`/`HAVING`, `ORDER BY … NULLS FIRST/LAST`, `LIMIT`/`OFFSET`, `UNION [ALL]`/`INTERSECT`/`EXCEPT`, `VALUES`, `INDEXED BY`/`NOT INDEXED`. **Fehlt:** geklammerte Joins `FROM (a JOIN b) JOIN c`. |
| `WITH` / `WITH RECURSIVE` | ja, auch vor `INSERT`/`UPDATE`/`DELETE`, auch `MATERIALIZED`/`NOT MATERIALIZED`. Rekursive CTEs werden zeilenweise erzeugt. **Fehlt:** `INTERSECT`/`EXCEPT` im ersten Teil einer rekursiven CTE. |
| Fensterfunktionen | `OVER (PARTITION BY … ORDER BY … Rahmen)`, `ROWS`/`RANGE`/`GROUPS`, `EXCLUDE`, benannte Fenster (`WINDOW`), `FILTER (WHERE …)`. |
| `INSERT` | `INSERT [OR ROLLBACK/ABORT/FAIL/IGNORE/REPLACE]`, `REPLACE`, `VALUES`, `SELECT`, `DEFAULT VALUES`, Upsert (`ON CONFLICT … DO NOTHING/DO UPDATE`, mehrere Klauseln, `excluded.`), `RETURNING`. |
| `UPDATE` | `UPDATE [OR …]`, `SET (a, b) = …`, `RETURNING`. **Fehlt:** `UPDATE … FROM`. `UPDATE … ORDER BY/LIMIT` fehlt ebenfalls; das Original hat es nur mit einer Compile-Option. |
| `DELETE` | mit `RETURNING`. `DELETE … ORDER BY/LIMIT` wie bei `UPDATE` nicht. |
| `CREATE TABLE` | Spalten, Typen, `PRIMARY KEY` (auch `AUTOINCREMENT`, zusammengesetzt), `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT` (auch Ausdruck), `COLLATE`, `REFERENCES`/`FOREIGN KEY`, berechnete Spalten (`VIRTUAL`/`STORED`), `WITHOUT ROWID`, `STRICT`, `AS SELECT`, `IF NOT EXISTS`, `TEMP`. |
| `CREATE INDEX` | `UNIQUE`, über Ausdrücke, partiell (`WHERE`), `IF NOT EXISTS`. |
| `CREATE VIEW` | ja, auch `TEMP`, beschreibbar über `INSTEAD OF`-Trigger. |
| `CREATE TRIGGER` | `BEFORE`/`AFTER`/`INSTEAD OF`, `FOR EACH ROW`, `WHEN`, `UPDATE OF`, `RAISE()`, `TEMP`. |
| `CREATE VIRTUAL TABLE` | **nein**. FTS5 und R-Tree fehlen (Stufe 7, offen). Eine Datei mit virtuellen Tabellen lässt sich öffnen, aber diese Tabellen lassen sich nicht lesen („virtual tables are not supported yet“). |
| `DROP TABLE/INDEX/VIEW/TRIGGER` | ja, `IF EXISTS`. |
| `ALTER TABLE` | `RENAME TO`, `RENAME COLUMN`, `ADD COLUMN`, `DROP COLUMN`. **Fehlt:** `ADD/DROP CONSTRAINT` und `ALTER COLUMN` (neu in 3.56). |
| Transaktionen | `BEGIN [DEFERRED/IMMEDIATE/EXCLUSIVE]`, `COMMIT`/`END`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO` (verschachtelt). |
| `ATTACH` / `DETACH` | ja, auch `ATTACH ''` und `':memory:'`. Diese beiden sind temporäre Dateien. Kein `KEY` bei `ATTACH`. |
| `VACUUM`, `VACUUM INTO 'datei'` | ja. |
| `ANALYZE` | schreibt `sqlite_stat1`. Der Planer dieser Bibliothek benutzt die Statistik nicht. |
| `REINDEX` | ja. |
| `EXPLAIN QUERY PLAN` | ja, mit dem Plan dieser Bibliothek. |
| `EXPLAIN` | **nein**: es gibt kein Bytecode-Programm. |
| `PRAGMA` | siehe unten. |

## Ausdrücke und Operatoren

Unterstützt sind:

- Arithmetik und Vergleiche wie SQLite, mit Affinität und Kollation
- `||`, `->`, `->>`
- `IS [NOT]`, `IS [NOT] DISTINCT FROM`
- `[NOT] BETWEEN`, `[NOT] IN` (Liste, Unterabfrage, Tabelle)
- `[NOT] LIKE … [ESCAPE …]`, `[NOT] GLOB`
- `CASE`, `CAST`, `EXISTS`, Unterabfragen als Wert, Zeilenwerte
- Parameter `?`, `?NNN`, `:name`, `@name`, `$name`
- Kollationen `BINARY`, `NOCASE`, `RTRIM`

Nicht unterstützt:

- `REGEXP` und `MATCH`. Im Original brauchen sie ohnehin eine eigene Funktion oder eine virtuelle
  Tabelle.
- eigene Kollationen
- `ORDER BY` innerhalb von Aggregaten, z. B. `group_concat(x ORDER BY y)` (seit 3.44). Meldung:
  „ORDER BY inside aggregate functions is not supported yet“.

## Funktionen

**Skalar:** `abs`, `char`, `coalesce`, `concat`, `concat_ws`, `format`, `glob`, `hex`, `if`,
`ifnull`, `iif`, `instr`, `last_insert_rowid`, `changes`, `total_changes`, `length`, `like`,
`likelihood`, `likely`, `unlikely`, `lower`, `upper`, `ltrim`, `rtrim`, `trim`, `max`, `min` (mit
mehreren Argumenten), `nullif`, `octet_length`, `printf`, `quote`, `random`, `randomblob`, `replace`,
`round`, `sign`, `sqlite_version`, `substr`, `substring`, `typeof`, `unicode`, `zeroblob`.

**Datum und Zeit:** `date`, `time`, `datetime`, `julianday`, `unixepoch`, `strftime`, `timediff`,
`current_date`, `current_time`, `current_timestamp`, alle Modifikatoren.

**Aggregate:** `avg`, `count`, `group_concat`, `string_agg`, `max`, `min`, `sum`, `total`. Dazu
`json_group_array` und `json_group_object`. Alle mit `DISTINCT` und `FILTER`.

**Fenster:** `row_number`, `rank`, `dense_rank`, `percent_rank`, `cume_dist`, `ntile`, `lag`,
`lead`, `first_value`, `last_value`, `nth_value`, sowie jedes Aggregat mit `OVER`.

**JSON:** alle `json_*`- und `jsonb_*`-Funktionen von 3.56, dazu die Tabellenfunktionen
`json_each` und `json_tree`. Die JSON-Tiefe ist auf 1000 begrenzt.

**Tabellenfunktionen:** `json_each`, `json_tree`, `pragma_*()` (z. B. `pragma_table_info('t')`).

**Fehlen** (Punkt 65). Ein Aufruf meldet „no such function: …“:

- **Mathe-Funktionen**: `acos`, `acosh`, `asin`, `asinh`, `atan`, `atan2`, `atanh`, `ceil`/`ceiling`,
  `cos`, `cosh`, `degrees`, `exp`, `floor`, `ln`, `log`, `log10`, `log2`, `mod`, `pi`, `pow`/`power`,
  `radians`, `sin`, `sinh`, `sqrt`, `tan`, `tanh`, `trunc`. Sie sind in den üblichen Builds des
  Originals eingeschaltet.
- `unhex` (Kern seit 3.41)
- `sqlite_source_id`, `sqlite_compileoption_used`, `sqlite_compileoption_get`, `sqlite_offset`
- optional im Original: `soundex`, `load_extension`

## PRAGMAs

| PRAGMA | Stand |
|---|---|
| `application_id`, `user_version`, `schema_version` | lesen und schreiben |
| `auto_vacuum` | nur lesen. Dateien mit `auto_vacuum` lassen sich lesen, aber nicht beschreiben. |
| `busy_timeout` | lesen und schreiben |
| `cache_size`, `temp_store`, `journal_size_limit` | werden gemerkt und gemeldet, ohne Wirkung |
| `database_list` | ja |
| `encoding` | lesen; Setzen vor dem ersten Anlegen einer Tabelle |
| `foreign_keys`, `defer_foreign_keys` | ja |
| `foreign_key_check`, `foreign_key_list` | ja |
| `freelist_count`, `page_count`, `page_size` | ja. `page_size` wirkt für neue Dateien und bei `VACUUM`. |
| `hard_heap_limit` | ja. Standard ist die Hälfte des Arbeitsspeichers. Geprüft wird der Speicher des Prozesses alle 4096 Zeilen; bei Überschreitung kommt Code 7. |
| `index_info`, `index_list`, `index_xinfo` | ja |
| `integrity_check`, `quick_check` | ja, höchstens 100 Meldungen |
| `journal_mode` | `delete` und `wal`. `truncate`, `persist`, `memory`, `off`: „not supported yet“. |
| `locking_mode` | `normal`. `exclusive`: „not supported yet“. |
| `optimize` | tut nichts |
| `query_only` | ja |
| `recursive_triggers` | ja |
| `secure_delete` | nur lesen (0). Einschalten: „not supported yet“. |
| `synchronous` | ja |
| `table_info`, `table_xinfo`, `table_list` | ja. Ohne Schema sucht `table_info` nur in `main`. |
| `wal_autocheckpoint`, `wal_checkpoint` | ja. Alle Modi arbeiten wie `PASSIVE`. |

Es gibt kein `PRAGMA key` und kein `PRAGMA rekey`; die Verschlüsselung läuft nur über die API.
Unbekannte PRAGMAs werden wie im Original ohne Fehler ignoriert.

## Grenzwerte

| Grenze | Wert | Bei Überschreitung |
|---|---|---|
| Länge eines Textes oder BLOBs | 1 000 000 000 Bytes | Code 18 „string or blob too big“ |
| Tiefe eines Ausdrucks | 1000 | Code 1 „Expression tree is too large (maximum depth 1000)“. Bei Klammern und Funktionen greift sie schon bei etwa 999 Ebenen (Punkt 58). |
| Tiefe von JSON | 1000 | Fehler wie im Original |
| Verschachtelung von Views/Unterabfragen | 64 | Fehler |
| Rekursion von Triggern | 999 | Fehler |
| Länge eines `LIKE`/`GLOB`-Musters | unter 50 000 Zeichen | Code 18 „LIKE or GLOB pattern too complex“ |
| Speicher (`hard_heap_limit`) | Hälfte des RAM | Code 7 |
| Tiefe eines B-Baums | 40 | Code 11 (beschädigt) |
| Busy-Timeout | 5000 ms (Standard) | Code 5 |
| Tabellen in einem Join | **keine Grenze** (Original: 64) | – (Punkt 62) |
| Teile eines zusammengesetzten `SELECT` | **keine Grenze** (Original: 500) | bei sehr vielen Teilen Code 7 (Punkt 62) |

## Abfrageplaner

Über einen Index gelesen werden:

- `=`, `IN` und Bereiche auf Index-Spalten
- rowid-Bereiche
- Joins über einen Index

Nicht über einen Index gelesen werden `ORDER BY` (es wird sortiert), `OR`-Terme und Indizes über
Ausdrücke (Punkt 24). Das betrifft nur die Laufzeit, nicht das Ergebnis.

Ohne `ORDER BY` kann die Reihenfolge der Zeilen vom Original abweichen. SQL legt sie dann nicht fest
(Punkt 25).
