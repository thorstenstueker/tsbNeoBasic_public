# tsbcsv – Referenz

## TsbCsvReader

Eigenschaften vor dem ersten Lesen setzen.

| Member | Bedeutung |
|---|---|
| `Shared Open(f As FolderItem, enc As TextEncoding = Nil)` | Datei lesen. Ohne `enc`: Byte-Reihenfolge-Marke, sonst UTF-8, wenn die Bytes gültiges UTF-8 sind, sonst Windows-1252. `IOException`, wenn die Datei fehlt |
| `Shared FromBytes(data As String, enc As TextEncoding = Nil)` | dasselbe für Bytes (Upload, Download) |
| `Constructor(text As String)` | Text aus dem Speicher |
| `Delimiter As String` | Trennzeichen, `""` = selbst finden (`;` Tabulator `\|` `,`); danach steht das gefundene darin. Die Excel-Zeile `sep=;` wird beachtet |
| `HasHeader As Boolean = True` | erste Zeile enthält die Spaltennamen |
| `Strict As Boolean = True` | meldet Text nach schließendem Anführungszeichen, offene Anführungszeichen und Zeilen mit anderer Spaltenzahl. `False`: nimmt, was da ist |
| `TrimFields As Boolean` | Leerraum um jedes Feld entfernen |
| `DecimalSeparator As String = ","` | für `NumberValue`: `","` oder `"."` |
| `NextRow() As Boolean` | nächste Zeile; Leerzeilen werden übersprungen |
| `Value(name)`, `Value(index)` | Feld nach Spaltenname oder Position ab 0. Unbekannter Name: Ausnahme; Position hinter dem Zeilenende: `""` |
| `NumberValue(name)`, `NumberValue(index)` | als Zahl; leer = 0; Tausendertrenner nur in Dreiergruppen, sonst Ausnahme |
| `Fields() As String()`, `FieldCount()`, `Headers() As String()` | alle Felder, ihre Zahl, die Spaltennamen |
| `ColumnIndex(name) As Integer` | Position oder -1; Groß- und Kleinschreibung egal |
| `LineNumber() As Integer` | Zeile der Datei, in der die aktuelle Zeile beginnt |
| `ToRowSet() As RowSet` | die übrigen Zeilen als `RowSet`, z. B. für Excel-Ausgabe und Berichte |
| `ImportInto(db, table, ownTransaction = True) As Integer` | fügt die übrigen Zeilen in eine Tabelle ein, Spaltennamen = Kopfzeile, leere Felder = NULL, alles oder nichts |
| `Shared IsUTF8(data As String) As Boolean` | sind die Bytes gültiges UTF-8 |

## TsbCsvWriter

| Member | Bedeutung |
|---|---|
| `Constructor(f As FolderItem)` | in eine Datei, eine vorhandene wird ersetzt |
| `Constructor()` | in den Speicher; Ergebnis mit `Text()` oder `Bytes()` |
| `Delimiter = ";"`, `DecimalSeparator = ","`, `LineEnding` (CR LF) | Form der Datei |
| `Encoding As TextEncoding` | `Nil` = UTF-8; z. B. `Encodings.WindowsANSI` für alte Programme |
| `ByteOrderMark As Boolean = True` | Kennung am Anfang; Excel braucht sie für Umlaute |
| `QuoteAll As Boolean` | jedes Feld in Anführungszeichen |
| `NullText As String` | Text für `Nil` und NULL |
| `ProtectFormulas As Boolean` | siehe Sicherheit |
| `WriteRow(ParamArray values As Variant)` | Text, Zahlen, Boolean, `Date`, `DateTime` (`2026-12-30 08:05:00`), `Nil` |
| `WriteFields(values() As String)` | eine Zeile aus Texten |
| `WriteRowSet(rs, header = True) As Integer` | alle Zeilen einer Abfrage mit Kopfzeile |
| `WriteRowSet(rs, headings() As String) As Integer` | mit eigenen Überschriften, auch ohne Zeilen |
| `Close()` | Datei abschließen; danach nimmt der Writer nichts mehr an |

`TsbCsvException` hat `LineNumber`.

## Sicherheit

Beginnt ein Text mit `=`, `+`, `-` oder `@`, führt eine Tabellenkalkulation ihn als Formel aus. Kommen die Daten von
fremden Benutzern und werden in Excel geöffnet, `ProtectFormulas = True` setzen: solche Texte bekommen ein `'` davor.
Der Standard ist aus, weil es die Daten ändert (`+49 …`). Zahlen bleiben immer unverändert.

## Grenzen

- Die ganze Datei liegt beim Lesen im Speicher.
- Ohne `enc` wird alles, was kein UTF-8 ist, als Windows-1252 gelesen. Andere Kodierungen angeben.
- Das Trennzeichen wird aus den ersten 20 Zeilen bestimmt. Bei Dateien ohne Kopfzeile, deren Zahlen Kommas haben, besser vorgeben.
- `WriteRowSet(rs)` schreibt bei einer Abfrage ohne Zeilen keine Kopfzeile, weil die Datenbank-Adds die Namen dann
  nicht liefern. Abhilfe: die Form mit eigenen Überschriften.
- `ImportInto` übergibt alle Werte als Text; die Datenbank wandelt sie um. Zahlen mit Komma und deutsche Datumsangaben
  vorher selbst umformen.

## Test

`tests/run-tests.sh` (`WINE=1` für Windows): 129 Prüfungen, darunter 500 zufällige Tabellen hin und zurück, dazu
der Vergleich mit dem `csv`-Modul von Python und Import und Export mit tsbsqlite.
