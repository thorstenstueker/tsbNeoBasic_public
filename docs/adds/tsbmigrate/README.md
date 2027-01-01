# tsbmigrate – Datenbankstand des Programms

Bringt die Tabellen einer Datenbank auf den Stand, den das Programm braucht. Jede Änderung ist ein nummerierter
Schritt und läuft genau einmal. Die Datenbank merkt sich in der Tabelle `tsb_schema`, welche Schritte erledigt sind. So
startet eine neue Programmversion auf einer alten Datenbank ohne Handarbeit, und ein altes Programm verweigert die
Arbeit auf einer neueren Datenbank, statt sie zu beschädigen.

Reiner tsbNeoBasic-Quelltext für alle Projektarten. Braucht eines der Datenbank-Adds: tsbsqlite, tsbpostgres,
tsbmysql oder tsbmssql.

## Verwendung

Den Ordner `tsbmigrate/` in den Projektordner kopieren. Beim Programmstart, nach dem Verbinden:

```basic
Dim m As New TsbMigrate(db)
m.Add(1, "Kunden", "CREATE TABLE kunde (id INTEGER NOT NULL PRIMARY KEY, name VARCHAR(80))")
m.Add(2, "Ort des Kunden", "ALTER TABLE kunde ADD ort VARCHAR(80)")
Try
  Call m.Run
Catch e As TsbMigrateException
  MsgBox e.Message                    ' nennt den Schritt; das Programm sollte hier enden
End Try
```

**Neue Programmversion:** unten einen Schritt mit höherer Nummer anfügen. Ausgelieferte Schritte nie ändern.

**Schritte in Code und Sicherung vorher**

```basic
m.AddCode(3, "Namen teilen", AddressOf NamenTeilen)     ' Sub NamenTeilen(db As Database)
m.Backup = AddressOf Sichern                            ' Sub Sichern(db As Database), läuft einmal vor den Schritten
```

**Vorhandene Datenbank übernehmen**, die schon so aussieht wie nach Schritt 2: einmal `m.Baseline(2)` aufrufen, wenn
`m.CurrentVersion = 0` ist.

Alle Member, MySQL-Besonderheit und Grenzen: [docs/referenz.md](docs/referenz.md).
