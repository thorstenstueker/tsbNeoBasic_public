# Einbinden

## Dateien

Die neun `.tsbnb`-Dateien aus `Connector/` in das Programm-Projekt kopieren, z. B. in einen
Ordner `MSSQL/` neben den eigenen Dateien. Nicht kopieren: `Connector/Test/`,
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

Mehr ist nicht zu tun: keine Bibliothek, kein ODBC-Treiber, nichts neben dem fertigen Programm.
Der Connector übersetzt in Konsolen-, Desktop- und Web-Projekten (geprüft: übersetzt und
ausgeführt unter Linux x64 und Windows x64 unter Wine; andere Ziele nicht geprüft).

## Erste Verbindung

```basic
Dim db As New MSSQLServerDatabase
db.Host = "sql.example.com"
db.DatabaseName = "firma"
db.UserName = "app"
db.Password = passwort            ' nicht als Text im Programm ablegen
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

`Host` kann auch `server\INSTANZ` sein (dann mit `Port` der Instanz, der SQL Server Browser wird
nicht gefragt) oder `server,port`. `"."`, `"(local)"` und `""` bedeuten `localhost`.

## Umstellen von der eingebauten Klasse (tsbNeoBasic bis 0.43.0)

Der Code bleibt. Zu prüfen ist nur `SSLMode`:

| früher | jetzt |
|---|---|
| 0–2: nur die Anmeldung verschlüsselt | 0 und 2: ohne TLS; 1 (Standard): TLS, wenn der Server TDS 8.0 kann |
| 3: alles verschlüsselt, Zertifikat ungeprüft | 3: TLS über TDS 8.0, Zertifikat nur mit `SSLAuthority` geprüft |
| 4–5: Zertifikat geprüft | 4–5: ebenso, mit Hostname |

Bei Servern ohne TDS 8.0 (bis 2019, 2022 unter Linux) gibt es also keine verschlüsselte
Anmeldung mehr, siehe [sicherheit.md](sicherheit.md). Ansonsten liefert der Connector dieselben
Werte wie die eingebaute Klasse (geprüft mit deren altem Test, Teil A in [test.md](test.md)).
