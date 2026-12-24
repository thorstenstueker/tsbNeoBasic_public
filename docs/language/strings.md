# Strings

A `String` is an immutable sequence of characters stored as UTF-8. String functions never
change a string in place; they return a new one. This page lists the string operations that
the compiler knows directly. Regular expressions, text streams and encodings in depth are part
of the [framework](../framework/strings-text.md).

## Characters and bytes

Most functions count **characters** (Unicode code points). Functions whose name ends in `B`
count **bytes** of the UTF-8 representation. For plain ASCII text both are the same.

```basic
Dim word As String = "Grüße"
Print Str(Len(word))       ' 5 characters
Print Str(LenB(word))      ' 7 bytes
```

A string may also carry arbitrary binary data (for example the result of `DecodeBase64` or of
a socket read). Use the byte functions (`LenB`, `MidB`, `LeftB`, `InStrB`, `AscB`, `ChrB`, …)
for such data; the character functions assume valid UTF-8.

Positions are **1-based** in the classic functions (`Mid`, `InStr`, `NthField`) and
**0-based** in the method forms `IndexOf` and `Middle`.

## Two calling styles

Most functions exist as a global function and as a method on the string value. The method form
passes the string as the first argument:

```basic
Dim s As String = "tsbNeoBasic"
Print Uppercase(s)          ' TSBNEOBASIC
Print s.Uppercase           ' the same
Print Left(s, 3)            ' tsb
Print s.Left(3)             ' the same
```

Methods can be chained: `name.Trim.Lowercase`.

## Reference

In the table, *s* is the string, *n* a count, *pos* a position.

### Length and access

| Global function | Method | Result |
|-----------------|--------|--------|
| `Len(s)` | `s.Len`, `s.Length` | number of characters |
| `LenB(s)` | `s.LenB`, `s.Bytes` | number of bytes |
| `Left(s, n)` | `s.Left(n)` | the first *n* characters |
| `Right(s, n)` | `s.Right(n)` | the last *n* characters |
| `Mid(s, pos [, n])` | `s.Mid(pos [, n])` | *n* characters from 1-based *pos* (to the end without *n*) |
| – | `s.Middle(pos [, n])` | like `Mid`, but *pos* is 0-based |
| `LeftB`, `RightB`, `MidB` | the same names; `s.LeftBytes(n)`, `s.RightBytes(n)`, `s.MiddleBytes(pos [, n])` (0-based *pos*) | byte-based variants |
| `Asc(s)` | `s.Asc` | code point of the first character (0 for "") |
| `AscB(s)` | `s.AscB`, `s.AscByte` | value of the first byte |
| `Chr(code)` | – | the character with that code point |
| `ChrB(byte)` | – | a one-byte string |
| – | `s.Codepoints` | `Integer()` array of all code points |
| – | `s.IsEmpty`, `s.Empty` | `True` for `""` |

```basic
Dim code As String = "AB-1234"
Print Left(code, 2)          ' AB
Print Mid(code, 4)           ' 1234
Print Mid(code, 4, 2)        ' 12
Print code.Middle(3, 2)      ' 12  (0-based)
Print Str(Asc("A"))          ' 65
Print Chr(8364)              ' €
```

Out-of-range counts and positions are clamped: `Left("abc", 10)` is `"abc"`,
`Mid("abc", 9)` is `""`.

### Searching

| Global function | Method | Result |
|-----------------|--------|--------|
| `InStr([start,] s, find)` | `s.InStr([start,] find)` | 1-based position of *find*, 0 if absent |
| `InStrB([start,] s, find)` | `s.InStrB([start,] find)` | byte position, case-sensitive |
| `InStrRev(s, find[, start])` | `s.InStrRev(find[, start])` | position of the last *find*, 0 if absent; only the first *start* characters are searched |
| – | `s.IndexOf([start,] find)` | 0-based position, -1 if absent; *start* is 0-based |
| – | `s.LastIndexOf([start,] find)` | 0-based position of the last *find*, -1 if absent; *start* is the last character looked at |
| – | `s.IndexOfBytes([start,] find)` | the same in bytes, case-sensitive |
| – | `s.Contains(find)` | `True` if *find* occurs |
| – | `s.BeginsWith(prefix)` | `True` if *s* starts with *prefix* |
| – | `s.EndsWith(suffix)` | `True` if *s* ends with *suffix* |

All character-based searches **ignore case**:

```basic
Dim sentence As String = "Hello World"
Print Str(InStr(sentence, "world"))       ' 7
Print Str(InStr(8, sentence, "o"))        ' 8
Print Str(sentence.IndexOf("o"))          ' 4
Print Str(sentence.IndexOf(5, "o"))       ' 7
Print Str(sentence.Contains("WORLD"))     ' True
Print Str(sentence.BeginsWith("hell"))    ' True
```

For a case-sensitive search use `InStrB`, which compares bytes.

### Changing case and trimming

| Global function | Method | Result |
|-----------------|--------|--------|
| `Uppercase(s)` | `s.Uppercase` | all letters upper case |
| `Lowercase(s)` | `s.Lowercase` | all letters lower case |
| `TitleCase(s)` | `s.TitleCase` | first letter of each word upper case, the rest lower case |
| `Trim(s)` | `s.Trim` | white space removed at both ends |
| `LTrim(s)` | `s.LTrim`, `s.TrimLeft` | … at the start |
| `RTrim(s)` | `s.RTrim`, `s.TrimRight` | … at the end |

```basic
Print TitleCase("the old man and the sea")   ' The Old Man And The Sea
Print "[" + "  padded  ".Trim + "]"          ' [padded]
```

### Replacing

| Global function | Method | Result |
|-----------------|--------|--------|
| `Replace(s, find, with)` | `s.Replace(find, with)` | first occurrence replaced |
| `ReplaceAll(s, find, with)` | `s.ReplaceAll(find, with)` | every occurrence replaced |
| `ReplaceLineEndings(s, eol)` | `s.ReplaceLineEndings(eol)` | CR LF, CR and LF all replaced by *eol* |

*find* is matched without regard to case:

```basic
Print ReplaceAll("Cat, cat, CAT", "cat", "dog")   ' dog, dog, dog
Dim unix As String = ReplaceLineEndings(fileText, EndOfLine.Unix)
```

### Fields, splitting and joining

| Global function | Method | Result |
|-----------------|--------|--------|
| `NthField(s, sep, n)` | `s.NthField(sep, n)` | the *n*-th field (1-based), "" if there is none |
| `CountFields(s, sep)` | `s.CountFields(sep)` | number of fields (0 for "") |
| `Split(s [, sep])` | `s.Split([sep])` | `String()` array of fields |
| `Join(array [, sep])` | – | the elements joined with *sep* |
| `NthFieldB`, `CountFieldsB`, `SplitB` | the same names; `s.NthFieldBytes`, `s.CountFieldsBytes`, `s.SplitBytes` | byte-based, for binary data |

The separator is matched without regard to case and defaults to a single space for `Split`
and `Join`. Empty fields are kept.

```basic
Dim record As String = "Lagos;Nigeria;Africa"
Print NthField(record, ";", 2)             ' Nigeria
Print Str(CountFields(record, ";"))        ' 3
Dim cols() As String = record.Split(";")
Print Join(cols, " | ")                    ' Lagos | Nigeria | Africa
```

### Comparing strings

| Expression | Result |
|------------|--------|
| `a = b`, `a < b`, … | case-insensitive comparison |
| `StrComp(a, b, mode)` | -1, 0 or 1; *mode* 0 compares bytes (case-sensitive), any other value compares without regard to case |
| `a.Compare(b [, mode])` | like `StrComp(a, b, mode)`; *mode* defaults to case-insensitive |

```basic
If answer = "YES" Then Print "accepted"          ' also accepts "yes", "Yes"
If StrComp(password, stored, 0) = 0 Then Print "exact match"
```

Case folding covers all Unicode letters (`"Ärger" = "ärger"` is `True`).

### Numbers and text

| Function | Result |
|----------|--------|
| `Str(number)`, `CStr(number)`, `number.ToString` | number as text (see below) |
| `Str(number, pattern)`, `Format(number, pattern)` | number formatted with a pattern |
| `Val(s)`, `CDbl(s)`, `s.ToDouble` | leading number in *s* as `Double`; 0 if there is none |
| `s.ToInteger`, `s.ToInt64` | the same, as `Integer`; exact over the whole range |
| `IsNumeric(s)` | `True` if the whole (trimmed) string is a number |
| `Hex(n)`, `Oct(n)`, `Bin(n)` | integer as hexadecimal (upper case), octal, binary text |
| `n.ToHex`, `n.ToOctal`, `n.ToBinary` | the same as methods |

`Str` of a floating-point value prints integral values without decimals and otherwise up to 7
significant digits; very large or small values use exponent notation:

```basic
Print Str(2.0)            ' 2
Print Str(1 / 3)          ' 0.3333333
Print Str(1234567.891)    ' 1234568
Print Str(1e20)           ' 1e+20
Print Str(True)           ' True
```

`Val` reads an optional sign, digits, a decimal point and an exponent from the start of the
string and ignores the rest. The prefixes `&h`, `&b` and `&o` are understood. Only `.` is
accepted as decimal separator. A `Double` holds whole numbers up to 2^53 (about
9 × 10^15) exactly; assigned directly to an `Int64`, `UInt64` or `Integer` (`Dim n As Integer = Val(s)`),
`Val` is exact beyond that too.

```basic
Print Str(Val("42 apples"))   ' 42
Print Str(Val("&hFF"))        ' 255
Print Str(Val("apples"))      ' 0
```

`Format` patterns:

| Character | Meaning |
|-----------|---------|
| `0` | a digit, padded with 0 |
| `#` | a digit, omitted when not needed |
| `.` | decimal point |
| `,` | thousands grouping (in the integer part) |
| `%` | multiply by 100 and show `%` |
| `+`, `-` | explicit sign |
| `;` | separates the patterns for positive; negative; zero values |
| anything else | copied as is (text before and after the number pattern) |

```basic
Print Format(1234.5, "#,##0.00")    ' 1,234.50
Print Format(7, "000")              ' 007
Print Format(0.256, "0.0%")         ' 25.6%
Print Format(-12, "0;(0)")          ' (12)
Print Format(3.14159, "0.00")       ' 3.14
```

Formatting uses `.` and `,` regardless of the system locale.

### Encoding helpers

| Function | Result |
|----------|--------|
| `EncodeBase64(s)`, `DecodeBase64(s)` | Base64 |
| `EncodeHex(s)`, `DecodeHex(s)` | hexadecimal byte notation (`"AB"` ↔ `"4142"`) |
| `EncodeURLComponent(s)`, `DecodeURLComponent(s)` | percent encoding |
| `DefineEncoding(s, enc)`, `ConvertEncoding(s, enc)` | bytes in another encoding to text and back (see below) |

## Line endings

`EndOfLine` is the platform's line ending (LF on Linux and macOS, CR LF on Windows).
`EndOfLine.Unix` (LF), `EndOfLine.Windows` (CR LF) and `EndOfLine.Macintosh` (CR) are fixed.

```basic
Dim report As String = "Total: 3" + EndOfLine + "Done"
```

## Text encodings

Text inside a program is always UTF-8. Other encodings are converted at the edges:

* `DefineEncoding(bytes, enc)` reads `bytes` as text in the encoding `enc` and returns it as
  UTF-8 text.
* `ConvertEncoding(text, enc)` returns the bytes of `text` in the encoding `enc`, for example to
  write them to a file, a socket or a device. Characters that the encoding cannot represent
  become `?`. Work on the result with the byte functions (`LenB`, `MidB`, `AscB`, …).

```basic
Dim latin As String = ConvertEncoding("Grüße", Encodings.WindowsANSI)
Print Str(LenB(latin))                                   ' 5
Print DefineEncoding(latin, Encodings.WindowsANSI)       ' Grüße
```

Encodings are named by their internet names (`TextEncoding.InternetName`), for example
`UTF-8`, `ISO-8859-1`, `windows-1252`, `macintosh`, `UTF-16`, `UTF-16BE`, `UTF-32`,
`Shift_JIS`; the WHATWG encoding labels are understood. `UTF-16` and `UTF-32` without `BE` are
little endian; when reading UTF-16, a byte order mark decides. An unknown name, and UTF-8
itself, leave the string unchanged.

> **Difference:** a string does not remember an encoding. `DefineEncoding` converts at once,
> and a string that holds the result of `ConvertEncoding` is just a sequence of bytes.

## Strings are values

Because strings are immutable, passing them around never creates surprising side effects:

```basic
Dim a As String = "x"
Dim b As String = a
b = b + "y"
Print a       ' x
```

Building a long string from many pieces is efficient when the pieces are collected in an array
and joined once:

```basic
Dim lines() As String
For i As Integer = 1 To 1000
  lines.Append "line " + Str(i)
Next
Dim text As String = Join(lines, EndOfLine)
```

## Strings and Nil

A string is never `Nil`; its "no value" state is `""`. Comparing a string with `Nil` does not
compile.
