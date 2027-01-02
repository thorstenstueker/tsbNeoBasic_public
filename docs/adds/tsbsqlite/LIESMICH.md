# tsbsqlite – SQLite für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.1.1; Code-Release von tsbDBsqlite) · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer
(hat keinen eigenen SQLite-Treiber mehr) · Projektarten: Konsole, Desktop, Web, Bibliothek

SQLite-Engine im Programm selbst, mit dem originalen Dateiformat, mit Verschlüsselung. Der Adapter
`SQLiteDatabase` hat die Member der früheren eingebauten Klasse: bestehender Code kompiliert
unverändert. Keine DLL (`.so`/`.dll`/`.dylib`), kein Modul `tsbDBsqliteLibrary`, kein Ordner `Libs`.

## Einbinden

Den Ordner `tsbsqlite/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch. Den Ordner
unverändert lassen. Neue Version: Ordner löschen,
neuen Ordner aus `addInstall/` kopieren, neu bauen.

| Ordner | Inhalt |
|---|---|
| `Engine/` | die SQLite-Engine (intern) |
| `API/` | `TsbSQLite`, `TsbStatement`, `TsbCursor` (`docs/bibliothek-api.md`) |
| `Adapter/` | `SQLiteDatabase`, `SQLiteBlob`, `TsbRowSet`, `TsbPreparedStatement`, `TsbDatabaseSupport` (`docs/adapter.md`) |

Klassennamen ohne Modulnamen schreiben: `SQLiteDatabase`, `TsbSQLite`, `TsbStatement`. Bis 1.0.x hieß
`SQLiteDatabase` `TsbSQLiteDatabase`.

## Abhängigkeiten

- **Braucht:** nichts.
- Verträgt sich mit tsbmysql, tsbmssql und tsbpostgres im selben Projekt (keine gleichen Namen).
- **Mehrere gleichzeitige Benutzer:** dafür **tsbpostgres** oder **tsbmysql** verwenden. In eine SQLite-Datei schreibt
  immer nur eine Verbindung; schreiben mehrere gleichzeitig, kann „database is locked“ kommen.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `docs/README.md` | Einstieg |
| `docs/coderelease.md` | diese Form (Engine im Programm) |
| `docs/adapter.md` | `SQLiteDatabase` und Abweichungen vom früheren Treiber |
| `docs/bibliothek-api.md` | `TsbSQLite`, `TsbStatement`, `TsbCursor` |
| `docs/sql.md` | unterstütztes SQL |
| `docs/verschluesselung.md` | verschlüsselte Datenbanken |
| `docs/anomalien.md` | bekannte Abweichungen vom Original |
| `docs/c-api.md` | die `sqlite3_*`-C-Schnittstelle – **nur in der DLL-Form, nicht in diesem Paket** |
| `Adapter/README.md` | Adapter, Hinweise |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen, Funde mit Risikobewertung |

Hinweis für KI-Assistenten: Für Programm-Code `docs/adapter.md` (Klasse `SQLiteDatabase`) und
`docs/anomalien.md` lesen. Die C-Schnittstelle `sqlite3_*` und die Testprojekte aus der Doku gibt es
in diesem Paket nicht.

Nicht enthalten: C-API, DLL, Testprogramme, Projektdateien (siehe Quell-Repository `tsbDBsqlite`).
