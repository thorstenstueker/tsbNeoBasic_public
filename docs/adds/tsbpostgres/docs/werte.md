# Werte und Namen

Der Connector tauscht alle Werte im **Textformat** von PostgreSQL aus. Nur Binärdaten (`bytea`)
gehen als Bytes zum Server. Dieses Dokument beschreibt beide Richtungen.

## Vom Server ins Programm

Der Typ des Werts im `Variant` (`rs.Column(…).Value`) richtet sich nach dem Typ der Spalte:

| PostgreSQL-Typ | Wert im Programm | Beispiel |
|---|---|---|
| `bool` | Boolean | `True` |
| `int2`, `int4`, `int8`, `oid` | Integer (64 Bit), exakt bis ±9223372036854775807 | `5000000000` |
| `float4`, `float8` | Double; auch NaN, +Infinity, −Infinity | `0.30000000000000004` |
| `bytea` | String mit den Bytes, ohne Kodierung | 3 Bytes `00 FF 41` |
| `timestamptz` | Text in der Zeitzone der Sitzung, **ohne** Zeitzonen-Angabe | `2024-02-29 12:14:15.5` |
| `NULL` (jeder Typ) | Nil, `IsNull` = True | |
| alle anderen | Text (UTF-8) wie vom Server | siehe unten |

Text wie vom Server, z. B.:

| Typ | Text |
|---|---|
| `numeric` | `123.456` (exakt; `DoubleValue` rundet, `StringValue` nicht) |
| `text`, `varchar` | wie gespeichert; `char(3)` mit Leerzeichen aufgefüllt: `c  ` |
| `date` | `2024-02-29` |
| `time` | `13:14:15` |
| `timestamp` | `2024-02-29 13:14:15.5` (Bruchteil nur, wenn vorhanden) |
| `interval` | `1 day 02:00:00` |
| `uuid` | `a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11` |
| `json` | genau wie gespeichert: `{"a":1}` |
| `jsonb` | normalisiert: `{"a": 1}` |
| Arrays | `{1,2}` |
| `inet` | `10.0.0.1` |
| `money` | nach `lc_monetary` des Servers, z. B. `$12.34` |

Die Zugriffe von `DatabaseColumn` wandeln weiter um: `IntegerValue`/`Int64Value`,
`DoubleValue`, `BooleanValue`, `DateValue`, `DateTimeValue`, `CurrencyValue`, `StringValue`. So
liefert `DateTimeValue` aus `2024-02-29 12:14:15.5` den Zeitpunkt 12:14:15.

### Datum und Zeit

- `date`, `time`, `timestamp`: Text im ISO-Format, weil der Connector `DateStyle = ISO, MDY` setzt.
  Nicht in der Sitzung ändern, sonst passen `DateValue`/`DateTimeValue` nicht mehr.
- `timestamptz`: PostgreSQL rechnet in die Zeitzone der Sitzung um (`SET TimeZone = …`, sonst die
  des Servers). Der Connector lässt die Angabe der Zeitzone (`+01`, `+05:30`) weg, damit
  `DateTimeValue` den Text lesen kann. Der Bruchteil der Sekunde bleibt. Ein angehängtes ` BC`
  bleibt ebenfalls.
- Wer die Zeitzone braucht: im SQL ausgeben, z. B. `to_char(ts, 'YYYY-MM-DD HH24:MI:SSOF')`, oder
  `SET TimeZone = 'UTC'` und als UTC behandeln.

Unterschied zur eingebauten Klasse: Diese füllt bei `timestamp` den Bruchteil auf 6 Stellen auf
(`…15.500000`) und lässt ihn bei `timestamptz` weg.

### Zahlen

- `int8` wird Ziffer für Ziffer gelesen. `Val` würde ab 2^53 Stellen verlieren.
- `float4`/`float8` werden mit `Val` gelesen. Der Server schickt die kürzeste exakte Darstellung
  (seit PostgreSQL 12), daher kommt genau der gespeicherte Wert an.
- `numeric` bleibt Text, weil kein Typ von tsbNeoBasic alle Stellen fasst. Für Geldbeträge
  `CurrencyValue` (4 Nachkommastellen) oder den Text selbst benutzen.

### Binärdaten

`bytea` kommt als String mit den Bytes, ohne Kodierung. Ins `MemoryBlock`:

```basic
Dim s As String = rs.Column("bild").StringValue
Dim mb As New MemoryBlock(s.LenB)
If s.LenB > 0 Then mb.StringValue(0, s.LenB) = s
```

Beide Ausgabeformate des Servers (`bytea_output = hex` und `escape`) werden gelesen.

## Vom Programm zum Server (Parameter)

Parameter `$1, $2, …` gehen **ohne Typangabe** zum Server (Typ-OID 0). PostgreSQL nimmt den Typ
aus der Anweisung: In `WHERE n = $1` ist `$1` vom Typ der Spalte `n`, in `VALUES ($1)` vom Typ der
Zielspalte. Das ist dasselbe Verhalten wie bei der eingebauten Klasse und bei psql. Folgen:

- Eine Zahl in eine Textspalte geht (`7` → `'7'`), Text mit Ziffern in eine Zahlspalte auch
  (`"6"` → `6`).
- Wo der Typ nicht aus der Anweisung folgt, meldet der Server „could not determine data type of
  parameter $1“. Dann einen Typ angeben: `SELECT $1::int + 1`, `pg_typeof($1::text)`.

So wird jeder Wert gesendet:

| Wert | gesendet als |
|---|---|
| Nil | NULL |
| Boolean | `true` / `false` |
| Integer, Int32, Int64, Color | ganze Zahl |
| Single, Double | Text mit so vielen Stellen, dass genau derselbe Wert ankommt; NaN, `Infinity`, `-Infinity` |
| Currency | Text des Betrags |
| String mit gültigem UTF-8 | Text |
| String, der kein gültiges UTF-8 ist (Bytes) | `bytea` (binär) |
| `MemoryBlock` | `bytea` (binär) |
| `Date`, `DateTime` | `YYYY-MM-DD HH:MM:SS` (ohne Zeitzone) |
| anderes | `StringValue` des Werts |

Mit `Bind(index, wert, typ)` oder `BindType` lässt sich die Art erzwingen, siehe
[referenz.md](referenz.md#tsbpgpreparedstatement-inherits-postgresqlpreparedstatement).
`SQLITE_BLOB` schickt jeden Wert als Bytes.

**Texte:** tsbNeoBasic hält jeden Text mit Kodierung intern als UTF-8. Der Connector schickt die
Bytes daher unverändert. Ein Text, der mit `DefineEncoding(…, Encodings.ISOLatin1)` aus Latin-1
entstand, ist schon UTF-8.

**`Date`/`DateTime`** gehen ohne Zeitzone. In eine `timestamptz`-Spalte gilt der Wert in der
Zeitzone der Sitzung.

## Namen in SQL

### Namen, die das Programm angibt

`AddRow`, `InsertRecord`, `Listen`, `StopListening`, `Notify` und der Spaltenname in einer
`DatabaseRow` für `AddRow` werden **wie in SQL** behandelt:

| Angabe | im SQL | trifft |
|---|---|---|
| `Kunde` (Buchstaben, Ziffern, `_`, `$`, nicht mit Ziffer beginnend, höchstens 63 Bytes) | `Kunde` | `kunde` (der Server schreibt klein) |
| `"Kunde"` (schon in Anführungszeichen) | `"Kunde"` | genau `Kunde` |
| `Mixed Case`, `größe`, `a-b` (anderes) | `"Mixed Case"` | genau diesen Namen |

Eine Tabelle, die mit `CREATE TABLE Kunde (…)` angelegt wurde, heißt beim Server `kunde`;
`AddRow("Kunde", …)` und `AddRow("kunde", …)` treffen sie beide. Eine Spalte, die mit
`"Wert"` angelegt wurde, erreicht `AddRow` nur mit `row.Column("""Wert""") = …`.

Ein Tabellenname mit Schema (`lager.artikel`) gilt in `AddRow` als **ein** Name mit Punkt und wird
gequotet. Für Tabellen außerhalb des `search_path` deshalb `ExecuteSQL` mit `INSERT` benutzen.

### Namen aus Ergebnissen

Spaltennamen in Ergebnissen sind genau die des Servers. `EditRow`/`SaveRow` setzen sie immer in
Anführungszeichen, damit genau diese Spalte geändert wird. Die Tabelle nehmen sie so, wie sie in
der Abfrage steht.

### Dynamisches SQL

Werte immer als Parameter `$n` übergeben, nie in den SQL-Text einsetzen. Für Namen, die erst zur
Laufzeit feststehen, `TsbPgSupport.QuoteIdent(name)` benutzen:

```basic
db.ExecuteSQL("DELETE FROM " + TsbPgSupport.QuoteIdent(tabelle) + " WHERE id = $1", id)
```

## Kodierung der Verbindung

**Unterstützt sind Datenbanken in der Kodierung `UTF8`.** Der Connector arbeitet auf der Verbindung
nur mit UTF-8 (`client_encoding = UTF8`); eine andere Client-Kodierung lässt sich nicht einstellen.
`SET client_encoding` in der Sitzung nicht ändern.

Datenbanken mit einer anderen echten Kodierung (`LATIN1`, `WIN1252` …) funktionieren technisch
auch, weil der Server umwandelt (geprüft mit `LATIN1`). Zeichen, die es dort nicht gibt, lehnt der
Server beim Schreiben ab (`22P05`, z. B. `€` in einer `LATIN1`-Datenbank). Sie gehören aber nicht
zum unterstützten Umfang.

**Achtung bei alten Datenbanken:** Ältere Datenbanken können in einem anderen Format angelegt
sein, vor allem mit `SQL_ASCII`. Darin speichert der Server nur Bytes, ohne zu wissen, welche
Kodierung sie haben. Stehen dort Umlaute in Latin-1 oder Windows-1252, kann der Server sie nicht
nach UTF-8 umwandeln, und das Lesen scheitert mit „invalid byte sequence for encoding "UTF8"“.
Solche Datenbanken sind mit dem Connector nicht benutzbar. Eine `SQL_ASCII`-Datenbank, in der nur
ASCII oder nur UTF-8 steht, geht dagegen.

Das hängt nicht von der Version des Servers ab, sondern davon, wie die Datenbank angelegt wurde:
Neue Datenbanken erben die Kodierung des Servers, und `initdb` nimmt sie aus der Sprache des
Systems (heute fast immer UTF-8). `SQL_ASCII` entsteht auch heute noch, wenn `initdb` mit der
Sprache `C`/`POSIX` ohne `-E UTF8` lief oder eine Datenbank mit `ENCODING 'SQL_ASCII'` angelegt
wurde. Beim Umzug auf einen neuen Server (`pg_dump`, `pg_upgrade`) behält eine Datenbank ihre
Kodierung. Prüfen:

```sql
SELECT datname, pg_encoding_to_char(encoding) FROM pg_database;
```

Abhilfe auf der Seite der Datenbank: mit `pg_dump --encoding=LATIN1` sichern und in eine neue
`UTF8`-Datenbank einspielen (vorher prüfen, welche Kodierung die Daten wirklich haben).
