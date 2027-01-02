# Adding it to a project

## Files

Copy the nine `.tsbnb` files from `Connector/` into the program project, e.g. into a
folder `MSSQL/` next to your own files. Do not copy: `Connector/Test/`,
`Connector/build/`, `Connector/ConnectorTest.tsbnbproj`.

```
MeinProgramm/
  MeinProgramm.tsbnbproj
  App.tsbnb
  MSSQL/
    MSSQLServerDatabase.tsbnb
    MSSQLServerPreparedStatement.tsbnb
    TsbMsRowSet.tsbnb
    TsbMsConnection.tsbnb
    TsbMsParams.tsbnb
    TsbMsSupport.tsbnb
    TsbMsColumn.tsbnb
    TsbMsResult.tsbnb
    TsbMsSocket.tsbnb
```

Nothing else is needed: no library, no ODBC driver, nothing next to the finished program.
The connector compiles in console, desktop and web projects (tested: compiled and
run on Linux x64 and Windows x64 under Wine; other targets not tested).

## First connection

```basic
Dim db As New MSSQLServerDatabase
db.Host = "sql.example.com"
db.DatabaseName = "firma"
db.UserName = "app"
db.Password = passwort            ' do not store as text in the program
db.SSLMode = MSSQLServerDatabase.SSLVerifyFull
If Not db.Connect Then
  Print "keine Verbindung: " + db.ErrorMessage + " (" + Str(db.ErrorCode) + ")"
  Return
End If
Print "SQL Server " + db.ServerVersion + ", verschlüsselt: " + Str(db.IsEncrypted)

Try
  db.ExecuteSQL("INSERT INTO kunde (name, ort) VALUES (?, ?)", "Müller", "Barntrup")
  Print "neue ID: " + Str(db.LastInsertedID)
  For Each row As DatabaseRow In db.SelectSQL("SELECT id, name FROM kunde WHERE ort = ?", "Barntrup")
    Print Str(row.Column("id").IntegerValue) + " " + row.Column("name").StringValue
  Next
Catch e As DatabaseException
  Print "Fehler " + Str(e.ErrorNumber) + ": " + e.Message
End Try
db.Close
```

`Host` can also be `server\INSTANZ` (then with the instance's `Port`; SQL Server Browser is
not queried) or `server,port`. `"."`, `"(local)"` and `""` mean `localhost`.

## Switching from the built-in class (tsbNeoBasic up to 0.43.0)

The code stays. Only `SSLMode` needs checking:

| before | now |
|---|---|
| 0–2: only the login encrypted | 0 and 2: without TLS; 1 (default): TLS if the server supports TDS 8.0 |
| 3: everything encrypted, certificate not verified | 3: TLS via TDS 8.0, certificate verified only with `SSLAuthority` |
| 4–5: certificate verified | 4–5: likewise, with host name |

So for servers without TDS 8.0 (up to 2019, 2022 on Linux) there is no encrypted
login any more, see [sicherheit.en.md](sicherheit.en.md). Otherwise the connector delivers the same
values as the built-in class (tested with its old test, part A in [test.en.md](test.en.md)).
