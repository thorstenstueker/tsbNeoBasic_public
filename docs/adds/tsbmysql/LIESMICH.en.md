# tsbmysql – MySQL/MariaDB for tsbNeoBasic (prelude extension)

Version 27.0.1 (since 2027-01-01, previously 27.0.0) · Requirement: tsbNeoBasic 27.0.0 or newer; MySQL 8.0+ or MariaDB 10.6+ ·
Project types: console, desktop, web, library

Classes `MySQLCommunityServer` and `MySQLPreparedStatement`, which tsbNeoBasic no longer has built in
since 27.0.0: existing code compiles unchanged. Protocol 4.1 over `SSLSocket` with TLS,
without libmysqlclient.

## Adding it to a project

Copy the folder `tsbmysql/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic automatically compiles every `.tsbnb` file below the project folder. All eight files in
`Connector/` must always be in the project.

## Dependencies

- **Requires:** nothing.
- Compatible with tsbsqlite, tsbmssql and tsbpostgres in the same project.

## Documentation

| File | Content |
|---|---|
| `README.en.md` | **Instructions:** connecting, queries, transactions, values, security, limits |
| `Connector/README.en.md` | technical description of the connector |
| `ROADMAP.md` | status, decisions, limits, findings with risk assessment |

Note for AI assistants: before writing code with `MySQLCommunityServer`, read `README.en.md`, especially
"Security" (the default is unencrypted, set `SSLMode`) and "Values" (`MYSQL_TYPE_…` instead of
`SQLITE_…`).

Not included: test program, test scripts, project files (see the source repository `tsbmysql`).
