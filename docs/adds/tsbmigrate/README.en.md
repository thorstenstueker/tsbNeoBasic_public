# tsbmigrate – database version of the program

Brings the tables of a database to the state the program needs. Every change is a numbered
step and runs exactly once. The database records in the table `tsb_schema` which steps are done. This way
a new program version starts on an old database without manual work, and an old program refuses to
work on a newer database instead of damaging it.

Pure tsbNeoBasic source code for all project types. Requires one of the database Adds: tsbsqlite, tsbpostgres,
tsbmysql or tsbmssql.

## Usage

Copy the folder `tsbmigrate/` into the project folder. At program start, after connecting:

```basic
Dim m As New TsbMigrate(db)
m.Add(1, "Kunden", "CREATE TABLE kunde (id INTEGER NOT NULL PRIMARY KEY, name VARCHAR(80))")
m.Add(2, "Ort des Kunden", "ALTER TABLE kunde ADD ort VARCHAR(80)")
Try
  Call m.Run
Catch e As TsbMigrateException
  MsgBox e.Message                    ' names the step; the program should end here
End Try
```

**New program version:** append a step with a higher number at the bottom. Never change delivered steps.

**Steps in code and a backup beforehand**

```basic
m.AddCode(3, "Namen teilen", AddressOf NamenTeilen)     ' Sub NamenTeilen(db As Database)
m.Backup = AddressOf Sichern                            ' Sub Sichern(db As Database), runs once before the steps
```

**Taking over an existing database** that already looks as it would after step 2: call `m.Baseline(2)` once if
`m.CurrentVersion = 0`.

All members, the MySQL peculiarity and limits: [docs/referenz.en.md](docs/referenz.en.md).
