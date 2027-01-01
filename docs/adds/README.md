# NeoBasic Adds

Adds extend tsbNeoBasic by features that are not part of the framework. An Add is a folder with
tsbNeoBasic source code that is copied into a project; it is compiled into the program, nothing
has to be installed next to it. The documentation of the Adds is in **German**.

State: collection 2026.12.31. This documentation is taken over from the package `addInstall.zip`;
it is written in the folder of each Add.

## Using an Add

1. Unpack `addInstall.zip`. It is attached to the release of tsbNeoBasic, next to the packages of the
   compiler; `addInstall.zip.sha256` checks it.
2. In the IDE: **Insert → Insert Add …**, choose the unpacked folder and tick the Adds
   ([IDE](../ide.md#inserting-adds)). Or `tsbneobasic adds insert`
   ([command line](../cli.md#adds-source-code-that-extends-a-project)). Or by hand: copy the folder of the Add **into the project folder**, next to the `.tsbnbproj`. Do not copy the
   whole folder `addInstall/`: some Adds contain the same classes for different project types.
3. Build. tsbNeoBasic compiles every `.tsbnb` file below the project folder.

| Rule | |
|---|---|
| `tsbzip` | also needs `tsbaes` |
| `tsbgoogleauth` | also needs `tsbqrcode` |
| `tsbmigrate` | also needs one of the database Adds |
| `tsbcli` | only for console projects |
| `tsbdesktopchart`, `tsbwebchart` | only one of them in a project |
| `tsbgauges_desktop`, `_web`, `_mobile` | only one of them in a project |
| `tsbplot_desktop`, `_web`, `_mobile` | only one of them in a project |

Example programs, `ROADMAP.md` (state, decisions, open points) and the checksums come with each Add;
where the documentation names such a file, it means the file in the folder of the Add.
How long Adds get updates: [Versions and support](../support.md).

## The Adds

### Databases

| Add | Version | What it does | Needs | Documentation |
|---|---|---|---|---|
| [`tsbsqlite`](tsbsqlite/LIESMICH.md) | 27.0.0 | SQLite engine (`SQLiteDatabase`), also encrypted | – | [documentation](tsbsqlite/docs/README.md) |
| [`tsbpostgres`](tsbpostgres/LIESMICH.md) | 27.0.0 | PostgreSQL 15 or newer (`PostgreSQLDatabase`) | – | [guide](tsbpostgres/README.md) · [documentation](tsbpostgres/docs/README.md) · [reference](tsbpostgres/docs/referenz.md) |
| [`tsbmysql`](tsbmysql/LIESMICH.md) | 27.0.0 | MySQL 8.0+ and MariaDB 10.6+ (`MySQLCommunityServer`) | – | [guide](tsbmysql/README.md) |
| [`tsbmssql`](tsbmssql/LIESMICH.md) | 27.0.0 | Microsoft SQL Server 2012 or newer (`MSSQLServerDatabase`) | – | [guide](tsbmssql/README.md) · [documentation](tsbmssql/docs/README.md) · [reference](tsbmssql/docs/referenz.md) |
| [`tsbmigrate`](tsbmigrate/LIESMICH.md) | 27.0.0 | brings the tables of a database up to date, step by step (`TsbMigrate`) | a database Add | [guide](tsbmigrate/README.md) · [reference](tsbmigrate/docs/referenz.md) |

### Cryptography and archives

| Add | Version | What it does | Needs | Documentation |
|---|---|---|---|---|
| [`tsbaes`](tsbaes/LIESMICH.md) | 27.0.0 | AES-128/192/256 (`TsbAes`) | – | [guide](tsbaes/README.md) · [documentation](tsbaes/docs/README.md) · [reference](tsbaes/docs/referenz.md) |
| [`tsbzip`](tsbzip/LIESMICH.md) | 27.0.0 | ZIP archives with passwords (`TsbZipArchive`) | `tsbaes` | [guide](tsbzip/README.md) · [documentation](tsbzip/docs/README.md) · [reference](tsbzip/docs/referenz.md) |

### Codes and sign-in

| Add | Version | What it does | Needs | Documentation |
|---|---|---|---|---|
| [`tsbqrcode`](tsbqrcode/LIESMICH.md) | 27.0.0 | QR code, Data Matrix, barcodes, GS1, UDI labels | – | [guide](tsbqrcode/README.md) · [documentation](tsbqrcode/docs/README.md) · [reference](tsbqrcode/docs/referenz.md) |
| [`tsbgoogleauth`](tsbgoogleauth/LIESMICH.md) | 27.0.0 | second factor, TOTP (`TsbAuthenticator`) | `tsbqrcode` | [guide](tsbgoogleauth/README.md) · [documentation](tsbgoogleauth/docs/README.md) · [reference](tsbgoogleauth/docs/referenz.md) |

### Charts, gauges, plots

| Add | Version | What it does | Needs | Documentation |
|---|---|---|---|---|
| [`tsbdesktopchart`](tsbdesktopchart/LIESMICH.md) | 27.0.0 | charts for desktop programs | – | [guide](tsbdesktopchart/README.md) |
| [`tsbwebchart`](tsbwebchart/LIESMICH.md) | 27.0.0 | charts for web programs | – | [guide](tsbwebchart/README.md) |
| [`tsbgauges_desktop`](tsbgauges_desktop/LIESMICH.md) | 27.0.1 | gauges for desktop programs | – | [guide](tsbgauges_desktop/README.md) |
| [`tsbgauges_web`](tsbgauges_web/LIESMICH.md) | 27.0.1 | gauges for web programs | – | [guide](tsbgauges_web/README.md) |
| [`tsbgauges_mobile`](tsbgauges_mobile/LIESMICH.md) | 27.0.1 | gauges for mobile apps | – | [guide](tsbgauges_mobile/README.md) |
| [`tsbplot_desktop`](tsbplot_desktop/LIESMICH.md) | 27.0.0 | plots of measured values for desktop programs | – | [guide](tsbplot_desktop/README.md) · [reference](tsbplot_desktop/docs/referenz.md) |
| [`tsbplot_web`](tsbplot_web/LIESMICH.md) | 27.0.0 | plots of measured values for web programs | – | [guide](tsbplot_web/README.md) · [reference](tsbplot_web/docs/referenz.md) |
| [`tsbplot_mobile`](tsbplot_mobile/LIESMICH.md) | 27.0.0 | plots of measured values for mobile apps | – | [guide](tsbplot_mobile/README.md) · [reference](tsbplot_mobile/docs/referenz.md) |

### Text, files, command line

| Add | Version | What it does | Needs | Documentation |
|---|---|---|---|---|
| [`tsbrichedit`](tsbrichedit/LIESMICH.md) | 27.0.0 | rich text editor for desktop programs: RTF, Markdown, printing, writes Word | – | [guide](tsbrichedit/README.md) · [reference](tsbrichedit/docs/referenz.md) |
| [`tsbcsv`](tsbcsv/LIESMICH.md) | 27.0.0 | read and write CSV files, import into databases (`TsbCsvReader`, `TsbCsvWriter`) | – | [guide](tsbcsv/README.md) · [reference](tsbcsv/docs/referenz.md) |
| [`tsbcli`](tsbcli/LIESMICH.md) | 27.0.0 | command line programs: options, help, colors, tables, progress (`TsbCli`) | – | [guide](tsbcli/README.md) · [reference](tsbcli/docs/referenz.md) |

### Network, invoices, sound, hardware

| Add | Version | What it does | Needs | Documentation |
|---|---|---|---|---|
| [`tsbmqtt`](tsbmqtt/LIESMICH.md) | 27.0.0 | MQTT 3.1.1 client (`TsbMqttClient`) | – | [guide](tsbmqtt/README.md) · [documentation](tsbmqtt/docs/README.md) · [reference](tsbmqtt/docs/referenz.md) |
| [`tsbzugferd`](tsbzugferd/LIESMICH.md) | 27.0.0 | electronic invoices ZUGFeRD/Factur-X, merging PDF files | – | [guide](tsbzugferd/README.md) · [documentation](tsbzugferd/docs/README.md) · [reference](tsbzugferd/docs/referenz.md) |
| [`tsbsepa`](tsbsepa/LIESMICH.md) | 27.0.0 | SEPA credit transfers, direct debits, bank statements, IBAN, GiroCode | – | [guide](tsbsepa/README.md) · [reference](tsbsepa/docs/referenz.md) |
| [`tsbmultimedia`](tsbmultimedia/LIESMICH.md) | 27.0.0 | sound: play, record, devices, WAV | – | [guide](tsbmultimedia/README.md) · [reference](tsbmultimedia/docs/referenz.md) |
| [`tsbbananapi`](tsbbananapi/LIESMICH.md) | 27.0.0 | GPIO and pin multiplexer of the Banana Pi R40; not yet tested on the board | – | [documentation](tsbbananapi/docs/DOKUMENTATION.md) |
