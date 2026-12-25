# Code-Release: tsbDBsqlite als Quellcode im eigenen Projekt

Stand: Version **1.0.0** (2026-12-11).

Für tsbNeoBasic-Programme wird tsbDBsqlite **als Quellcode in das Projekt gelegt**. Das Programm
enthält die Datenbank-Engine dann selbst. Es braucht **keine** `.so`, `.dll` oder `.dylib`, kein
Modul `tsbDBsqliteLibrary.tsbnb` und keinen Ordner `Libs`.

Die Bibliothek als DLL gibt es weiterhin, aber nur noch für Programme in C und anderen Sprachen
und als Ersatz für `libsqlite3` (siehe [README.md](README.md), Abschnitt „Zwei Formen“).

## Wo die Dateien liegen

Im Repository, Ordner `coderelease/`:

```
coderelease/
  tsbDBsqlite/              ← DIESEN Ordner in das eigene Projekt kopieren
    Engine/                 die SQLite-Engine (71 Dateien)
    API/                    TsbSQLite, TsbStatement, TsbCursor
    Adapter/                SQLiteDatabase, TsbRowSet, TsbPreparedStatement, TsbDatabaseSupport
    LIESMICH.txt            Kurzanleitung mit Versionsnummer
  Pruefung.tsbnbproj        Prüfprojekt (nicht kopieren)
  Pruefung/App.tsbnb        Prüfprogramm (nicht kopieren)
```

Dasselbe als Zip: `build/package/tsbDBsqlite-<Version>-source.zip` (enthält nur den Ordner
`tsbDBsqlite/`).

`coderelease/tsbDBsqlite/` ist eine **Kopie**, die `tools/package.sh` aus `Engine/`, `API/` und
`Adapter/` erzeugt. Nicht von Hand darin ändern: Änderungen gehören in die Quellordner, danach
`tools/package.sh` ausführen. `tests/run.sh source` tut das bei jedem Lauf selbst.

## Einbinden

1. Den Ordner `coderelease/tsbDBsqlite/` **unverändert** in den Ordner des eigenen Projekts
   kopieren, neben die `.tsbnbproj`:

   ```
   MeinProgramm/
     MeinProgramm.tsbnbproj
     App.tsbnb
     …
     tsbDBsqlite/
       Engine/
       API/
       Adapter/
       LIESMICH.txt
   ```

   Der Compiler nimmt alle `.tsbnb` unter dem Projektordner automatisch mit; eine Liste der
   Dateien gibt es nicht. Der Ordner darf auch tiefer liegen oder anders heißen, er darf aber
   **keine eigene `.tsbnbproj`** enthalten (sonst übergeht ihn der Compiler).

2. Nicht zusätzlich ins Projekt legen:
   - `tsbDBsqliteLibrary.tsbnb` (das Modul der DLL) – die Klassen gäbe es sonst doppelt.
   - die Dateien aus `Adapter/Test/` oder `coderelease/Pruefung/` – sie enthalten eine eigene `App`.

3. Bauen wie jedes andere Programm, für jedes Ziel:

   ```sh
   tsbneobasic build --release --target windows-x64 MeinProgramm.tsbnbproj
   ```

   Die Engine wird mitübersetzt (etwa 3 Sekunden).

4. Ausliefern: nur das fertige Programm. Keine DLL, kein `Libs`-Ordner.

## Benutzen

Klassennamen **ohne** Modulnamen schreiben.

Mit dem Adapter (wie `SQLiteDatabase`, Einzelheiten in [adapter.md](adapter.md)):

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

Direkt mit den Klassen der Bibliothek ([bibliothek-api.md](bibliothek-api.md)):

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

## Neue Version übernehmen

1. Im eigenen Projekt den Ordner `tsbDBsqlite/` löschen.
2. Den neuen Ordner aus `coderelease/` hineinkopieren (Version steht in `LIESMICH.txt` und in
   `TsbSQLite.Version`).
3. Neu bauen.

## Prüfen, ob das Code-Release baut und läuft

```sh
tsbneobasic run coderelease/Pruefung.tsbnbproj
```

Das Prüfprojekt baut `coderelease/tsbDBsqlite/` genau so wie ein eigenes Projekt und führt einige
Schritte über den Adapter und die Klassen aus (Anlegen, Einfügen, Abfragen, Text mit NUL-Byte).
Am Ende steht `code release ok`. Seine Projektdatei sorgt außerdem dafür, dass der Build der DLL
die Kopie in `coderelease/` nicht mitübersetzt – deshalb `Pruefung.tsbnbproj` nicht löschen.

Die vollständigen Tests mit dem Code-Release: `tests/run.sh source` (siehe
[README.md](README.md), Prüfnachweis).

## Unterschiede zur DLL

| | Code-Release | DLL |
|---|---|---|
| Ausliefern | nur das Programm | Programm + `.so`/`.dll`/`.dylib` passend zum Ziel |
| Ins Projekt | Ordner `tsbDBsqlite/` | Modul `tsbDBsqliteLibrary.tsbnb` + 4 Adapter-Dateien |
| Text mit NUL-Bytes oder ungültigem UTF-8 | kommt unverändert an | abgeschnitten am NUL bzw. U+FFFD (Punkt 68) |
| Fehler | Rückgabewerte, `ErrorCode`/`ErrorMessage`, im Adapter `DatabaseException` | ebenso |
| C-Schnittstelle `sqlite3_*` | nicht enthalten | enthalten |
| Laufzeit | die des Programms | eigene Laufzeit in der DLL |

## Was nicht enthalten ist

- `CApi/` (die `sqlite3_*`-Funktionen für C-Programme) – nur in der DLL.
- Tests, Dokumentation, `tools/`.
