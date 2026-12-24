# Strings and text

* [How strings work](#how-strings-work)
* [String functions](#string-functions)
* [String methods](#string-methods)
* [Line endings](#line-endings)
* [Number formatting](#number-formatting)
* [Encoding and decoding](#encoding-and-decoding)
* [Text encodings](#text-encodings)
* [Regular expressions](#regular-expressions)

---

## How strings work

`String` values are immutable, reference-counted sequences of **UTF-8** bytes. Functions without
a `B` suffix (`Len`, `Mid`, `Left`, …) count **characters**; the `B` variants (`LenB`, `MidB`,
`LeftB`, …) count **bytes**. A String can also hold arbitrary binary data (for example the
result of `Crypto.SHA256` or the content of a binary file); use the byte functions for such data.

String comparison with `=`, `<`, `>` is **case-insensitive**, as in API 1. Use
`StrComp(a, b, 0)` or `a.Compare(b, 0)` for a case-sensitive comparison.

The classic functions use **1-based** positions (`Mid(s, 1, 3)` returns the first three
characters). The 2019r2 methods (`IndexOf`, `Middle`) use **0-based** positions.

---

## String functions

Global functions, handled directly by the compiler.

### Length and parts

| Function | Description |
|----------|-------------|
| `Len(s)` | Number of characters. |
| `LenB(s)` | Number of bytes. |
| `Left(s, n)`, `Right(s, n)` | First / last `n` characters. |
| `Mid(s, start[, length])` | Characters from 1-based `start`; without `length` up to the end. |
| `LeftB`, `RightB`, `MidB` | Same, in bytes. |
| `NthField(s, separator, n)` | The `n`-th field (1-based) of `s` split at `separator`. |
| `CountFields(s, separator)` | Number of fields. |
| `NthFieldB`, `CountFieldsB` | Byte-based (case-sensitive) variants. |
| `Split(s[, separator])` | Array of fields (default separator: a space). `Split(s, "")` splits into characters. |
| `SplitB(s[, separator])` | Byte-based split. |
| `Join(parts()[, separator])` | Joins a String array (default separator: a space). |

### Searching and replacing

| Function | Description |
|----------|-------------|
| `InStr([start,] s, find)` | 1-based position of `find` (case-insensitive), 0 if not found. |
| `InStrB([start,] s, find)` | Byte position, case-sensitive. |
| `Replace(s, find, replacement)` | Replaces the first occurrence (case-insensitive search). |
| `ReplaceAll(s, find, replacement)` | Replaces all occurrences. |
| `ReplaceLineEndings(s, eol)` | Converts CR LF, CR and LF to `eol`. |
| `StrComp(a, b, mode)` | -1, 0 or 1; `mode` 0 = binary (case-sensitive), otherwise case-insensitive. |

### Case and whitespace

| Function | Description |
|----------|-------------|
| `Uppercase(s)`, `Lowercase(s)`, `TitleCase(s)` | Change case. |
| `Trim(s)`, `LTrim(s)`, `RTrim(s)` | Remove leading/trailing whitespace. |

### Characters and codes

| Function | Description |
|----------|-------------|
| `Chr(code)` | Character with a Unicode code point. |
| `ChrB(byte)` | A single byte. |
| `Asc(s)` | Code point of the first character. |
| `AscB(s)` | Value of the first byte. |

### Conversion

| Function | Description |
|----------|-------------|
| `Str(value)`, `CStr(value)` | Number or Boolean as text. Doubles print up to 7 significant digits. |
| `Str(value, pattern)` | Same as `Format(value, pattern)`. |
| `Format(number, pattern)` | Formatted number, see [Number formatting](#number-formatting). |
| `Val(s)`, `CDbl(s)` | Leading number of `s` as Double; trailing text is ignored; `&h…` hex prefixes are understood. |
| `IsNumeric(s)` | `True` if `s` is a number. |
| `Hex(n)`, `Oct(n)`, `Bin(n)` | Integer in base 16 / 8 / 2. |

`DefineEncoding(s, enc)` turns bytes in the encoding `enc` into UTF-8 text;
`ConvertEncoding(s, enc)` returns the bytes of a text in the encoding `enc` (see
[Text encodings](#text-encodings)).

---

## String methods

Every String value also has methods. Most of them are another spelling of the global
functions (`s.Len` = `Len(s)`, `s.Mid(2, 3)` = `Mid(s, 2, 3)`, `s.NthField(",", 2)`, …);
the following are specific to the method form:

| Method | Description |
|--------|-------------|
| `s.Length`, `s.Bytes` | Number of characters. |
| `s.IndexOf([start,] find)` | **0-based** position of `find`, -1 if not found. |
| `s.LastIndexOf([start,] find)` | **0-based** position of the last `find`, -1 if not found; `start` is the last character looked at. `path.Left(path.LastIndexOf("/"))` is the folder of a path. |
| `s.Contains(find)` | `True` if `find` occurs (case-insensitive). |
| `s.BeginsWith(prefix)`, `s.EndsWith(suffix)` | Prefix / suffix test. |
| `s.Middle(start[, length])` | Like `Mid`, with a 0-based start. |
| `s.Compare(other[, mode])` | Like `StrComp`; default mode is case-insensitive. |
| `s.TrimLeft`, `s.TrimRight` | Same as `LTrim`, `RTrim`. |
| `s.Field(sep, n)`, `s.LastField(sep, n)` | Same as `NthField`. |
| `s.ToInteger`, `s.ToInt64`, `s.ToDouble` | Numeric value. |
| `s.ToString`, `s.ToText` | The string itself. |
| `s.Empty`, `s.IsEmpty` | `True` for "". |
| `s.Characters` | Array of single characters. |
| `s.Codepoints` | Array of the Unicode code points. |
| `s.ReplaceB(find, repl)`, `s.ReplaceAllB(find, repl)` | Byte-based replace. |

Shared members of the type names:

| Member | Description |
|--------|-------------|
| `String.FromCodePoint(cp)` | Character with a code point. |
| `String.ChrByte(b)` | A single byte. |
| `Text.Join(items(), separator)` | Joins an array. |
| `Text.FromUnicodeCodepoint(cp)` | Character with a code point. |
| `Text.Empty` | "". |
| `Text.FromCString(p, enc)` | String from a zero-terminated buffer at `p`. |

```basic
Var line As String = "2025-04-07;Graz;12.5"
Var parts() As String = line.Split(";")
Print parts(1)                          // Graz
Print Str(line.IndexOf("Graz"))         // 11
If line.BeginsWith("2025") Then Print "this year"
Print Uppercase(NthField(line, ";", 2)) // GRAZ
```

---

## Line endings

| Expression | Value |
|------------|-------|
| `EndOfLine` | The line ending of the platform the program runs on. |
| `EndOfLine.Windows` | CR LF |
| `EndOfLine.Unix` | LF |
| `EndOfLine.Macintosh` | CR |

```basic
Var normalized As String = ReplaceLineEndings(fileText, EndOfLine.Unix)
Var rows() As String = normalized.Split(EndOfLine.Unix)
```

---

## Number formatting

`Format(number, pattern)` (and `Str(number, pattern)`) formats a number with a pattern made
of these characters:

| Character | Meaning |
|-----------|---------|
| `0` | A digit, padded with 0. |
| `#` | A digit, omitted if not needed. |
| `.` | Decimal point. |
| `,` | Thousands grouping (in the integer part). |
| `%` | Multiplies by 100 and shows a percent sign. |
| `+`, `-` | Shows the sign at this place. |
| `\x` | The literal character `x`. |
| other text | Copied literally. |

Up to three sections separated by `;` give the patterns for positive, negative and zero
values.

```basic
Print Format(1234.5, "#,##0.00")       // 1,234.50
Print Format(0.256, "0.0%")            // 25.6%
Print Format(-3, "0;(0);zero")         // (3)
Print Format(7, "000")                 // 007
```

---

## Encoding and decoding

| Function | Description |
|----------|-------------|
| `EncodeBase64(s)` | Base64 text of the bytes of `s`. |
| `DecodeBase64(s)` | The bytes back. |
| `EncodeHex(s)` | Hexadecimal text (two digits per byte). |
| `DecodeHex(s)` | The bytes back. |
| `EncodeURLComponent(s)` | Percent-encoded text for URLs. |
| `DecodeURLComponent(s)` | Decodes it. |

```basic
Var digest As String = Crypto.SHA1("hello")
Print EncodeHex(digest)
Print "https://example.org/search?q=" + EncodeURLComponent("rock & roll")
```

---

## Text encodings

All text inside a program is UTF-8. Text in other encodings is converted when it enters or
leaves the program:

* `DefineEncoding(bytes, enc)` decodes bytes in `enc` into UTF-8 text.
* `ConvertEncoding(text, enc)` encodes text into the bytes of `enc`; characters the encoding
  cannot represent become `?`.
* `TextInputStream` (with an encoding given to `Open`, set in `Encoding`, or passed to `Read`,
  `ReadLine`, `ReadAll`) decodes what it reads; `TextOutputStream` (with an encoding given to
  `Create` or set in `Encoding`) encodes what it writes. Without an encoding both use the bytes
  as they are (UTF-8).
* `BinaryStream.Read(count, enc)` decodes the bytes read when `enc` is given.
* `TextEncoding.ConvertDataToText` and `ConvertTextToData` do the same for a `MemoryBlock`.

Encodings are identified by their internet name (`UTF-8`, `ISO-8859-1`, `windows-1252`,
`macintosh`, `UTF-16`, `UTF-16BE`, `UTF-32`, `UTF-32BE`, `Shift_JIS`, and the other WHATWG
encoding labels). `UTF-16` and `UTF-32` without `BE` are written little endian and without a
byte order mark; when UTF-16 is read, a byte order mark decides. An unknown name (and UTF-8)
leaves the bytes unchanged.

Not converted: the encoding argument of the socket methods (`Read`, `ReadAll`, `Lookahead`) and
of `MemoryBlock.StringValue` is ignored, and database text is expected to be UTF-8.

> **Note:** `TextInputStream.ReadLine` splits at the byte LF (10). For UTF-16 and UTF-32 files
> read the whole text with `ReadAll` and split it with `Split(text, EndOfLine…)` instead.

### Encodings module

`Encodings.UTF8`, `Encodings.ASCII`, `Encodings.ISOLatin1`, `Encodings.WindowsANSI`,
`Encodings.MacRoman`, `Encodings.UTF16` return `TextEncoding` objects.

### TextEncoding

| Member | Signature | Description |
|--------|-----------|-------------|
| InternetName | `Property InternetName As String` | IANA name, e.g. "UTF-8". |
| UTF8, ASCII, UTF16 | `Shared Function UTF8() As TextEncoding` … | Encoding objects (namespaced style). |
| FromIANAName | `Shared Function FromIANAName(n As String) As TextEncoding` | Encoding by name. |
| ConvertDataToText | `Function ConvertDataToText(data As MemoryBlock, allowLossyConversion As Boolean = False) As String` | The bytes as String. |
| ConvertTextToData | `Function ConvertTextToData(t As String, allowLossyConversion As Boolean = False) As MemoryBlock` | The String as bytes. |
| Chr | `Function Chr(code As Integer) As String` | Character with a Unicode code point (the same for every encoding). |
| Equals | `Function Equals(other As TextEncoding) As Boolean` | Same name. |

---

## Regular expressions

Regular expressions use a PCRE-like syntax with back-references and look-around. **Offsets
are byte offsets**, as in API 1.

### RegEx

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor()` | New expression with default options. |
| SearchPattern | `Property SearchPattern As String` | The pattern. |
| ReplacementPattern | `Property ReplacementPattern As String` | Replacement text; `\1` or `$1` insert groups, `\n`/`\r` line breaks. |
| SearchStartPosition | `Property SearchStartPosition As Integer` | Byte offset where the next `Search` starts; updated after every match. |
| Options | `Property Options As RegExOptions` | Matching options. |
| Search | `Function Search(targetString As String) As RegExMatch` | First match from `SearchStartPosition`, or `Nil`. |
| Search | `Function Search(targetString As String, searchStartPosition As Integer) As RegExMatch` | Search from a given offset. |
| Search | `Function Search() As RegExMatch` | Next match in the previous target. |
| Replace | `Function Replace(targetString As String, searchStartPosition As Integer = 0) As String` | Replaces the first match, or all matches when `Options.ReplaceAllMatches` is `True`. |
| Replace | `Function Replace() As String` | Replace in the previous target. |

An invalid pattern raises `RegExException`.

### RegExOptions

| Property | Default | Description |
|----------|---------|-------------|
| CaseSensitive | `False` | Distinguish upper and lower case. |
| DotMatchAll | `False` | `.` also matches line breaks. |
| Greedy | `True` | Quantifiers match as much as possible. |
| MatchEmpty | `True` | Allow empty matches. |
| ReplaceAllMatches | `False` | `Replace` replaces every match. |
| TreatTargetAsOneLine | `False` | `^`/`$` match only at the start/end of the whole text. |
| StringBeginIsLineBegin, StringEndIsLineEnd, LineEndType | – | Accepted for compatibility. |

### RegExMatch

| Member | Signature | Description |
|--------|-----------|-------------|
| SubExpressionCount | `Function SubExpressionCount() As Integer` | Number of groups including the whole match (group 0). |
| SubExpressionString | `Function SubExpressionString(index As Integer) As String` | Text of a group ("" if it did not take part). |
| SubExpressionStartB | `Function SubExpressionStartB(index As Integer) As Integer` | Byte offset of a group. |
| Replace | `Function Replace() As String` / `Function Replace(replacementPattern As String) As String` | The replacement text for this match. |

### Example

```basic
// collect all e-mail-like words
Var re As New RegEx
re.SearchPattern = "([\w.]+)@([\w.]+)"
Var text As String = "Ask anna@example.org or tom@test.net"
Var m As RegExMatch = re.Search(text)
While m <> Nil
  Print m.SubExpressionString(1) + " at " + m.SubExpressionString(2)
  m = re.Search
Wend

// reformat dates
Var d As New RegEx
d.SearchPattern = "(\d{4})-(\d{2})-(\d{2})"
d.ReplacementPattern = "$3.$2.$1"
d.Options.ReplaceAllMatches = True
Print d.Replace("from 2025-01-02 to 2025-02-03")   // from 02.01.2025 to 03.02.2025
```
