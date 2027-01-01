# MSSQLServerDatabase – Microsoft SQL Server in tsbNeoBasic-Programmen

Kurzanleitung. Die ausführliche Dokumentation steht in [`../docs/`](../docs/README.md).

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0). Voraussetzung: tsbNeoBasic 27.0.0 oder neuer. SQL Server 2012 oder neuer (TDS 7.4;
geprüft mit 2022 und 2025, ältere Versionen ungeprüft);
verschlüsselt (TLS) nur mit TDS 8.0: SQL Server 2025, SQL Server 2022 unter Windows, Azure SQL.

Der Connector ist reiner tsbNeoBasic-Quelltext. Er spricht das TDS-Protokoll direkt über
`SSLSocket`, ohne ODBC, ohne FreeTDS und ohne Bibliothek neben dem Programm. tsbNeoBasic hat ab
27.0.0 keinen eigenen SQL-Server-Treiber: Code für `MSSQLServerDatabase` kompiliert mit diesen
Dateien unverändert.

## Einbinden

Diese Dateien aus diesem Ordner in das Programm-Projekt kopieren (ohne `Test/`, `build/` und
`ConnectorTest.tsbnbproj`):

| Datei | Inhalt |
|---|---|
| `MSSQLServerDatabase.tsbnb` | die Datenbank-Klasse (`Inherits Database`) |
| `MSSQLServerPreparedStatement.tsbnb` | vorbereitete Anweisung (`Inherits SQLitePreparedStatement`) |
| `TsbMsRowSet.tsbnb` | Ergebnis einer Abfrage (`Inherits RecordSet`) |
| `TsbMsConnection.tsbnb` | das Protokoll: Verbindung, TLS, Anmeldung, Anweisungen, Werte lesen |
| `TsbMsParams.tsbnb` | Parameter für `sp_executesql` |
| `TsbMsSupport.tsbnb` | Bytes, Umwandlung der Werte, Platzhalter, Namen |
| `TsbMsColumn.tsbnb`, `TsbMsResult.tsbnb`, `TsbMsSocket.tsbnb` | Hilfsklassen |

Der Connector läuft in Konsolen-, Desktop- und Web-Projekten. Er wird fest in das Programm
übersetzt; neben dem Programm liegt keine weitere Datei.

## Benutzen

```basic
Dim db As New MSSQLServerDatabase
db.Host = "server"            ' "" = localhost; auch "server\INSTANZ" (mit Port) oder "server,1433"
db.Port = 1433                ' 0 = 1433
db.DatabaseName = "firma"     ' "" = Standard-Datenbank des Logins
db.UserName = "app"
db.Password = passwort
db.SSLMode = MSSQLServerDatabase.SSLRequire
If Not db.Connect Then
  MsgBox db.ErrorMessage
  Return
End If
db.ExecuteSQL("INSERT INTO kunde (name, ort) VALUES (?, ?)", name, ort)
Print "neue ID: " + Str(db.LastInsertedID)
Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE ort = ?", "Barntrup")
While Not rs.AfterLastRow
  System.DebugLog rs.Column("name").StringValue
  rs.MoveToNextRow
Wend
db.Close
```

Vorhanden: `Host`, `Port`, `DatabaseName`, `UserName`, `Password`, `AppName`, `Timeout`, `SSLMode`,
`SSLAuthority`, `Connect`, `Close`, `SelectSQL`/`ExecuteSQL` mit `?`, `SQLSelect`/`SQLExecute` mit
`Error`/`ErrorCode`/`ErrorMessage`, `Prepare` mit `Bind`/`BindType`, `AddRow`/`InsertRecord`,
`LastInsertedID`, Transaktionen, `TableSchema`/`FieldSchema`, `RowSet`/`RecordSet` mit Cursor,
`For Each`, `Column`/`Field`/`IdxField`, `EditRow`/`SaveRow`/`RemoveRow` (auch
`Edit`/`Update`/`DeleteRecord`). `MSSQLServerDatabase` erbt von `Database`: Code mit
`Dim db As Database` läuft unverändert.

**Zusätzlich:** `ErrorCode` ist die Fehlernummer des Servers (z. B. 208 „Invalid object name“,
2627 doppelter Schlüssel), dazu `ErrorState`, `ErrorSeverity`, `ErrorProcedure`, `ErrorLine`;
`RowsAffected`, `InTransaction`, `IsEncrypted`, `ServerVersion`, `LastServerMessage` (`PRINT`),
`TsbMsRowSet.ColumnTypeName`.

**Platzhalter:** `?` außerhalb von Texten, `[Namen]` und Kommentaren wird zu `@P1`, `@P2` …; SQL,
das schon `@P1` … benutzt, bleibt, wie es ist. Mit Werten laufen Anweisungen über `sp_executesql`
(der Server speichert den Plan), ohne Werte als Batch (mehrere Anweisungen erlaubt, `GO` nicht).

**Werte:** Ganzzahlen → Integer, `REAL`/`FLOAT` → Double, `BIT` → Boolean, Binärtypen → die Bytes,
`DECIMAL`/`NUMERIC`/`MONEY` → Text mit allen Stellen, `UNIQUEIDENTIFIER` in Großbuchstaben,
Datum/Zeit als `JJJJ-MM-TT HH:MM:SS[.Bruchteil]`, `DATETIMEOFFSET` mit Versatz (`… +01:00`),
`VARCHAR` aus der Codepage der Sortierung, `NVARCHAR`/`XML` als UTF-8-Text. Details in
[`docs/werte.md`](../docs/werte.md).

## Verschlüsselung – bitte lesen

| `SSLMode` | Verhalten |
|---|---|
| `SSLDisable` (0), `SSLAllow` (2) | ohne TLS |
| `SSLPrefer` (1, **Standard**) | TLS, wenn der Server TDS 8.0 kann (Zertifikat ungeprüft), sonst ohne |
| `SSLRequire` (3) | TLS oder keine Verbindung; Zertifikat nur mit `SSLAuthority` geprüft |
| `SSLVerifyCA` (4), `SSLVerifyFull` (5) | TLS, Zertifikat und Hostname geprüft (`SSLAuthority` oder die Wurzelzertifikate des Systems) |

TLS geht nur über **TDS 8.0** („strict“): SQL Server 2025, SQL Server 2022 unter Windows, Azure
SQL. Der Server braucht dafür ein Zertifikat, das **nicht selbst signiert** ist. SQL Server bis
2019 und SQL Server 2022 unter Linux/Docker können nur **unverschlüsselt** angesprochen werden:
Das Passwort geht dann nur verschleiert über das Netz. Das ist nur in einem vertrauenswürdigen
Netz vertretbar. Verlangt der Server Verschlüsselung (Force Encryption), kommt eine klare
Fehlermeldung. Hintergrund und Einrichtung: [`docs/sicherheit.md`](../docs/sicherheit.md).

## Was anders ist als bei der früheren eingebauten Klasse

- `SSLMode` 0–2 haben früher nur die Anmeldung verschlüsselt (TLS im TDS-Paket). Das kann
  `SSLSocket` nicht; hier bedeutet 0 und 2 „ohne TLS“, Standard ist 1 (TLS, wenn möglich).
- Nicht vorhanden: Windows-Anmeldung/Kerberos/Entra ID, SQL Server Browser (eine Instanz braucht
  den Port), MARS, Abbrechen einer laufenden Abfrage, Zeitlimit für Abfragen (`Timeout` gilt für
  Verbindung und Anmeldung, 0 = 30 s), Ausgabeparameter, Bulk Copy.
- Das ganze Ergebnis wird beim `SelectSQL` gelesen und liegt im Speicher. Bei mehreren
  Ergebnismengen gilt die erste mit Spalten.
- Eine Verbindung gehört zu einem Thread. Während eine Anweisung läuft, wartet der aufrufende
  Thread.

## Test

`tests/run-tests.sh` startet zwei SQL Server in Containern (2022 ohne TLS, 2025 mit Zertifikat
einer dafür erzeugten Test-CA, nur auf 127.0.0.1), baut `ConnectorTest.tsbnbproj`, führt den Test
aus und entfernt die Container. Teil A vergleicht Zeile für Zeile mit der Ausgabe der früheren
eingebauten Klasse, Teil B prüft einzeln mit erwarteten Werten (158 Prüfungen).

```sh
tests/run-tests.sh        # -v zeigt jede Prüfung;  WINE=1 für den Windows-Build
```
