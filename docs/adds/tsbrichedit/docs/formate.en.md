# File formats and limits

| | RTF | Markdown | Word | Text |
|---|---|---|---|---|
| extension | `.rtf` | `.md`, `.markdown` | `.docx` | all others |
| read | yes | yes | **no** | yes |
| write | yes | yes | yes | yes |
| bold, italic, strikethrough | yes | yes | yes | – |
| underline | yes | as `<u>` | yes | – |
| font, size, color | yes | – (only font for code) | yes | – |
| text marker | yes | – | nearest of Word's 15 colors | – |
| superscript and subscript | yes | – | as normal text | – |
| headings | yes | yes | yes | – |
| links | yes | yes | blue text **without address** | – |
| alignment, indents, spacing | yes | only alignment of table columns | yes | – |
| lists with levels | yes | yes | yes; sublevels of numbers are 1.1. instead of a. | as characters before the text |
| own list sign, own start number | yes | start number only | as text, does not continue counting in Word | as characters before the text |
| tables | yes | yes, without merged cells and colors | yes | cells separated by tab |
| pictures | yes | as files in the folder `<Name>-bilder` | yes | – |
| paper and margins | yes | – | yes | – |

In a program, `TsbRichDocument.Loses(format)` tells whether a document loses something in
Markdown or text.

## RTF from other programs

Not taken over are headers and footers, footnotes, fields (except links), tables inside tables,
drawings and comments. `TsbRichDocument.LostParts` names what is missing (`header`, `footnote`,
`field`, `nested`, `drawing`, `comment`), and the editor warns before it overwrites such a file.

## Markdown

Quotes, horizontal rules (`---`) and anything unknown stay as they are written. Pictures from
the net are not loaded; their text stays.

## Text

UTF-8, UTF-16 with byte order mark (BOM) and otherwise Windows-1252 are read. UTF-8 is written.

## Safe saving

A file is only replaced once the new one has been written completely. In case of an error, the
old one is kept.

## Limits of the editor

- If a character is missing in the selected font (Chinese, Japanese, emoji), a box appears.
  It is saved correctly.
- Writing direction only from left to right, no hyphenation, no spell checking.
- Selected text cannot be moved with the mouse.
- **Screen readers** cannot read the text aloud, because it is drawn.
- Desktop only. Not yet tested on real Windows, macOS, Linux ARM and in Microsoft Word
  (state: `ROADMAP.md`).
