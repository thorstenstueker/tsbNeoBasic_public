# Wie der Connector arbeitet

Für alle, die den Connector prüfen, ändern oder erweitern wollen.

## Schichten

```
Programm
  │  Database-API: SelectSQL, ExecuteSQL, Prepare, AddRow, Listen …
  ▼
PostgreSQLDatabase ──► TsbPgRowSet, TsbPgPreparedStatement, TsbPgLargeObject
  │  Run(sql, werte, typen, anweisung, erweitert)
  │  Werte → TsbPgParams (TsbPgSupport.AddParam)
  ▼
TsbPgConnection           Protokoll 3.0: Nachrichten bauen und lesen, Anmeldung (TsbPgScram)
  │  Werte ← TsbPgSupport.ValueOf
  ▼
TsbPgSocket (TCPSocket)   Bytes
```

- `PostgreSQLDatabase` kennt die Database-API und die Fehlerangaben. Sie entscheidet, welches
  Protokoll eine Anweisung benutzt.
- `TsbPgConnection` kennt nur das Protokoll. Sie löst bei jedem Fehler `DatabaseException` aus und
  legt die Felder des Fehlers in `Err…` ab.
- `TsbPgSupport` hat keinen Zustand: Umwandlungen und Namen.

## Verbindungsaufbau

1. `TCPSocket.Connect(host, port)`, dann warten, bis `IsConnected` (höchstens `Timeout`).
2. **StartupMessage**: Protokoll 3.0 (196608), `user`, `database`, `application_name`,
   `client_encoding=UTF8`, `DateStyle=ISO, MDY`.
3. **Anmeldung** (`Authenticate`): Nachrichten `R` mit Code 0 (OK), 3 (Klartext), 5 (MD5 mit
   Salz), 10/11/12 (SASL: Mechanismen, Fortsetzung, Ende). Antworten als `p`-Nachricht.
4. Bis `ReadyForQuery` (`Z`): `BackendKeyData` (`K`, Prozessnummer und Schlüssel),
   `ParameterStatus` (`S`), `NegotiateProtocolVersion` (`v`, ignoriert).

Jeder Fehler hier schließt den Socket und löst eine Ausnahme aus; `Connect` wandelt sie in False.

## Zwei Wege für Anweisungen

**Einfaches Protokoll** (`RunSimple`): eine `Query`-Nachricht (`Q`) mit dem SQL-Text. Erlaubt
mehrere Anweisungen, keine Parameter. Benutzt von `ExecuteSQL` ohne Werte.

**Erweitertes Protokoll** (`RunExtended`): in **einer** Sendung

```
[Close S tsbpg_alt …]  Parse (P)  Bind (B)  Describe Portal (D)  Execute (E)  Sync (S)
```

- `Parse` mit Name ("" = unbenannte Anweisung) und den Typ-OIDs der Parameter. Entfällt, wenn
  eine benannte Anweisung schon vorbereitet ist.
- `Bind` mit den Werten: Format 0 (Text) oder 1 (binär, nur `bytea`); Ergebnisse immer im
  Textformat.
- `Describe` liefert die Spalten (`RowDescription`) oder `NoData`.
- `Execute` ohne Zeilen-Grenze, dann `Sync`.

Ein Hin- und Rückweg je Anweisung. Bei einem Fehler überspringt der Server alles bis zum `Sync`;
der Connector liest bis `ReadyForQuery`, dann löst er die Ausnahme aus. Die Verbindung ist danach
sofort wieder benutzbar.

`SelectSQL`, `ExecuteSQL` mit Werten, vorbereitete Anweisungen, `AddRow`, `SaveRow`, Large
Objects und alle internen Abfragen benutzen das erweiterte Protokoll.

## Antworten lesen (`ReadResults`)

| Nachricht | Behandlung |
|---|---|
| `T` RowDescription | neues Ergebnis: Namen und Typ-OIDs der Spalten |
| `D` DataRow | Werte über `ValueOf(text, oid)` umwandeln und anhängen |
| `C` CommandComplete | Befehlskennung (z. B. `UPDATE 3`); dieses Ergebnis wird das Ergebnis |
| `1` `2` `3` `n` `I` `s` `t` | quittiert, ohne Inhalt |
| `E` ErrorResponse | Felder merken (nur der erste Fehler), weiterlesen bis `Z` |
| `G` CopyInResponse | `CopyFail` schicken (beim erweiterten Protokoll auch `Sync`) |
| `H` `d` `c` | COPY-Ausgabe lesen und verwerfen |
| `W` CopyBoth | Verbindung schließen (Replikation nicht unterstützt) |
| `Z` ReadyForQuery | Status der Transaktion merken, fertig |
| anderes | Protokollfehler, Verbindung schließen |

Beim einfachen Protokoll mit mehreren Anweisungen gilt das Ergebnis der letzten mit
`CommandComplete`.

**Asynchrone Nachrichten** werden bei jedem Lesen aussortiert (`HandleAsync`): `A`
(Benachrichtigung → Warteschlange `Note…`), `N` (Hinweis → `LastNotice`), `S` (Parameter →
`ServerParameters`).

## Warten auf den Server

Es gibt keine Ereignis-Schleife: Der Connector fragt den Socket selbst ab (`Fill`).

```
Schleife:
  Socket.Poll
  Daten da?         → anhängen, zurück
  Fehler/getrennt?  → Verbindung schließen, Ausnahme
  Zeitlimit?        → (nur bei Verbindung/Anmeldung) Ausnahme
  länger als 0,3 ms gewartet? → App.SleepCurrentThread(1)
```

Kurze Antworten kommen so ohne Pause (eine Anweisung ca. 60 µs auf demselben Rechner); bei langen
Abfragen gibt der Connector den Prozessor ab. `App.SleepCurrentThread` gibt es in Konsole, Desktop
und Bibliothek; `DoEvents` würde in Desktop-Projekten fehlen. In einem `Thread` lässt das Warten
andere Threads laufen.

## Eingangspuffer

Empfangenes steht in einem String `mBuf` mit Lesezeiger `mPos`. Eine Nachricht wird gelesen, wenn
ihr Kopf (Typ + Länge, 5 Bytes) und ihr ganzer Inhalt da sind; der Inhalt wird als `MemoryBlock`
(Big Endian) ausgeschnitten. Ist mehr als die Hälfte des Puffers gelesen, wird er beim nächsten
Empfang verkürzt. So bleibt der Aufwand auch bei 200 000 Zeilen linear.

## Werte

Siehe [werte.md](werte.md). Umsetzung in `TsbPgSupport`:

- `ValueOf(text, oid)`: nach Typ-OID Boolean/Int64/Double/Bytes/Text.
- `AddParam(params, wert, typ)`: Text, Format und OID eines Parameters.
- `DoubleText(d)`: Format mit so vielen Nachkommastellen, dass 17 gültige Stellen entstehen
  (`Str` rundet auf 7, `Format` kann keine Exponentenschreibweise).
- `ParseInt64(text)`: Ziffern einzeln, negativ aufgebaut, damit auch −2^63 passt.
- `DecodeBytea`: Hex-Format (`\x…`) und Escape-Format.

## Vorbereitete Anweisungen

`TsbPgPreparedStatement` merkt sich Name (`tsbpg_N`), Verbindungsnummer (`Generation`) und
„Signatur“ (die Typ-OIDs der Parameter, z. B. `0,17`).

- Erstes Ausführen: `Parse` mit neuem Namen.
- Weitere Ausführungen: nur `Bind/Describe/Execute/Sync`.
- Andere Signatur (z. B. jetzt `bytea` statt Text) oder neue Verbindung: alte Anweisung zum
  Schließen vormerken, neu vorbereiten.
- Scheitert die Anweisung nach erfolgreichem `Parse` (`ParseComplete` kam), gilt sie trotzdem als
  vorbereitet (`LastParsed`).
- Destruktor: Name zum Schließen vormerken. Die `Close`-Nachrichten gehen mit der nächsten
  Anweisung der Verbindung mit (kein eigener Hin- und Rückweg, keine Ein-/Ausgabe im Destruktor).

## Zeilen ändern

`SaveRow` und `RemoveRow` brauchen die Tabelle und die Zeile.

1. **Tabelle:** aus dem SQL der Abfrage mit einem regulären Ausdruck:
   `SELECT … FROM [schema.]tabelle [[AS] alias] [WHERE|ORDER|LIMIT|OFFSET …]`. Passt er nicht
   (Join, Unterabfrage, `GROUP BY` …), Fehler.
2. **Zeile:** über ihre physische Adresse. Eine Unterabfrage sucht die erste Zeile mit den gelesenen
   Werten:

   ```sql
   SELECT tableoid AS o, ctid AS c FROM tabelle
    WHERE "a" IS NOT DISTINCT FROM $3 AND "b" IS NOT DISTINCT FROM $4 … LIMIT 1
   ```

   `IS NOT DISTINCT FROM` vergleicht auch NULL richtig. Typen ohne `=` (`json`, `xml`, geometrische
   Typen) werden als Text verglichen.
3. **Ändern:**

   ```sql
   UPDATE tabelle AS tsbpg_t SET "b" = $1 FROM (…) AS tsbpg_row
    WHERE tsbpg_t.tableoid = tsbpg_row.o AND tsbpg_t.ctid = tsbpg_row.c
   ```

   bzw. `DELETE FROM tabelle AS tsbpg_t USING (…) …`. `tableoid` macht die Adresse auch bei
   partitionierten Tabellen eindeutig.
4. **Prüfen:** Die Befehlskennung muss eine Zeile melden (`UPDATE 1`). Bei `UPDATE 0` hat sich die
   Zeile seit dem Lesen geändert: Fehler, nichts geändert.

Nur geänderte Spalten werden geschrieben (verglichen mit dem gelesenen Wert, Texte byte-genau).
Der Vergleich in Schritt 2 benutzt die gelesenen Werte, die genau zurückgeschickt werden (Double
exakt, `bytea` binär, `timestamptz` in der Zeitzone der Sitzung).

## Schema

`TableSchema` und `FieldSchema` lesen die Systemtabellen (`pg_class`, `pg_attribute`, `pg_type`,
`pg_index`). `FieldSchema` sucht zuerst den genauen Namen der Tabelle, sonst den Namen wie in SQL
über `to_regclass` (auch `schema.tabelle`). `to_regclass` bekommt nur Namen, die
`TsbPgSupport.IsRelationName` als gültig erkennt; für alle anderen NULL. Grund: Vor PostgreSQL 16
meldet `to_regclass` bei ungültigen Namen einen Fehler, und der Planer wertet die Funktion schon
aus, wenn der genaue Name bereits passt. Ein Fehler würde außerdem eine offene Transaktion des
Programms abbrechen (ROADMAP Punkt 11).

## Benachrichtigungen

PostgreSQL schickt `NotificationResponse` jederzeit, auch zwischen Anweisungen. Während einer
Anweisung landen sie in der Warteschlange. `CheckForNotifications` liest ohne zu warten, was im
Socket liegt, nimmt nur vollständige asynchrone Nachrichten aus dem Puffer und löst danach für jede
Benachrichtigung das Ereignis aus.

## Large Objects

Statt der Fastpath-Schnittstelle von libpq benutzt der Connector die SQL-Funktionen des Servers
(`lo_creat`, `lo_open`, `loread`, `lowrite`, `lo_lseek64`, `lo_tell64`, `lo_close`, `lo_unlink`).
Jeder Aufruf ist eine Anweisung über das erweiterte Protokoll; Daten gehen als `bytea` binär.

## Was absichtlich fehlt

- Binärformat für Ergebnisse: Das Textformat ist für alle Typen gleich zu lesen und entspricht dem,
  was die eingebaute Klasse liefert. Der Geschwindigkeitsgewinn wäre klein.
- Zeilenweises Lesen (Cursor auf dem Server): Die Database-API erwartet `RowCount` und freies
  Bewegen. Für sehr große Mengen in SQL mit `LIMIT/OFFSET` oder `DECLARE CURSOR`/`FETCH` arbeiten.
- Abbrechen (`CancelRequest`): bräuchte eine zweite Verbindung während einer laufenden Anweisung,
  die der Connector selbst blockiert. `ProcessID` und `SecretKey` sind dafür schon gespeichert.
