# tsbagenda_desktop – user interface of the agenda for desktop programs (prelude extension)

Version 27.0.0 · tested with tsbNeoBasic 27.1.2 · project type: desktop

Contains the user interface of the agenda (TsbAgendaPanel).

## Using it

Copy the folders `tsbagenda/` and `tsbagenda_desktop/` from `addInstall/` into the project folder, and a
database add. tsbNeoBasic compiles every `.tsbnb` file below the project folder automatically.

## Dependencies

- **Needs:** **tsbagenda** (backend) and **tsbsqlite** or **tsbpostgres**.
- **Several users at the same time:** use **tsbpostgres** or **tsbmysql**, not tsbsqlite.
- **Not together with** `tsbagenda_web` in the same project (same classes).

## Documentation

Overview in `tsbagenda/README.en.md`; user guide, use, reference and security in `tsbagenda/docs/`.
