# tsbDBsqlite in tsbNeoBasic-Programmen

Der Adapter ist der SQLite-Treiber für tsbNeoBasic-Programme: tsbNeoBasic hat ab 27.0.0 keinen
eigenen. Mit dem Ordner im Projekt kompiliert Code für `SQLiteDatabase` unverändert (bis 1.0.x hieß
die Klasse `TsbSQLiteDatabase`).

## Einbinden

Am einfachsten mit dem Code-Release: den Ordner `coderelease/tsbDBsqlite/` (im Repository) in den
Projektordner kopieren (Engine, Schnittstelle und Adapter; keine DLL nötig). Beschreibung:
`docs/coderelease.md`.

Mit der DLL:

1. In das Programm-Projekt aufnehmen:
   - `tsbDBsqliteLibrary.tsbnb` (aus dem Build-Ordner der Bibliothek, `build/<Ziel>/`)
   - `SQLiteDatabase.tsbnb`, `TsbRowSet.tsbnb`, `TsbPreparedStatement.tsbnb`,
     `TsbDatabaseSupport.tsbnb` (aus diesem Ordner, ohne `Test/` und `AdapterTest.tsbnbproj`)
2. Die Bibliothek in den Ordner `Libs` neben dem Programm legen: `libtsbDBsqlite.so` (Linux),
   `tsbDBsqlite.dll` (Windows) oder `libtsbDBsqlite.dylib` (macOS).

## Umstellen

```basic
' vorher
Dim db As New SQLiteDatabase
' nachher
Dim db As New SQLiteDatabase
```

Alles Übrige bleibt: `DatabaseFile`, `Connect`, `CreateDatabaseFile`, `CreateDatabase`,
`SelectSQL`/`ExecuteSQL` mit `?`-Werten, `SQLSelect`/`SQLExecute` mit `Error`, `Prepare` mit
`Bind`/`BindType`, `AddRow`/`InsertRecord`, Transaktionen, `TableSchema`/`FieldSchema`,
`LastRowID`, `BackUp`, `RowSet`/`RecordSet` mit Cursor, `Column`/`Field`/`IdxField`,
`EditRow`/`SaveRow`/`RemoveRow` (auch `Edit`/`Update`/`DeleteRecord`).
`SQLiteDatabase` erbt von `Database`: Code, der mit `Dim db As Database` arbeitet, läuft
unverändert.

## Was anders ist

- **`For Each row As DatabaseRow In rs` geht nicht** – das Framework liest dabei seine eigenen
  internen Zeilen. Stattdessen `For Each row As DatabaseRow In TsbRowSet(rs).Rows` oder
  `While Not rs.AfterLastRow … rs.MoveToNextRow … Wend`.
- Variablen vom Typ `SQLiteDatabase` werden zu `SQLiteDatabase`.
- **Dieselbe Datei nicht gleichzeitig mit `SQLiteDatabase` und `SQLiteDatabase` öffnen.** Die
  beiden sind verschiedene Datenbank-Programme; unter macOS sehen sie im selben Programm ihre
  Sperren gegenseitig nicht, die Datei kann dann beschädigt werden. In einem Programm für eine
  Datei immer nur eine der beiden Klassen benutzen. Mehrere `SQLiteDatabase`-Verbindungen und
  mehrere Programme mit `SQLiteDatabase` sperren sich dagegen auf allen Systemen wie SQLite.
- Verschlüsselung wie bei `SQLiteDatabase`: `EncryptionKey` vor `Connect`/`CreateDatabaseFile`,
  `Encrypt(key)` (auch Passwort wechseln), `Decrypt`. Eigenes Dateiformat (XChaCha20, HMAC-SHA256,
  PBKDF2): verschlüsselte Dateien lassen sich nur mit dieser Bibliothek öffnen, nicht mit
  anderen SQLite-Programmen oder der früheren eingebauten Klasse. `BackUp` einer verschlüsselten Datenbank ist mit
  demselben Passwort verschlüsselt.
- `CreateBlob`/`OpenBlob` liefern ein `SQLiteBlob` (ab 1.1.0). `BackUp` ersetzt eine frühere
  Sicherung erst, wenn die neue vollständig ist (ab 1.1.0).
- `DatabaseFile = Nil` ergibt eine private Datenbank in einer temporären Datei, die `Close`
  löscht.
- `EditRow`/`SaveRow`/`RemoveRow` gehen bei Abfragen auf eine Tabelle (`SELECT … FROM t [WHERE …]
  [ORDER BY …] [LIMIT …]`); die Zeile wird über die gelesenen Werte gefunden (bei mehreren
  gleichen Zeilen trifft es die erste).
- Abweichend von der früheren eingebauten Klasse, aber wie SQLite selbst: `Date`/`DateTime`-Werte werden
  als `YYYY-MM-DD HH:MM:SS` gespeichert, Constraint-Fehler haben den Code 19, `ColumnAt` mit
  ungültigem Index löst `OutOfBoundsException` aus, nach `RemoveRow` ist die Zeile auch aus
  dem Ergebnis entfernt.

## Test

`AdapterTest.tsbnbproj` führt einen festen Ablauf aus und vergleicht die Ausgabe Zeile für Zeile
mit festen Sollwerten (`Test/Expected.tsbnb`, siehe `docs/adapter.md`):

```sh
tsbneobasic run Adapter/AdapterTest.tsbnbproj -- Adapter/Test/data
```

Vorher `libtsbDBsqlite.so` nach `Adapter/build/<Ziel>/` und `tsbDBsqliteLibrary.tsbnb` nach
`Adapter/Test/` kopieren.
