# Werte

## Ergebnisse

| SQL-Typ | Wert (`Variant`) | Beispiel `StringValue` |
|---|---|---|
| `tinyint`, `smallint`, `int`, `bigint` | Integer (Int64, exakt) | `-9223372036854775808` |
| `real`, `float` | Double | `1.5` |
| `bit` | Boolean | `True` |
| `decimal`, `numeric` | Text mit allen Stellen der Skala (auch 38 Stellen exakt) | `1234.5678`, `-0.50` |
| `money`, `smallmoney` | Text ohne Nullen am Ende | `12.34`, `-922337203685477.5808` |
| `char`, `varchar`, `text` | Text, umgewandelt aus der Codepage der Sortierung | `Grüße` |
| `nchar`, `nvarchar`, `ntext`, `xml` | Text (UTF-8) | `😀 Ж` |
| `binary`, `varbinary`, `image`, CLR-Typen (`geography` …) | die Bytes (String ohne Kodierung) | |
| `date` | Text | `2026-11-28` |
| `time(n)` | Text, Bruchteil ohne Nullen am Ende | `23:59:58.5` |
| `datetime`, `smalldatetime`, `datetime2(n)` | Text | `2026-11-28 10:15:30.123` |
| `datetimeoffset(n)` | Text in der Ortszeit des Versatzes, mit Versatz | `2026-11-28 10:15:30.25 +01:00` |
| `uniqueidentifier` | Text in Großbuchstaben | `6F9619FF-8B86-D011-B42D-00C04FC964FF` |
| `sql_variant` | wie der enthaltene Typ | |
| `NULL` | `Nil` (`IsNull` True) | `""` |

`DateValue`/`DateTimeValue` einer Datums-Spalte funktionieren über den Text. Diese Formate sind
dieselben wie bei der früheren eingebauten Klasse (geprüft, Teil A des Tests).

**Codepages von `varchar`.** Aus der Sortierung der Spalte: UTF-8-Sortierungen (`…_UTF8`, ab SQL
Server 2019) als UTF-8, sonst die Windows-Codepage der Sprache (1250–1258, 874, Shift_JIS,
EUC-KR, GBK, Big5). Die alten SQL-Sortierungen mit Codepage 437 oder 850 werden als
windows-1252 gelesen (Umlaute können dort falsch erscheinen; Abhilfe: `nvarchar`).

## Parameter

| Wert im Programm | gesendet als | Hinweis |
|---|---|---|
| Integer (alle Breiten), `Color` | `bigint` | |
| `Double`, `Single` | `float` (genau derselbe Wert) | |
| `Boolean` | `bit` | |
| `String` (gültiges UTF-8) | `nvarchar(4000)` bzw. `nvarchar(max)` | |
| `String` (kein UTF-8), `MemoryBlock` | `varbinary(8000)` bzw. `varbinary(max)` | Bytes unverändert |
| `Date`, `DateTime` | Text `JJJJ-MM-TTTHH:MM:SS` | ISO 8601: gilt in jeder Sprache |
| `Currency` | Text `12.3456` | der Server wandelt in `money`/`decimal` |
| `Nil` | `NULL` | bei `?` als Literal |

Der Server wandelt den Parameter in den Typ der Spalte (wie bei jedem anderen Client).
Datumsangaben als Text, z. B. `"28.11.2026"`, deutet der Server nach Sprache und `DATEFORMAT` der
Sitzung. Eindeutig ist `"2026-11-28T10:15:30"` oder ein `Date`-Objekt.
