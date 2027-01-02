# NeoBasic Adds

Adds extend tsbNeoBasic by features that are not part of the framework. An Add is a folder with
tsbNeoBasic source code that is copied into a project; it is compiled into the program, nothing
has to be installed next to it. The documentation of every Add is in **English** and **German**.

State: collection 2027.01.02. This documentation is taken over from the package `addInstall.zip`;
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
| `tsbagenda` | also needs one of the database Adds |
| `tsbagenda_desktop`, `tsbagenda_web` | also need `tsbagenda`; only one of them in a project |
| `tsbcli` | only for console projects |
| `tsbimagecheck` | outside web projects delete its folder `Web/` |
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
| [`tsbsqlite`](tsbsqlite/LIESMICH.en.md) | 27.0.0 | SQLite engine (`SQLiteDatabase`), also encrypted | – | [documentation](tsbsqlite/docs/README.en.md) · [Dokumentation](tsbsqlite/docs/README.md) |
| [`tsbpostgres`](tsbpostgres/LIESMICH.en.md) | 27.0.0 | PostgreSQL 15 or newer (`PostgreSQLDatabase`) | – | [guide](tsbpostgres/README.en.md) · [documentation](tsbpostgres/docs/README.en.md) · [reference](tsbpostgres/docs/referenz.en.md) · [Anleitung](tsbpostgres/README.md) · [Dokumentation](tsbpostgres/docs/README.md) · [Referenz](tsbpostgres/docs/referenz.md) |
| [`tsbmysql`](tsbmysql/LIESMICH.en.md) | 27.0.1 | MySQL 8.0+ and MariaDB 10.6+ (`MySQLCommunityServer`) | – | [guide](tsbmysql/README.en.md) · [Anleitung](tsbmysql/README.md) |
| [`tsbmssql`](tsbmssql/LIESMICH.en.md) | 27.0.0 | Microsoft SQL Server 2012 or newer (`MSSQLServerDatabase`) | – | [guide](tsbmssql/README.en.md) · [documentation](tsbmssql/docs/README.en.md) · [reference](tsbmssql/docs/referenz.en.md) · [Anleitung](tsbmssql/README.md) · [Dokumentation](tsbmssql/docs/README.md) · [Referenz](tsbmssql/docs/referenz.md) |
| [`tsbmigrate`](tsbmigrate/LIESMICH.en.md) | 27.0.0 | brings the tables of a database up to date, step by step (`TsbMigrate`) | a database Add | [guide](tsbmigrate/README.en.md) · [reference](tsbmigrate/docs/referenz.en.md) · [Anleitung](tsbmigrate/README.md) · [Referenz](tsbmigrate/docs/referenz.md) |

### Cryptography and archives

| Add | Version | What it does | Needs | Documentation |
|---|---|---|---|---|
| [`tsbaes`](tsbaes/LIESMICH.en.md) | 27.0.0 | AES-128/192/256 (`TsbAes`) | – | [guide](tsbaes/README.en.md) · [documentation](tsbaes/docs/README.en.md) · [reference](tsbaes/docs/referenz.en.md) · [Anleitung](tsbaes/README.md) · [Dokumentation](tsbaes/docs/README.md) · [Referenz](tsbaes/docs/referenz.md) |
| [`tsbzip`](tsbzip/LIESMICH.en.md) | 27.0.0 | ZIP archives with passwords (`TsbZipArchive`) | `tsbaes` | [guide](tsbzip/README.en.md) · [documentation](tsbzip/docs/README.en.md) · [reference](tsbzip/docs/referenz.en.md) · [Anleitung](tsbzip/README.md) · [Dokumentation](tsbzip/docs/README.md) · [Referenz](tsbzip/docs/referenz.md) |

### Codes and sign-in

| Add | Version | What it does | Needs | Documentation |
|---|---|---|---|---|
| [`tsbqrcode`](tsbqrcode/LIESMICH.en.md) | 27.0.0 | QR code, Data Matrix, barcodes, GS1, UDI labels | – | [guide](tsbqrcode/README.en.md) · [documentation](tsbqrcode/docs/README.en.md) · [reference](tsbqrcode/docs/referenz.en.md) · [Anleitung](tsbqrcode/README.md) · [Dokumentation](tsbqrcode/docs/README.md) · [Referenz](tsbqrcode/docs/referenz.md) |
| [`tsbgoogleauth`](tsbgoogleauth/LIESMICH.en.md) | 27.0.0 | second factor, TOTP (`TsbAuthenticator`) | `tsbqrcode` | [guide](tsbgoogleauth/README.en.md) · [documentation](tsbgoogleauth/docs/README.en.md) · [reference](tsbgoogleauth/docs/referenz.en.md) · [Anleitung](tsbgoogleauth/README.md) · [Dokumentation](tsbgoogleauth/docs/README.md) · [Referenz](tsbgoogleauth/docs/referenz.md) |

### Charts, gauges, plots

| Add | Version | What it does | Needs | Documentation |
|---|---|---|---|---|
| [`tsbdesktopchart`](tsbdesktopchart/LIESMICH.en.md) | 27.0.0 | charts for desktop programs | – | [guide](tsbdesktopchart/README.en.md) · [Anleitung](tsbdesktopchart/README.md) |
| [`tsbwebchart`](tsbwebchart/LIESMICH.en.md) | 27.0.0 | charts for web programs | – | [guide](tsbwebchart/README.en.md) · [Anleitung](tsbwebchart/README.md) |
| [`tsbgauges_desktop`](tsbgauges_desktop/LIESMICH.en.md) | 27.0.1 | gauges for desktop programs | – | [guide](tsbgauges_desktop/README.en.md) · [Anleitung](tsbgauges_desktop/README.md) |
| [`tsbgauges_web`](tsbgauges_web/LIESMICH.en.md) | 27.0.1 | gauges for web programs | – | [guide](tsbgauges_web/README.en.md) · [Anleitung](tsbgauges_web/README.md) |
| [`tsbgauges_mobile`](tsbgauges_mobile/LIESMICH.en.md) | 27.0.1 | gauges for mobile apps | – | [guide](tsbgauges_mobile/README.en.md) · [Anleitung](tsbgauges_mobile/README.md) |
| [`tsbplot_desktop`](tsbplot_desktop/LIESMICH.en.md) | 27.0.0 | plots of measured values for desktop programs | – | [guide](tsbplot_desktop/README.en.md) · [reference](tsbplot_desktop/docs/referenz.en.md) · [Anleitung](tsbplot_desktop/README.md) · [Referenz](tsbplot_desktop/docs/referenz.md) |
| [`tsbplot_web`](tsbplot_web/LIESMICH.en.md) | 27.0.0 | plots of measured values for web programs | – | [guide](tsbplot_web/README.en.md) · [reference](tsbplot_web/docs/referenz.en.md) · [Anleitung](tsbplot_web/README.md) · [Referenz](tsbplot_web/docs/referenz.md) |
| [`tsbplot_mobile`](tsbplot_mobile/LIESMICH.en.md) | 27.0.0 | plots of measured values for mobile apps | – | [guide](tsbplot_mobile/README.en.md) · [reference](tsbplot_mobile/docs/referenz.en.md) · [Anleitung](tsbplot_mobile/README.md) · [Referenz](tsbplot_mobile/docs/referenz.md) |

### Text, files, command line

| Add | Version | What it does | Needs | Documentation |
|---|---|---|---|---|
| [`tsbrichedit`](tsbrichedit/LIESMICH.en.md) | 27.0.0 | rich text editor for desktop programs: RTF, Markdown, printing, writes Word | – | [guide](tsbrichedit/README.en.md) · [reference](tsbrichedit/docs/referenz.en.md) · [Anleitung](tsbrichedit/README.md) · [Referenz](tsbrichedit/docs/referenz.md) |
| [`tsbimagecheck`](tsbimagecheck/LIESMICH.en.md) | 27.0.0 | checks uploaded pictures before they are opened (`TsbImageUploader`, `TsbImageCheck`) | – | [guide](tsbimagecheck/README.en.md) · [reference](tsbimagecheck/docs/referenz.en.md) · [Anleitung](tsbimagecheck/README.md) · [Referenz](tsbimagecheck/docs/referenz.md) |
| [`tsbcsv`](tsbcsv/LIESMICH.en.md) | 27.0.0 | read and write CSV files, import into databases (`TsbCsvReader`, `TsbCsvWriter`) | – | [guide](tsbcsv/README.en.md) · [reference](tsbcsv/docs/referenz.en.md) · [Anleitung](tsbcsv/README.md) · [Referenz](tsbcsv/docs/referenz.md) |
| [`tsbcli`](tsbcli/LIESMICH.en.md) | 27.0.0 | command line programs: options, help, colors, tables, progress (`TsbCli`) | – | [guide](tsbcli/README.en.md) · [reference](tsbcli/docs/referenz.en.md) · [Anleitung](tsbcli/README.md) · [Referenz](tsbcli/docs/referenz.md) |

### Medical practice and clinic

| Add | Version | What it does | Needs | Documentation |
|---|---|---|---|---|
| [`tsbagenda`](tsbagenda/LIESMICH.en.md) | 27.0.0 | agenda: appointments, waiting room, patients, beds, shifts (`TsbAgendaStore`), without user interface | a database Add | [guide](tsbagenda/README.en.md) · [reference](tsbagenda/docs/referenz.en.md) · [Anleitung](tsbagenda/README.md) · [Referenz](tsbagenda/docs/referenz.md) |
| [`tsbagenda_desktop`](tsbagenda_desktop/LIESMICH.en.md) | 27.0.0 | user interface of the agenda for desktop programs, German and English (`TsbAgendaPanel`) | `tsbagenda` | – |
| [`tsbagenda_web`](tsbagenda_web/LIESMICH.en.md) | 27.0.0 | user interface of the agenda for web programs, German and English (`TsbWebAgendaPanel`, `TsbWebBookingPanel`) | `tsbagenda` | – |

### Network, invoices, sound, hardware

| Add | Version | What it does | Needs | Documentation |
|---|---|---|---|---|
| [`tsbmqtt`](tsbmqtt/LIESMICH.en.md) | 27.0.0 | MQTT 3.1.1 client (`TsbMqttClient`) | – | [guide](tsbmqtt/README.en.md) · [documentation](tsbmqtt/docs/README.en.md) · [reference](tsbmqtt/docs/referenz.en.md) · [Anleitung](tsbmqtt/README.md) · [Dokumentation](tsbmqtt/docs/README.md) · [Referenz](tsbmqtt/docs/referenz.md) |
| [`tsbzugferd`](tsbzugferd/LIESMICH.en.md) | 27.0.0 | electronic invoices ZUGFeRD/Factur-X, merging PDF files | – | [guide](tsbzugferd/README.en.md) · [documentation](tsbzugferd/docs/README.en.md) · [reference](tsbzugferd/docs/referenz.en.md) · [Anleitung](tsbzugferd/README.md) · [Dokumentation](tsbzugferd/docs/README.md) · [Referenz](tsbzugferd/docs/referenz.md) |
| [`tsbsepa`](tsbsepa/LIESMICH.en.md) | 27.0.0 | SEPA credit transfers, direct debits, bank statements, IBAN, GiroCode | – | [guide](tsbsepa/README.en.md) · [reference](tsbsepa/docs/referenz.en.md) · [Anleitung](tsbsepa/README.md) · [Referenz](tsbsepa/docs/referenz.md) |
| [`tsbmultimedia`](tsbmultimedia/LIESMICH.en.md) | 27.0.0 | sound: play, record, devices, WAV | – | [guide](tsbmultimedia/README.en.md) · [reference](tsbmultimedia/docs/referenz.en.md) · [Anleitung](tsbmultimedia/README.md) · [Referenz](tsbmultimedia/docs/referenz.md) |
| [`tsbbananapi`](tsbbananapi/LIESMICH.en.md) | 27.0.0 | GPIO and pin multiplexer of the Banana Pi R40; not yet tested on the board | – | [documentation](tsbbananapi/docs/DOKUMENTATION.en.md) · [Dokumentation](tsbbananapi/docs/DOKUMENTATION.md) |
