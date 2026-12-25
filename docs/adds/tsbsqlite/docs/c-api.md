# Die SQLite-C-Schnittstelle (`sqlite3_*`)

Die Bibliothek exportiert 75 Funktionen mit den Namen, Parametern, Rückgabecodes und
Lebensdauern von `sqlite3.h`. Sie stehen in `tsbDBsqlite.h`, Zeilen 45–119, und sind in
`CApi/SqliteCApi.tsbnb` umgesetzt. Ein C-Programm, das nur diese Funktionen benutzt, läuft ohne
Änderung mit tsbDBsqlite.

## Einbinden

- **Neu übersetzen:** das Programm gegen `libtsbDBsqlite.so` / `tsbDBsqlite.dll` (`tsbDBsqlite.lib`)
  / `libtsbDBsqlite.dylib` binden statt gegen `libsqlite3`. Statt `sqlite3.h` `tsbDBsqlite.h`
  einbinden. Die Handles sind dort `void *`, also nicht `sqlite3 *` und `sqlite3_stmt *`. Eigene
  `typedef`s oder Casts sind nötig.
- **Austausch ohne Neuübersetzen (Linux):** eine Kopie oder einen Link
  `libsqlite3.so.0 → libtsbDBsqlite.so` in einen Ordner aus `LD_LIBRARY_PATH` legen. Das ist nicht
  mit einem fremden Programm geprüft (Punkt 11). Ruft das Programm eine Funktion, die hier fehlt,
  startet es nicht (fehlendes Symbol).
- **Voraussetzung für Callbacks und Destruktoren:** libffi (`libffi.so.8`) muss auf dem Rechner sein.
  Siehe „Callbacks“ unten.

## Sicherheit der Handles

`sqlite3 *` und `sqlite3_stmt *` sind keine Speicheradressen, sondern **Nummern**, die die
Bibliothek prüft. Ein falsches, fremdes oder schon freigegebenes Handle ergibt `SQLITE_MISUSE` (21)
statt eines Absturzes. Zeiger auf den Speicher des Aufrufers (SQL-Text, gebundene Werte,
Ausgabeparameter) benutzt die Bibliothek wie das Original. Falsche Zeiger dort kann sie nicht
erkennen.

## Bibliothek

| Funktion | Verhalten |
|---|---|
| `const char *sqlite3_libversion(void)` | `"3.56.0"`. |
| `int sqlite3_libversion_number(void)` | `3056000`. |
| `const char *sqlite3_sourceid(void)` | `"tsbDBsqlite 1.0.0 (SQLite 3.56.0 compatible, memory safe)"`. **Anders als im Original**, das hier Datum und Prüfsumme liefert. |
| `int sqlite3_threadsafe(void)` | `1` (serialisiert: Aufrufe laufen nacheinander unter der Sperre der Laufzeit). |
| `int sqlite3_initialize(void)`, `int sqlite3_shutdown(void)` | Tun nichts, `SQLITE_OK`. |
| `void *sqlite3_malloc(int n)`, `sqlite3_malloc64(sqlite3_uint64 n)` | `malloc` der C-Bibliothek. `NULL` bei n ≤ 0. |
| `void *sqlite3_realloc(void *p, int n)`, `sqlite3_realloc64` | `realloc`. Bei n ≤ 0 wird `p` freigegeben und `NULL` geliefert. |
| `void sqlite3_free(void *p)` | `free`. `NULL` ist erlaubt. Gibt auch die Fehlermeldung von `sqlite3_exec` frei. |
| `const char *sqlite3_errstr(int rc)` | Englischer Text zum Code, wie im Original. |
| `int sqlite3_complete(const char *sql)` | 1, wenn der Text mit einer vollständigen Anweisung endet (`;` außerhalb von Texten, Kommentaren und Trigger-Rümpfen). |

## Verbindungen

| Funktion | Verhalten |
|---|---|
| `int sqlite3_open(const char *filename, sqlite3 **ppDb)` | Wie `sqlite3_open_v2(filename, ppDb, READWRITE \| CREATE, NULL)`. |
| `int sqlite3_open_v2(const char *filename, sqlite3 **ppDb, int flags, const char *zVfs)` | Siehe Liste unter der Tabelle. |
| `int sqlite3_close(sqlite3 *)` | Schließt die Verbindung. Sind noch Anweisungen offen, kommt `SQLITE_BUSY` „unable to close due to unfinalized statements …“, wie im Original. `NULL` ist erlaubt. |
| `int sqlite3_close_v2(sqlite3 *)` | Wie `close`. Offene Anweisungen halten die Verbindung als „Zombie“, bis die letzte mit `finalize` beendet ist. |
| `int sqlite3_key(sqlite3 *, const void *pKey, int nKey)` | Setzt das Passwort, direkt nach `sqlite3_open`. Die Datei wird mit dem Schlüssel neu geöffnet, eine neue Datei wird verschlüsselt. Bei falschem Schlüssel meldet die erste Anweisung `SQLITE_NOTADB` (26). Mit offenen Anweisungen kommt `SQLITE_MISUSE`. |
| `int sqlite3_key_v2(sqlite3 *, const char *zDbName, const void *pKey, int nKey)` | Wie `key`, aber nur für die Hauptdatenbank (`zDbName` `NULL` oder `"main"`). |
| `int sqlite3_rekey(sqlite3 *, const void *pKey, int nKey)` | Wechselt das Passwort. Ein leerer Schlüssel entschlüsselt. Die Datei wird neu geschrieben und ersetzt. Mit offenen Anweisungen kommt `SQLITE_BUSY`, auf einer temporären Datenbank ein Fehler. Andere Verbindungen müssen geschlossen sein. |
| `int sqlite3_rekey_v2(…, const char *zDbName, …)` | Wie `rekey`, nur `"main"`. |

`sqlite3_open_v2` im Einzelnen:

- **Flags:** `READONLY` (1), `READWRITE` (2), `CREATE` (4), `URI` (0x40), `MEMORY` (0x80).
  Genau eines von `READONLY` und `READWRITE` muss gesetzt sein, sonst kommt `SQLITE_MISUSE`.
  Andere Flags (`NOMUTEX`, `FULLMUTEX`, `SHAREDCACHE` …) werden ignoriert.
- **URI:** Mit `SQLITE_OPEN_URI` und einem Namen `file:…` werden Pfad und `mode=ro`, `mode=rw` und
  `mode=memory` ausgewertet. Andere Parameter werden ignoriert, zum Beispiel `cache`, `immutable`
  und `vfs`.
- **Temporäre Datenbank:** `""`, `":memory:"`, `mode=memory` und `SQLITE_OPEN_MEMORY` öffnen eine
  private Datenbank in einer **temporären Datei** (`tsbdbsqlite-mem-…`). `close` löscht sie.
- **`zVfs`** wird ignoriert.
- **Datei beschädigt oder keine Datenbank:** Das Öffnen gelingt, wie im Original. Die erste
  Anweisung meldet den Fehler (11 bzw. 26).
- `*ppDb` ist auch bei einem Fehler gesetzt und muss mit `sqlite3_close` freigegeben werden, wie im
  Original.

## Fehler und Zustand

| Funktion | Verhalten |
|---|---|
| `const char *sqlite3_errmsg(sqlite3 *)` | Text des letzten Fehlers, gültig bis zum nächsten Aufruf auf der Verbindung. Ein falsches Handle ergibt „bad parameter or other API misuse“, `NULL` ergibt „out of memory“. |
| `int sqlite3_errcode(sqlite3 *)` | Code des letzten Fehlers. |
| `int sqlite3_extended_errcode(sqlite3 *)` | **Abweichung:** liefert den Hauptcode, z. B. 19 statt 2067 für `UNIQUE` (Punkt 49). |
| `int sqlite3_extended_result_codes(sqlite3 *, int onoff)` | Wird angenommen, ohne Wirkung. |
| `int sqlite3_busy_timeout(sqlite3 *, int ms)` | Wartezeit auf Sperren. 0 heißt, nicht zu warten. **Abweichung:** ohne Aufruf wartet die Verbindung 5000 ms, das Original gar nicht (Punkt 64). |
| `int sqlite3_busy_handler(sqlite3 *, int (*)(void *, int), void *)` | **Abweichung:** Die Funktion wird gemerkt, aber nicht aufgerufen. `NULL` heißt, nicht zu warten. Jede andere Funktion bedeutet, wie `busy_timeout(5000)` zu warten (Punkt 49). |
| `int sqlite3_changes(sqlite3 *)`, `sqlite3_int64 sqlite3_changes64(sqlite3 *)` | Zeilen, die die letzte `INSERT`/`UPDATE`/`DELETE`-Anweisung geändert hat. |
| `int sqlite3_total_changes(sqlite3 *)`, `sqlite3_total_changes64` | Zeilen seit dem Öffnen. Die 32-Bit-Form liefert die unteren 31 Bits. |
| `sqlite3_int64 sqlite3_last_insert_rowid(sqlite3 *)` | rowid der zuletzt eingefügten Zeile. |
| `void sqlite3_set_last_insert_rowid(sqlite3 *, sqlite3_int64)` | Setzt diesen Wert. |
| `int sqlite3_get_autocommit(sqlite3 *)` | 1 ohne offene Transaktion, sonst 0. |
| `const char *sqlite3_db_filename(sqlite3 *, const char *zDbName)` | Pfad der Datenbank `"main"`, `"temp"` oder einer angehängten. `""` für eine temporäre, `NULL`, wenn es keine dieses Namens gibt. |
| `int sqlite3_db_readonly(sqlite3 *, const char *zDbName)` | 1 nur lesbar, 0 beschreibbar, -1 keine solche Datenbank. |
| `void sqlite3_interrupt(sqlite3 *)` | **Abweichung:** tut nichts. Eine laufende Anweisung läuft zu Ende (Punkt 49). |
| `int sqlite3_is_interrupted(sqlite3 *)` | Immer 0. |

## Anweisungen

| Funktion | Verhalten |
|---|---|
| `int sqlite3_prepare_v2(sqlite3 *, const char *sql, int nByte, sqlite3_stmt **, const char **pzTail)` | Bereitet die erste Anweisung vor. `nByte < 0` bedeutet bis zur NUL. `*pzTail` zeigt hinter die Anweisung in den Text des Aufrufers. Ein Text ohne Anweisung ergibt `*ppStmt = NULL` und `SQLITE_OK`, wie im Original. |
| `sqlite3_prepare_v3(…, unsigned prepFlags, …)` | Wie `v2`. `prepFlags` wird ignoriert. |
| `sqlite3_prepare(…)` | Wie `v2`. |
| `int sqlite3_step(sqlite3_stmt *)` | `SQLITE_ROW` (100), `SQLITE_DONE` (101) oder ein Fehlercode. Nach `SQLITE_DONE` beginnt ein weiterer Aufruf von vorn, wie im Original. |
| `int sqlite3_reset(sqlite3_stmt *)` | Zurück an den Anfang. Liefert den Code des letzten fehlgeschlagenen `step`, sonst 0. Bindungen bleiben. |
| `int sqlite3_finalize(sqlite3_stmt *)` | Gibt die Anweisung frei. `NULL` ist erlaubt. Danach ist das Handle ungültig, jede weitere Verwendung ergibt `MISUSE`. |
| `int sqlite3_clear_bindings(sqlite3_stmt *)` | Alle Parameter auf NULL. |
| `const char *sqlite3_sql(sqlite3_stmt *)` | Text der Anweisung. |
| `sqlite3 *sqlite3_db_handle(sqlite3_stmt *)` | Die Verbindung. |
| `int sqlite3_stmt_readonly(sqlite3_stmt *)` | 1, wenn die Anweisung nichts ändert. |
| `int sqlite3_stmt_busy(sqlite3_stmt *)` | 1 zwischen dem ersten `step` und dem Ende. |
| `sqlite3_stmt *sqlite3_next_stmt(sqlite3 *, sqlite3_stmt *)` | Die nächste offene Anweisung der Verbindung, in der Reihenfolge der Vorbereitung. `NULL` liefert die erste. |

## Parameter binden (ab 1)

| Funktion | Verhalten |
|---|---|
| `sqlite3_bind_null(st, i)` | NULL. |
| `sqlite3_bind_int(st, i, int)`, `sqlite3_bind_int64(st, i, sqlite3_int64)` | Ganzzahl. |
| `sqlite3_bind_double(st, i, double)` | Gleitkommazahl. |
| `sqlite3_bind_text(st, i, const char *, int n, void(*)(void *))` | UTF-8-Text. `n < 0` bedeutet bis zur NUL. |
| `sqlite3_bind_text64(st, i, const char *, sqlite3_uint64 n, destructor, unsigned char encoding)` | Wie `bind_text`. `encoding` 1 = UTF-8, 2 = UTF-16LE, 3 = UTF-16BE; UTF-16 wird umgewandelt. |
| `sqlite3_bind_blob(st, i, const void *, int n, destructor)`, `sqlite3_bind_blob64` | BLOB. |
| `sqlite3_bind_zeroblob(st, i, int n)`, `sqlite3_bind_zeroblob64` | BLOB aus n Null-Bytes. |
| `int sqlite3_bind_parameter_count(st)` | Größter Parameterindex. |
| `int sqlite3_bind_parameter_index(st, const char *name)` | Index von `:name`, `@name`, `$name` oder `?NNN`, sonst 0. |
| `const char *sqlite3_bind_parameter_name(st, int i)` | Name mit Präfix. `NULL` für `?` und für einen Index außerhalb. |

Rückgabe der Bind-Funktionen:

- `SQLITE_OK` bei Erfolg.
- `SQLITE_RANGE` (25) für einen Index außerhalb.
- `SQLITE_MISUSE`, während die Anweisung läuft.

**Destruktoren:** Die Bibliothek kopiert den Wert immer. `SQLITE_STATIC` (0) und
`SQLITE_TRANSIENT` (-1) wirken daher gleich. Eine andere Destruktor-Funktion wird gleich nach dem
Kopieren über libffi aufgerufen, auch wenn das Binden fehlschlägt. Das entspricht dem Vertrag des
Originals.

## Ergebnisse (ab 0)

| Funktion | Verhalten |
|---|---|
| `int sqlite3_column_count(st)` | Zahl der Ergebnisspalten. |
| `int sqlite3_data_count(st)` | Werte der aktuellen Zeile, 0 ohne Zeile oder nach `DONE`. |
| `const char *sqlite3_column_name(st, i)` | Spaltenname. `NULL` für einen Index außerhalb. |
| `const char *sqlite3_column_decltype(st, i)` | Deklarierter Typ, `NULL` für Ausdrücke. |
| `int sqlite3_column_type(st, i)` | 1–5. `SQLITE_NULL` (5) auch ohne Zeile. |
| `sqlite3_int64 sqlite3_column_int64(st, i)` | Ganzzahl, mit Umwandlung wie im Original. |
| `int sqlite3_column_int(st, i)` | Die unteren 32 Bits von `column_int64`, wie im Original. |
| `double sqlite3_column_double(st, i)` | Gleitkommazahl. |
| `const unsigned char *sqlite3_column_text(st, i)` | UTF-8-Text mit NUL. `NULL` für SQL-NULL. |
| `const void *sqlite3_column_blob(st, i)` | Bytes. `NULL` für SQL-NULL. |
| `int sqlite3_column_bytes(st, i)` | Länge in Bytes des Textes bzw. BLOBs. |

**Lebensdauer:** Die Zeiger von `column_text`, `column_blob`, `column_name` usw. gelten wie im
Original bis zum nächsten `step`, `reset` oder `finalize`. `column_text` und `column_blob` auf
dieselbe Spalte wandeln den Wert wie im Original um.

## `sqlite3_exec`

```c
int sqlite3_exec(sqlite3 *, const char *sql,
                 int (*callback)(void *, int, char **, char **), void *arg, char **errmsg);
```

- Führt alle Anweisungen des Textes aus.
- Für jede Zeile ruft es `callback(arg, n, werte, namen)` auf. Ein NULL-Wert ist ein `NULL`-Zeiger.
- Gibt der Callback einen Wert ungleich 0 zurück, endet `exec` mit `SQLITE_ABORT`.
- Bei einem Fehler bekommt `*errmsg` eine Kopie der Meldung. Der Aufrufer gibt sie mit
  `sqlite3_free` frei.
- Der Callback wird über libffi aufgerufen. Fehlt libffi, meldet `exec` mit Callback einen Fehler.
  Ohne Callback (`NULL`) braucht `exec` libffi nicht.

## Callbacks und libffi

Funktionszeiger des Aufrufers (der `exec`-Callback und die Bind-Destruktoren) ruft die Bibliothek
über libffi auf. libffi wird zur Laufzeit geladen (`Soft Declare`):

- Linux: `libffi.so.8`.
- Windows und macOS: über den Namen der Systembibliothek (ungeprüft auf echter Hardware).

Fehlt libffi, meldet `exec` mit Callback einen Fehler. Destruktoren werden dann nicht aufgerufen,
der Speicher des Aufrufers bleibt belegt.

## Fehlende Funktionen

Alle anderen Funktionen von `sqlite3.h` gibt es nicht, darunter:

- eigene Funktionen und Kollationen: `sqlite3_create_function*`, `sqlite3_create_collation*`,
  `sqlite3_value_*`, `sqlite3_result_*`
- `sqlite3_backup_*` und `sqlite3_blob_*`
- UTF-16-Funktionen: `sqlite3_column_text16`, `sqlite3_open16`, `sqlite3_prepare16*`
- variadische Funktionen: `sqlite3_mprintf`, `sqlite3_config`, `sqlite3_db_config`. Sie lassen sich
  in tsbNeoBasic nicht deklarieren (Punkt 8).
- `sqlite3_column_value`, `sqlite3_expanded_sql`, `sqlite3_table_column_metadata`,
  `sqlite3_wal_checkpoint_v2`, `sqlite3_update_hook`, `sqlite3_commit_hook`, `sqlite3_trace_v2`,
  `sqlite3_progress_handler`, `sqlite3_load_extension`, `sqlite3_enable_load_extension`

Ein Programm, das eine davon braucht, startet mit der Bibliothek nicht (fehlendes Symbol).
Verwandte Funktionen gibt es oft als SQL, zum Beispiel `PRAGMA wal_checkpoint`.
