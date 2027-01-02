# tsbPostgres – Dokumentation

Version 27.0.0 (seit 2026-12-30, vorher 1.1.1). Stand: 2026-12-11, geprüft mit tsbNeoBasic 27.0.0 (Entwicklungsstand) gegen
PostgreSQL 18.3. Braucht tsbNeoBasic 27.0.0 oder neuer (TLS, `For Each`).

tsbPostgres ist ein PostgreSQL-Connector für tsbNeoBasic. Er besteht aus zehn Quelltext-Dateien,
die in ein Programm-Projekt kopiert werden. tsbNeoBasic hat ab 27.0.0 keinen eigenen
PostgreSQL-Treiber mehr: Mit diesen Dateien im Projekt kompiliert Code, der für `PostgreSQLDatabase`
geschrieben ist, unverändert (bis 1.0.x hieß die Klasse `TsbPostgreSQLDatabase`).

Der Connector ist **reiner tsbNeoBasic-Code**. Er spricht das Frontend/Backend-Protokoll 3.0 von
PostgreSQL selbst über `SSLSocket` (TLS über `SSLRequest`). Es gibt keine libpq, keine Bibliothek neben dem Programm und
keinen Rust- oder C-Code. Was er tut, steht vollständig in den `.tsbnb`-Dateien und lässt sich dort
nachlesen und prüfen.

## Voraussetzungen

| Was | Voraussetzung |
|---|---|
| Server | **PostgreSQL 15 oder neuer** (alle derzeit gepflegten Versionen). Getestet mit 15.20 und 18.3, alles bestanden; 16 und 17 nicht eigens geprüft |
| Datenbank | **Kodierung `UTF8`**. Prüfen: `SELECT datname, pg_encoding_to_char(encoding) FROM pg_database;` (siehe [werte.md](werte.md#kodierung-der-verbindung)) |
| Anmeldung | `scram-sha-256` empfohlen, mit TLS über eine `hostssl`-Zeile (siehe [sicherheit.md](sicherheit.md)) |
| tsbNeoBasic | 27.0.0 oder neuer |

## Die Dokumente

| Datei | Inhalt |
|---|---|
| [einbinden.md](einbinden.md) | Dateien ins Projekt nehmen, von `PostgreSQLDatabase` umstellen, Verbindung einstellen, Server vorbereiten |
| [referenz.md](referenz.md) | Alle Klassen mit allen Eigenschaften, Methoden, Konstanten und Ereignissen |
| [werte.md](werte.md) | Wie Werte zwischen tsbNeoBasic und PostgreSQL umgewandelt werden (beide Richtungen), Namen in SQL |
| [fehler.md](fehler.md) | Fehlerbehandlung mit Ausnahmen und klassisch, SQLSTATE, Verbindungsabbruch |
| [beispiele.md](beispiele.md) | Fertige Beispiele: Abfragen, Transaktionen, vorbereitete Anweisungen, Binärdaten, Benachrichtigungen, Large Objects, Zeilen ändern |
| [sicherheit.md](sicherheit.md) | Anmeldung, TLS, Empfehlungen für Server und Programm |
| [architektur.md](architektur.md) | Wie der Connector innen arbeitet: Aufbau, Protokoll, Warten, Puffer, vorbereitete Anweisungen, `SaveRow` |
| [test.md](test.md) | Das Testprogramm, der Test-Server, der Prüfnachweis, wie man Tests ergänzt |
| [anomalien.md](anomalien.md) | Alle Abweichungen von der früheren eingebauten Klasse (tsbNeoBasic bis 0.43.0), alle Grenzen |

`ROADMAP.md` im Projektordner ist das Arbeitsprotokoll mit Entscheidungen und der Bewertung aller
offenen Punkte. Die Nummern „Punkt N“ und „B N“ in diesen Dokumenten verweisen dorthin.

## In einer Minute

```basic
Dim db As New PostgreSQLDatabase
db.Host = "server.firma.lan"
db.DatabaseName = "firma"
db.UserName = "app"
db.Password = passwort
If Not db.Connect Then
  MsgBox db.ErrorMessage
  Return
End If

db.ExecuteSQL("INSERT INTO kunde (name, ort) VALUES ($1, $2)", "Müller", "Barntrup")

Dim rs As RowSet = db.SelectSQL("SELECT id, name FROM kunde WHERE ort = $1 ORDER BY name", "Barntrup")
While Not rs.AfterLastRow
  System.DebugLog rs.Column("id").StringValue + " " + rs.Column("name").StringValue
  rs.MoveToNextRow
Wend
db.Close
```

## Was der Connector kann

- Anmeldung mit **trust**, **password**, **md5** und **SCRAM-SHA-256**. Bei SCRAM prüft er auch,
  dass der Server das Passwort kennt.
- `SelectSQL`/`ExecuteSQL` mit Parametern `$1, $2, …` (bis 65535), mehrere Anweisungen in einem
  `ExecuteSQL` ohne Parameter.
- Vorbereitete Anweisungen, die auf dem Server einmal vorbereitet und dann wiederverwendet werden.
- Transaktionen, Status der Transaktion (`TransactionStatus`).
- `AddRow`/`InsertRecord`, `EditRow`/`SaveRow`/`RemoveRow` – bei der früheren eingebauten Klasse defekt.
- `TableSchema`/`FieldSchema` – bei der früheren eingebauten Klasse ohne Ergebnis.
- LISTEN/NOTIFY mit dem Ereignis `ReceivedNotification`, auch mit Nutztext.
- Large Objects.
- Fehler mit SQLSTATE, Detail und Hinweis des Servers.
- Werte exakt: `int8` über den ganzen Bereich, `Double` ohne Rundung, Binärdaten byte-genau, Unicode.

## Was er nicht kann

- Client-Zertifikate, `SCRAM-SHA-256-PLUS` (Channel Binding). Siehe [sicherheit.md](sicherheit.md).
- `COPY … FROM STDIN`, Unix-Domain-Sockets, Kerberos/GSSAPI/SSPI, Abbrechen laufender Abfragen.
- Datenbanken in einer anderen Kodierung als `UTF8` gehören nicht zum unterstützten Umfang.

Vollständig: [anomalien.md](anomalien.md).

## Prüfnachweis

| Test | Ergebnis |
|---|---|
| Teil A: dieselben Schritte mit der früheren eingebauten Klasse (0.43.0) und dem Connector | 60 Zeilen, 0 Unterschiede |
| Teil B: Prüfungen mit erwarteten Werten | 120 Prüfungen, 0 Fehler (PostgreSQL 15.20 und 18.3) |
| Übersetzen in Konsolen-, Desktop-, Web- und Bibliotheksprojekt | ohne Fehler und ohne Warnung |
| Geschwindigkeit (Linux x64, Server auf demselben Rechner) | 200 000 Zeilen mit 3 Spalten in ca. 0,25 s; 1000 kleine Abfragen in ca. 0,05 s |

Plattformen: übersetzt für alle sechs Desktop-Ziele; ausgeführt unter Linux x64 und als
Windows-Programm unter Wine, beide mit allen Prüfungen bestanden. Nicht ausgeführt: echtes Windows,
macOS, ARM; PostgreSQL 16 und 17; Server im Netz statt auf demselben Rechner. Siehe
[einbinden.md](einbinden.md#5-plattformen). Einzelheiten: [test.md](test.md).
