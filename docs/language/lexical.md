# Lexical structure

This page describes how source text is split into tokens: comments, lines, identifiers,
literals and keywords.

## Lines and statements

Source code is line-oriented. Each statement occupies one line; the end of the line ends the
statement. Blank lines and indentation have no meaning (indent for readability).

There is no statement separator character. In particular, a colon does **not** separate two
statements; it builds a `Pair` (see [operators.md](operators.md#the-pair-operator)).

```basic
Dim total As Integer = 0
total = total + 5
```

## Comments

Three comment forms are recognised. Each one runs to the end of the line.

| Form | Example |
|------|---------|
| apostrophe | `' remember the last value` |
| double slash | `// remember the last value` |
| `Rem` keyword | `Rem remember the last value` |

```basic
Dim retries As Integer = 3   ' how often we try again
// a whole-line comment
Rem the old-fashioned way also works
Dim remainder As Integer = 10 Mod 3   ' "remainder" is an identifier, not a comment
```

`Rem` only starts a comment when it is a word of its own; identifiers that merely begin with
the letters "rem" are not affected. Comment characters inside a string literal are part of
the string.

## Line continuation

A line whose last token is a single underscore `_` continues on the next line. The underscore
must not be glued to a preceding identifier (`total_` is an identifier), so put a space in
front of it. A comment may follow it.

```basic
Dim message As String = "Dear " + customerName + "," + _   // greeting
  EndOfLine + "your order has shipped."

If quantity > 0 And _
   price > 0 Then
  Print "valid"
End If
```

## Identifiers

Identifiers name variables, properties, methods, classes, modules and so on.

* They start with a letter or `_` and continue with letters, digits or `_`.
* Letters outside ASCII are accepted (`größe`, `naïve`).
* Identifiers are **case-insensitive**: `Total`, `total` and `TOTAL` are the same name.
  The case folding applies to the ASCII letters A–Z; letters outside ASCII are compared
  exactly.
* Type suffix characters of older BASIC dialects (`$`, `%`, `!`, `#`) are not part of the
  language.
* Qualified names use the dot: `Geometry.Point`, `Account.kMaxBalance`, `Colors.Red`.

```basic
Dim itemCount As Integer = 4
ITEMCOUNT = ITEMCOUNT + 1       ' same variable
Print Str(itemcount)            ' 5
```

## Literals

### Integer literals

| Form | Example | Value |
|------|---------|-------|
| decimal | `1024` | 1024 |
| hexadecimal | `&hFF` | 255 |
| binary | `&b1010` | 10 |
| octal | `&o17` | 15 |

The prefixes are case-insensitive (`&HFF` = `&hff`). Hexadecimal, binary and octal literals
are read as unsigned 64-bit patterns and then stored in a 64-bit signed `Integer`, so
`&hFFFFFFFFFFFFFFFF` is `-1`.

Digits can be grouped with `_` between two digits: `1_000_000`, `&hFFFF_0000`, `&b1010_0101`,
`1_234.567_8`. (A line continuation `_` always follows a space, so the two cannot be confused.)

A decimal literal that does not fit into a signed 64-bit integer becomes a floating-point
literal (and loses precision). Write very large unsigned values in hexadecimal.

A minus sign in front of a literal is the unary minus operator; it is folded into the constant
at compile time.

### Floating-point literals

```basic
3.14159
.5          ' leading digit may be omitted
1728.       ' trailing decimal point
2.5e3       ' 2500
1E-6
```

A literal with a decimal point or an exponent has the type `Double`.

### String literals

Strings are enclosed in double quotes. A double quote inside the string is written twice.
There are no backslash escapes.

```basic
Dim title As String = "The ""Quick"" Guide"   ' The "Quick" Guide
Dim empty As String = ""
Dim path As String = "C:\temp\new"           ' backslashes are ordinary characters
```

A string literal must end on the same line. To include line breaks, concatenate
`EndOfLine` or `Chr(10)`:

```basic
Dim twoLines As String = "first" + EndOfLine + "second"
```

### Unicode code point literals

`&u` followed by hexadecimal digits is a one-character string with that code point:

```basic
Dim euro As String = &u20AC      ' "€"
Dim letterA As String = &u41     ' "A"
```

### Color literals

`&c` followed by six hexadecimal digits (`RRGGBB`) is a `Color`. Eight digits add an alpha
byte (`RRGGBBAA`), where `00` means opaque and `FF` fully transparent.

```basic
Dim warning As Color = &cFF8000       ' orange, opaque
Dim glass As Color = &cFFFFFF80       ' white, half transparent
```

### Boolean literals and Nil

`True` and `False` are the two `Boolean` values. `Nil` is the "no object" value; it can be
assigned to and compared with object, `Variant`, `Ptr`, delegate and array variables (not to
strings or numbers).

```basic
Dim ready As Boolean = True
Dim current As Dictionary = Nil
If current Is Nil Then Print "nothing loaded"
```

## Keywords

The following words have a fixed meaning. Words in the first group can never be used as the
start of an expression (and are therefore unusable as variable names):

```
And  As  ByRef  ByVal  Case  Catch  Const  Continue  Dim  Do  DownTo  Each  Else  ElseIf
End  Exception  Exit  Finally  For  If  In  Is  IsA  Loop  Mod  Next  Not  Or  Raise
Redim  Return  Select  Static  Step  Then  To  Try  Until  Var  Wend  While  Xor
```

The following words are recognised in specific positions:

```
AddHandler  AddressOf  Alias  Assigns  Attributes  Break  Call  CType  Declare  Delegate
Event  Extends  False  Function  Global  GoTo  Handles  Inherits  Implements  Lib  Me  New
Nil  Optional  ParamArray  Private  Protected  Public  RaiseEvent  RemoveHandler  Self
Shared  Soft  Sub  Super  True  Using  WeakAddressOf
```

`GoTo label` jumps to a line label (`label:` alone on its line) in the same method; see
[control-flow.md](control-flow.md#goto). `Break` stops the program in the
[debugger of the IDE](../ide.md#debugger); in every other build and run it does nothing. `Using Namespace` is accepted and ignored.

`If` followed directly by `(` is the inline conditional `If(condition, a, b)`; elsewhere it
starts an `If` statement. `CType(` is the conversion operator.

Preprocessor directives start with `#`: `#If`, `#ElseIf`, `#Else`, `#EndIf` (also
`#End If`), `#Pragma`. See [preprocessor.md](preprocessor.md).

## Symbols

| Symbol | Meaning |
|--------|---------|
| `+ - * / \ ^` | arithmetic (see [operators.md](operators.md)) |
| `= <> < > <= >=` | comparison; `=` is also assignment |
| `+= -= *= /=` | compound assignment |
| `( )` | grouping, calls, array indexes |
| `,` | argument and declaration separator |
| `.` | member access |
| `:` | `Pair` construction |
| `_` | line continuation (at the end of a line) |
| `&h &b &o &c &u` | literal prefixes |
| `#` | preprocessor directive |

The ampersand is not an operator. Concatenate strings with `+`.
