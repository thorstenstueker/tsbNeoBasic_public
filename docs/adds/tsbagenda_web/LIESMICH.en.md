# tsbagenda_web – user interface of the agenda for web programs (prelude extension)

Version 27.0.0 · tested with tsbNeoBasic 27.1.2 · project type: web

Contains the user interface of the agenda (TsbWebAgendaPanel, TsbWebBookingPanel, TsbWebAgendaService).

## Using it

Copy the folders `tsbagenda/` and `tsbagenda_web/` from `addInstall/` into the project folder, and a
database add. tsbNeoBasic compiles every `.tsbnb` file below the project folder automatically.

## Dependencies

- **Needs:** **tsbagenda** (backend) and **tsbsqlite** or **tsbpostgres**.
- **Several users at the same time:** use **tsbpostgres** or **tsbmysql**, not tsbsqlite.
- **Not together with** `tsbagenda_desktop` in the same project (same classes).

## Documentation

Overview in `tsbagenda/README.en.md`; user guide, use, reference and security in `tsbagenda/docs/`.
