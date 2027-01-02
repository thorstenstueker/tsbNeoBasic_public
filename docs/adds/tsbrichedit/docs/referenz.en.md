# tsbrichedit – reference

All public classes and methods. Examples to copy: [rezepte.en.md](rezepte.en.md). What the
file formats keep: [formate.en.md](formate.en.md).

## Notes for AI assistants

Read this section and [rezepte.en.md](rezepte.en.md) before writing code with this Add.

- **Use `TsbRichEditor` for a window.** `TsbRichView` only for your own user interface,
  `TsbRichDocument` without a window. Project type Desktop only.
- **Save the content:** `Editor1.RTF`. Markdown and PlainText lose formatting.
- **Reading `Document` returns a copy.** Changes to it only take effect after
  `Editor1.Document = d`. That starts a new document without undo steps. Changes that the
  user can undo go through `Editor1.Area` (`SetStyle`, `SetParagraph`,
  `InsertText`, `InsertDocument` …).
- **Do not change `CurrentParagraph` and paragraphs from `Paragraphs` directly:** they are shared with the
  undo steps. Use `SetStyle`, `SetParagraph`, `InsertRuns` and `ReplaceAll`.
- **Formats are a text and a value:** `SetStyle("bold", True)`, `SetParagraph("align", 2)`. An
  unknown name does nothing and reports nothing: compare the spelling with the tables below.
- **Measures in points** (1 cm = 28.35 points), not in pixels. Positions count from 0.
- **Word (`.docx`) can only be written.** `TsbRichDocument.Open` raises
  `UnsupportedFormatException` for it; the editor shows a message.
- **Methods with a result** that is not needed are called with `Call`: `Call Editor1.Save`.
- Leave the folder unchanged; a new version replaces it completely.

## Overview

| Class | Task |
|---|---|
| `TsbRichEditor` | the whole editor as a control |
| `TsbRichView` | only the text area |
| `TsbRichDocument` | the document: read, change, write |
| `TsbRichParagraph`, `TsbRichRun` | paragraph; piece of text with one style or picture |
| `TsbRichTable`, `TsbRichCell`, `TsbRichTableEdit` | table, cell; restructuring tables |
| `TsbRichRange` | a range in the document |
| `TsbRichFormat` | names and values of the formats |
| `TsbRichLayout`, `TsbRichLines`, `TsbRichLook`, `TsbRichTableBox`, `TsbRichMeasure` | breaking into lines and pages, drawing |
| `TsbRichToolbar`, `TsbRichRuler`, `TsbRichDialog`, `TsbRichTexts` | parts of the user interface, language |
| `TsbRichRTF`, `TsbRichRTFReader`, `TsbRichRTFState`, `TsbRichRTFCell`, `TsbRichRTFRow`, `TsbRichMarkdown`, `TsbRichWord`, `TsbRichState` | internals; use them through `TsbRichDocument` |

## TsbRichEditor

### Properties

| Name | Type | Meaning |
|---|---|---|
| `RTF`, `Markdown`, `PlainText` | String | content. Setting it starts a new document without asking |
| `Document` | TsbRichDocument | copy of the content; setting it as above |
| `Modified` | Boolean | changed since opening or saving |
| `File` | FolderItem | opened or saved file, `Nil` for a new document |
| `ReadOnly` | Boolean | view only, no formatting toolbar |
| `FileButtons` | Boolean | New, Open, Save including Ctrl+N, O, S |
| `ToolbarVisible`, `RulerVisible`, `StatusVisible`, `FindVisible` | Boolean | parts of the user interface |
| `PageView` | Boolean | `True` pages, `False` endless |
| `Zoom` | Double | 1 = 100 % |
| `Area` | TsbRichView | the text area |

### Methods

| Name | Meaning |
|---|---|
| `NewDocument() As Boolean` | empty document, asks about saving first; `False` = cancelled |
| `OpenDocument(f As FolderItem = Nil) As Boolean` | opens; without a file with a dialog. Asks about unsaved changes and shows errors itself |
| `Save() As Boolean` | saves, asks for the name for a new document |
| `SaveAs() As Boolean` | asks for the name; the extension determines the format |
| `SaveTo(f As FolderItem) As Boolean` | saves without a dialog for the name |
| `ConfirmDiscard() As Boolean` | asks about saving; `False` = the user wants to stay |
| `PrintDocument()` | prints with a dialog |
| `Command(id As String)` | like the toolbar button, see below |

### Events

| Name | When |
|---|---|
| `DocumentChanged()` | text or format changed |
| `StateChanged()` | different file, saved or changed for the first time |

### Commands for `Command`

| Area | Names |
|---|---|
| file | `new`, `open`, `save`, `saveas`, `print`, `page` (menu), `pagesetup` |
| edit | `undo`, `redo`, `cut`, `copy`, `paste`, `pastetext`, `selectall`, `find` |
| text | `bold`, `italic`, `underline`, `strike`, `super`, `sub`, `color`, `marker`, `link`, `clear` |
| paragraph | `left`, `center`, `right`, `justify`, `spacing`, `paragraph`, `indent`, `outdent`, `pagebreak` |
| lists | `bullets`, `numbers`, `signs` |
| insert | `table`, `picture` |
| table at the cursor | `rowabove`, `rowbelow`, `columnleft`, `columnright`, `deleterows`, `deletecolumns`, `deletetable`, `merge`, `split`, `cellcolor`, `nofill`, `border`, `noborder`, `top`, `middle`, `bottom` |

## Formats

For `SetStyle` and `SetParagraph` of `TsbRichView` and `TsbRichDocument`.

| Text | Value |
|---|---|
| `bold`, `italic`, `underline`, `strike` | Boolean |
| `script` | 1 superscript, −1 subscript, 0 normal |
| `font` | name; `""` = font of the document |
| `size` | points; 0 = size of the document |
| `color`, `back` | Color: font, text marker |
| `nocolor`, `noback` | removes them; value `Nil` |
| `link` | address; `""` = none |
| `clear` | removes everything except the link; value `Nil` |

| Paragraph | Value |
|---|---|
| `align` | 1 left, 2 center, 3 right, 4 justified |
| `left`, `right`, `first` | indents; `first` negative = hanging |
| `addleft` | changes the left indent by this value |
| `before`, `after` | space before, after |
| `spacing` | line spacing, 1 = single |
| `heading` | 0 to 6 (0 = normal text) |
| `list` | 0 none, 1 bullets, 2 numbering |
| `level`, `addlevel` | level 0 to 8; change of level |
| `start` | number of this item, 0 = continue counting |
| `sign` | sign of the list, at most 8 characters: `"·"`, `"-"`, `"§"`. In a numbered list it stands in front of the number (`- 1.`). `""` = the usual one. Normal paragraphs become a bulleted list |
| `pagebreak` | Boolean: starts on a new page |
| `clear` | resets the paragraph; value `Nil` |

## TsbRichView

Properties: `Document`, `RTF`, `PlainText` (paragraphs end with `Chr(10)`), `Modified`, `ReadOnly`,
`PageView`, `Zoom` as above. `PlainText` can only be read here.

| Selection and state | Meaning |
|---|---|
| `Select(start As Integer, length As Integer = 0)`, `SelectAll()` | select and scroll there |
| `SelStart()`, `SelLength()`, `SelectedText()`, `HasSelection()` | counted like `PlainText` |
| `SelectedRange() As TsbRichRange` | as a range |
| `CurrentStyle() As TsbRichRun`, `CurrentParagraph() As TsbRichParagraph` | format at the cursor, read only |
| `CurrentLink() As String`, `InTable() As Boolean` | at the cursor |
| `WordCount(ByRef characters As Integer) As Integer` | words; characters via the parameter |
| `PageCount()`, `CurrentPage()`, `PageLandscape()` | pages from 1; landscape |
| `CanUndo()`, `CanRedo()`, `Undo()`, `Redo()` | undo |

| Changing | Meaning |
|---|---|
| `InsertText(s)` | writes at the cursor, line ends become paragraphs |
| `InsertDocument(d)` | inserts a document in place of the selection |
| `SetStyle(key, value)`, `SetParagraph(key, value)` | formats; without a selection for the next text |
| `SetParagraphs(keys() As String, values() As Double)` | several numeric values as one undo step |
| `ToggleStyle(key)`, `ToggleScript(1 oder -1)`, `ToggleList(1 oder 2)` | on or off |
| `ChangeIndent(1 oder -1)` | in lists the level, otherwise the indent |
| `ClearFormatting()` | removes all formats of the selection |
| `SetLink(address)` | set link, `""` removes it |
| `InsertPicture(p, width = 0, height = 0)`, `InsertPictureFile(f) As Boolean` | picture; 0 = its own size |
| `InsertTable(rows, columns)`, `TableCommand(id)`, `SetCellColor(c)` | table; names see above |
| `InsertPageBreak()` | new page |
| `SetPage(width, height, left, top, right, bottom)` | paper and margins |
| `Cut()`, `Copy()`, `Paste()`, `PasteText()`, `Command(id)` | clipboard |
| `Find(text, matchCase = False, backwards = False) As Boolean` | selects the next occurrence |
| `ReplaceNext(text, replacement, matchCase = False) As Boolean` | replaces the occurrence, moves on |
| `ReplaceEverywhere(text, replacement, matchCase = False) As Integer` | all; count |

| View and printing | Meaning |
|---|---|
| `ZoomForWidth() As Double` | zoom at which the page fits the width |
| `StandardSize() As Double` | size of text without its own size |
| `PrintDocument(title = "") As Boolean` | with a dialog; `False` = cancelled |
| `PrintTo(g, left = 0, top = 0, paperWidth = 0, paperHeight = 0)` | draws all pages, `NextPage` in between |
| `RulerPlace(ByRef pointSize, ByRef left, ByRef width)` | position of the text for your own ruler |
| `TableItems() As String()` | entries for a table menu as `id|Text` |
| `Arrange()`, `SetFocus()`, `CommandDown()` | rearrange; focus; Ctrl (macOS: Command) pressed |

Events: `DocumentChanged()`, `StyleChanged()` (cursor or format), `ViewChanged()` (scrolled,
zoomed), `KeyPressed(key As String) As Boolean` (`True` = key handled),
`LinkClicked(address As String) As Boolean` (Ctrl+click; `True` = handled, otherwise the browser
opens http, https and mailto).

## TsbRichDocument

There is always at least one paragraph, and the last one is never in a table.

| Reading and writing | Meaning |
|---|---|
| `Open(f, format = FormatAuto)` *(Shared)* | reads according to the extension; `IOException`, for Word `UnsupportedFormatException` |
| `Save(f, format = FormatAuto)` | writes; `IOException`, for Word also `DOCXException` |
| `FromRTF(rtf)`, `FromMarkdown(md, baseFolder = Nil)`, `FromText(s)` *(Shared)* | from text |
| `ToRTF()`, `ToMarkdown()`, `ToText()`, `ToReadableText()` | as text; `ToReadableText` with list signs, cells separated by tab |
| `FormatRTF`, `FormatMarkdown`, `FormatText`, `FormatWord`, `FormatAuto` | the formats |
| `FormatOf(f)` *(Shared)*, `OpenedFormat` | format according to the extension; the one detected when opening |
| `Loses(format) As Boolean` | would anything be lost in this format? |
| `LostParts() As String` | what was dropped when reading, see [formate.en.md](formate.en.md) |
| `DecodeText(data)`, `IsUTF8(data)`, `WriteFile(f, data)` *(Shared)* | decode a text file; replace safely |

| Property | Meaning |
|---|---|
| `Paragraphs()` | the paragraphs, including those of the cells |
| `DefaultFont`, `DefaultFontSize` | font where nothing is specified; 12 points |
| `PageWidth`, `PageHeight`, `MarginLeft`, `MarginRight`, `MarginTop`, `MarginBottom` | page, default A4 |
| `PictureLinks` | internal: picture addresses from Markdown |

| Changing | Meaning |
|---|---|
| `SetStyle(r, key, value)`, `SetParagraph(r, key, value)` | formats for a range |
| `RangeOf(p1, o1, p2, o2)`, `WholeRange()` | range from paragraph and character |
| `InsertRuns(p, o, runs As TsbRichParagraph)` | text into a paragraph |
| `Insert(ByRef p, ByRef o, other)` | a whole document |
| `InsertTable(ByRef p, ByRef o, rows, columns)` | table; afterwards `p` is in the first cell |
| `Split(p, o)`, `Delete(r, ByRef p, ByRef o)` | split paragraph; delete range |
| `ReplaceAll(find, replacement, matchCase = False) As Integer` | all occurrences; count |
| `Splice(first, last, list())`, `FinishEnd()` | exchange paragraphs; then tidy up the end |

| Queries | Meaning |
|---|---|
| `Clone()`, `NewLike()`, `Slice(r)` | copy; empty one with the same page; excerpt |
| `Length()`, `TextWidth()` | characters; width between the margins |
| `Locate(pos, ByRef p, ByRef o)`, `PositionOf(p, o)` | position in `ToText` ↔ paragraph and character |
| `ParagraphsIn(r)`, `PartOf(r, i, ByRef from, ByRef upTo)` | paragraphs touched; part of a paragraph |
| `ListNumbers()`, `ListMarks()` | number and sign per paragraph |
| `BulletText(level)`, `NumberText(n, level)`, `FindIn(s, find, start, matchCase)` *(Shared)* | helpers |
| `SameCell(p1, p2)`, `CellStart(p, cell)`, `CellBounds(p, ByRef first, ByRef last)`, `TableBounds(…)` | cells and table of a paragraph |

## TsbRichParagraph

| Member | Meaning |
|---|---|
| `Runs()`, `Text()`, `Length()`, `IsEmptyText()` | content |
| `Alignment`, `LeftIndent`, `RightIndent`, `FirstIndent`, `SpaceBefore`, `SpaceAfter`, `LineSpacing`, `PageBreakBefore`, `Heading` | like the formats above |
| `ListType` (`ListNone`, `ListBullet`, `ListNumber`), `ListLevel`, `ListStart`, `ListSign` | list |
| `Table`, `CellIndex` | table and index in `Table.Cells`; `Nil` = none |
| `Constructor(content = "")`, `Append(r)`, `AppendAll(other)` | build up |
| `Clone()`, `CloneFormat()`, `TakeFormat(other)`, `Slice(offset, count)`, `Replaced(offset, count, middle)` | copies |
| `StyleAt(offset) As TsbRichRun` | style at a position |
| `Measured`, `WordCount` | cache, do not use |

## TsbRichRun

| Member | Meaning |
|---|---|
| `Text`, `Length()` | content; a picture is the character U+FFFC |
| `Bold`, `Italic`, `Underline`, `Strike`, `Script`, `FontName`, `FontSize`, `Link` | like the formats |
| `HasColor`, `TextColor`, `HasBack`, `BackColor` | a color only applies if `Has…` is `True` |
| `PictureType`, `PictureData`, `PictureWidth`, `PictureHeight` | picture |
| `FromPicture(p, width = 0, height = 0)`, `FromPictureData(data, type, …)`, `FromFile(f, maxWidth = 0)` *(Shared)* | create a picture; `FromFile` returns `Nil` if it is not one |
| `IsPicture()`, `ToPicture()`, `PictureSize(ByRef w, ByRef h)` | query the picture |
| `Constructor(content = "")`, `WithText(newText)`, `Clone()`, `SameStyle(other)`, `IsMonospace()` | helpers |

## Tables

| `TsbRichTable` | Meaning |
|---|---|
| `RowCount`, `ColumnCount()`, `ColumnWidths()`, `RowHeights()` | measures; height 0 = according to content |
| `Cells()`, `CellAt(row, column)` | merged cells appear once, at the top left |
| `BorderWidth`, `BorderColor`, `LeftIndent` | lines (0 = none), indent |
| `CellLeft(index)`, `CellWidth(index)`, `Width()`, `GrowToCells(…)`, `Clone()`, `Create(…)` | helpers |

`TsbRichCell`: `Row`, `Column`, `RowSpan`, `ColumnSpan`, `HasBack`, `BackColor`,
`VerticalAlignment` (0 top, 1 middle, 2 bottom), `Clone()`.

`TsbRichTableEdit` restructures a table: create it with the document and a paragraph of the table, set `Row1`,
`Column1`, `Row2`, `Column2` (from 0) or `TakeRange(r)`, make changes, finally `Apply`.

| Member | Meaning |
|---|---|
| `InsertRow(row)`, `InsertColumn(column)` | before it; count = at the end |
| `DeleteRows(first, last)`, `DeleteColumns(first, last)`, `KeepOnly(r)` | remove; keep only these |
| `Merge()`, `Unmerge()` | merge, split the cells of the rectangle |
| `SetBack(on, c)`, `SetVerticalAlignment(value)`, `SetBorder(width, c)`, `MoveLine(column, by)` | appearance |
| `Apply() As Integer` | writes into the document, returns the first paragraph of the table |
| `IsGone()`, `Result()`, `Table()` | table deleted completely; result without `Apply` |

`TsbRichRange`: `P1`, `O1`, `P2`, `O2` (paragraph and character), `Table` with `Row1` … `Column2` for whole
cells, `IsEmptyRange()`, `HasCell(index)`.

## User interface and drawing

- `TsbRichTexts.Language`: `"de"`, `"en"` or `""` (language of the system). Set it before the window.
- `TsbRichToolbar` (Canvas): `AddButton(id, tip)`, `AddSeparator()`, `RemoveAllButtons()`,
  `SetChecked(id, value)`, `SetEnabled(id, value)`, `NeededWidth()`, `LeftOf(index)`, event
  `ButtonPressed(id)`. There are icons for the names of the commands above.
- `TsbRichRuler` (Canvas): `Show(…)`, event `IndentChanged(left, first, right)`.
- `TsbRichDialog`: `Ask(parent, title, names(), values()) As Boolean`, `NumberOf(s, otherwise)`,
  `TextOf(value)`.
- `TsbRichFormat`: `SetRun`, `SetParagraph`, `CleanSign(s)`, `HangOf(type, sign)`,
  `HeadingSize(level)`, `ListText`, `ListStep`, `ListHang`.
- `TsbRichLayout` draws a document onto any `Graphics`, for example for a preview:

```basic
Var layout As New TsbRichLayout(Editor1.Document, True)
Var bild As New Picture(595, 842)
layout.Paint(bild.Graphics, layout.PageTop(0), layout.PageTop(0) + 842)
```

Further members of `TsbRichLayout`: `PageCount`, `TotalHeight`, `PageAt(y)`, `Hit(…)`,
`Caret(…)`, `LineAt(p, o)`, `BoxOf(p)`, `PictureAt(…)`, `ColumnLineAt(…)`, `LineNextTo(…)`,
`LineHeightOf(line)`, `Printing`. The comments in the source code describe them.
