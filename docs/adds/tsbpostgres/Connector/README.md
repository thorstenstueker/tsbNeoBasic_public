# PostgreSQLDatabase – PostgreSQL in tsbNeoBasic-Programmen

Kurzanleitung. Die ausführliche Dokumentation steht in [`../docs/`](../docs/README.md).

Version 27.0.0 (seit 2026-12-30, vorher 1.1.1). Voraussetzung: tsbNeoBasic 27.0.0 oder neuer, PostgreSQL 15 oder neuer, Datenbank
in der Kodierung `UTF8`.

Der Connector ist reiner tsbNeoBasic-Quelltext. Er spricht das PostgreSQL-Protokoll 3.0 direkt über
`SSLSocket` (TLS über `SSLRequest`), ohne libpq und ohne Bibliothek neben dem Programm. tsbNeoBasic
hat ab 27.0.0 keinen eigenen PostgreSQL-Treiber: Code für `PostgreSQLDatabase` kompiliert mit diesen
Dateien unverändert (bis 1.0.x hieß die Klasse `TsbPostgreSQLDatabase`).

## Einbinden

Diese Dateien aus diesem Ordner in das Programm-Projekt kopieren (ohne `Test/`, `build/` und
`ConnectorTest.tsbnbproj`):

| Datei | Inhalt |
|---|---|
| `PostgreSQLDatabase.tsbnb` | die Datenbank-Klasse (`Inherits Database`) |
| `TsbPgRowSet.tsbnb` | Ergebnis einer Abfrage (`Inherits RecordSet`) |
| `TsbPgPreparedStatement.tsbnb` | vorbereitete Anweisung (`Inherits PostgreSQLPreparedStatement`) |
| `TsbPgLargeObject.tsbnb` | Large Object (`Inherits PostgreSQLLargeObject`) |
| `TsbPgConnection.tsbnb` | das Protokoll: Verbindung, Anmeldung, Anweisungen, Benachrichtigungen |
| `TsbPgScram.tsbnb` | Anmeldung SCRAM-SHA-256 |
| `TsbPgSupport.tsbnb` | Umwandlung der Werte, Namen in SQL |
| `TsbPgResult.tsbnb`, `TsbPgParams.tsbnb`, `TsbPgSocket.tsbnb` | Hilfsklassen |

Der Connector läuft in Konsolen-, Desktop-, Web- und Bibliotheksprojekten (geprüft mit
`tsbneobasic check`). Er wird fest in das Programm übersetzt; neben dem Programm liegt keine
weitere Datei.

## Umstellen

```basic
' bis 1.0.x hieß die Klasse TsbPostgreSQLDatabase; Code für PostgreSQLDatabase bleibt, wie er ist
Dim db As New PostgreSQLDatabase

db.Host = "server"            ' "" = localhost
db.Port = 5432                ' 0 = 5432
db.DatabaseName = "firma"
db.UserName = "app"
db.Password = passwort
If Not db.Connect Then
  MsgBox db.ErrorMessage
  Return
End If
db.ExecuteSQL("INSERT INTO kunde (name, ort) VALUES ($1, $2)", name, ort)
Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE ort = $1", "Barntrup")
While Not rs.AfterLastRow
  System.DebugLog rs.Column("name").StringValue
  rs.MoveToNextRow
Wend
db.Close
```

Alles Übrige bleibt: `Host`, `Port`, `DatabaseName`, `UserName`, `Password`, `AppName`, `Timeout`,
`SSLMode`, `Connect`, `Close`, `SelectSQL`/`ExecuteSQL` mit `$1, $2, …`, `SQLSelect`/`SQLExecute`
mit `Error`/`ErrorCode`/`ErrorMessage`, `Prepare` mit `Bind`/`BindType` (Index 0 ist `$1`),
`AddRow`/`InsertRecord`, Transaktionen, `TableSchema`/`FieldSchema`, `RowSet`/`RecordSet` mit
Cursor, `Column`/`Field`/`IdxField`, `EditRow`/`SaveRow`/`RemoveRow` (auch
`Edit`/`Update`/`DeleteRecord`), `Listen`/`StopListening`/`Notify`/`CheckForNotifications` mit dem
Ereignis `ReceivedNotification`, `CreateLargeObject`/`OpenLargeObject`/`DeleteLargeObject`.
`PostgreSQLDatabase` erbt von `Database`: Code, der mit `Dim db As Database` arbeitet, läuft
unverändert.

**Werte** wie bei `PostgreSQLDatabase`: `bool` → Boolean, `int2`/`int4`/`int8`/`oid` → Integer
(exakt bis ±9223372036854775807), `float4`/`float8` → Double (auch NaN, ±Infinity), `bytea` → die
Bytes, alles andere (`numeric`, `date`, `timestamp`, `uuid`, `json`, Arrays …) → Text. Parameter
gehen ohne Typ an den Server, er nimmt den Typ aus der Anweisung (wie die eingebaute Klasse und
psql). `MemoryBlock` und Texte, die kein gültiges UTF-8 sind, gehen als `bytea`. Ein `Double` geht
so genau hinaus, dass derselbe Wert ankommt.

**Zusätzlich:** `SQLState` (z. B. `23505` bei doppeltem Schlüssel), `ErrorDetail`, `ErrorHint`,
`Notify(name, text)`, `ServerVersion`, `TransactionStatus` (`I`/`T`/`E`), `IsConnected`,
`Connection.ProcessID`, `TsbPgRowSet.ColumnTypeOid`.

**Anmeldung:** trust, password (Klartext), md5 und SCRAM-SHA-256. Bei SCRAM prüft der Connector
auch die Signatur des Servers (ein Server, der das Passwort nicht kennt, wird abgewiesen).

## Was anders ist

- **TLS** (ab 1.1.0): `SSLPrefer`, `SSLRequire`, `SSLVerifyCA`, `SSLVerifyFull` wie in
  `docs/sicherheit.md`; `SSLVerifyCA` prüft auch den Hostnamen (strenger als libpq). Keine
  Client-Zertifikate. Außerhalb des eigenen Rechners `SSLVerifyFull` mit `SSLAuthority`; am Server
  `scram-sha-256` statt `password`.
- `For Each row As DatabaseRow In rs` geht ab tsbNeoBasic 27.0.0 (bis 0.43.0 nur über
  `TsbPgRowSet(rs).Rows`).
- Das ganze Ergebnis wird beim `SelectSQL` gelesen und liegt im Speicher.
- **Namen in `AddRow`, `Listen`, `Notify`:** wie in SQL. Ein einfacher Name (`Kunde`) wird vom
  Server klein geschrieben (`kunde`). Für einen Namen mit Großbuchstaben, der mit Anführungszeichen
  angelegt wurde, den Namen in Anführungszeichen angeben: `row.Column("""Wert""") = 42`. Namen mit
  Leerzeichen o. Ä. werden automatisch in Anführungszeichen gesetzt.
- `EditRow`/`SaveRow`/`RemoveRow` gehen bei Abfragen auf eine Tabelle (`SELECT … FROM
  [schema.]tabelle [alias] [WHERE …] [ORDER BY …] [LIMIT …] [OFFSET …]`). Die Zeile wird über die
  gelesenen Werte gefunden (bei mehreren gleichen Zeilen die erste). Wurde sie inzwischen geändert
  oder gelöscht, kommt eine `DatabaseException` – es geht nie still verloren.
- Werte, die die eingebaute Klasse anders zeigt: `timestamp` mit Bruchteil kommt wie vom Server
  (`2024-02-29 13:14:15.5`, eingebaut `…15.500000`); `timestamptz` ohne Zeitzonen-Angabe in der
  Zeitzone der Sitzung, aber mit Bruchteil (eingebaut ohne); `money` wie vom Server (`$12.34`,
  eingebaut `12.34`).
- Die eingebaute Klasse hat Fehler, die der Connector nicht hat (ROADMAP, Punkte B3–B6): Sie
  speichert einen `MemoryBlock`-Parameter als Text „MemoryBlock“, `AddRow`/`InsertRecord` und
  `SaveRow` scheitern mit einem Syntaxfehler, `TableSchema`/`FieldSchema` liefern `Nil`.
- Large Objects arbeiten über die Server-Funktionen (`loread`, `lowrite` …), wie immer nur in einer
  Transaktion. `Position` wird nach jedem Schritt aktualisiert; Setzen bewegt nicht, dafür `Seek`.
- `COPY … FROM STDIN` wird mit einer Fehlermeldung abgelehnt, `COPY … TO STDOUT` verwirft die Daten.
- Nicht vorhanden: Unix-Domain-Sockets, Kerberos/GSSAPI/SSPI, Abbrechen einer laufenden Abfrage,
  Zeitlimit für Abfragen (`Timeout` gilt für Verbindung und Anmeldung, 0 = 30 s).
- Eine Verbindung gehört zu einem Thread. Während eine Anweisung läuft, wartet der aufrufende
  Thread (wie bei der eingebauten Klasse).

## Test

Der Test liegt im Repository (nicht im Release-Paket). `tests/run-tests.sh` legt einen eigenen PostgreSQL-Server in einem temporären
Ordner an (eigener Port, eigene Rollen für alle Anmeldearten; ein installierter Server bleibt
unberührt), baut `ConnectorTest.tsbnbproj`, führt den Test aus und hält den Server wieder an.

- Teil A: ein fester Ablauf, die Ausgabe wird Zeile für Zeile mit festen Sollwerten verglichen
  (`Test/Expected.tsbnb`, aufgenommen aus 1.0.0, dessen Ausgabe gleich der der früheren
  eingebauten `PostgreSQLDatabase` war).
- Teil B: Prüfungen mit erwarteten Werten, u. a. alle Anmeldearten und falsche Passwörter,
  Zahlen-Grenzwerte, Unicode, alle 256 Byte-Werte, `AddRow`, `SaveRow`/`RemoveRow` (auch bei
  geänderter Zeile), `TableSchema`/`FieldSchema`, vorbereitete Anweisungen, SQLSTATE,
  LISTEN/NOTIFY, Large Objects, COPY, große Ergebnisse, Verbindungsabbruch.

```sh
tests/run-tests.sh        # -v zeigt jede Zeile
```
