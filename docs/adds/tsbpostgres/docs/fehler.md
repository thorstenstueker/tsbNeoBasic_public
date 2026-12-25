# Fehlerbehandlung

## Zwei Arten, wie bei `Database`

**Mit Ausnahmen** – `DatabaseException` mit `Message` = Meldung und `ErrorNumber` = 1:
`SelectSQL`, `ExecuteSQL`, `AddRow`, `BeginTransaction`, `CommitTransaction`,
`RollbackTransaction`, `Listen`, `StopListening`, `Notify`, `CreateLargeObject`,
`OpenLargeObject`, `DeleteLargeObject`, alle Methoden von `TsbPgLargeObject`, `EditRow`,
`SaveRow`, `RemoveRow` und bei vorbereiteten Anweisungen `SelectSQL`/`ExecuteSQL`.

**Klassisch** – nichts wird ausgelöst, das Ergebnis steht in `Error`, `ErrorCode`, `ErrorMessage`:
`Connect` (gibt False zurück), `SQLSelect` (gibt Nil zurück), `SQLExecute`, `InsertRecord`,
`Commit`, `Rollback`, `Edit`, `Update`, `DeleteRecord`, `TableSchema` und `FieldSchema` (geben Nil
zurück), `CheckForNotifications`, bei vorbereiteten Anweisungen `SQLSelect`/`SQLExecute`.

Auch die Methoden mit Ausnahmen setzen `Error`, `ErrorCode`, `ErrorMessage`, `SQLState`,
`ErrorDetail` und `ErrorHint`. Jede erfolgreiche Anweisung löscht sie.

`ErrorCode` und `ErrorNumber` sind **immer 1** (wie bei der eingebauten Klasse). Die Art des
Fehlers steht in `SQLState`.

```basic
Try
  db.ExecuteSQL("INSERT INTO kunde (id, name) VALUES ($1, $2)", id, name)
Catch e As DatabaseException
  Select Case db.SQLState
  Case "23505"
    MsgBox "Diese Nummer gibt es schon. " + db.ErrorDetail
  Case "23502"
    MsgBox "Pflichtfeld fehlt: " + e.Message
  Case Else
    MsgBox "Datenbankfehler " + db.SQLState + ": " + e.Message
  End Select
End Try
```

## SQLSTATE

Der Code hat fünf Zeichen; die ersten zwei geben die Klasse an. Häufige Codes:

| Code | Bedeutung |
|---|---|
| `08001` | (Connector) TLS verlangt, aber vom Server nicht angeboten, oder Client-Zertifikat gesetzt |
| `08003` | (Connector) nicht verbunden |
| `08006` | (Connector) Verbindung verloren, Server antwortet nicht, Protokollfehler, Anmeldung nicht möglich |
| `0A000` | Funktion nicht unterstützt |
| `22001` | Text zu lang für `varchar(n)` |
| `22003` | Zahl außerhalb des Bereichs |
| `22007`, `22008` | ungültiges Datum / Datum außerhalb des Bereichs |
| `22012` | Division durch null |
| `22P02` | ungültiger Text für den Typ (z. B. `'abc'` für `int`) |
| `23502` | NOT NULL verletzt |
| `23503` | Fremdschlüssel verletzt |
| `23505` | UNIQUE / PRIMARY KEY verletzt |
| `23514` | CHECK verletzt |
| `25P02` | Transaktion gescheitert, Befehle bis zum Ende ignoriert |
| `28000` | Anmeldung nicht erlaubt (`pg_hba.conf`) |
| `28P01` | falsches Passwort |
| `3D000` | Datenbank unbekannt |
| `40001` | Serialisierungsfehler (bei `SERIALIZABLE`: Transaktion wiederholen) |
| `40P01` | Deadlock erkannt (Transaktion wiederholen) |
| `42501` | keine Berechtigung |
| `42601` | Syntaxfehler |
| `42703` | Spalte unbekannt |
| `42704` | Objekt unbekannt (z. B. Large Object) |
| `42P01` | Tabelle unbekannt |
| `53300` | zu viele Verbindungen |
| `57014` | Anweisung abgebrochen (`statement_timeout`) |
| `57P01` | Server wird heruntergefahren / Sitzung beendet |

Vollständige Liste: Anhang „PostgreSQL Error Codes“ der PostgreSQL-Dokumentation.

Bei einem Syntaxfehler gibt `db.Connection.ErrPosition` die Stelle im SQL an (Zeichen ab 1).

## Fehler in einer Transaktion

Nach einem Fehler in einer Transaktion lehnt PostgreSQL jede weitere Anweisung ab („current
transaction is aborted …“, `25P02`), bis zum `ROLLBACK`. `db.TransactionStatus` ist dann `E`.

```basic
db.BeginTransaction
Try
  db.ExecuteSQL("UPDATE konto SET stand = stand - $1 WHERE id = $2", betrag, von)
  db.ExecuteSQL("UPDATE konto SET stand = stand + $1 WHERE id = $2", betrag, nach)
  db.CommitTransaction
Catch e As DatabaseException
  If db.IsConnected Then db.RollbackTransaction
  Raise e
End Try
```

`COMMIT` in einer gescheiterten Transaktion ist für PostgreSQL ein `ROLLBACK` ohne Fehler. Der
Code oben vermeidet das, weil der Fehler vorher eine Ausnahme auslöst.

## Verbindungsverlust

Bricht die Verbindung ab (Server neu gestartet, Netz weg, Sitzung vom Administrator beendet), dann:

1. löst die nächste Anweisung eine `DatabaseException` aus (z. B. „the server closed the
   connection“ oder die Meldung des Servers „terminating connection due to administrator command“),
2. ist `db.IsConnected` danach False,
3. lösen alle weiteren Anweisungen „the database is not connected“ (`08003`) aus,
4. stellt `db.Connect` die Verbindung neu her. Eine offene Transaktion ist verloren; vorbereitete
   Anweisungen werden beim nächsten Ausführen von selbst neu vorbereitet.

`CheckForNotifications` bemerkt den Verlust ohne Ausnahme: danach `db.Error` True und
`db.IsConnected` False.

```basic
Function SicherAbfragen(db As PostgreSQLDatabase, sql As String) As RowSet
  For versuch As Integer = 1 To 2
    Try
      If Not db.IsConnected And Not db.Connect Then Raise New DatabaseException(db.ErrorMessage, 1)
      Return db.SelectSQL(sql)
    Catch e As DatabaseException
      If db.IsConnected Or versuch = 2 Then Raise e
    End Try
  Next
End Function
```

Nur **lesende** Anweisungen so wiederholen: Bei einer ändernden Anweisung ist nach einem Abbruch
unbekannt, ob der Server sie noch ausgeführt hat.

## Zeitlimits

- `Timeout` gilt für Verbindungsaufbau und Anmeldung (Standard 30 s).
- Für Abfragen gibt es im Connector kein Zeitlimit. Auf dem Server setzen:
  `db.ExecuteSQL("SET statement_timeout = '30s'")`. Dann bricht der Server zu lange Anweisungen mit
  `57014` ab und die Verbindung bleibt nutzbar.
- Antwortet der Server gar nicht mehr (Netz hängt ohne Abbruch), wartet eine Anweisung, bis das
  Betriebssystem die TCP-Verbindung aufgibt.

## Meldungen des Connectors

| Meldung | Ursache |
|---|---|
| `the server does not offer TLS (SSLMode …)` | `SSLMode` Require/VerifyCA/VerifyFull, der Server hat `ssl = off` |
| `TLS handshake with … failed: … certificate verify failed (…)` | Zertifikat nicht vertrauenswürdig oder Hostname nicht im Zertifikat: `SSLAuthority` setzen, `Host` wie im Zertifikat |
| `client certificates (SSLCertificate, SSLKey) are not supported …` | `SSLCertificate`/`SSLKey` gesetzt |
| `could not connect to server host:port: …` | Server nicht erreichbar, Port zu, Name unbekannt |
| `timeout: could not connect …` / `timeout: the server does not answer` | `Timeout` abgelaufen |
| `the server requires a password, but none was given` | `Password` leer |
| `the server requires the login …; this connector supports SCRAM-SHA-256 without channel binding …` | Server verlangt z. B. nur `SCRAM-SHA-256-PLUS` |
| `the server requires a Kerberos/GSSAPI/SSPI login …` | `gss`/`sspi` in `pg_hba.conf` |
| `the SCRAM signature of the server is wrong …` / `… without proving that it knows the password` | Gegenstelle ist nicht der echte Server (oder kennt das Passwort nicht) |
| `the database is not connected` | kein `Connect` oder Verbindung verloren |
| `the server closed the connection` / `the connection to the server was lost: …` | Verbindung abgebrochen |
| `COPY FROM STDIN is not supported by this connector` | `COPY … FROM STDIN` |
| `the row can only be changed for a query on one table` | `SaveRow`/`RemoveRow` bei einer Abfrage mit Join, Unterabfrage o. Ä. |
| `the row was not found in the table (changed or deleted since it was read)` | `SaveRow`/`RemoveRow`: Zeile inzwischen geändert |
| `call EditRow first` / `there is no current row` | Reihenfolge bei `SaveRow`/`EditRow` |
| `protocol error: …` | Gegenstelle spricht kein gültiges PostgreSQL-Protokoll; die Verbindung wird geschlossen |
| `too many parameters (at most 65535)` | mehr als 65535 Werte |
