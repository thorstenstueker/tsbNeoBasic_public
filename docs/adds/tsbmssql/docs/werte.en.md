# Values

## Results

| SQL type | Value (`Variant`) | Example `StringValue` |
|---|---|---|
| `tinyint`, `smallint`, `int`, `bigint` | Integer (Int64, exact) | `-9223372036854775808` |
| `real`, `float` | Double | `1.5` |
| `bit` | Boolean | `True` |
| `decimal`, `numeric` | text with all digits of the scale (38 digits exact as well) | `1234.5678`, `-0.50` |
| `money`, `smallmoney` | text without trailing zeros | `12.34`, `-922337203685477.5808` |
| `char`, `varchar`, `text` | text, converted from the code page of the collation | `Grüße` |
| `nchar`, `nvarchar`, `ntext`, `xml` | text (UTF-8) | `😀 Ж` |
| `binary`, `varbinary`, `image`, CLR types (`geography` …) | the bytes (String without encoding) | |
| `date` | text | `2026-11-28` |
| `time(n)` | text, fraction without trailing zeros | `23:59:58.5` |
| `datetime`, `smalldatetime`, `datetime2(n)` | text | `2026-11-28 10:15:30.123` |
| `datetimeoffset(n)` | text in the local time of the offset, with offset | `2026-11-28 10:15:30.25 +01:00` |
| `uniqueidentifier` | text in upper case | `6F9619FF-8B86-D011-B42D-00C04FC964FF` |
| `sql_variant` | like the contained type | |
| `NULL` | `Nil` (`IsNull` True) | `""` |

`DateValue`/`DateTimeValue` of a date column work via the text. These formats are
the same as with the former built-in class (tested, part A of the test).

**Code pages of `varchar`.** From the collation of the column: UTF-8 collations (`…_UTF8`, from SQL
Server 2019) as UTF-8, otherwise the Windows code page of the language (1250–1258, 874, Shift_JIS,
EUC-KR, GBK, Big5). The old SQL collations with code page 437 or 850 are read as
windows-1252 (umlauts can appear wrong there; remedy: `nvarchar`).

## Parameters

| Value in the program | sent as | Note |
|---|---|---|
| Integer (all widths), `Color` | `bigint` | |
| `Double`, `Single` | `float` (exactly the same value) | |
| `Boolean` | `bit` | |
| `String` (valid UTF-8) | `nvarchar(4000)` or `nvarchar(max)` | |
| `String` (not UTF-8), `MemoryBlock` | `varbinary(8000)` or `varbinary(max)` | bytes unchanged |
| `Date`, `DateTime` | text `JJJJ-MM-TTTHH:MM:SS` | ISO 8601: valid in every language |
| `Currency` | text `12.3456` | the server converts to `money`/`decimal` |
| `Nil` | `NULL` | with `?` as a literal |

The server converts the parameter to the type of the column (as with any other client).
Dates given as text, e.g. `"28.11.2026"`, are interpreted by the server according to the language and `DATEFORMAT` of the
session. `"2026-11-28T10:15:30"` or a `Date` object is unambiguous.
