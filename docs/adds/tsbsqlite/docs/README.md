# tsbDBsqlite – Dokumentation

Stand: Version **27.0.0** (2026-12-30), kompatibel zum Dateiformat und zur SQL-Sprache von SQLite 3.56.0.

tsbDBsqlite ist eine vollständige SQLite-Umsetzung in tsbNeoBasic. Sie ist **speichersicher**:
Es gibt keine Pufferüberläufe und keinen Zugriff auf freigegebenen Speicher, weil die ganze Engine
in einer Sprache mit geprüften Grenzen und Referenzzählung geschrieben ist. Die Bibliothek liest
und schreibt normale SQLite-Dateien. Sie arbeitet gleichzeitig mit anderen Programmen auf derselben
Datei, auch mit dem Original. Dafür nutzt sie dieselben Sperren, dasselbe Rollback-Journal und
dasselbe WAL-Log.

**Mehrere gleichzeitige Benutzer:** dafür **tsbpostgres** oder **tsbmysql** verwenden. In eine SQLite-Datei schreibt
immer nur eine Verbindung; schreiben mehrere gleichzeitig, kann „database is locked“ (Code 5) kommen.

## Zwei Formen

| Form | Für | Inhalt |
|---|---|---|
| **Code-Release** (empfohlen für tsbNeoBasic-Programme) | tsbNeoBasic-Programme | Ordner `tsbDBsqlite/` mit `Engine/`, `API/` und `Adapter/`, wird in das Projekt kopiert. Das Programm enthält die Engine selbst: keine DLL, kein erzeugtes Modul, keine Bibliotheksgrenze. |
| **Bibliothek (DLL)** | C und andere Sprachen; Ersatz für `libsqlite3` | `libtsbDBsqlite.so` / `tsbDBsqlite.dll` / `libtsbDBsqlite.dylib` mit Header, `sqlite3_*`-Schnittstelle |

Beide Formen haben dieselbe Engine und dieselben Klassen (`TsbSQLite`, `TsbStatement`, `TsbCursor`,
Adapter `SQLiteDatabase`). BASIC-Code schreibt die Klassennamen ohne Modulnamen und läuft so mit
beiden Formen. Unterschied: Über die DLL kommt Text als C-Zeichenkette an, also mit U+FFFD statt
ungültiger UTF-8-Bytes und abgeschnitten am ersten NUL-Byte (Punkt 68); im Code-Release kommen
die Bytes unverändert an. Die `sqlite3_*`-Schnittstelle gibt es nur in der DLL.

**Code-Release:** liegt fertig im Ordner `coderelease/tsbDBsqlite/` des Repositorys (neu erzeugt mit
`tools/package.sh`, als Zip in `build/package/tsbDBsqlite-<Version>-source.zip`). Wie man es in ein
Projekt legt: [coderelease.md](coderelease.md).

## Die Dokumente

| Datei | Inhalt |
|---|---|
| [coderelease.md](coderelease.md) | **Für tsbNeoBasic-Programme:** tsbDBsqlite als Quellcode ins eigene Projekt legen (Ordner `coderelease/`), ohne DLL. Wo die Dateien liegen, Einbinden, Update, Prüfen. |
| [bibliothek-api.md](bibliothek-api.md) | Die exportierte Schnittstelle der Bibliothek: `TsbSQLite`, `TsbStatement`, `TsbCursor`. Jede Funktion mit BASIC- und C-Namen. Dazu Fehlercodes und Speicherregeln für C. |
| [c-api.md](c-api.md) | Die 75 Funktionen `sqlite3_*`, mit denen ein C-Programm die Bibliothek wie `libsqlite3` benutzt. |
| [adapter.md](adapter.md) | Der BASIC-Projektconnector (`Adapter/`): `SQLiteDatabase`, `TsbRowSet`, `TsbPreparedStatement`, `TsbDatabaseSupport`, `SQLiteBlob`. Er ersetzt die frühere eingebaute `SQLiteDatabase`. |
| [sql.md](sql.md) | Unterstützte SQL-Anweisungen, Funktionen, PRAGMAs und Grenzwerte. |
| [verschluesselung.md](verschluesselung.md) | Das Format der Verschlüsselung, ihre Benutzung und ihre Sicherheitseigenschaften. |
| [anomalien.md](anomalien.md) | Alle bekannten Abweichungen vom Original, Grenzen und offenen Fehler, mit Risiko und Roadmap-Nummer. |

`ROADMAP.md` im Projektordner ist das Arbeitsprotokoll mit allen Entscheidungen und Funden. Die
Nummern „Punkt NN“ in diesen Dokumenten verweisen dorthin.

## Dateien der Bibliothek

Ein Build erzeugt je Ziel in `build/<Ziel>/` folgende Dateien:

| Ziel | Bibliothek | Weitere Dateien |
|---|---|---|
| `linux-x64`, `linux-arm64`, `linux-armhf` | `libtsbDBsqlite.so` | `tsbDBsqlite.h`, `tsbDBsqliteLibrary.tsbnb`, `libtsbDBsqlite.cdx.json` |
| `windows-x64` | `tsbDBsqlite.dll` (+ Importbibliothek `tsbDBsqlite.lib`) | wie oben, `tsbDBsqlite.cdx.json` |
| `macos-x64`, `macos-arm64` | `libtsbDBsqlite.dylib` | wie oben |

- `tsbDBsqlite.h` ist der C-Header. Er enthält die Klassenfunktionen und die `sqlite3_*`-Funktionen.
- `tsbDBsqliteLibrary.tsbnb` ist das BASIC-Modul, das der Compiler zur Bibliothek erzeugt. Ein
  BASIC-Programm nimmt es in sein Projekt auf.
- `*.cdx.json` ist die Stückliste (SBOM) der Bibliothek.
- Die Bibliothek ist etwa 13 MB groß, weil sie ihre eigene Laufzeit enthält.

**Bauen:**

```sh
tsbneobasic build --release --target linux-x64 tsbDBsqlite.tsbnbproj
```

Ein Build ohne `--release` ist ein Test-Build. In ihm wirken `TestSetCrashPoint` und
`TestSetLockStrategy`. Ein Release-Build ignoriert sie.

**Zum Projekt gehören** alle `*.tsbnb` unter dem Projektordner (`API/`, `Engine/`, `CApi/`). Ordner
mit einer eigenen Projektdatei gehören nicht dazu: `Adapter/` und die Tests unter `tests/`.

## Schnellstart in BASIC (mit dem Adapter)

1. Den Ordner `coderelease/tsbDBsqlite/` in den Projektordner kopieren. Mehr ist nicht nötig
   (Einzelheiten: [coderelease.md](coderelease.md)).

   Alternativ mit der DLL: `build/<Ziel>/tsbDBsqliteLibrary.tsbnb` und die fünf Dateien aus
   `Adapter/` (ohne `Test/`) ins Projekt kopieren und die Bibliothek in den Ordner `Libs` neben
   dem fertigen Programm legen.
2. Die Klasse `SQLiteDatabase` verwenden:

```basic
Dim db As New SQLiteDatabase
db.DatabaseFile = SpecialFolder.Documents.Child("kunden.sqlite")
db.EncryptionKey = passwort            ' nur bei verschlüsselter Datei
If Not db.CreateDatabaseFile Then
  MsgBox db.ErrorMessage
  Return
End If
db.ExecuteSQL("CREATE TABLE IF NOT EXISTS kunde (id INTEGER PRIMARY KEY, name TEXT)")
db.ExecuteSQL("INSERT INTO kunde (name) VALUES (?)", eingabe)
Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE name LIKE ?", "M%")
While Not rs.AfterLastRow
  System.DebugLog rs.Column("name").StringValue
  rs.MoveToNextRow
Wend
db.Close
```

Einzelheiten: [adapter.md](adapter.md).

## Schnellstart in BASIC (direkt mit der Bibliothek)

```basic
Dim db As New TsbSQLite
If Not db.Create("/pfad/daten.sqlite") Then
  System.DebugLog db.ErrorMessage
  Return
End If
Dim st As TsbStatement = db.Prepare("SELECT name FROM kunde WHERE id > ?")
Call st.BindInteger(1, 10)
While st.Step = 100
  System.DebugLog st.ColumnText(0)
Wend
st.Close
db.Close
```

## Schnellstart in C

Mit der eigenen Schnittstelle:

```c
#include "tsbDBsqlite.h"
TsbSQLiteRef db = TsbSQLite_New();
if (!TsbSQLite_Open(db, "daten.sqlite")) { /* TsbSQLite_ErrorMessage(db) */ }
TsbStatementRef st = TsbSQLite_Prepare(db, "SELECT name FROM kunde");
while (TsbStatement_Step(st) == 100) {
    char *name = TsbStatement_ColumnText(st, 0);
    puts(name);
    tsbDBsqlite_FreeString(name);
}
TsbStatement_Release(st);
TsbSQLite_Release(db);
```

Mit der SQLite-Schnittstelle (`sqlite3_open`, `sqlite3_prepare_v2` …) siehe [c-api.md](c-api.md).

## Prüfnachweis 1.0.0

Alle Läufe fanden unter Linux x64 statt, jeweils mit 0 Fehlern (Test-Build):

| Test | Prüfungen |
|---|---|
| SQL-Vergleich mit dem Original | 1557 |
| WriterTest | 4468 |
| ReaderTest | 89 |
| InteropTest | 3893 |
| CApiTest | 58 |
| LockTest, mit den Sperrprotokollen von Linux, macOS (simuliert) und Windows (simuliert) | je 48 |
| AdapterTest | 65 |
| CipherTest | 230 |

Fuzz-Tests: 6000 SQL-Fälle (Seeds 1 bis 3), 1000 beschädigte Dateien, 600 beschädigte
verschlüsselte Dateien und alle Verschachtelungsformen bis zur Tiefe 100 000 im Thread, ohne Fund.

Nachtest des Release-Builds (`--release`): SQL-Vergleich 1557, CipherTest 223 (ohne den
Absturz-Test, der den Test-Build braucht), ReaderTest 89, AdapterTest 65, Fuzz SQL Seed 3 mit 2000
Fällen. Alles ohne Fehler. Gebaut für alle sechs Ziele (`build/release-100.log`).

**Code-Release** (nach 1.0.0, 2026-12-11): `tests/run.sh source` und `tests/run.sh dll` –
SQL-Vergleich 1557, WriterTest 4468, ReaderTest 89, InteropTest 3893, LockTest 3 × 48, AdapterTest 65,
Fuzz SQL Seed 1 mit 300 Fällen in beiden Formen ohne Fehler; CipherTest 230 (DLL) bzw. 214 (Quelle,
ohne den C-Teil); CApiTest 58 (nur DLL).

Für 1.0.0 noch nicht gelaufen:
- Windows unter Wine (das macht der Nutzer mit `tests/wine.sh`).
- echte Rechner mit Windows oder macOS sowie ARM.
