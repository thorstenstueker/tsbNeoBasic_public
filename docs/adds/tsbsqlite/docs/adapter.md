# Der BASIC-Projektconnector (Adapter)

Der Adapter im Ordner `Adapter/` ist der SQLite-Treiber für tsbNeoBasic-Programme. tsbNeoBasic hat
ab 27.0.0 keinen eigenen SQLite-Treiber mehr: Mit diesem Ordner im Projekt kompiliert Code, der für
`SQLiteDatabase` geschrieben ist, unverändert. Bis 1.0.x hieß die Klasse `TsbSQLiteDatabase`; ab
1.1.0 heißt sie `SQLiteDatabase` (bestehender Code mit `TsbSQLiteDatabase` ersetzt den Namen). Er
besteht aus fünf Dateien:

| Datei | Inhalt |
|---|---|
| `SQLiteDatabase.tsbnb` | `Class SQLiteDatabase Inherits Database`: die Verbindung |
| `SQLiteBlob.tsbnb` | `Class SQLiteBlob`: ein BLOB als Datenstrom (`CreateBlob`, `OpenBlob`) |
| `TsbRowSet.tsbnb` | `Class TsbRowSet Inherits RecordSet`: das Ergebnis einer Abfrage, auch als `RowSet` |
| `TsbPreparedStatement.tsbnb` | `Class TsbPreparedStatement Inherits SQLitePreparedStatement`: von `Prepare` |
| `TsbDatabaseSupport.tsbnb` | `Module TsbDatabaseSupport`: Binden und Lesen von Werten (intern) |

Der Adapter läuft mit beiden Formen der Bibliothek (siehe [README.md](README.md)): im
Code-Release ist er enthalten (`tsbDBsqlite/Adapter/`); mit der DLL kommt das Modul
`tsbDBsqliteLibrary.tsbnb` aus `build/<Ziel>/` dazu (für alle Ziele gleich).

Das Testprojekt `Adapter/AdapterTest.tsbnbproj` führt einen festen Ablauf mit dem Adapter aus und
vergleicht die Ausgabe Zeile für Zeile mit festen Sollwerten (`Adapter/Test/Expected.tsbnb`). Die
Sollwerte sind am 2026-12-11 aus dem Adapter 1.0.0 aufgenommen; dessen Ausgabe war bis dahin Zeile
für Zeile gleich der der eingebauten `SQLiteDatabase` von tsbNeoBasic bis 0.43.0 (gegen die bis
1.0.0 verglichen wurde). Das Ändern von Zeilen mit BLOBs, `CreateBlob`/`OpenBlob` und `BackUp`
werden gegen feste Sollwerte geprüft. Stand 27.0.0: 97 Prüfungen, 0 Fehler.

### SQLiteBlob

Wie bei SQLite ist die Länge fest: `Write` ändert Bytes an Ort und Stelle und speichert den ganzen
Wert sofort (`UPDATE … WHERE rowid = ?`, gespeichert als BLOB). Der Wert wird beim Öffnen ganz
gelesen, große Werte liegen also ganz im Speicher.

| Mitglied | Beschreibung |
|---|---|
| `Length`, `Position`, `EOF`, `EndOfFile` | Länge, Lese-/Schreibposition (auf 0 … `Length` begrenzt), Ende erreicht |
| `Function Read(count As Integer, enc As TextEncoding = Nil) As String` | Liest bis zu `count` Bytes ab `Position` |
| `Sub Write(data As String)` | Schreibt ab `Position`. `IOException`, wenn nur zum Lesen geöffnet oder über das Ende hinaus |
| `Sub Close()` | Gibt den Wert frei |

## Einbinden

**Mit dem Code-Release (empfohlen):** den Ordner `coderelease/tsbDBsqlite/` in den Projektordner
kopieren. Keine DLL, kein Modul; beim Wechsel auf eine neue Version den Ordner ersetzen.
Einzelheiten: [coderelease.md](coderelease.md).

**Mit der DLL:**

1. Ins Programm-Projekt kopieren:
   - `tsbDBsqliteLibrary.tsbnb`
   - `SQLiteDatabase.tsbnb`, `TsbRowSet.tsbnb`, `TsbPreparedStatement.tsbnb`,
     `TsbDatabaseSupport.tsbnb`, `SQLiteBlob.tsbnb`

   Nicht mitkopieren: `Adapter/Test/` und `AdapterTest.tsbnbproj`.
2. Die Bibliothek in den Ordner `Libs` neben dem fertigen Programm legen:
   - Linux: `libtsbDBsqlite.so`
   - Windows: `tsbDBsqlite.dll`
   - macOS: `libtsbDBsqlite.dylib`

   Die Bibliothek muss zum Ziel des Programms passen, zum Beispiel `linux-arm64` zu `linux-arm64`.
3. Ab der nächsten Version der Bibliothek beide Teile zusammen tauschen: das Modul und die
   Bibliothek.

## Umstellen

- Code für `SQLiteDatabase` bleibt, wie er ist. Nur wer eine Version bis 1.0.x benutzt hat, ersetzt
  `TsbSQLiteDatabase` durch `SQLiteDatabase`.
- Code, der mit `Database`, `RowSet`, `RecordSet` oder `SQLitePreparedStatement` arbeitet, bleibt
  unverändert.
- `For Each row In rs` geht ab tsbNeoBasic 27.0.0 unverändert, siehe `TsbRowSet`.
- Dieselbe Datei in einem Programm **nicht** gleichzeitig mit `SQLiteDatabase` und einem
  anderen SQLite (z. B. `libsqlite3` über `Declare`) öffnen. Es sind zwei verschiedene Datenbank-Programme. Unter macOS sehen sie
  im selben Prozess die Sperren des anderen nicht, die Datei kann dann beschädigt werden.
- Zwischen mehreren `SQLiteDatabase`-Verbindungen und mehreren Programmen mit tsbDBsqlite wirken
  die Sperren auf allen Systemen wie in SQLite.

## Fehlerbehandlung

Wie bei `Database` gibt es zwei Arten:

- **Mit Ausnahmen** (die neueren Namen): `SelectSQL`, `ExecuteSQL`, `AddRow`, `CreateDatabase`,
  `BeginTransaction`, `CommitTransaction`, `RollbackTransaction`, `EditRow`, `SaveRow`,
  `RemoveRow`, `Encrypt`, `Decrypt` und `BackUp` ohne Handler. Sie lösen `DatabaseException` aus,
  mit `Message` = Text und `ErrorNumber` = SQLite-Code.
- **Klassisch** (`Error`, `ErrorCode`, `ErrorMessage`): `SQLSelect` (gibt `Nil` zurück),
  `SQLExecute`, `InsertRecord`, `Commit`, `Rollback`, `Edit`, `Update`, `DeleteRecord`,
  `TableSchema` und `FieldSchema` (geben `Nil` zurück). `Connect` und `CreateDatabaseFile` geben
  False zurück.

Auch die Funktionen mit Ausnahmen setzen `Error`/`ErrorCode`/`ErrorMessage`. Jeder erfolgreiche
Aufruf löscht diese Werte.

Die Fehlercodes sind die von SQLite, siehe [bibliothek-api.md](bibliothek-api.md#fehlercodes).
Wichtig sind:
- 1: SQL-Fehler
- 5: gesperrt
- 14: Datei fehlt oder lässt sich nicht öffnen
- 19: Constraint verletzt
- 21: nicht verbunden
- 26: keine Datenbank oder falsches Passwort

---

## Klasse `SQLiteDatabase` (`Inherits Database`)

### Eigenschaften

| Mitglied | Beschreibung |
|---|---|
| `Property DatabaseFile As FolderItem` | Die Datenbankdatei. `Nil` bedeutet eine private Datenbank in einer temporären Datei (`tsbdbsqlite-db-….sqlite` im Temp-Ordner), die `Close` samt `-journal`, `-wal` und `-shm` löscht. |
| `Property BusyTimeout As Integer = 5000` | Millisekunden, die auf Sperren anderer Verbindungen gewartet wird, bevor „database is locked“ (5) kommt. Wirkt beim nächsten `Connect`. Diese Eigenschaft gibt es nur hier, nicht bei `SQLiteDatabase`. |
| `Computed EncryptionKey As String` | Das Passwort für das nächste `Connect`/`CreateDatabaseFile`. `""` bedeutet unverschlüsselt. Eine neue Datei mit Passwort wird verschlüsselt angelegt. Bei falschem Passwort gibt `Connect` False zurück, `ErrorCode` 26. |
| `Computed LibraryVersion As String` (nur lesen) | `"3.56.0"`, die SQLite-Version, mit der die Bibliothek kompatibel ist. Die Version von tsbDBsqlite selbst liefert `tsbDBsqliteLibrary.TsbSQLite.Version`. |
| `Error As Boolean`, `ErrorCode As Integer`, `ErrorMessage As String` | Geerbt von `Database`. Siehe „Fehlerbehandlung“. |

### Verbinden

| Mitglied | Beschreibung |
|---|---|
| `Function Connect() As Boolean` | Öffnet die vorhandene Datei. Fehlt sie, kommt False mit Code 14 „unable to open database file“. Mit `DatabaseFile = Nil` wird eine neue private Datenbank angelegt. Eine vorher offene Verbindung wird geschlossen. |
| `Function CreateDatabaseFile() As Boolean` | Legt die Datei an, wenn sie fehlt, und öffnet sie. Eine vorhandene Datei wird nur geöffnet. |
| `Sub CreateDatabase()` | Wie `CreateDatabaseFile`, löst aber bei einem Fehler `DatabaseException` aus. |
| `Sub Close()` | Schließt die Verbindung. Eine offene Transaktion wird zurückgerollt, eine private temporäre Datei gelöscht. Mehrfacher Aufruf ist erlaubt. Der `Destructor` ruft `Close` auf. |
| `Function IsConnected() As Boolean` | True, wenn verbunden. |
| `Function Library() As tsbDBsqliteLibrary.TsbSQLite` | Die Verbindung der Bibliothek, für Funktionen, die `Database` nicht hat, z. B. `db.Library.IntegrityCheck`, `UsesWal` oder `PageCount`. `Nil`, wenn nicht verbunden. Nur kurz benutzen und nicht schließen. |
| `Function LastRowID() As Integer` | rowid der zuletzt eingefügten Zeile, 0 ohne Verbindung. |

### SQL

Werte **immer** als Parameter übergeben (`?`, `?NNN`, `:name`). Sie werden der Reihe nach gebunden,
nie in den SQL-Text eingesetzt.

| Mitglied | Beschreibung |
|---|---|
| `Function SelectSQL(sql As String, ParamArray values As Variant) As RowSet` | Führt eine Abfrage aus und liefert alle Zeilen als `TsbRowSet`. Der Cursor steht auf der ersten Zeile. Fehler: `DatabaseException`. |
| `Sub ExecuteSQL(sql As String, ParamArray values As Variant)` | Führt eine Anweisung ohne Ergebnis aus. **Ohne Werte** darf der Text mehrere Anweisungen enthalten, getrennt durch `;`. Sie laufen nacheinander bis zum ersten Fehler, Anweisungen davor bleiben ohne Transaktion wirksam. **Mit Werten** wird nur die erste Anweisung ausgeführt; der Rest des Textes wird ohne Meldung übergangen. Liefert die Anweisung Zeilen, werden sie verworfen. |
| `Function SQLSelect(sql As String) As RecordSet` | Klassisch: wie `SelectSQL` ohne Werte. Bei einem Fehler `Nil` und `Error` = True. |
| `Sub SQLExecute(sql As String)` | Klassisch: wie `ExecuteSQL` ohne Werte. Bei einem Fehler wird `Error` gesetzt. |
| `Function Prepare(sql As String) As SQLitePreparedStatement` | Liefert ein `TsbPreparedStatement`. Der SQL-Text wird erst beim ersten Ausführen vorbereitet, also zeigt sich ein Syntaxfehler erst dort. |

**Wertetypen beim Binden** (Parameter und `AddRow`), nach `TsbDatabaseSupport.BindOne`:

| Wert in BASIC | gespeichert als |
|---|---|
| `Nil` | NULL |
| `Boolean` | INTEGER 1/0 |
| `Integer`, `Int32`, `Int64`, `Color` | INTEGER |
| `Single`, `Double`, `Currency` | REAL. Currency verliert dabei die Exaktheit. |
| `String` mit gültigem UTF-8 | TEXT |
| `String` mit ungültigem UTF-8 (Bytes; streng nach RFC 3629, also auch Surrogates und überlange Formen) | BLOB |
| `MemoryBlock` | BLOB |
| `Date`, `DateTime` (auch im `Variant`) | TEXT `"YYYY-MM-DD HH:MM:SS"` (`SQLDateTime`) |
| andere Objekte | TEXT (ihr `StringValue`) |

**Wertetypen beim Lesen** (`DatabaseColumn.Value`):

| SQLite-Typ | Wert im `Variant` |
|---|---|
| INTEGER | `Int64` |
| REAL | `Double` |
| TEXT | `String` (UTF-8) |
| BLOB | `String` mit den Bytes, ohne Kodierung. `NativeValue`/`StringValue` liefern die Bytes. |
| NULL | `Nil` (`Value.IsNull`) |

`DateValue`, `DateTimeValue`, `BooleanValue`, `IntegerValue` usw. wandeln um wie bei der eingebauten
Klasse. Das leistet `DatabaseColumn` des Frameworks.

### Zeilen aus Code

| Mitglied | Beschreibung |
|---|---|
| `Sub AddRow(table As String, row As DatabaseRow)` | `INSERT INTO "table" ("spalte", …) VALUES (?, …)` mit den Spalten der `DatabaseRow`. Ohne Spalten wird `DEFAULT VALUES` eingefügt. Tabellen- und Spaltennamen werden gequotet. Fehler: `DatabaseException`. |
| `Sub InsertRecord(table As String, row As DatabaseRow)` | Klassisch: wie `AddRow`, Fehler in `Error`. |

### Transaktionen

| Mitglied | Beschreibung |
|---|---|
| `Sub BeginTransaction()` | `BEGIN TRANSACTION`. Eine schon offene Transaktion ergibt `DatabaseException` „cannot start a transaction within a transaction“. |
| `Sub CommitTransaction()` | `COMMIT`. Bei Code 5 (gesperrt) bleibt die Transaktion offen. |
| `Sub RollbackTransaction()` | `ROLLBACK`. |
| `Sub Commit()`, `Sub Rollback()` | Klassisch: dasselbe, Fehler in `Error`. Ohne offene Transaktion setzt `Commit` den Fehler „cannot commit - no transaction is active“ und `Rollback` den Fehler „cannot rollback - no transaction is active“, wie SQLite. |

### Schema

| Mitglied | Beschreibung |
|---|---|
| `Function TableSchema() As RecordSet` | Eine Zeile je Tabelle mit der Spalte `TableName`, nach Namen sortiert, ohne `sqlite_*`-Tabellen. Views gehören nicht dazu. Bei einem Fehler `Nil`. |
| `Function FieldSchema(table As String) As RecordSet` | Eine Zeile je Spalte: `ColumnName`, `FieldType`, `IsPrimary` (0/1), `NotNull` (0/1), `Length` (immer 0). Für `FieldType` wird der deklarierte Typ der Reihe nach geprüft: enthält er `INT`, ist es 19; `BOOL` 12; `DATE`/`TIME` 10; `REAL`/`FLOA`/`DOUB` 7; leer oder `BLOB` 15; sonst 5 (Text). Eine unbekannte Tabelle ergibt ein leeres Ergebnis. |

### Verschlüsselung und Sicherung

Format und Sicherheit: [verschluesselung.md](verschluesselung.md).

| Mitglied | Beschreibung |
|---|---|
| `Sub Encrypt(key As String)` | Verschlüsselt die verbundene Datenbank mit `key` oder wechselt das Passwort. `""` entschlüsselt. Andere Verbindungen zur Datei müssen geschlossen sein; das wird nicht geprüft. Nicht innerhalb einer Transaktion. Ohne Verbindung kommt `DatabaseException` 21, bei einer privaten Datenbank (`DatabaseFile = Nil`) `DatabaseException` 1. Danach gilt `EncryptionKey = key`. |
| `Sub Decrypt()` | Entfernt die Verschlüsselung. Danach ist `EncryptionKey = ""`. |
| `Sub BackUp(dest As SQLiteDatabase, handler As SQLiteBackupInterface = Nil, period As Integer = 0)` | Schreibt eine Kopie nach `dest.DatabaseFile` und verbindet `dest` damit. Siehe Liste unter der Tabelle. |
| `Function CreateBlob(table As String, column As String, row As Integer, length As Integer, databaseName As String = "") As SQLiteBlob` | Setzt die Spalte der Zeile (`rowid`) auf `length` Null-Bytes und öffnet sie zum Schreiben. `Nil`, wenn es die Zeile nicht gibt. |
| `Function OpenBlob(table As String, column As String, row As Integer, readWrite As Boolean, databaseName As String = "") As SQLiteBlob` | Öffnet den Wert der Spalte der Zeile. `Nil`, wenn es die Zeile nicht gibt. |

`BackUp` im Einzelnen:

- Die Kopie entsteht mit `VACUUM INTO` in einer temporären Datei neben dem Ziel
  (`<Name>.backup-<Zahl>`). Erst wenn sie vollständig ist, ersetzt sie das Ziel (Umbenennen).
  Schlägt die Sicherung fehl, bleibt eine frühere Sicherung erhalten und die temporäre Datei wird
  gelöscht (ab 1.1.0; bis 1.0.x wurde das Ziel zuerst gelöscht). `dest` wird vorher geschlossen.
- Die Kopie einer verschlüsselten Datenbank ist mit demselben Passwort verschlüsselt, und `dest`
  bekommt den `EncryptionKey`.
- Die Sicherung läuft **synchron** und auf einmal. `period` wird ignoriert.
- Mit `handler` wird am Ende `handler.Complete` aufgerufen, bei einem Fehler
  `handler.Error(code)` statt einer Ausnahme. `Progress` wird nicht aufgerufen (ungeprüft gegen
  die eingebaute Klasse).
- Ohne Handler löst ein Fehler `DatabaseException` aus.

### Für den Adapter selbst (öffentlich, aber intern gedacht)

| Mitglied | Beschreibung |
|---|---|
| `Function RunSelect(sql, values(), types(), stmt) As TsbRowSet` | Führt eine Abfrage aus und sammelt alle Zeilen. `stmt` ist eine schon vorbereitete Anweisung oder `Nil`. |
| `Sub RunExecute(sql, values(), types(), stmt)` | Führt eine Anweisung ohne Ergebnis aus. Ohne Werte und ohne `stmt` darf der Text mehrere Anweisungen enthalten. |
| `Function NewStatement(sql As String) As tsbDBsqliteLibrary.TsbStatement` | Bereitet `sql` vor. Fehler: `DatabaseException`. |
| `Function Fail(code As Integer, msg As String) As Boolean` | Setzt `Error`/`ErrorCode`/`ErrorMessage`, gibt False zurück. |
| `Sub ClearError()` | Löscht den Fehlerzustand. |

### Nicht vorhanden

- Klassische `SQLiteDatabase`-Eigenschaften wie `MultiUser`, `ThreadYieldInterval`,
  `ShortColumnNames` und `LoadExtensions` hat die eingebaute Klasse in tsbNeoBasic auch nicht.
  SQL-Gegenstücke: `PRAGMA journal_mode = WAL` und `ATTACH DATABASE ? AS x`.

---

## Klasse `TsbRowSet` (`Inherits RecordSet`)

Das Ergebnis von `SelectSQL`, `SQLSelect`, `TableSchema`, `FieldSchema` und
`TsbPreparedStatement.SelectSQL`. Es hat die Mitglieder von `RowSet` und `RecordSet`.

- **Alle Zeilen werden beim Ausführen gelesen** und im Speicher gehalten. Danach hält das Ergebnis
  keine Sperre mehr, und die Verbindung darf schreiben. Sehr große Ergebnisse brauchen
  entsprechend viel Speicher. Dann mit `LIMIT`/`OFFSET` seitenweise lesen oder direkt mit
  `db.Library.Prepare` arbeiten.
- Der Cursor steht nach der Abfrage auf der ersten Zeile.

### Spalten

| Mitglied | Beschreibung |
|---|---|
| `Function ColumnCount() As Integer` / `FieldCount` | Zahl der Spalten. |
| `Function Column(name As String) As DatabaseColumn` / `Field` | Spalte der aktuellen Zeile nach Namen. Groß- und Kleinschreibung zählt nicht. Bei gleichen Namen gilt die erste. Ein unbekannter Name ergibt `InvalidArgumentException`. Vor der ersten oder nach der letzten Zeile kommt `Nil`. |
| `Function ColumnAt(index As Integer) As DatabaseColumn` | Nach Index ab **0**. Ein Index außerhalb ergibt `OutOfBoundsException`. |
| `Function IdxField(index As Integer) As DatabaseColumn` | Klassisch: Index ab **1**. |
| `Function Rows() As DatabaseRow()` | Alle Zeilen als Array, für `For Each row As DatabaseRow In TsbRowSet(rs).Rows`. Jede Zeile ist eine Kopie, Änderungen daran wirken nicht auf die Datenbank. |

### Cursor

| Mitglied | Beschreibung |
|---|---|
| `Function RowCount() As Integer` / `RecordCount` | Zahl der Zeilen. |
| `Sub MoveToNextRow()` / `MoveNext` | Zur nächsten Zeile. Am Ende steht der Cursor hinter der letzten. |
| `Sub MoveToPreviousRow()` / `MovePrevious` | Zur vorigen Zeile. Am Anfang steht der Cursor vor der ersten. |
| `Sub MoveToFirstRow()` / `MoveFirst` | Zur ersten Zeile. |
| `Sub MoveToLastRow()` / `MoveLast` | Zur letzten Zeile. |
| `Function AfterLastRow() As Boolean` / `EOF` | True hinter der letzten Zeile, und bei einem leeren Ergebnis. |
| `Function BeforeFirstRow() As Boolean` / `BOF` | True vor der ersten Zeile, und bei einem leeren Ergebnis. |
| `Sub Close()` | Gibt die Zeilen frei. Danach ist `RowCount` 0. |

**Durchlaufen:**

```basic
Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde")
While Not rs.AfterLastRow
  … rs.Column("name").StringValue …
  rs.MoveToNextRow
Wend
' oder
For Each row As DatabaseRow In TsbRowSet(rs).Rows
  … row.Column("name").StringValue …
Next
```

`For Each row As DatabaseRow In rs` direkt über das Ergebnis geht ab tsbNeoBasic 27.0.0. Mit 0.43.0
endete das Programm dabei ohne Meldung (Ursache im Framework, Punkt 51); dort `Rows` benutzen.

### Ändern der aktuellen Zeile

| Mitglied | Beschreibung |
|---|---|
| `Sub EditRow()` / `Edit` | Beginnt das Bearbeiten der aktuellen Zeile. Ohne Zeile kommt `DatabaseException` 1. Danach Werte über `rs.Column("x").Value = …` setzen. |
| `Sub SaveRow()` / `Update` | Schreibt die geänderten Spalten zurück: `UPDATE "t" SET "x" = ? … WHERE rowid = (SELECT rowid FROM "t" WHERE "a" IS ? AND "b" IS ? … LIMIT 1)`. Ohne vorheriges `EditRow` kommt `DatabaseException` 1. |
| `Sub RemoveRow()` / `DeleteRecord` | Löscht die aktuelle Zeile auf demselben Weg. Sie wird auch aus dem Ergebnis entfernt, und der Cursor steht auf der folgenden. |

**Bedingungen und Grenzen** (siehe auch [anomalien.md](anomalien.md)):

- Die Abfrage muss die Form `SELECT … FROM tabelle [alias] [WHERE …] [ORDER BY …] [LIMIT …]`
  haben. Ohne `JOIN`, Unterabfrage, `GROUP BY` oder `UNION`. Sonst kommt `DatabaseException` „the
  row can only be changed for a query on one table“.
- Alle Ergebnisspalten müssen Spalten dieser Tabelle mit ihrem echten Namen sein, ohne Alias und
  ohne Ausdruck. Sonst schlägt das `UPDATE` fehl („no such column“).
- Die Zeile wird über **alle gelesenen Werte** gesucht, nicht über den Primärschlüssel. Bei
  mehreren gleichen Zeilen trifft es die erste.
- Tabellen `WITHOUT ROWID` haben keine rowid; Ändern geht dort nicht.
- Jeder Wert wird mit dem Typ gesucht, mit dem er gelesen wurde: ein BLOB als BLOB, ein Text als
  TEXT. Ein Text, dessen gespeicherte Bytes kein gültiges UTF-8 sind, kommt beim Lesen mit U+FFFD
  an ihrer Stelle; gesucht wird er über seine gespeicherten Bytes.
  Wird eine solche Spalte geändert, wird der gelesene Wert mit U+FFFD geschrieben.
- Hat sich die Zeile seit dem Lesen geändert oder wurde sie gelöscht, kommt `DatabaseException`
  „the row was not found in table … (changed or deleted since it was read)“ (Code 1; bei
  `Update`/`DeleteRecord` stattdessen `Error`). Das Ergebnis bleibt dann unverändert. Bis 0.7.1
  geschah hier still nichts (Punkt 66).

---

## Klasse `TsbPreparedStatement` (`Inherits SQLitePreparedStatement`)

Kommt von `db.Prepare(sql)`. Es hat die Mitglieder von `SQLitePreparedStatement`.

| Mitglied | Beschreibung |
|---|---|
| `Sub Bind(index As Integer, value As Variant)` | Wert für das `?` mit Index ab **0**. |
| `Sub Bind(index As Integer, value As Variant, type As Integer)` | Wert und Typ, siehe `BindType`. |
| `Sub BindType(index As Integer, type As Integer)` | Speichertyp: `SQLITE_NULL`, `SQLITE_BLOB`, `SQLITE_BOOLEAN` (0/1), `SQLITE_DOUBLE`, `SQLITE_INTEGER`/`SQLITE_INT64`, `SQLITE_TEXT`. Ohne Typ zählt der Wert (Tabelle oben). Ein Wert `Nil` ist immer NULL. |
| `Function SelectSQL(ParamArray values As Variant) As RowSet` | Führt die Abfrage aus. Mit `values` werden diese statt der gebundenen Werte benutzt, die Typen aus `BindType` gelten weiter. Fehler: `DatabaseException`. |
| `Sub ExecuteSQL(ParamArray values As Variant)` | Führt die Anweisung aus. |
| `Function SQLSelect(ParamArray values As Variant) As RecordSet` | Klassisch: bei einem Fehler `Nil`, der Fehler steht in `db.Error`. |
| `Sub SQLExecute(ParamArray values As Variant)` | Klassisch: der Fehler steht in `db.Error`. |

- Die Anweisung wird beim ersten Ausführen vorbereitet und danach wiederverwendet.
- Jedes Ausführen setzt sie zurück und bindet alle Werte neu.
- Ein negativer Index ergibt `OutOfBoundsException`.
- Der `Destructor` schließt die Anweisung.
- Ein `TsbPreparedStatement` hält eine vorbereitete Anweisung der Verbindung. Wird die Verbindung
  geschlossen, ist es unbrauchbar.

---

## Modul `TsbDatabaseSupport`

Hilfsfunktionen des Adapters. Normale Programme brauchen sie nicht.

| Mitglied | Beschreibung |
|---|---|
| `Const kByValue As Integer = -1` | „Typ nach dem Wert“ für `types()`. |
| `Function BindAll(st, values() As Variant, types() As Integer) As Integer` | Bindet `values(i)` an Parameter `i + 1`, mit `types(i)`, wenn es den gibt. Gibt den ersten Fehlercode zurück, sonst 0. |
| `Function BindOne(st, index As Integer, v As Variant, type As Integer) As Integer` | Bindet einen Wert nach den Tabellen oben. |
| `Function TextOf(v As Variant) As String` | Text eines Werts, wie er gespeichert wird. Datum als `SQLDateTime`, `MemoryBlock` als UTF-8. |
| `Function BlobOf(v As Variant) As MemoryBlock` | Bytes eines Werts. |
| `Function IsUtf8(s As String) As Boolean` | True, wenn die Bytes gültiges UTF-8 sind. Geprüft werden Startbytes (`C2`–`DF`, `E0`–`EF`, `F0`–`F4`) und Folgebytes. Seit 1.0.0 streng nach RFC 3629: Überlange Formen, Surrogates und Werte über U+10FFFF gelten als ungültig; solche Werte werden als BLOB gespeichert. |
| `Function ValueOf(st, i As Integer) As Variant` | Wert der Spalte `i` der aktuellen Zeile: `Int64`, `Double`, `String` oder `Nil`. |
| `Sub RunToEnd(st, names() As String, rows() As Variant, collect As Boolean)` | Führt die Anweisung bis zum Ende aus. Mit `collect` werden Spaltennamen und Werte gesammelt. Fehler: `DatabaseException`. |
| `Function QuoteName(name As String) As String` | Setzt einen Namen in `"…"` und verdoppelt innere `"`. |
