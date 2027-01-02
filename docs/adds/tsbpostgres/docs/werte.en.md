# Values and names

The connector exchanges all values in PostgreSQL's **text format**. Only binary data (`bytea`) is
sent to the server as bytes. This document describes both directions.

## From the server into the program

The type of the value in the `Variant` (`rs.Column(…).Value`) depends on the type of the column:

| PostgreSQL type | Value in the program | Example |
|---|---|---|
| `bool` | Boolean | `True` |
| `int2`, `int4`, `int8`, `oid` | Integer (64 bit), exact up to ±9223372036854775807 | `5000000000` |
| `float4`, `float8` | Double; also NaN, +Infinity, −Infinity | `0.30000000000000004` |
| `bytea` | String with the bytes, without encoding | 3 bytes `00 FF 41` |
| `timestamptz` | text in the session's time zone, **without** a time zone indication | `2024-02-29 12:14:15.5` |
| `NULL` (any type) | Nil, `IsNull` = True | |
| all others | text (UTF-8) as from the server | see below |

Text as from the server, e.g.:

| Type | Text |
|---|---|
| `numeric` | `123.456` (exact; `DoubleValue` rounds, `StringValue` does not) |
| `text`, `varchar` | as stored; `char(3)` padded with spaces: `c  ` |
| `date` | `2024-02-29` |
| `time` | `13:14:15` |
| `timestamp` | `2024-02-29 13:14:15.5` (fraction only if present) |
| `interval` | `1 day 02:00:00` |
| `uuid` | `a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11` |
| `json` | exactly as stored: `{"a":1}` |
| `jsonb` | normalised: `{"a": 1}` |
| arrays | `{1,2}` |
| `inet` | `10.0.0.1` |
| `money` | according to the server's `lc_monetary`, e.g. `$12.34` |

The accessors of `DatabaseColumn` convert further: `IntegerValue`/`Int64Value`, `DoubleValue`,
`BooleanValue`, `DateValue`, `DateTimeValue`, `CurrencyValue`, `StringValue`. Thus
`DateTimeValue` of `2024-02-29 12:14:15.5` returns the point in time 12:14:15.

### Date and time

- `date`, `time`, `timestamp`: text in ISO format, because the connector sets `DateStyle = ISO, MDY`.
  Do not change it in the session, otherwise `DateValue`/`DateTimeValue` no longer fit.
- `timestamptz`: PostgreSQL converts into the session's time zone (`SET TimeZone = …`, otherwise
  that of the server). The connector omits the time zone indication (`+01`, `+05:30`) so that
  `DateTimeValue` can read the text. The fraction of a second remains. An appended ` BC` also
  remains.
- If you need the time zone: output it in SQL, e.g. `to_char(ts, 'YYYY-MM-DD HH24:MI:SSOF')`, or
  `SET TimeZone = 'UTC'` and treat it as UTC.

Difference from the built-in class: it pads the fraction of `timestamp` to 6 digits
(`…15.500000`) and omits it for `timestamptz`.

### Numbers

- `int8` is read digit by digit. `Val` would lose digits from 2^53 on.
- `float4`/`float8` are read with `Val`. The server sends the shortest exact representation (since
  PostgreSQL 12), so exactly the stored value arrives.
- `numeric` remains text because no tsbNeoBasic type holds all digits. For amounts of money use
  `CurrencyValue` (4 decimal places) or the text itself.

### Binary data

`bytea` arrives as a String with the bytes, without encoding. Into a `MemoryBlock`:

```basic
Dim s As String = rs.Column("bild").StringValue
Dim mb As New MemoryBlock(s.LenB)
If s.LenB > 0 Then mb.StringValue(0, s.LenB) = s
```

Both output formats of the server (`bytea_output = hex` and `escape`) are read.

## From the program to the server (parameters)

Parameters `$1, $2, …` go to the server **without a type specification** (type OID 0). PostgreSQL
takes the type from the statement: in `WHERE n = $1`, `$1` has the type of column `n`, in
`VALUES ($1)` the type of the target column. This is the same behaviour as with the built-in class
and with psql. Consequences:

- A number into a text column works (`7` → `'7'`), text with digits into a number column too
  (`"6"` → `6`).
- Where the type does not follow from the statement, the server reports „could not determine data
  type of parameter $1“. Then specify a type: `SELECT $1::int + 1`, `pg_typeof($1::text)`.

This is how every value is sent:

| Value | sent as |
|---|---|
| Nil | NULL |
| Boolean | `true` / `false` |
| Integer, Int32, Int64, Color | integer |
| Single, Double | text with so many digits that exactly the same value arrives; NaN, `Infinity`, `-Infinity` |
| Currency | text of the amount |
| String with valid UTF-8 | text |
| String that is not valid UTF-8 (bytes) | `bytea` (binary) |
| `MemoryBlock` | `bytea` (binary) |
| `Date`, `DateTime` | `YYYY-MM-DD HH:MM:SS` (without time zone) |
| other | `StringValue` of the value |

With `Bind(index, wert, typ)` or `BindType` the kind can be forced, see
[referenz.en.md](referenz.en.md#tsbpgpreparedstatement-inherits-postgresqlpreparedstatement).
`SQLITE_BLOB` sends every value as bytes.

**Texts:** tsbNeoBasic holds every text with an encoding internally as UTF-8. The connector
therefore sends the bytes unchanged. A text that was created from Latin-1 with
`DefineEncoding(…, Encodings.ISOLatin1)` is already UTF-8.

**`Date`/`DateTime`** are sent without a time zone. In a `timestamptz` column the value applies in
the session's time zone.

## Names in SQL

### Names given by the program

`AddRow`, `InsertRecord`, `Listen`, `StopListening`, `Notify` and the column name in a
`DatabaseRow` for `AddRow` are treated **as in SQL**:

| Given | in SQL | matches |
|---|---|---|
| `Kunde` (letters, digits, `_`, `$`, not starting with a digit, at most 63 bytes) | `Kunde` | `kunde` (the server converts to lower case) |
| `"Kunde"` (already in quotation marks) | `"Kunde"` | exactly `Kunde` |
| `Mixed Case`, `größe`, `a-b` (other) | `"Mixed Case"` | exactly this name |

A table created with `CREATE TABLE Kunde (…)` is called `kunde` on the server;
`AddRow("Kunde", …)` and `AddRow("kunde", …)` both match it. A column created with `"Wert"` can
only be reached by `AddRow` with `row.Column("""Wert""") = …`.

A table name with schema (`lager.artikel`) counts in `AddRow` as **one** name with a dot and is
quoted. For tables outside the `search_path`, therefore use `ExecuteSQL` with `INSERT`.

### Names from results

Column names in results are exactly those of the server. `EditRow`/`SaveRow` always put them in
quotation marks so that exactly this column is changed. They take the table as it stands in the
query.

### Dynamic SQL

Always pass values as parameters `$n`, never insert them into the SQL text. For names that are only
determined at run time, use `TsbPgSupport.QuoteIdent(name)`:

```basic
db.ExecuteSQL("DELETE FROM " + TsbPgSupport.QuoteIdent(tabelle) + " WHERE id = $1", id)
```

## Connection encoding

**Databases in the `UTF8` encoding are supported.** On the connection the connector works only with
UTF-8 (`client_encoding = UTF8`); a different client encoding cannot be set. Do not change
`SET client_encoding` in the session.

Databases with another real encoding (`LATIN1`, `WIN1252` …) also work technically because the
server converts (checked with `LATIN1`). Characters that do not exist there are rejected by the
server on writing (`22P05`, e.g. `€` in a `LATIN1` database). They are, however, not part of the
supported scope.

**Caution with old databases:** older databases may have been created in a different format, above
all with `SQL_ASCII`. In it the server stores only bytes without knowing which encoding they have.
If umlauts are stored there in Latin-1 or Windows-1252, the server cannot convert them to UTF-8, and
reading fails with „invalid byte sequence for encoding "UTF8"“. Such databases cannot be used with
the connector. An `SQL_ASCII` database containing only ASCII or only UTF-8, on the other hand,
works.

This does not depend on the version of the server but on how the database was created: new databases
inherit the server's encoding, and `initdb` takes it from the system's locale (nowadays almost
always UTF-8). `SQL_ASCII` still arises today if `initdb` ran with the locale `C`/`POSIX` without
`-E UTF8` or a database was created with `ENCODING 'SQL_ASCII'`. When moving to a new server
(`pg_dump`, `pg_upgrade`), a database keeps its encoding. Check:

```sql
SELECT datname, pg_encoding_to_char(encoding) FROM pg_database;
```

Remedy on the database side: back up with `pg_dump --encoding=LATIN1` and load into a new `UTF8`
database (first check which encoding the data really has).
