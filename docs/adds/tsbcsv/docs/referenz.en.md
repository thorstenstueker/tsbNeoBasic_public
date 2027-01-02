# tsbcsv – reference

## TsbCsvReader

Set properties before the first read.

| Member | Meaning |
|---|---|
| `Shared Open(f As FolderItem, enc As TextEncoding = Nil)` | read a file. Without `enc`: byte order mark, otherwise UTF-8 if the bytes are valid UTF-8, otherwise Windows-1252. `IOException` if the file is missing |
| `Shared FromBytes(data As String, enc As TextEncoding = Nil)` | the same for bytes (upload, download) |
| `Constructor(text As String)` | text from memory |
| `Delimiter As String` | delimiter, `""` = find it (`;` tab `\|` `,`); afterwards it contains the one found. The Excel line `sep=;` is honored |
| `HasHeader As Boolean = True` | the first line contains the column names |
| `Strict As Boolean = True` | reports text after a closing quotation mark, open quotation marks and lines with a different number of columns. `False`: takes what is there |
| `TrimFields As Boolean` | remove whitespace around every field |
| `DecimalSeparator As String = ","` | for `NumberValue`: `","` or `"."` |
| `NextRow() As Boolean` | next row; empty lines are skipped |
| `Value(name)`, `Value(index)` | field by column name or position from 0. Unknown name: exception; position past the end of the line: `""` |
| `NumberValue(name)`, `NumberValue(index)` | as a number; empty = 0; thousands separators only in groups of three, otherwise exception |
| `Fields() As String()`, `FieldCount()`, `Headers() As String()` | all fields, their number, the column names |
| `ColumnIndex(name) As Integer` | position or -1; upper and lower case do not matter |
| `LineNumber() As Integer` | line of the file in which the current row begins |
| `ToRowSet() As RowSet` | the remaining rows as a `RowSet`, e.g. for Excel output and reports |
| `ImportInto(db, table, ownTransaction = True) As Integer` | inserts the remaining rows into a table, column names = header line, empty fields = NULL, all or nothing |
| `Shared IsUTF8(data As String) As Boolean` | are the bytes valid UTF-8 |

## TsbCsvWriter

| Member | Meaning |
|---|---|
| `Constructor(f As FolderItem)` | into a file; an existing one is replaced |
| `Constructor()` | into memory; result with `Text()` or `Bytes()` |
| `Delimiter = ";"`, `DecimalSeparator = ","`, `LineEnding` (CR LF) | form of the file |
| `Encoding As TextEncoding` | `Nil` = UTF-8; e.g. `Encodings.WindowsANSI` for old programs |
| `ByteOrderMark As Boolean = True` | mark at the beginning; Excel needs it for umlauts |
| `QuoteAll As Boolean` | every field in quotation marks |
| `NullText As String` | text for `Nil` and NULL |
| `ProtectFormulas As Boolean` | see Security |
| `WriteRow(ParamArray values As Variant)` | text, numbers, Boolean, `Date`, `DateTime` (`2026-12-30 08:05:00`), `Nil` |
| `WriteFields(values() As String)` | one line from texts |
| `WriteRowSet(rs, header = True) As Integer` | all rows of a query with header line |
| `WriteRowSet(rs, headings() As String) As Integer` | with own headings, also without rows |
| `Close()` | finish the file; afterwards the writer accepts nothing more |

`TsbCsvException` has `LineNumber`.

## Security

If a text begins with `=`, `+`, `-` or `@`, a spreadsheet executes it as a formula. If the data come from
external users and are opened in Excel, set `ProtectFormulas = True`: such texts get a `'` in front.
The default is off because it changes the data (`+49 …`). Numbers always remain unchanged.

## Limits

- The whole file is in memory when reading.
- Without `enc`, everything that is not UTF-8 is read as Windows-1252. State other encodings.
- The delimiter is determined from the first 20 lines. For files without a header line whose numbers have commas, better specify it.
- `WriteRowSet(rs)` writes no header line for a query without rows, because the database Adds then do not
  deliver the names. Remedy: the form with own headings.
- `ImportInto` passes all values as text; the database converts them. Convert numbers with a comma and German dates
  yourself beforehand.

## Test

`tests/run-tests.sh` (`WINE=1` for Windows): 129 checks, including 500 random tables there and back, plus
the comparison with the Python `csv` module and import and export with tsbsqlite.
