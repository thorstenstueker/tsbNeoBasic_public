# tsbmigrate – Referenz

## TsbMigrate

| Member | Bedeutung |
|---|---|
| `Constructor(db As Database)` | verbundene Datenbank, keine offene Transaktion |
| `Add(version, title, ParamArray statements As String)` | Schritt in SQL, **je Text eine Anweisung**. Nummern steigen, Lücken sind erlaubt |
| `AddCode(version, title, AddressOf Methode)` | Schritt in Code: `Sub Methode(db As Database)`; darin keine Transaktion beginnen oder beenden |
| `Run() As Integer` | führt die fehlenden Schritte aus, gibt ihre Zahl zurück |
| `Pending() As String()` | was `Run` tun würde; ändert nichts |
| `CurrentVersion() As Integer` | höchster erledigter Schritt, 0 = neue Datenbank |
| `Baseline(version)` | vermerkt die Schritte bis `version` als erledigt, ohne sie auszuführen; nur, solange nichts vermerkt ist |
| `Backup` | wird einmal vor dem ersten Schritt gerufen, nicht bei einer neuen Datenbank; eine Ausnahme darin hält alles an |
| `TableName As String = "tsb_schema"` | Name der Merktabelle |

`TsbMigrateException` hat `Version` (der Schritt) und in `ErrorNumber` den Code der Datenbank.

## Was Run prüft

| Meldung | Ursache und Abhilfe |
|---|---|
| the program is older than the database | Die Datenbank kennt Schritte, die das Programm nicht hat: neuere Programmversion nehmen |
| was changed in the program after it ran | Ein erledigter Schritt hat jetzt anderes SQL: Text wiederherstellen, Änderung als neuen Schritt. Schritte in Code werden nicht verglichen |
| is new, but the database already has step … | Neuer Schritt mit zu kleiner Nummer: ans Ende stellen |
| was started but did not finish | siehe MySQL |

## Fehler in einem Schritt

Jeder Schritt läuft in einer Transaktion. Schlägt er fehl, macht die Datenbank ihn rückgängig und bleibt beim Schritt
davor. Starten zwei Programme zugleich, führt nur eines den Schritt aus.

**MySQL und MariaDB** können `CREATE`, `ALTER` und `DROP` nicht rückgängig machen. Bricht ein Schritt dort ab, bleibt er
mit `done = 0` vermerkt, und `Run` verweigert weitere Schritte. Dann die Tabellen von Hand auf den Stand vor dem Schritt
bringen und die Zeile löschen: `DELETE FROM tsb_schema WHERE version = …`. Dieselbe Meldung kommt, wenn gerade ein zweites
Programm den Schritt ausführt. Deshalb dort je Schritt nur eine Änderung vornehmen und vorher sichern.

## Grenzen

- Kein Zurück zu einem älteren Stand; dafür ist die Sicherung da.
- SQLite: `PRAGMA foreign_keys` wirkt in einer Transaktion nicht, also nicht in einem Schritt.
- Die Zeit in `applied` ist die Ortszeit des Rechners.

## Test

`tests/run-tests.sh`: 25 Prüfungen je Datenbank (MariaDB 26) mit SQLite, PostgreSQL, MariaDB und mit `MSSQL=1` SQL
Server 2022, unter Linux; mit `WINE=1` als Windows-Programm gegen SQLite, PostgreSQL und MariaDB. Oracle MySQL wurde
nicht geprüft.
