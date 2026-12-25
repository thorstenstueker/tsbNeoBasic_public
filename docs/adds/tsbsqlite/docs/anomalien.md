# Anomalien: Abweichungen, Grenzen, bekannte Fehler

Stand 1.1.0 (2026-12-11). Hier steht alles, worin sich tsbDBsqlite vom Original (SQLite 3.56.0) oder
der Adapter von der früheren eingebauten `SQLiteDatabase` (tsbNeoBasic bis 0.43.0) unterscheidet.
Dazu kommen die bekannten offenen Fehler. Ab tsbNeoBasic 27.0.0 ist der Adapter der SQLite-Treiber.

Die Nummern verweisen auf die Punkte in `ROADMAP.md`, dort stehen Nachweis und Verlauf. Das Risiko
ist dort bewertet als Wahrscheinlichkeit × Auswirkung, jeweils niedrig, mittel oder hoch.

**Grundsatz:** Was fehlt, meldet einen Fehler. Falsche Daten entstehen nicht. Ausnahmen davon sind
in diesem Dokument **fett** markiert.

## 1. Offene Fehler

Keine. Die letzten offenen Fehler sind in 1.0.0 behoben:

| Nr. | Was | Behebung |
|---|---|---|
| 63 | `LIKE`, `GLOB` sowie `trim`/`ltrim`/`rtrim` mit Zeichenliste brauchten bei langem Text quadratisch lange (100 000 Zeichen: 10,8 s). | Der Text wird in einem Durchgang über die Bytes zerlegt. 1 000 000 Zeichen brauchen jetzt deutlich unter 1 s. Ungültiges UTF-8 wird wie im Original gelesen. |
| 66 | Adapter: `SaveRow`/`Update` und `RemoveRow`/`DeleteRecord` änderten **still nichts** bei Zeilen mit einem BLOB aus gültigem UTF-8 (auch einem leeren BLOB) oder mit Text aus ungültigem UTF-8. | Die Zeile wird mit dem gelesenen Typ gesucht. Wird sie nicht gefunden (etwa weil sie seit dem Lesen geändert wurde), kommt ein Fehler. |
| 67 | Adapter: `IsUtf8` prüfte nicht streng. Surrogates, überlange Formen und Werte über U+10FFFF wurden als TEXT gespeichert und kamen beim Lesen als U+FFFD zurück (68). | Strenge Prüfung nach RFC 3629; solche Bytes werden als BLOB gespeichert. |

## 2. Eigene Schnittstelle der Bibliothek (`TsbSQLite`, `TsbStatement`, `TsbCursor`)

| Punkt | Verhalten |
|---|---|
| `TsbStatement.Step` nach 101 | Bleibt bei 101 bis `Reset`. `sqlite3_step` beginnt dagegen von selbst neu, wie das Original. |
| `TsbSQLite.Changes` | Zählt nur `InsertRow`/`UpdateRow`/`DeleteRow`. Für SQL `SELECT changes()` benutzen. |
| `TsbSQLite.ExecuteSchema` | Älterer Weg aus Stufe 2. `CREATE TEMP TABLE` ergibt dort „temporary tables are not supported yet“. Über `Execute` oder `Prepare` geht es. |
| `TsbCursor` | Die Spaltenfunktionen ohne Zeile oder nach einem Abbruch lösen eine Ausnahme aus. In BASIC ist das eine `RuntimeException`. `TsbStatement` liefert stattdessen Standardwerte. |
| Offene Cursor und Anweisungen nach einer Änderung (15, 28) | Ändert eine Verbindung eine Tabelle, die ein offener `TsbCursor` oder ein laufendes `SELECT` liest, bricht dieses beim nächsten Schritt mit Code 4 „abort“ ab. Das Original liest weiter. Risiko mittel × gering. Abhilfe: das Ergebnis erst ganz lesen, dann ändern. Der Adapter macht das immer so. |
| Unbrauchbare Verbindung | Nach einem abgebrochenen Commit (E/A-Fehler) melden alle Funktionen Code 21, bis zum `Close`. Beim nächsten Öffnen wird das Journal bzw. Log verarbeitet. |
| `Fresh` | Ist die Datei bei Abfragen der Eigenschaften (`PageCount`, `ObjectNames` …) gesperrt, kommt der letzte bekannte Stand mit `ErrorCode` 5. |
| Leere Zeile (18) | `InsertRow` mit `{}`/`[]` fügt `DEFAULT VALUES` ein. Das ist eine bewusste Entscheidung. |

## 3. C-Schnittstelle `sqlite3_*` (8, 11, 49, 64)

| Punkt | Verhalten | Risiko |
|---|---|---|
| Umfang | 75 Funktionen. Alle anderen fehlen, z. B. `create_function`, `value_*`, `result_*`, `backup_*`, `blob_*`, `*16`, `mprintf`, `config`, Hooks. Ein Programm, das eine davon braucht, startet nicht (fehlendes Symbol). | mittel × mittel (für „jedes Programm läuft ohne Änderung“) |
| Variadische Funktionen (8) | `sqlite3_mprintf`, `sqlite3_config`, `sqlite3_db_config` lassen sich in tsbNeoBasic nicht deklarieren. Sie fehlen. | mittel × mittel |
| **Busy-Timeout-Standard (64)** | Ohne `sqlite3_busy_timeout` wartet eine Verbindung **5000 ms** auf Sperren. Das Original wartet gar nicht und meldet sofort `SQLITE_BUSY`. Programme mit eigener Wiederholschleife warten dadurch länger. Mit `sqlite3_busy_timeout(db, 0)` verhält sich die Bibliothek wie das Original. | niedrig × gering |
| `sqlite3_extended_errcode` | Liefert den Hauptcode (19 statt 2067 usw.). | niedrig × gering |
| `sqlite3_busy_handler` | Die Funktion wird nicht aufgerufen. `NULL` heißt, nicht zu warten, sonst wird 5000 ms gewartet. | niedrig × gering |
| `sqlite3_interrupt` | Tut nichts. | niedrig × gering |
| `sqlite3_sourceid` | Eigener Text statt Datum und Prüfsumme. | niedrig × gering |
| `sqlite3_prepare_v3` | `prepFlags` wird ignoriert. | niedrig × gering |
| `sqlite3_open_v2` | `zVfs` und die meisten Flags und URI-Parameter werden ignoriert (siehe [c-api.md](c-api.md)). | niedrig × gering |
| `:memory:`, `""`, `mode=memory` | Eine temporäre Datei statt Arbeitsspeicher. Sie wird beim Schließen gelöscht, bleibt nach einem Absturz aber liegen. | niedrig × gering |
| libffi | Callbacks (`exec`) und Destruktoren brauchen libffi. Fehlt sie, meldet `exec` mit Callback einen Fehler, und Destruktoren werden nicht gerufen (Speicherleck beim Aufrufer). | niedrig × mittel |
| Austausch von `libsqlite3.so.0` (11) | Mit einem fremden Programm nicht geprüft. Die Bibliothek ist etwa 13 MB groß. | niedrig × gering |
| Handles | Sind geprüfte Nummern, keine Zeiger. Ein falsches Handle ergibt `MISUSE` statt eines Absturzes. Das ist eine Verbesserung. | – |

## 4. SQL

### Was fehlt (Fehlermeldung, keine falschen Daten)

| Nr. | Was |
|---|---|
| 65 | Mathe-Funktionen (`sqrt`, `pow`, `floor`, `ceil`, `ln`, `log`, `exp`, `pi`, `mod`, `trunc`, `sin` … – in den üblichen Builds des Originals vorhanden); `unhex`; `sqlite_source_id`; `sqlite_compileoption_used/get`; `sqlite_offset` |
| 65 | `UPDATE … FROM`; `ORDER BY` in Aggregaten (`group_concat(x ORDER BY y)`); geklammerte Joins `FROM (a JOIN b)` |
| 23 | `EXPLAIN` ohne `QUERY PLAN`; eigene Kollationen; `REGEXP`/`MATCH` |
| 39 | `ALTER TABLE … ADD/DROP CONSTRAINT`, `ALTER COLUMN` |
| Stufe 7 | virtuelle Tabellen: FTS5, R-Tree, `CREATE VIRTUAL TABLE`. Solche Tabellen in vorhandenen Dateien lassen sich nicht lesen. |
| 47 | `journal_mode` `truncate`/`persist`/`memory`/`off`; `locking_mode = exclusive`; `secure_delete = 1` |
| 43 | `RETURNING` auf einer View mit `INSTEAD OF` |
| 48 | TEMP-Trigger auf Tabellen einer anderen Datenbank |
| 34 | Argumente von `json_each`/`json_tree`, die eine spätere Tabelle im `FROM` benutzen |
| – | `INTERSECT`/`EXCEPT` im ersten Teil einer rekursiven CTE |

### Schreiben wird abgelehnt (14)

Folgende Ziele lassen sich nicht beschreiben:

- Dateien mit `auto_vacuum`
- Dateien mit Schemaformat unter 4
- direkte Änderungen an `sqlite_schema`
- virtuelle Tabellen

Lesen geht bei den ersten beiden. Die Meldung ist klar. (Tabellen mit Triggern und Views sind
seit Stufe 5d beschreibbar.)

### Anderes Ergebnis als im Original

| Nr. | Abweichung | Risiko |
|---|---|---|
| 44 | **`OR REPLACE` (auch Upsert mit `REPLACE`) prüft verdrängte Zeilen nicht gegen Fremdschlüssel und löst keine `ON DELETE`-Aktion aus.** Kind-Zeilen können danach auf eine gelöschte Zeile zeigen. | niedrig × mittel |
| 43 | **`OR REPLACE` löscht verdrängte Zeilen ohne `DELETE`-Trigger**, auch mit `recursive_triggers = ON`. Die Konfliktregel der auslösenden Anweisung gilt nicht für die Anweisungen im Trigger. | niedrig × gering |
| 44 | Beim Suchen der Kind-Zeilen gilt die Affinität der Kind-Spalte statt der der Eltern-Spalte. Das wirkt sich nur bei gemischten Typen aus. | niedrig × gering |
| 48 | **`COMMIT` über mehrere Dateien (`ATTACH`) ist nicht atomar.** Es gibt kein Super-Journal. Ein Absturz mitten im Commit kann eine Datei bestätigt hinterlassen und die andere nicht. | niedrig × mittel |
| 48 | Fremdschlüssel suchen Tabellen ohne Schema in allen Datenbanken. Qualifizierte Namen in Views und Triggern sind erlaubt (das Original lehnt sie ab). `REINDEX schema.x` wirkt nicht auf angehängte Datenbanken. | niedrig × gering |
| 33 | Bei `ON CONFLICT (…) WHERE …` wird nicht geprüft, ob das `WHERE` das des partiellen Index einschließt. Ziele über Ausdrucks-Indizes werden nicht erkannt. | niedrig × gering |
| 35 | `SELECT *` über gleichnamige Quellen ohne Alias liefert Spalten statt „ambiguous column name“. | niedrig × gering |
| 36 | Ein JSON-Wert bleibt auch durch eine materialisierte Unterabfrage hindurch JSON. | niedrig × gering |
| 37 | Bei falsch benutzten Fensterfunktionen kommt eine andere, genauere Fehlermeldung. | niedrig × gering |
| 38 | Gleitende Fensterrahmen rechnen je Zeile neu. Bei `REAL`-Summen kann die letzte Stelle abweichen. Bei gleichen Sortierwerten ist die Sortierung stabil. | niedrig × gering |
| 39, 41 | Einige Sonderfälle bei `ALTER TABLE … RENAME` (Quotes in `DEFAULT`/Indizes, Meldungstexte). | niedrig × gering |
| 44 | „foreign key mismatch“ und eine fehlende Elterntabelle werden erst beim ersten `Step` gemeldet, nicht schon beim Vorbereiten. | niedrig × gering |
| 47 | `EXPLAIN QUERY PLAN` zeigt den eigenen Plan. `wal_checkpoint` arbeitet immer wie `PASSIVE`; die Zahl der Log-Frames weicht ab. `optimize` tut nichts. `cache_size`, `temp_store` und `journal_size_limit` haben keine Wirkung. `table_info` ohne Schema sucht nur in `main`. | niedrig × gering |
| 58 | Die Tiefengrenze 1000 greift bei Klammern und Funktionen schon bei etwa 999. Bei sehr tiefen Ausdrücken dauert der Fehlerweg bis zu 1 s. | niedrig × gering |
| 62 | Joins über mehr als 64 Tabellen werden ausgeführt (das Original lehnt ab). 100 000 `UNION ALL`-Teile ergeben „out of memory“ statt „too many terms“. | niedrig × gering |
| 25 | Ohne `ORDER BY` kann die Zeilenreihenfolge abweichen. Nackte Spalten in Aggregaten kommen aus der letzten Zeile der Gruppe. Beides legt SQL nicht fest. | – |
| 32 | Wo 3.54 und 3.56 sich unterscheiden (`printf('%#05x')`, Modifikator `'+24:00'`, `ALTER TABLE`-Sonderfälle), gilt 3.56. | – |

### Laufzeit und Speicher

| Nr. | Verhalten | Risiko |
|---|---|---|
| 24 | Indizes werden nicht für `ORDER BY`, `OR` und Ausdrücke benutzt. | niedrig × gering |
| 16 | Alle geänderten Seiten einer Transaktion liegen bis zum Commit im Speicher. | niedrig × mittel |
| 26 | `UPDATE`/`DELETE` sammeln zuerst alle betroffenen rowids. `INSERT … SELECT` liest zuerst alle Quellzeilen. | niedrig × gering |
| 40 | `DROP COLUMN` und `VACUUM` halten die Daten im Speicher. `VACUUM` behält die Seitengröße, übernimmt aber weder reservierte Bytes noch `auto_vacuum`. | niedrig × gering |
| 17 | Die Datei schrumpft nur durch `VACUUM`. Ein `auto_vacuum` gibt es nicht. | niedrig × gering |
| 43 | Trigger-Programme werden bei jedem Lauf neu vorbereitet. | – |
| 12 | Speicherfehler sind ausgeschlossen, Logikfehler bleiben möglich (falsches Ergebnis, Endlosschleife, hoher Speicherbedarf). Gegenmittel: die Grenzen aus [sql.md](sql.md#grenzwerte) und Fuzz-Tests. | – |

## 5. Dateien, Sperren, mehrere Prozesse

| Nr. | Verhalten | Risiko |
|---|---|---|
| 5 | Die Sperren und `fsync` für Windows und macOS sind umgesetzt, ab 1.1.0 auch für Android (Zweige von Linux, `errno` über `__errno`) und iOS (Zweige von macOS). Geprüft: unter Linux simuliert und unter Wine. **Nicht** geprüft: echte Windows- und macOS-Rechner, Android- und iOS-Geräte, ARM-Hardware, Stromausfall. Bis 1.0.x liefen Android und iOS ohne Sperren und ohne `fsync` (Ersatz über `BinaryStream`). | niedrig × hoch |
| 20 | Busy-Timeout-Standard 5000 ms. Es gibt keinen eigenen Busy-Handler (Callback). | niedrig × gering |
| 21 | Netzwerk-Dateisysteme (NFS, SMB) sind nicht geprüft. Die Sperren hängen dort vom Dateisystem ab, wie beim Original. | niedrig × mittel |
| 22 | Ein WAL-Commit, der nach dem Schreiben der Frames abbricht, zählt, wie im Original. | – |
| 48 | TEMP-Datenbanken und `ATTACH ''`/`':memory:'` sind temporäre Dateien (`tsbdbsqlite-temp-…`, `tsbdbsqlite-attach-…`). Nach einem Absturz bleiben sie liegen. Dass sie beim Schließen gelöscht werden, ist nicht durch einen Test belegt. | niedrig × gering |
| Adapter | (bis tsbNeoBasic 0.43.0) Dieselbe Datei nicht gleichzeitig mit der eingebauten `SQLiteDatabase` und mit diesem Adapter im selben Programm öffnen. Ab 27.0.0 gibt es die eingebaute Klasse nicht mehr. | niedrig × hoch |

## 6. Verschlüsselung (56)

Ausführlich in [verschluesselung.md](verschluesselung.md).

| Verhalten | Risiko |
|---|---|
| Eigenes Format, nur mit dieser Bibliothek lesbar (gewollt). Mit Dateien der eingebauten Klasse oder von SQLCipher nicht kompatibel. | – |
| Seitengröße, Journal-Modus und Dateigröße bleiben sichtbar. | niedrig × gering |
| Das Zurückspielen alter, echter Seitenfassungen wird nicht erkannt. | niedrig × mittel |
| Das Passwort und der HMAC-Schlüssel liegen als `String` im Framework und lassen sich nicht sicher löschen. | niedrig × mittel |
| Kein `PRAGMA key`/`rekey`. Kein `ATTACH` einer verschlüsselten Datei. | niedrig × gering |
| `Encrypt`/`Decrypt`/`rekey` prüfen nicht, ob andere Verbindungen offen sind. Bricht der Vorgang zwischen den Umbenennungen ab, liegen zwei Dateien da. | niedrig × mittel |

## 7. Adapter (`SQLiteDatabase` und Co.) im Vergleich zur eingebauten Klasse

| Punkt | Verhalten | Risiko |
|---|---|---|
| 51 | **`For Each row In rs`** ging bis tsbNeoBasic 0.43.0 nicht (das Programm endete ohne Meldung, Ursache im Framework). **Behoben in tsbNeoBasic 27.0.0** (dort Anomalie A-188); mit 0.43.0: `TsbRowSet(rs).Rows` oder `While Not rs.AfterLastRow`. | niedrig × mittel |
| `EditRow`/`SaveRow`/`RemoveRow` | Nur für `SELECT … FROM tabelle [WHERE/ORDER BY/LIMIT]`, und nur mit echten Spaltennamen ohne Alias. Die Zeile wird über alle gelesenen Werte gefunden, jeweils mit dem gelesenen Typ: bei gleichen Zeilen die erste. Hat sich die Zeile inzwischen geändert oder wurde sie gelöscht, kommt `DatabaseException` „the row was not found …“ (bis 0.7.1: still nichts, Punkt 66). Bei `WITHOUT ROWID` geht es nicht. | niedrig × gering |
| BLOB-Spalte mit `String` ändern (66) | Ein neuer Wert aus gültigem UTF-8 wird als TEXT gespeichert (Regel „nach Wert“), auch in einer Spalte, die vorher einen BLOB hatte. | niedrig × gering |
| Text mit ungültigem UTF-8 oder NUL-Bytes lesen (68), nur mit der DLL | Kommt mit U+FFFD an Stelle der ungültigen Bytes an und endet am ersten NUL-Byte. Mit dem Quell-Paket kommen die Bytes unverändert an. Wird die Spalte geändert, steht danach U+FFFD in der Datei. Die echten Bytes liefert `TsbStatement.ColumnBlob`. Gefunden wird die Zeile über ihre echten Bytes. | niedrig × gering |
| Ergebnis im Speicher | `SelectSQL` liest **alle** Zeilen auf einmal. Bei sehr großen Ergebnissen ist der Speicherbedarf hoch. Dafür hält das Ergebnis keine Sperre. | niedrig × mittel |
| BLOB beim Lesen | Kommt als `String` mit Bytes zurück, nicht als `MemoryBlock`. `StringValue` und `NativeValue` liefern die Bytes. | niedrig × gering |
| `String` mit ungültigem UTF-8 schreiben | Wird als **BLOB** gespeichert. | – |
| `IsUtf8` (67) | Seit 1.0.0 streng nach RFC 3629: Überlange Formen, Surrogates und Werte über U+10FFFF gelten als ungültig und werden als BLOB gespeichert (bis 0.7.1 als TEXT). | – |
| `Date`/`DateTime` | Werden als `YYYY-MM-DD HH:MM:SS` gespeichert, wie in SQLite üblich. | – |
| `Currency` | Wird als REAL gespeichert und verliert dabei die Exaktheit. | niedrig × gering |
| Fehlercodes | SQLite-Codes. Constraint-Fehler sind 19, nicht 1. | – |
| `ColumnAt` außerhalb | `OutOfBoundsException`. | – |
| `RemoveRow` | Entfernt die Zeile auch aus dem Ergebnis (`RowCount` sinkt). | – |
| `ExecuteSQL` mit Werten | Führt nur die **erste** Anweisung des Textes aus. Der Rest wird ohne Meldung übergangen. Ohne Werte laufen alle. | niedrig × mittel |
| `Prepare` | Der Text wird erst beim ersten Ausführen vorbereitet. Ein Syntaxfehler zeigt sich daher dort. | – |
| `BackUp` | Läuft synchron und auf einmal über `VACUUM INTO`. `period` wird ignoriert, `Progress` nicht aufgerufen. Bis 1.0.x wurde die Zieldatei zuerst gelöscht; **behoben in 1.1.0**: die Kopie entsteht in einer temporären Datei und ersetzt das Ziel erst, wenn sie vollständig ist. | – |
| `CreateBlob`/`OpenBlob` | Gab es bis 1.0.x nicht; **ab 1.1.0** vorhanden (`SQLiteBlob`). Der Wert liegt beim Öffnen ganz im Speicher; `Write` speichert jedes Mal den ganzen Wert. | niedrig × gering |
| `LibraryVersion` | `"3.56.0"`, die kompatible SQLite-Version, nicht die Version von tsbDBsqlite. | – |
| `BusyTimeout` | Eigenschaft nur im Adapter, Standard 5000 ms. | – |
| `FieldSchema` | `Length` ist immer 0. `FieldType` wird aus dem deklarierten Typ abgeleitet (siehe [adapter.md](adapter.md#schema)). | niedrig × gering |
| `DatabaseFile = Nil` | Private Datenbank in einer temporären Datei. `Encrypt` geht dort nicht. | – |

## 8. Plattformen

| Plattform | Stand 1.0.0 |
|---|---|
| Linux x64 | alle Tests bestanden (siehe [README.md](README.md#prüfnachweis-100)) |
| Linux arm64, armhf | gebaut, **nicht** auf Hardware getestet |
| Windows x64 | gebaut. Unter Wine bestanden bis 0.6.1. **0.7.1 und 1.0.0 unter Wine noch nicht gelaufen** (`tests/wine.sh`). Echtes Windows nicht getestet. |
| macOS x64, arm64 | gebaut. Die Sperrlogik ist unter Linux simuliert. **Nicht** auf echter Hardware getestet. |
