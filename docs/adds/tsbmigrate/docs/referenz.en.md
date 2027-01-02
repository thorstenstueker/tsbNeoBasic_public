# tsbmigrate – reference

## TsbMigrate

| Member | Meaning |
|---|---|
| `Constructor(db As Database)` | connected database, no open transaction |
| `Add(version, title, ParamArray statements As String)` | step in SQL, **one statement per text**. Numbers increase, gaps are allowed |
| `AddCode(version, title, AddressOf Methode)` | step in code: `Sub Methode(db As Database)`; do not begin or end a transaction in it |
| `Run() As Integer` | executes the missing steps, returns their number |
| `Pending() As String()` | what `Run` would do; changes nothing |
| `CurrentVersion() As Integer` | highest completed step, 0 = new database |
| `Baseline(version)` | records the steps up to `version` as done without executing them; only as long as nothing is recorded |
| `Backup` | is called once before the first step, not for a new database; an exception in it stops everything |
| `TableName As String = "tsb_schema"` | name of the record table |

`TsbMigrateException` has `Version` (the step) and in `ErrorNumber` the code of the database.

## What Run checks

| Message | Cause and remedy |
|---|---|
| the program is older than the database | The database knows steps that the program does not have: take a newer program version |
| was changed in the program after it ran | A completed step now has different SQL: restore the text, make the change as a new step. Steps in code are not compared |
| is new, but the database already has step … | New step with too small a number: put it at the end |
| was started but did not finish | see MySQL |

## Errors in a step

Every step runs in a transaction. If it fails, the database rolls it back and stays at the step
before. If two programs start at the same time, only one executes the step.

**MySQL and MariaDB** cannot roll back `CREATE`, `ALTER` and `DROP`. If a step aborts there, it stays
recorded with `done = 0`, and `Run` refuses further steps. Then bring the tables by hand to the state before the step
and delete the row: `DELETE FROM tsb_schema WHERE version = …`. The same message appears if a second
program is just executing the step. Therefore make only one change per step there and back up beforehand.

## Limits

- No way back to an older state; that is what the backup is for.
- SQLite: `PRAGMA foreign_keys` has no effect within a transaction, thus not within a step.
- The time in `applied` is the local time of the computer.

## Test

`tests/run-tests.sh`: 25 checks per database (MariaDB 26) with SQLite, PostgreSQL, MariaDB and with `MSSQL=1` SQL
Server 2022, on Linux; with `WINE=1` as a Windows program against SQLite, PostgreSQL and MariaDB. Oracle MySQL has not
been verified.
