# Schnittstelle der Bibliothek

Die Bibliothek exportiert drei Klassen: `TsbSQLite` (Verbindung), `TsbStatement` (vorbereitete
SQL-Anweisung) und `TsbCursor` (Zeilen einer Tabelle ohne SQL). Jede Klasse ist zweifach erreichbar:

- **In BASIC** als `TsbSQLite`, `TsbStatement` und `TsbCursor`: im Code-Release direkt (die
  Klassen aus `API/` sind Teil des Programms), mit der DLL über das erzeugte Modul
  `tsbDBsqliteLibrary` (Datei `build/<Ziel>/tsbDBsqliteLibrary.tsbnb`; dort auch mit Modulnamen
  `tsbDBsqliteLibrary.TsbSQLite` erreichbar). Ohne Modulnamen geschrieben läuft der Code mit
  beiden Formen. Texte kommen über die DLL als C-Zeichenkette an (Punkt 68).
- **In C** über `tsbDBsqlite.h`. Die Funktionen heißen `<Klasse>_<Methode>(self, …)`.

Daneben gibt es die SQLite-Schnittstelle `sqlite3_*`, siehe [c-api.md](c-api.md).

## Allgemeine Regeln

### Typen

| BASIC (im Modul) | C | Bemerkung |
|---|---|---|
| `Int64` | `int64_t` | Alle ganzzahligen Ergebnisse. Fehlercodes kommen in BASIC als `Int64` zurück. |
| `Int32` | `int32_t` | Parameter `ms`, `v`, `point` und die Indizes von `TsbStatement`. |
| `Boolean` | `uint8_t` (0/1) | |
| `String` | `const char *` (Eingabe) / `char *` (Ergebnis) | Immer UTF-8. |
| `MemoryBlock` | `const void *` + `int64_t size` / `void *` + `int64_t *size` | BLOBs. |
| `String()` | `char **` + `int64_t *count` | Listen von Namen. |
| Klasse | `TsbSQLiteRef`, `TsbStatementRef`, `TsbCursorRef` | Handles. |

### Fehler

- Die Funktionen melden Fehler über ihren Rückgabewert: `False`, `""`, `Nil`/`NULL` oder einen
  Fehlercode. `ErrorCode` und `ErrorMessage` des Objekts sagen dann, was los war.
- Ein erfolgreicher Aufruf setzt `ErrorCode` auf 0 zurück.
- Wenige Funktionen lösen in der Bibliothek eine Ausnahme aus, zum Beispiel die Spaltenfunktionen
  eines geschlossenen `TsbCursor`. In BASIC kommt diese Ausnahme als **`RuntimeException`** an.
  `Message` enthält dann den Text, `ErrorNumber` die Nummer. In C liefert die Funktion 0/`NULL`,
  `tsbDBsqlite_LastError()` liefert den Text und `tsbDBsqlite_LastErrorNumber()` die Nummer. Beide
  gelten je Thread.

### Fehlercodes

Die Codes sind dieselben wie in SQLite:

| Code | Name | Bedeutung |
|---|---|---|
| 0 | OK | kein Fehler |
| 1 | ERROR | SQL-Fehler, fehlende Tabelle, Syntaxfehler, Grenze überschritten |
| 2 | INTERNAL | interner Fehler der Bibliothek (sollte nicht vorkommen; bitte melden) |
| 3 | PERM | keine Berechtigung |
| 4 | ABORT | Abbruch, z. B. ein offener Cursor nach einer Änderung (Punkt 15) |
| 5 | BUSY | Datei gesperrt, „database is locked“ nach Ablauf des Busy-Timeouts |
| 6 | LOCKED | Tabelle in derselben Verbindung gesperrt |
| 7 | NOMEM | Speichergrenze (`hard_heap_limit`) überschritten |
| 8 | READONLY | Schreiben auf eine nur lesbare Verbindung |
| 10 | IOERR | Ein-/Ausgabefehler |
| 11 | CORRUPT | Datei beschädigt („database disk image is malformed“) |
| 12 | NOTFOUND | nicht gefunden |
| 13 | FULL | Datenträger voll |
| 14 | CANTOPEN | Datei lässt sich nicht öffnen |
| 15 | PROTOCOL | Sperrprotokoll gestört |
| 17 | SCHEMA | Schema hat sich geändert |
| 18 | TOOBIG | Text oder BLOB zu groß (über 1 000 000 000 Bytes) |
| 19 | CONSTRAINT | `UNIQUE`, `NOT NULL`, `CHECK`, `FOREIGN KEY` verletzt |
| 20 | MISMATCH | Datentyp passt nicht (z. B. rowid kein Integer) |
| 21 | MISUSE | Fehlbedienung: Verbindung nicht offen, nach Fehler unbrauchbar, falsches Handle |
| 22 | NOLFS | |
| 23 | AUTH | |
| 25 | RANGE | Parameter- oder Spaltenindex außerhalb des Bereichs |
| 26 | NOTADB | keine Datenbankdatei oder falsches Passwort |
| 100 | ROW | `Step`: eine Zeile liegt bereit |
| 101 | DONE | `Step`: die Anweisung ist fertig |

### Spaltentypen

Diese Werte liefert `ColumnType`: 1 Integer, 2 Gleitkomma, 3 Text, 4 BLOB, 5 NULL.

### Regeln für C

- **Texte, die die Bibliothek zurückgibt** (`char *`), gehören dem Aufrufer. Er gibt sie mit
  `tsbDBsqlite_FreeString` frei.
- Jede Textfunktion hat eine Variante `…Buf(…, char *buf, int64_t size)`. Sie schreibt höchstens
  `size - 1` Bytes und eine abschließende NUL in den Puffer und teilt nie ein UTF-8-Zeichen. Sie
  gibt die volle Länge ohne NUL zurück, bei einem Fehler -1. Mit `buf = NULL` und `size = 0`
  erfragt man nur die Länge.
- **BLOBs** (`void *` + `size`) und Arrays gibt der Aufrufer mit `tsbDBsqlite_FreeArray` frei.
  Listen von Texten (`char **` + `count`) gibt er mit `tsbDBsqlite_FreeStringArray(p, count)` frei.
- **Handles**: `TsbSQLite_New()` erzeugt eine Verbindung. `<Klasse>_Release` gibt ein Handle frei,
  `<Klasse>_Retain` erhöht seinen Zähler. Auch Handles, die die Bibliothek zurückgibt (`Prepare`,
  `OpenTable`), muss der Aufrufer mit `Release` freigeben.
- **Threads**: Aufrufe aus beliebigen Threads sind erlaubt. Ein Objekt gleichzeitig aus mehreren
  Threads zu benutzen ist nicht geprüft (ungeprüft); wir empfehlen eine Verbindung je Thread.
- `tsbDBsqlite_Poll(ms)` lässt Timer und Threads der Bibliothek zwischen den Aufrufen laufen. Die
  Datenbank selbst braucht es nicht.

### Modul `tsbDBsqliteLibrary` (BASIC)

- `Sub Poll(ms As Int32 = 0)` entspricht `tsbDBsqlite_Poll`.
- Das Modul enthält außerdem `Declare`-Hüllen für die `sqlite3_*`-Funktionen (`LibVersion`, `Open`,
  `OpenV2`, `PrepareV2`, `StepStmt`, `ResetStmt`, `Exec` …), mit `Ptr`-Parametern wie in C. Für
  BASIC-Programme sind die Klassen bequemer. Die Hüllen eignen sich vor allem für Tests.
- Die Bibliothek wird zur Laufzeit gesucht. Sie liegt im Ordner `Libs` neben dem Programm oder
  neben der ausführbaren Datei.

---

## Klasse `TsbSQLite` – eine Verbindung

Eine Verbindung zu einer Datenbankdatei. Mehrere Verbindungen und Programme können dieselbe Datei
gleichzeitig benutzen, auch das Original. Für die Sperren gilt:

- Eine Verbindung wartet bis zum Busy-Timeout (Standard 5000 ms) auf die anderen. Danach meldet
  sie Code 5.
- Schreiben darf immer nur eine Verbindung zur Zeit.
- Lesen läuft im WAL-Modus parallel zum Schreiben. Im Rollback-Modus wird es während des Commits
  gesperrt.

### Konstruktion und Freigabe

| BASIC | C | Beschreibung |
|---|---|---|
| `New tsbDBsqliteLibrary.TsbSQLite` | `TsbSQLiteRef TsbSQLite_New(void)` | Neue, noch geschlossene Verbindung. |
| (automatisch) | `TsbSQLite_Release(db)` | Gibt die Verbindung frei. Eine offene Datei wird dabei geschlossen. |

### Bibliotheksinformation (Shared)

| BASIC | C | Beschreibung |
|---|---|---|
| `Shared Function Version() As String` | `char *TsbSQLite_Version(void)` | Version der Bibliothek, z. B. `"1.0.0"`. |
| `Shared Function CipherSelfTest() As String` | `char *TsbSQLite_CipherSelfTest(void)` | Prüft XChaCha20, HMAC-SHA256 und PBKDF2 gegen die veröffentlichten Testvektoren und das Seitenformat. Gibt `""` zurück, wenn alles stimmt, sonst die Fehler, einen je Zeile. Sinnvoll einmal beim Programmstart. |
| `Shared Sub TestSetLockStrategy(mode As String)` | `void TsbSQLite_TestSetLockStrategy(const char *mode)` | **Nur für Tests.** Unter 64-Bit-Linux benutzen Dateien, die ab jetzt geöffnet werden, das Sperrprotokoll von macOS (`"process"`) oder Windows (`"windows"`) statt dem von Linux (`""`). Ein Release-Build ignoriert den Aufruf. |

### Öffnen, Erzeugen, Schließen

| BASIC | C | Beschreibung |
|---|---|---|
| `Function Open(path As String) As Boolean` | `TsbSQLite_Open` | Öffnet eine vorhandene Datei zum Lesen und Schreiben. Ist die Datei schreibgeschützt, wird sie nur lesend geöffnet. Eine vorher offene Datei wird geschlossen. Fehler: 14 (fehlt oder lässt sich nicht öffnen), 26 (keine Datenbank oder falsches Passwort), 11 (beschädigt), 5 (gesperrt). |
| `Function OpenReadOnly(path As String) As Boolean` | `TsbSQLite_OpenReadOnly` | Öffnet nur zum Lesen. Schreibversuche geben Code 8. |
| `Function Create(path As String) As Boolean` | `TsbSQLite_Create` | Öffnet die Datei. Fehlt sie, wird eine leere Datenbank angelegt. Mit gesetztem Passwort (`SetKey`) wird eine neue Datei verschlüsselt angelegt. |
| `Sub Close()` | `TsbSQLite_Close` | Schließt die Datei. Eine offene Transaktion wird zurückgerollt, und alle Anweisungen und Cursor dieser Verbindung werden unbrauchbar. Mehrfacher Aufruf ist erlaubt. |
| `Function IsOpen() As Boolean` | `TsbSQLite_IsOpen` | True, wenn eine Datei offen ist. |
| `Function IsReadOnly() As Boolean` | `TsbSQLite_IsReadOnly` | True, wenn die Verbindung nur lesen darf. |
| `Sub SetBusyTimeout(ms As Int32)` | `TsbSQLite_SetBusyTimeout` | Wartezeit in Millisekunden auf Sperren anderer Verbindungen, Standard 5000. Wirkt sofort und beim nächsten `Open`. 0 heißt, nicht zu warten. |
| `Sub TestSetCrashPoint(point As Int32)` | `TsbSQLite_TestSetCrashPoint` | **Nur für Tests.** Der nächste Commit hält an wie bei einem Absturz: 1 nach dem Journal bzw. den Log-Frames, 2 nach der Hälfte der Seiten. Die Verbindung ist danach unbrauchbar. Ein Release-Build ignoriert den Aufruf. |

### Verschlüsselung

Siehe [verschluesselung.md](verschluesselung.md).

| BASIC | C | Beschreibung |
|---|---|---|
| `Sub SetKey(key As String)` | `TsbSQLite_SetKey` | Das Passwort für das **nächste** `Open`/`Create`. `""` bedeutet unverschlüsselt. Bei falschem Passwort gibt `Open` False zurück, Code 26. |
| `Function IsEncrypted() As Boolean` | `TsbSQLite_IsEncrypted` | True, wenn die offene Datenbank verschlüsselt ist. |
| `Function Encrypt(newKey As String) As Boolean` | `TsbSQLite_Encrypt` | Verschlüsselt die offene Datenbank mit `newKey` oder wechselt ihr Passwort. `""` entschlüsselt sie. Die Datenbank wird neu in eine zweite Datei geschrieben, die dann die erste ersetzt. Danach ist die Verbindung mit dem neuen Passwort wieder offen. Bedingungen: keine Transaktion offen, andere Verbindungen zur Datei geschlossen (das wird nicht geprüft). Eine temporäre Datenbank lässt sich nicht verschlüsseln. |
| `Function Decrypt() As Boolean` | `TsbSQLite_Decrypt` | Entfernt die Verschlüsselung, wie `Encrypt("")`. |

### Transaktionen

Ohne Transaktion wird jede Änderung für sich bestätigt.

| BASIC | C | Beschreibung |
|---|---|---|
| `Function BeginTransaction() As Boolean` | `TsbSQLite_BeginTransaction` | Beginnt eine Transaktion, wie `BEGIN`. |
| `Function Commit() As Boolean` | `TsbSQLite_Commit` | Bestätigt die Transaktion. Bei Code 5 (gesperrt) bleibt die Transaktion offen: erneut `Commit` aufrufen oder `Rollback`. |
| `Function Rollback() As Boolean` | `TsbSQLite_Rollback` | Verwirft die Transaktion. |
| `Function InTransaction() As Boolean` | `TsbSQLite_InTransaction` | True, wenn eine Transaktion offen ist. Das gilt auch für eine, die mit SQL `BEGIN` begonnen wurde. |

### SQL ausführen

| BASIC | C | Beschreibung |
|---|---|---|
| `Function Prepare(sql As String) As TsbStatement` | `TsbStatementRef TsbSQLite_Prepare(db, sql)` | Bereitet die **erste** Anweisung des Textes vor. Den Rest liefert `TsbStatement.Tail`. Bei einem Fehler wird `Nil`/`NULL` zurückgegeben und `ErrorCode`/`ErrorMessage` gesetzt. Ein Text ohne Anweisung (leer, nur Kommentar) gibt eine Anweisung, die nichts tut. Werte immer über Parameter (`?`, `:name`) binden, nie in den Text einsetzen. |
| `Function Execute(sql As String) As Boolean` | `TsbSQLite_Execute` | Führt **alle** Anweisungen des Textes nacheinander aus. Die Zeilen eines `SELECT` werden verworfen. Hält beim ersten Fehler an. Anweisungen davor bleiben wirksam, wenn keine Transaktion offen ist. Ohne Parameter, daher nur für festen SQL-Text. |
| `Function ExecuteSchema(sql As String) As Boolean` | `TsbSQLite_ExecuteSchema` | Führt eine Schema-Anweisung aus (`CREATE TABLE`, `CREATE [UNIQUE] INDEX`, `DROP TABLE`, `DROP INDEX` und weitere `CREATE`/`DROP`/`ALTER`). Stammt aus Stufe 2. Heute ist `Execute` der allgemeine Weg. |
| `Function TotalChanges() As Int64` | `TsbSQLite_TotalChanges` | Zahl der Zeilen, die seit dem Öffnen geändert wurden, durch SQL und durch die Zeilenfunktionen. |
| `Function LastInsertRowid() As Int64` | `TsbSQLite_LastInsertRowid` | rowid der zuletzt eingefügten Zeile dieser Verbindung. |
| `Function Changes() As Int64` | `TsbSQLite_Changes` | Zeilen, die das letzte `InsertRow`/`UpdateRow`/`DeleteRow` geändert hat (0 oder 1). **Nicht** für SQL-Anweisungen, dafür `SELECT changes()` benutzen. |

### Zeilen ohne SQL (Stufe 2)

`InsertRow`, `UpdateRow` und `DeleteRow` ändern eine Zeile ohne SQL-Text. Die Werte kommen als
JSON:

- Ein Objekt `{"spalte": wert, …}` setzt die genannten Spalten.
- Ein Array `[wert, …]` setzt alle Spalten in Tabellenreihenfolge.
- Erlaubte Werte sind `null`, `true`/`false` (als 1/0), Zahlen, Texte und BLOBs als
  `{"$blob": "hex"}`.
- Der Schlüssel `"rowid"` setzt die rowid.
- `{}` oder `[]` fügt eine Zeile aus Standardwerten ein (`DEFAULT VALUES`).

| BASIC | C | Beschreibung |
|---|---|---|
| `Function InsertRow(tableName As String, rowJSON As String) As Boolean` | `TsbSQLite_InsertRow` | Fügt eine Zeile ein. `CHECK`, `UNIQUE`, `NOT NULL`, berechnete Spalten und Indizes werden beachtet. |
| `Function UpdateRow(tableName As String, rowid As Int64, rowJSON As String) As Boolean` | `TsbSQLite_UpdateRow` | Ändert die genannten Spalten der Zeile mit dieser rowid. Gibt auch dann True zurück, wenn es die Zeile nicht gibt; dann ist `Changes` = 0. |
| `Function DeleteRow(tableName As String, rowid As Int64) As Boolean` | `TsbSQLite_DeleteRow` | Löscht die Zeile. Gibt auch dann True zurück, wenn es sie nicht gibt; dann ist `Changes` = 0. |

### Datenbank-Eigenschaften

| BASIC | C | Beschreibung |
|---|---|---|
| `Function PageSize() As Int64` | `TsbSQLite_PageSize` | Seitengröße in Bytes. |
| `Function PageCount() As Int64` | `TsbSQLite_PageCount` | Zahl der Seiten. |
| `Function TextEncoding() As String` | `TsbSQLite_TextEncoding` | `"UTF-8"`, `"UTF-16le"` oder `"UTF-16be"`. |
| `Function UserVersion() As Int64` | `TsbSQLite_UserVersion` | Wie `PRAGMA user_version`. |
| `Function SetUserVersion(v As Int32) As Boolean` | `TsbSQLite_SetUserVersion` | Wie `PRAGMA user_version = v`. |
| `Function ApplicationID() As Int64` | `TsbSQLite_ApplicationID` | Wie `PRAGMA application_id`. |
| `Function SetApplicationID(v As Int32) As Boolean` | `TsbSQLite_SetApplicationID` | Wie `PRAGMA application_id = v`. |
| `Function SchemaVersion() As Int64` | `TsbSQLite_SchemaVersion` | Wie `PRAGMA schema_version`. |
| `Function UsesWal() As Boolean` | `TsbSQLite_UsesWal` | True im WAL-Modus. Dann gibt es neben der Datei `<Datei>-wal` und `<Datei>-shm`. |
| `Function IntegrityCheck() As String` | `TsbSQLite_IntegrityCheck` | Wie `PRAGMA integrity_check`: `"ok"` oder die gefundenen Probleme, eines je Zeile. |

Ist die Datei beim Abfragen gerade gesperrt, liefern diese Funktionen den zuletzt bekannten Stand,
und `ErrorCode` ist 5.

### Schema

| BASIC | C | Beschreibung |
|---|---|---|
| `Function ObjectNames(typeName As String) As String()` | `char **TsbSQLite_ObjectNames(db, type, &count)` | Namen der Objekte eines Typs: `"table"`, `"index"`, `"view"`, `"trigger"`. `""` liefert alle. |
| `Function ObjectType(name As String) As String` | `TsbSQLite_ObjectType` | Typ eines Objekts, oder `""`, wenn es keines dieses Namens gibt. |
| `Function ObjectSQL(name As String) As String` | `TsbSQLite_ObjectSQL` | Die `CREATE`-Anweisung des Objekts, oder `""`. |
| `Function ColumnNames(tableName As String) As String()` | `TsbSQLite_ColumnNames` | Spaltennamen der Tabelle. Bei unbekannter Tabelle eine leere Liste und Code 1 „no such table“. |
| `Function ColumnTypes(tableName As String) As String()` | `TsbSQLite_ColumnTypes` | Die deklarierten Typen der Spalten, wie in `CREATE TABLE`. |
| `Function OpenTable(tableName As String) As TsbCursor` | `TsbSQLite_OpenTable` | Cursor über alle Zeilen einer Tabelle in rowid-Reihenfolge, ohne SQL. Bei einem Fehler `Nil`/`NULL`. |

### Fehlerzustand

| BASIC | C | Beschreibung |
|---|---|---|
| `Function ErrorCode() As Int64` | `TsbSQLite_ErrorCode` | Code des letzten Fehlers, 0 = kein Fehler. |
| `Function ErrorMessage() As String` | `TsbSQLite_ErrorMessage` | Text des letzten Fehlers, im Wortlaut des Originals. |

Nach bestimmten Fehlern ist eine Verbindung **unbrauchbar**: ein abgebrochener Commit nach einem
E/A-Fehler oder einem Test-Absturzpunkt. Dann melden alle Funktionen Code 21 „the connection is
unusable after an error; close it“. Abhilfe ist `Close` und neu öffnen. Beim Öffnen verarbeitet die
Bibliothek ein liegengebliebenes Journal bzw. Log wie das Original.

---

## Klasse `TsbStatement` – vorbereitete Anweisung

Entsteht durch `TsbSQLite.Prepare`. **Parameter sind ab 1 nummeriert, Ergebnisspalten ab 0.**

```basic
Dim st As tsbDBsqliteLibrary.TsbStatement = db.Prepare("SELECT a, b FROM t WHERE c > ?")
Call st.BindInteger(1, 10)
While st.Step = 100
  … st.ColumnText(0) …
Wend
st.Close
```

### Ausführen

| BASIC | C | Beschreibung |
|---|---|---|
| `Function Step() As Int64` | `TsbStatement_Step` | Führt die Anweisung bis zur nächsten Zeile aus. Rückgabe 100: eine Zeile liegt bereit. 101: die Anweisung ist fertig. Jeder andere Wert ist ein Fehlercode (`ErrorCode`, `ErrorMessage`). Nach 101 liefert jedes weitere `Step` wieder 101. Für einen neuen Lauf zuerst `Reset` aufrufen. (`sqlite3_step` beginnt dagegen nach `SQLITE_DONE` von selbst von vorn, wie das Original.) |
| `Function Reset() As Int64` | `TsbStatement_Reset` | Zurück an den Anfang. Gebundene Werte bleiben. Gibt den Code des letzten `Step`-Fehlers zurück, sonst 0. Gibt die Lesesperre frei. |
| `Function ClearBindings() As Int64` | `TsbStatement_ClearBindings` | Setzt alle Parameter auf NULL. |
| `Sub Close()` | `TsbStatement_Close` | Beendet die Anweisung und gibt ihre Lesesperre frei. Danach ist nur noch `Release` sinnvoll. Anweisungen sollten geschlossen werden, sobald sie fertig sind, sonst hält eine Lesesperre andere Schreiber auf. |

### Parameter (ab 1)

| BASIC | C | Beschreibung |
|---|---|---|
| `Function BindNull(index As Int32) As Int64` | `TsbStatement_BindNull` | NULL binden. |
| `Function BindInteger(index As Int32, v As Int64) As Int64` | `TsbStatement_BindInteger` | Ganzzahl binden. |
| `Function BindDouble(index As Int32, v As Double) As Int64` | `TsbStatement_BindDouble` | Gleitkommazahl binden. |
| `Function BindText(index As Int32, v As String) As Int64` | `TsbStatement_BindText` | Text binden. In BASIC wird er nach UTF-8 umgewandelt. |
| `Function BindBlob(index As Int32, v As MemoryBlock) As Int64` | `TsbStatement_BindBlob(st, i, ptr, size)` | BLOB binden. `Nil` bindet einen leeren BLOB (ungeprüft). |
| `Function BindParameterCount() As Int64` | `TsbStatement_BindParameterCount` | Größter Parameterindex. |
| `Function BindParameterIndex(name As String) As Int64` | `TsbStatement_BindParameterIndex` | Index von `":name"`, `"@name"`, `"$name"` oder `"?NNN"`. Den Präfix mit angeben. 0, wenn es den Namen nicht gibt. |
| `Function BindParameterName(index As Int32) As String` | `TsbStatement_BindParameterName` | Name eines Parameters mit Präfix. `""` für ein schlichtes `?` und für einen Index außerhalb. |

Die `Bind…`-Funktionen geben zurück:

- 0 bei Erfolg.
- 25 (RANGE) für einen Index außerhalb.
- 21 (MISUSE), während die Anweisung läuft, also nach einem `Step` mit 100 und vor `Reset`.

### Ergebnisse (ab 0)

| BASIC | C | Beschreibung |
|---|---|---|
| `Function ColumnCount() As Int64` | `TsbStatement_ColumnCount` | Zahl der Ergebnisspalten, 0 bei Anweisungen ohne Ergebnis. |
| `Function DataCount() As Int64` | `TsbStatement_DataCount` | Zahl der Werte in der aktuellen Zeile, 0 ohne Zeile. |
| `Function ColumnName(index As Int32) As String` | `TsbStatement_ColumnName` | Name der Spalte: der Alias oder, wie im Original, der Text des Ausdrucks. |
| `Function ColumnDeclaredType(index As Int32) As String` | `TsbStatement_ColumnDeclaredType` | Deklarierter Typ, wenn die Spalte direkt eine Tabellenspalte ist, sonst `""`. |
| `Function ColumnType(index As Int32) As Int64` | `TsbStatement_ColumnType` | 1 Integer, 2 Gleitkomma, 3 Text, 4 BLOB, 5 NULL. |
| `Function ColumnIsNull(index As Int32) As Boolean` | `TsbStatement_ColumnIsNull` | True bei NULL. |
| `Function ColumnInteger(index As Int32) As Int64` | `TsbStatement_ColumnInteger` | Wert als Ganzzahl. Wandelt um wie das Original: Text mit Zahl am Anfang wird zur Zahl, sonst 0. |
| `Function ColumnDouble(index As Int32) As Double` | `TsbStatement_ColumnDouble` | Wert als Gleitkommazahl. |
| `Function ColumnText(index As Int32) As String` | `TsbStatement_ColumnText` | Wert als UTF-8-Text. Zahlen werden wie in SQLite formatiert, NULL ergibt `""`. |
| `Function ColumnBlob(index As Int32) As MemoryBlock` | `void *TsbStatement_ColumnBlob(st, i, &size)` | Wert als Bytes. In C mit `tsbDBsqlite_FreeArray` freigeben. |

Ohne aktuelle Zeile liefern die Spaltenfunktionen Standardwerte (0, `""`, leerer BLOB). Ein Index
außerhalb setzt `ErrorCode` 25 und liefert ebenfalls Standardwerte.

### Information

| BASIC | C | Beschreibung |
|---|---|---|
| `Function SQL() As String` | `TsbStatement_SQL` | Text dieser Anweisung. |
| `Function Tail() As String` | `TsbStatement_Tail` | SQL-Text nach dieser Anweisung. So lassen sich mehrere Anweisungen in einem Text nacheinander vorbereiten. |
| `Function IsReadOnly() As Boolean` | `TsbStatement_IsReadOnly` | True, wenn die Anweisung die Datenbank nicht ändert. |
| `Function IsBusy() As Boolean` | `TsbStatement_IsBusy` | True zwischen dem ersten `Step` und dem Ende bzw. `Reset`. |
| `Function ErrorCode() As Int64` | `TsbStatement_ErrorCode` | Code des letzten Fehlers dieser Anweisung. |
| `Function ErrorMessage() As String` | `TsbStatement_ErrorMessage` | Text des letzten Fehlers. |

---

## Klasse `TsbCursor` – Zeilen einer Tabelle

Entsteht durch `TsbSQLite.OpenTable`. Er liest alle Zeilen einer Tabelle in rowid-Reihenfolge,
ohne SQL. Er ist der Lesepfad von Stufe 1. Für neue Programme ist `Prepare` mit `SELECT` meist
besser.

```c
TsbCursorRef c = TsbSQLite_OpenTable(db, "kunde");
while (TsbCursor_MoveNext(c)) { … TsbCursor_ColumnText(c, 0) … }
TsbCursor_Release(c);
```

| BASIC | C | Beschreibung |
|---|---|---|
| `Function MoveNext() As Boolean` | `TsbCursor_MoveNext` | Zur nächsten Zeile; beim ersten Aufruf zur ersten. False am Ende oder bei einem Fehler (dann `ErrorCode` ≠ 0). |
| `Function ColumnCount() As Int64` | `TsbCursor_ColumnCount` | Zahl der Spalten der Tabelle. |
| `Function ColumnName(index As Int64) As String` | `TsbCursor_ColumnName` | Spaltenname. |
| `Function ColumnDeclaredType(index As Int64) As String` | `TsbCursor_ColumnDeclaredType` | Deklarierter Typ. |
| `Function ColumnType(index As Int64) As Int64` | `TsbCursor_ColumnType` | 1–5 wie oben. |
| `Function ColumnIsNull(index As Int64) As Boolean` | `TsbCursor_ColumnIsNull` | True bei NULL. |
| `Function ColumnInteger(index As Int64) As Int64` | `TsbCursor_ColumnInteger` | Wert als Ganzzahl. |
| `Function ColumnDouble(index As Int64) As Double` | `TsbCursor_ColumnDouble` | Wert als Gleitkommazahl. |
| `Function ColumnText(index As Int64) As String` | `TsbCursor_ColumnText` | Wert als Text. |
| `Function ColumnBlob(index As Int64) As MemoryBlock` | `TsbCursor_ColumnBlob(c, i, &size)` | Wert als Bytes. |
| `Function Rowid() As Int64` | `TsbCursor_Rowid` | rowid der aktuellen Zeile. |
| `Function ErrorCode() As Int64` | `TsbCursor_ErrorCode` | Code des letzten Fehlers. |
| `Function ErrorMessage() As String` | `TsbCursor_ErrorMessage` | Text des letzten Fehlers. |

**Anders als `TsbStatement`:**

- Die Spaltenfunktionen ohne aktuelle Zeile oder auf einem abgebrochenen Cursor **lösen eine
  Ausnahme aus**. In BASIC ist das eine `RuntimeException`, in C ein Rückgabewert 0/`NULL` mit
  `tsbDBsqlite_LastError`. Für einen Index außerhalb gilt vermutlich dasselbe (ungeprüft).
- Ändert dieselbe oder eine andere Verbindung die Tabelle, bricht der Cursor beim nächsten
  `MoveNext` mit Code 4 ab (Punkt 15).
- Berechnete Spalten (`VIRTUAL`) werden berechnet geliefert.
