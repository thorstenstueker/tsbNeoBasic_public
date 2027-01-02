# Einbinden und umstellen

## 1. Dateien ins Projekt nehmen

Alle zehn `.tsbnb`-Dateien aus `Connector/` (im Release-Paket `tsbPostgres-27.0.0.zip` oder im
Repository) in den Ordner des Programm-Projekts kopieren, oder in einen Unterordner davon.
tsbNeoBasic nimmt jede `.tsbnb` unter dem Projektordner auf.

| Datei | Art | Aufgabe |
|---|---|---|
| `PostgreSQLDatabase.tsbnb` | `Class … Inherits Database` | die Datenbank, die das Programm benutzt |
| `TsbPgRowSet.tsbnb` | `Class … Inherits RecordSet` | Ergebnis einer Abfrage |
| `TsbPgPreparedStatement.tsbnb` | `Class … Inherits PostgreSQLPreparedStatement` | vorbereitete Anweisung |
| `TsbPgLargeObject.tsbnb` | `Class … Inherits PostgreSQLLargeObject` | geöffnetes Large Object |
| `TsbPgConnection.tsbnb` | `Class` | das Protokoll: Verbindung, Anmeldung, Anweisungen |
| `TsbPgScram.tsbnb` | `Class` | Anmeldung SCRAM-SHA-256 |
| `TsbPgSupport.tsbnb` | `Module` | Umwandlung der Werte, Namen in SQL, Bytes |
| `TsbPgResult.tsbnb` | `Class` | Ergebnis einer Anweisung (intern) |
| `TsbPgParams.tsbnb` | `Class` | Parameter einer Anweisung (intern) |
| `TsbPgSocket.tsbnb` | `Class … Inherits SSLSocket` | die TCP-Verbindung, auf Wunsch mit TLS (intern) |

**Nicht** mitkopieren: `Connector/Test/`, `Connector/ConnectorTest.tsbnbproj`, `Connector/build/`.
Sonst hat das Programm zwei `App`-Klassen.

Es braucht **keine** weitere Datei neben dem fertigen Programm: keine `.so`/`.dll`/`.dylib`, keine
libpq. Der Connector wird beim Bauen fest in das Programm übersetzt. Er geht in Konsolen-,
Desktop-, Web- und Bibliotheksprojekten.

Die internen Klassen beginnen mit `TsbPg`; die Datenbank heißt `PostgreSQLDatabase`. Hat das Programm schon eine
Klasse mit einem dieser Namen, muss eine umbenannt werden.

### Aktualisieren

Eine neue Version des Connectors ersetzt alle zehn Dateien zusammen. Einzelne Dateien
verschiedener Versionen nicht mischen.

## 2. Von `PostgreSQLDatabase` umstellen

Ab tsbNeoBasic 27.0.0 gibt es keine eingebaute `PostgreSQLDatabase` mehr. Mit den Dateien des
Connectors im Projekt kompiliert Code für `PostgreSQLDatabase` unverändert. Wer 1.0.x benutzt hat:
`TsbPostgreSQLDatabase` durch `PostgreSQLDatabase` ersetzen.
- Code mit `Database`, `RowSet`, `RecordSet`, `DatabaseRow`, `DatabaseColumn`,
  `SQLitePreparedStatement`, `PostgreSQLPreparedStatement` und `PostgreSQLLargeObject` bleibt
  unverändert. Die Klassen des Connectors erben davon.
- Eine Unterklasse von `PostgreSQLDatabase` (z. B. für `ReceivedNotification`) bleibt unverändert;
  sie erbt jetzt von der Klasse des Connectors.
- `For Each row As DatabaseRow In rs` geht ab tsbNeoBasic 27.0.0 direkt (mit 0.43.0 siehe unten).
- TLS über `SSLMode`, siehe [sicherheit.md](sicherheit.md).

### `For Each` über ein Ergebnis

Ab tsbNeoBasic 27.0.0 geht `For Each row As DatabaseRow In rs` direkt. Mit 0.43.0 las das
Framework dabei seine eigenen internen Zeilen; dort eine dieser Formen (sie gehen auch weiterhin):

```basic
' 1. mit dem Cursor
While Not rs.AfterLastRow
  System.DebugLog rs.Column("name").StringValue
  rs.MoveToNextRow
Wend

' 2. über die Zeilen des Connectors
For Each row As DatabaseRow In TsbPgRowSet(rs).Rows
  System.DebugLog row.Column("name").StringValue
Next
```

### Was sich sonst ändern kann

- Ein `MemoryBlock` als Parameter wird jetzt richtig als Bytes gespeichert. Die eingebaute Klasse
  speichert den Text „MemoryBlock“ (B6). Wer solche Daten schon hat, muss sie neu schreiben.
- `AddRow`, `SaveRow`, `TableSchema`, `FieldSchema` funktionieren jetzt. Code, der wegen der
  Fehler der eingebauten Klasse eigene Umwege hatte, kann sie behalten oder entfernen.
- `timestamp`, `timestamptz` und `money` sehen als Text etwas anders aus, siehe
  [werte.md](werte.md#datum-und-zeit).

## 3. Verbindung einstellen

| Eigenschaft | Bedeutung | Ohne Angabe |
|---|---|---|
| `Host` | Rechnername oder IP-Adresse des Servers | `localhost` |
| `Port` | TCP-Port | 5432 |
| `DatabaseName` | Datenbank | wie der Benutzer |
| `UserName` | Rolle, mit der angemeldet wird | – (nötig) |
| `Password` | Passwort (nur, wenn der Server eines verlangt) | leer |
| `AppName` | erscheint beim Server als `application_name`, z. B. in `pg_stat_activity` | leer |
| `Timeout` | Sekunden für Verbindungsaufbau und Anmeldung | 30 |
| `SSLMode` | `SSLDisable`, `SSLAllow`: ohne TLS; `SSLPrefer`: TLS wenn angeboten; `SSLRequire`: TLS; `SSLVerifyCA`/`SSLVerifyFull`: TLS mit Zertifikats- und Hostnamenprüfung (siehe [sicherheit.md](sicherheit.md)) | `SSLDisable` |

Mit `SSLAuthority` (PEM-Datei) gibt das Programm die Stammzertifikate vor, gegen die das Zertifikat
des Servers geprüft wird; ohne sie gelten die des Systems. Client-Zertifikate (`SSLKey`,
`SSLCertificate`) gibt es nicht: gesetzt scheitert `Connect` mit TLS. `SSLAuthorityDirectory`,
`SSLCipher` und `MultiThreaded` gibt es nur, damit vorhandener Code übersetzt; sie wirken nicht.

Beim Anmelden setzt der Connector außerdem `client_encoding = UTF8` und `DateStyle = ISO, MDY`.
Beides nicht in der Sitzung ändern (siehe [werte.md](werte.md)).

`Connect` gibt `True` oder `False` zurück. Bei `False` stehen der Grund in `ErrorMessage` und, wenn
der Server abgelehnt hat, der Code in `SQLState` (z. B. `28P01` falsches Passwort, `3D000`
Datenbank unbekannt). `Connect` auf einer offenen Verbindung schließt sie zuerst.

`Close` meldet die Sitzung beim Server ab. Der Destruktor ruft `Close` auf; trotzdem ausdrücklich
schließen, wenn die Verbindung nicht mehr gebraucht wird.

## 4. Server vorbereiten

**Voraussetzung:** PostgreSQL 15 oder neuer, und die Datenbank in der Kodierung `UTF8`. Ältere
Versionen und andere Kodierungen werden nicht unterstützt (bei Versionen vor 15 kann es gehen, wird
aber nicht geprüft). Neue Datenbank:

```sql
CREATE DATABASE meine_db ENCODING 'UTF8' TEMPLATE template0 OWNER mein_benutzer;
```

Der Server muss TCP-Verbindungen annehmen (`listen_addresses` in `postgresql.conf`) und eine
passende Zeile in `pg_hba.conf` haben: mit TLS `hostssl`, ohne TLS `host`. Empfohlen:

```
# pg_hba.conf
host    firma   app   192.168.10.0/24   scram-sha-256
```

```sql
-- postgresql.conf: password_encryption = 'scram-sha-256' (Standard seit PostgreSQL 14)
CREATE ROLE app LOGIN PASSWORD '…';
GRANT CONNECT ON DATABASE firma TO app;
```

- `scram-sha-256` verwenden. `md5` geht, ist aber veraltet. `password` schickt das Passwort im
  Klartext über das Netz – nicht verwenden.
- `trust` nur für Rechner, denen man vollständig vertraut.
- Kerberos (`gss`), `sspi` und `cert` gehen nicht; `Connect` meldet das klar.
- `ldap`, `radius` und `pam` gehen, weil sie vom Client ein Klartext-Passwort verlangen. Das
  Passwort geht dabei aber unverschlüsselt über das Netz – ohne TLS nicht verwenden.

## 5. Plattformen

Der Connector wird mit dem Programm für dessen Ziel übersetzt; es gibt nichts Eigenes zu bauen.
Er benutzt nur `SSLSocket`, `Crypto`, `MemoryBlock` und `RegEx`, die es auf allen Zielen gibt.

| Ziel | übersetzt | Test ausgeführt |
|---|---|---|
| `linux-x64` | ja | ja: alle Prüfungen bestanden |
| `windows-x64` | ja | unter Wine: alle Prüfungen bestanden; echtes Windows noch nicht |
| `linux-arm64`, `linux-armhf` | ja | nein (kein ARM-Gerät) |
| `macos-x64`, `macos-arm64` | ja | nein (kein Mac) |
| Android, iOS, ESP32 | nicht geprüft | nein |

```sh
tsbneobasic build --release --target windows-x64 MeinProgramm.tsbnbproj
```

Unter Windows kommen Kommandozeilen-Argumente mit Umlauten bei tsbNeoBasic 0.43.0 falsch an
(B8). Ein Passwort mit Umlaut daher nicht über die Kommandozeile übergeben.

## 6. Programmart

- **Konsole:** keine Besonderheit.
- **Desktop:** Jede Anweisung wartet, bis der Server geantwortet hat. In dieser Zeit reagiert die
  Oberfläche nicht (wie bei der eingebauten Klasse). Lange Abfragen in einem `Thread` ausführen, mit
  einer eigenen Verbindung für diesen Thread.
- **Bibliothek:** keine Besonderheit.
- **Web:** Jede Sitzung braucht eine eigene Verbindung oder einen Zugriff, der nacheinander
  erfolgt. Eine Verbindung darf nie von zwei Threads gleichzeitig benutzt werden.
