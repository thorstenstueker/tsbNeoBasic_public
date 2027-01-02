# tsbagenda – backend of the agenda for doctors' practices and practice clinics (prelude extension)

Version 27.0.0 · tested with tsbNeoBasic 27.1.2 · project types: console, desktop, web, library

Appointments, patients, beds, shifts, waiting list, reminders, statistics, without user interface.

## Using it

Copy the folder `tsbagenda/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic compiles every `.tsbnb` file below the project folder automatically.

## Dependencies

- **Needs:** a database: **tsbsqlite** or **tsbpostgres** (also **tsbmysql** from 27.0.1 on).
- **Several users at the same time:** use **tsbpostgres** or **tsbmysql**, not tsbsqlite.
- **User interface:** **tsbagenda_desktop** or **tsbagenda_web**, not both in the same project.

## Documentation

| File | Content |
|---|---|
| `README.en.md` | overview |
| `docs/handbuch.en.md` | user guide |
| `docs/einbinden.en.md` | use in a program, online booking, interface |
| `docs/referenz.en.md` | all classes and members |
| `docs/sicherheit.en.md` | data protection and security |
| `ROADMAP.md` | state and open points (German) |

Note for AI assistants: read `docs/einbinden.en.md` and `docs/referenz.en.md` before writing code with
these classes.

Not included: test program, examples, scripts (see the source repository `Agenda_Desktop`).
