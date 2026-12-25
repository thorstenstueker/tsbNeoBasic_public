# Wie der Connector arbeitet

Für alle, die den Connector prüfen, ändern oder erweitern wollen. Grundlage ist die
Protokollbeschreibung [MS-TDS] von Microsoft.

## Schichten

```
Programm
  │  Database-API: SelectSQL, ExecuteSQL, Prepare, AddRow, SaveRow …
  ▼
MSSQLServerDatabase ──► TsbMsRowSet, MSSQLServerPreparedStatement
  │  Run(sql, werte, typen): ? → @P1 …, Werte → TsbMsParams
  ▼
TsbMsConnection        TDS 7.4: Pakete, PRELOGIN, LOGIN7, SQLBatch, RPC, Token-Strom, Werte
  │  Umwandlung ← TsbMsSupport (Dezimal, Datum, GUID, Codepages, UTF-16)
  ▼
TsbMsSocket (SSLSocket) Bytes, TLS (TDS 8.0)
```

`TsbMsConnection` löst bei jedem Fehler `DatabaseException` aus und legt die Felder des
Server-Fehlers in `Err…` ab. `MSSQLServerDatabase` übernimmt sie in `ErrorCode`, `ErrorState` …

## Verbindungsaufbau

1. `Connect(host, port)`, warten bis verbunden (höchstens `Timeout`).
2. Mit TLS (TDS 8.0): `Secure = True` mit ALPN `tds/8.0`, Handshake abwarten. Scheitert er bei
   `SSLPrefer`, baut `MSSQLServerDatabase` eine neue Verbindung ohne TLS auf.
3. **PRELOGIN** (Paket 0x12): Version, Verschlüsselung `ENCRYPT_NOT_SUP`, Instanz, Thread, MARS aus.
   Antwortet der Server ohne TLS mit `ENCRYPT_ON`/`ENCRYPT_REQ`, Abbruch mit Hinweis.
4. **LOGIN7** (Paket 0x10): TDS 7.4, Paketgröße 4096, `ODBC_ON` (ANSI_NULLS, QUOTED_IDENTIFIER …
   wie ODBC/JDBC), Benutzer, verschleiertes Passwort, Programm, Server, Datenbank.
5. Antwort: `LOGINACK` (Version), `ENVCHANGE` (Datenbank, Sortierung, Paketgröße), `INFO`, `DONE`.
   Ein `ERROR` (18456, 4060 …) beendet die Verbindung.

## Anfragen

- **Ohne Werte: SQLBatch** (Paket 0x01): `ALL_HEADERS` mit Transaktions-Kennung, dann das SQL in
  UTF-16.
- **Mit Werten: RPC** (Paket 0x03) auf `sp_executesql` (Prozedur-Nummer 10): SQL, Deklaration
  (`@P1 bigint, @P2 nvarchar(4000)`), dann die Werte. Werte bis 8000 Bytes mit Länge, größere als
  PLP (`…(MAX)`, ein Stück).
- Nachrichten über der Paketgröße werden in Pakete geteilt. Mit TLS geht **jedes Paket in einem
  eigenen `Write`** (eigener TLS-Datensatz): SQL Server 2025 trennt sonst die Verbindung (Fund F3).
- Die Paketgröße des Servers wird nur übernommen, wenn sie kleiner ist als die angefragte
  (SQL Server 2025 meldet mit TLS 4266 statt 4096).

**Transaktionen:** `ENVCHANGE` 8 liefert die Kennung einer begonnenen Transaktion, 9/10/17 ihr
Ende. Die Kennung geht in `ALL_HEADERS` jeder weiteren Anfrage mit.

## Antworten lesen

Alle Pakete einer Antwort (bis „Ende der Nachricht“) werden gesammelt, dann der Token-Strom
gelesen:

| Token | Behandlung |
|---|---|
| `COLMETADATA` 0x81 | Spalten einer Ergebnismenge; die erste mit Spalten wird das Ergebnis, spätere werden gelesen und verworfen |
| `ROW` 0xD1, `NBCROW` 0xD2 | Werte (NBCROW: mit Bitmaske der NULL-Spalten) |
| `DONE`/`DONEPROC`/`DONEINPROC` | Zeilenzahl (`RowsAffected`), Ende einer Ergebnismenge |
| `ERROR` 0xAA, `INFO` 0xAB | erster Fehler wird gemerkt; Meldungen → `LastServerMessage` |
| `ENVCHANGE` 0xE3 | Datenbank, Paketgröße, Sortierung, Transaktion |
| `RETURNSTATUS`, `RETURNVALUE` | gelesen; Ausgabeparameter verworfen |
| `ORDER`, `COLINFO`, `TABNAME`, `SESSIONSTATE`, `FEATUREEXTACK` | übersprungen |
| anderes | Protokollfehler, Verbindung schließen |

Nach einem `ERROR` wird die Antwort fertig gelesen, dann die Ausnahme ausgelöst: Die Verbindung
bleibt benutzbar. Bei Schwere ≥ 20 wird sie geschlossen.

## Werte lesen

`ReadTypeInfo` liest den Typ jeder Spalte (feste Typen, Typen mit 1-Byte-Länge, mit 2-Byte-Länge
und Sortierung, `…(MAX)` als PLP, `text`/`ntext`/`image` mit Textzeiger, `xml`, CLR-Typen,
`sql_variant`). `ReadValue` liest Länge bzw. NULL, `FixedValue` wandelt:

- `decimal`: Betrag (bis 16 Bytes) wird durch wiederholte Division durch 10 in Ziffern zerlegt.
- `money`: 64-Bit-Zahl (obere Hälfte zuerst) / 10 000, über den Text von `Str` (exakt).
- Datum: Tage seit 0001-01-01 → Kalenderdatum (proleptisch gregorianisch, ganzzahlig);
  `datetime`: Tage seit 1900 + 1/300 s; `datetimeoffset`: UTC + Versatz.
- UTF-16 → UTF-8 über `DefineEncoding`; ein vorangestelltes Byte-Order-Mark sorgt dafür, dass ein
  Wert, der selbst mit U+FEFF beginnt, ihn behält.

## Warten und Eingang

Keine Ereignis-Schleife nötig: `Fill` ruft `Socket.Poll`, nimmt Empfangenes, und gibt nach 0,3 ms
ohne Daten den Prozessor ab (`App.SleepCurrentThread(1)`). `TsbMsSocket` nimmt die Daten schon im
Ereignis `DataAvailable` an (`Received`): Trennt der Server die Verbindung, leert die Laufzeit den
Empfangspuffer (ROADMAP F1, Betriebsverhalten). So kommt auch seine letzte Meldung an, z. B. die
einer abgelehnten Anmeldung.

## Was absichtlich fehlt

- Zeilenweises Lesen: Die Database-API erwartet `RowCount` und freies Bewegen.
- `sp_prepare`/`sp_execute`: `sp_executesql` nutzt den Plan-Cache des Servers ebenso und braucht
  keine Verwaltung von Handles über Verbindungen.
- Abbrechen (ATTENTION): bräuchte ein zweites Programm-Ereignis während einer laufenden
  Anweisung, die der Connector selbst blockiert.
