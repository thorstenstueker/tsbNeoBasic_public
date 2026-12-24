# Office files (Excel and Word)

Three classes create and read office files without any external program, license or Office
installation. The libraries are pure Rust and built into the runtime:

| Class | Does | Library |
|---|---|---|
| `XLSXWorkbook` (+ `XLSXSheet`, `XLSXFormat`, `XLSXChart`) | writes Excel workbooks (.xlsx) | rust_xlsxwriter |
| `SpreadsheetReader` | reads .xlsx, .xlsm, .xlsb, .xls and OpenDocument .ods | calamine |
| `DOCXDocument` (+ `DOCXParagraph`, `DOCXTable`, `DOCXFormat`) | writes Word documents (.docx) | docx-rs |
| `DOCXTemplate` | fills Word documents made in Word (placeholders, repeated table rows) | zip (own code) |

They work in desktop, console and web programs and in mobile apps; not on ESP32 or the 8-bit
chips. A program that does not use them carries none of their code.

These classes are additions of tsbNeoBasic. The classes `ExcelApplication`, `WordDocument` …
of API 1 are something else: they remote-control an installed Microsoft Office through OLE
automation (Windows only, see [system.md](system.md)). The new classes need no Office and run
everywhere.

Rows and columns count from **0** (cell A1 is row 0, column 0), as everywhere else in the
framework. Errors raise an `XLSXException` or `DOCXException` (both `RuntimeException`s) with
the reason in `Message`.

```
Dim wb As New XLSXWorkbook
Dim ws As XLSXSheet = wb.AddSheet("Sales")
Dim head As New XLSXFormat
head.Bold = True
head.BackgroundColor = &cDDEEFF
ws.WriteRow(0, 0, Array("Month", "Amount"), head)
Call ws.WriteRowSet(db.SelectSQL("SELECT Month, Amount FROM sales"), 1, 0)
ws.FreezePanes(1, 0)
wb.SaveAs(SpecialFolder.Documents.Child("sales.xlsx"))

Dim doc As New DOCXDocument
Call doc.AddTitle("Report 2026")
Call doc.AddHeading("Summary", 1)
Dim b As New DOCXFormat
b.Bold = True
Call doc.AddParagraph("Revenue rose by ").AddText("12 %", b).AddText(".")
Call doc.AddTable(db.SelectSQL("SELECT * FROM sales"))
doc.SaveAs(SpecialFolder.Documents.Child("report.docx"))
```

## XLSXWorkbook

| Member | Description |
|---|---|
| `Constructor()` | an empty workbook |
| `Function AddSheet(name As String = "") As XLSXSheet` | a new sheet (empty name: Sheet1, Sheet2 …). A name that is taken (case ignored), longer than 31 characters or contains `[ ] : * ? / \` raises `XLSXException` |
| `Function SheetCount() As Integer` | number of sheets |
| `Function Sheet(index As Integer) As XLSXSheet`, `Function Sheet(name As String) As XLSXSheet` | a sheet added before (Nil if there is none) |
| `Property Title, Author, Subject, Keywords, Comments, Company, Category, Manager As String` | document properties |
| `Sub SaveAs(f As FolderItem)` | writes the file (a workbook without sheets gets an empty Sheet1) |
| `Function ToString() As String`, `Function ToMemoryBlock() As MemoryBlock` | the file's bytes (for a `WebFile`, an e-mail attachment, a database BLOB) |

## XLSXSheet

Writing cells:

| Member | Description |
|---|---|
| `Sub Write(row, column, value As Variant, format As XLSXFormat = Nil)` | text, number (Integer, Double, Currency …), Boolean, `Date`/`DateTime` (with the number format `yyyy-mm-dd` or `yyyy-mm-dd hh:mm:ss` unless the format sets another), Nil (empty cell with the format). Text that starts with `=` stays text |
| `Sub Cell(row, column, Assigns value As Variant)` | `ws.Cell(1, 2) = 42` |
| `Sub WriteFormula(row, column, formula As String, format = Nil, result As Double = 0)` | a formula (`"=SUM(B2:B5)"`); `result` is the value shown by programs that do not recalculate (viewers, `SpreadsheetReader`). Excel and LibreOffice recalculate on opening |
| `Sub WriteLink(row, column, url As String, text As String = "", format = Nil)` | a hyperlink (`https:`, `mailto:`, `internal:Sheet2!A1`) |
| `Sub WriteRow(row, column, values As Variant, format = Nil)` | an array to the right from the cell |
| `Sub WriteColumn(row, column, values As Variant, format = Nil)` | an array downwards from the cell |
| `Function WriteRowSet(rs As RowSet, row = 0, column = 0, headerFormat = Nil, format = Nil) As Integer` | the column names, then every row; returns the number of data rows |
| `Sub MergeCells(row1, column1, row2, column2, text As String = "", format = Nil)` | one cell over the range |
| `Sub InsertPicture(row, column, p As Picture or f As FolderItem, scaleX = 1, scaleY = 1)` | a picture (PNG, JPEG, GIF, BMP) with its top left corner in the cell |
| `Sub InsertChart(row, column, chart As XLSXChart)` | a chart with its top left corner in the cell |

Layout and printing:

| Member | Description |
|---|---|
| `Sub ColumnWidth(column, Assigns width As Double)`, `Sub SetColumnWidth(firstColumn, lastColumn, width)` | width in characters of the default font |
| `Sub RowHeight(row, Assigns height As Double)` | height in points |
| `Sub HideColumn(column)`, `Sub HideRow(row)` | |
| `Sub FreezePanes(row, column)` | rows above and columns left of the cell stay visible when scrolling |
| `Sub AutoFilter(row1, column1, row2, column2)` | filter buttons in the first row of the range |
| `Sub AutoFitColumns()` | column widths from the written values (an estimate: the file holds no font metrics) |
| `Landscape As Boolean`, `PaperSize As Integer` (9 = A4, 1 = Letter, 8 = A3), `PrintGridlines As Boolean`, `Zoom As Integer` (10–400) | |
| `Header As String`, `Footer As String` | with Excel's codes: `&L`, `&C`, `&R` (left, centre, right part), `&P` page, `&N` pages, `&D` date, `&F` file name |
| `Sub SetMargins(left, right, top, bottom As Double)` | in millimetres (as for Word documents) |
| `Sub FitToPages(width, height As Integer)` | print on at most this many pages (0 = any number in that direction) |
| `Sub RepeatRows(firstRow, lastRow)` | rows printed at the top of every page |
| `Sub PrintArea(row1, column1, row2, column2)` | |
| `Sub TabColor(Assigns c As Color)`, `Hidden As Boolean`, `Sub Activate()` | the sheet's tab; `Activate` makes it the one shown on opening |
| `Sub Protect(password As String = "")` | protects the sheet; cells whose format has `Locked = False` stay editable |
| `Index As Integer`, `Name As String` (read only) | |

## XLSXFormat

A cell format. One format can be used for any number of cells; the file stores each different
format once.

| Property | Description |
|---|---|
| `Bold`, `Italic`, `Underline`, `Strikethrough As Boolean` | |
| `FontName As String`, `FontSize As Double` | default Calibri 11 |
| `TextColor`, `BackgroundColor`, `BorderColor As Color` | |
| `NumberFormat As String` | Excel's number format codes: `"#,##0.00"`, `"0 %"`, `"#,##0.00 €"`, `"dd.mm.yyyy"`, `"[Red]-#,##0"` … |
| `Alignment As String` | `Left`, `Center`, `Right`, `Justify`, `Fill`, `CenterAcross` |
| `VerticalAlignment As String` | `Top`, `Center`, `Bottom`, `Justify` |
| `WrapText`, `ShrinkToFit As Boolean`, `Indent As Integer` (0–15), `Rotation As Integer` (−90…90 degrees, 270 = stacked) | |
| `Border`, `BorderTop`, `BorderBottom`, `BorderLeft`, `BorderRight As String` | `Thin`, `Medium`, `Thick`, `Dashed`, `Dotted`, `Double`, `Hair`, `None` |
| `Locked As Boolean` (default True), `HideFormula As Boolean` | take effect when the sheet is protected |

## XLSXChart

| Member | Description |
|---|---|
| `Constructor(type As String = "Column")` | `Column`, `Bar`, `Line`, `Area`, `Pie`, `Doughnut`, `Scatter`, `Radar` |
| `Sub AddSeries(values As String, categories As String = "", name As String = "")` | ranges in A1 notation: `"B2:B7"` (on the chart's sheet) or `"Data!B2:B7"`, `"'My sheet'!B2:B7"` |
| `Stacked`, `PercentStacked As Boolean` | for Column, Bar, Line, Area |
| `Title`, `XAxisTitle`, `YAxisTitle As String` | |
| `Legend As String` | `Right` (default), `Left`, `Top`, `Bottom`, `None` |
| `Width`, `Height As Integer` | pixels (default 480 × 288) |
| `Style As Integer` | Excel's chart styles 1–48 |
| `Function SeriesCount() As Integer` | |

## SpreadsheetReader

Reads the whole file when it is opened; then the cells of every sheet can be read in any
order. Reads what the file stores: the values of formulas are the results saved by the program
that wrote the file (nothing is recalculated).

| Member | Description |
|---|---|
| `Shared Function Open(f As FolderItem) As SpreadsheetReader` | the format is recognised from the content (.xlsx, .xlsm, .xlsb, .xls, .ods) |
| `Shared Function FromData(data As MemoryBlock) As SpreadsheetReader`, `Constructor(data As String)` | from bytes (an upload, a BLOB) |
| `Function SheetCount() As Integer`, `Function SheetName(index) As String`, `Function SheetIndex(name) As Integer` (−1 if none) | |
| `Function RowCount(sheet = 0) As Integer`, `Function ColumnCount(sheet = 0) As Integer` | up to the last used cell, counted from A1 |
| `Function CellType(row, column, sheet = 0) As Integer` | `CellEmpty` 0, `CellText` 1, `CellNumber` 2, `CellBoolean` 3, `CellDate` 4, `CellError` 5, `CellDuration` 6 |
| `Function Cell(row, column, sheet = 0) As Variant` | Nil (empty), String, Int64 (whole numbers), Double, Boolean, `Date`; errors and durations as text |
| `Function CellText(row, column, sheet = 0) As String` | the value as text: numbers without exponent where possible, `True`/`False`, dates `YYYY-MM-DD HH:MM:SS`, errors as Excel shows them (`#DIV/0!`) |
| `Function CellNumber(row, column, sheet = 0) As Double` | numbers, Booleans (1/0), dates (Excel's serial day number), text that is a number; otherwise 0 |
| `Function CellFormula(row, column, sheet = 0) As String` | the formula without `=` ("" if the cell has none) |

A file that cannot be read raises `XLSXException`. Cells outside the used range are empty.

## DOCXDocument

The document is built from paragraphs and tables in the order they are added. Paragraphs can
get more text, and table cells more paragraphs, at any time before saving.

Units: font sizes and spacing in **points**, page size, margins, indents and column widths in
**millimetres**, picture sizes in points.

| Member | Description |
|---|---|
| `Function AddParagraph(text = "", style = "", format As DOCXFormat = Nil) As DOCXParagraph` | a paragraph at the end; `style` is a paragraph style name (below) |
| `Function AddTitle(text) As DOCXParagraph`, `Function AddHeading(text, level = 1) As DOCXParagraph` | styles `Title` and `Heading 1` … `Heading 6` (shown in Word's navigation and tables of contents) |
| `Function AddBullet(text, level = 0, format = Nil) As DOCXParagraph` | a bulleted list item, levels 0–8 |
| `Function AddNumbered(text, level = 0, newList As Boolean = False, format = Nil) As DOCXParagraph` | a numbered list item (1., 1.1. …); `newList` starts again at 1 |
| `Sub AddPageBreak()` | |
| `Function AddPicture(p As Picture or f As FolderItem, width = 0, height = 0) As DOCXParagraph` | a picture in a paragraph of its own; size in points (0 = from the other side's proportion; both 0 = its pixel size at 96 dpi). Pictures are stored as PNG |
| `Function AddTable(rows, columns) As DOCXTable` | an empty table |
| `Function AddTable(rs As RowSet, headerFormat As DOCXFormat = Nil) As DOCXTable` | the column names (bold unless a format is given) and every row |
| `Function AddHeaderParagraph(text = "", format = Nil) As DOCXParagraph`, `Function AddFooterParagraph(…)` | the page header and footer (same on every page) |
| `Sub DefineStyle(name, format As DOCXFormat, alignment = "", spaceBefore = -1, spaceAfter = -1, basedOn = "")` | a paragraph style of its own (or a new look for a built-in one) |
| `PageWidth`, `PageHeight As Double` (default A4 210 × 297), `Landscape As Boolean` | |
| `LeftMargin`, `RightMargin`, `TopMargin` (25), `BottomMargin` (20) `As Double` | |
| `FontName As String` (Word's default when empty), `FontSize As Double` (11) | the document's default font |
| `Title`, `Author`, `Subject`, `Keywords`, `Description`, `Language As String` | document properties |
| `Sub SaveAs(f As FolderItem)`, `Function ToString() As String`, `Function ToMemoryBlock() As MemoryBlock` | |

Built-in paragraph styles: `Title`, `Subtitle`, `Heading 1` … `Heading 6`, `Quote`, `Caption`
(with the names Word uses, so they appear in its style list).

## DOCXParagraph

| Member | Description |
|---|---|
| `Function AddText(text As String, format As DOCXFormat = Nil) As DOCXParagraph` | more text; returns the paragraph, so calls can be chained: `p.AddText("a").AddText("b", bold)`. `EndOfLine` in the text is a line break, `Chr(9)` a tab |
| `Sub AddPageNumber()`, `Sub AddPageCount()` | fields (in a footer: "Page 3 of 7") |
| `Sub AddLineBreak()`, `Sub AddPageBreak()`, `Sub AddTab()` | |
| `Sub AddPicture(p As Picture or f As FolderItem, width = 0, height = 0)` | a picture in the line |
| `Alignment As String` | `Left`, `Center`, `Right`, `Justify` |
| `SpaceBefore`, `SpaceAfter As Double` (points), `LineSpacing As Double` (1 = single, 1.5, 2) | |
| `LeftIndent`, `RightIndent`, `FirstLineIndent As Double` | millimetres; a negative first line indent is a hanging indent |
| `KeepWithNext`, `PageBreakBefore As Boolean` | |
| `Style As String` | |
| `Function Text() As String` | the text added so far |

## DOCXTable

| Member | Description |
|---|---|
| `Function RowCount()`, `Function ColumnCount() As Integer` | |
| `Sub SetText(row, column, text, format As DOCXFormat = Nil)` | the text of the cell's first paragraph (added to it) |
| `Function Cell(row, column) As DOCXParagraph` | the cell's first paragraph |
| `Function AddCellParagraph(row, column, text = "", format = Nil) As DOCXParagraph` | one more paragraph in the cell |
| `Sub ColumnWidth(column, Assigns width As Double)` | millimetres; columns without a width share the rest of the text width |
| `Sub RowHeight(row, Assigns height As Double)` | minimum height in points |
| `Borders As Boolean` (default True) | |
| `Sub CellBackground(row, column, Assigns c As Color)`, `Sub CellVerticalAlignment(row, column, Assigns value As String)` (`Top`, `Center`, `Bottom`) | |
| `Sub MergeColumns(row, column, columns)` | the cell spans `columns` columns (the cells it covers are not shown) |
| `Sub MergeRows(row1, row2, column)` | one cell from `row1` to `row2`; its text is that of `row1` |

## DOCXFormat

Character formatting for text in paragraphs and for `DefineStyle`.

| Property | Description |
|---|---|
| `Bold`, `Italic`, `Underline`, `Strikethrough As Boolean` | |
| `FontName As String`, `FontSize As Double` (points) | |
| `TextColor As Color` | |
| `Highlight As String` | Word's marker colours: `yellow`, `green`, `cyan`, `magenta`, `blue`, `red`, `darkBlue`, `darkCyan`, `darkGreen`, `darkMagenta`, `darkRed`, `darkYellow`, `darkGray`, `lightGray`, `black` |

## DOCXTemplate

A letter, invoice or certificate is designed in Word; the program only fills it in. The
template is an ordinary .docx with **placeholders** `{{Name}}` where values go:

```text
Dear {{Customer}},
your invoice of {{Date}} comes to {{Total}} EUR.

| Item           | Qty           |
| {{Pos.Item}}   | {{Pos.Qty}}   |
```

```vb
Dim tpl As DOCXTemplate = DOCXTemplate.Open(SpecialFolder.Resources.Child("invoice.docx"))
tpl.Value("Customer") = cust.Name
Dim now As New Date
tpl.Value("Date") = now.SQLDate
tpl.Value("Total") = Format(total, "0.00")
tpl.AddRows("Pos", db.SelectSQL("SELECT Item, Qty FROM Positions WHERE Invoice = ?", id))
tpl.SaveAs(target)
```

| Member | Description |
|---|---|
| `Shared Function Open(f As FolderItem) As DOCXTemplate`, `Shared Function FromData(data As MemoryBlock) As DOCXTemplate`, `Constructor(data As String)` | the template; a file that is not a Word document raises a `DOCXException` |
| `Function Names() As String()` | the placeholders of the document, each once, in order |
| `Value(name As String) As String` (also assignable) | the value of `{{name}}` |
| `Sub AddRow(table As String, values As Dictionary)` | a row of the table that holds `{{table.Field}}`: the dictionary's keys are the fields |
| `Sub AddRows(table As String, rs As RowSet)` | a row for every row of `rs`; its column names are the fields |
| `ClearMissing As Boolean` | placeholders without a value become empty (default: they stay as they are, so a forgotten one shows) |
| `Function ToMemoryBlock() As MemoryBlock`, `Function Data() As String`, `Sub SaveAs(f As FolderItem)` | the filled document; the template itself is not changed and can be filled again |

Rules:

* Names ignore upper and lower case, and spaces inside the braces: `{{ customer }}` is
  `{{Customer}}`.
* The value takes the format of the place where the placeholder starts (bold, font, colour …).
  Word often splits text that was typed, checked for spelling or formatted in pieces into
  several parts; placeholders are found all the same, as long as they lie inside one paragraph.
* `EndOfLine` in a value is a line break, `Chr(9)` a tab; `<`, `>` and `&` are written as text.
* The **table row** that holds placeholders `{{Pos.…}}` is repeated for each `AddRow` /
  `AddRows` row of `Pos`, in place, with its format; a field the row has no value for is
  empty. Without any row the template row is removed. Only that row is repeated: headings and
  sums of the table stay. A name given to `AddRow` that no row of the document uses raises a
  `DOCXException` when the document is made.
* The body, headers, footers, footnotes and endnotes are filled. Everything else in the file –
  pictures, styles, settings – is copied byte for byte.
* Placeholders in text boxes and content controls are filled like any other; in a field only
  the text Word shows is filled, not the field code. Conditional blocks and pictures as values
  are not offered.

## Reports as Word and Excel files

A report drawn in the IDE's report designer ([pdf.md](pdf.md#reports)) can be written as a
Word document or an Excel workbook as well as a PDF. The data is passed in the same way:

```
Dim doc As New DOCXDocument(New Invoice)       // or DOCXDocument.FromReport(New Invoice)
doc.Data("Customer") = customerDict
doc.Data("Items") = db.SelectSQL("SELECT Name, Price FROM items")
Call doc.AddParagraph("Payable within 14 days.")   // optional: follows the report
doc.SaveAs(SpecialFolder.Documents.Child("invoice.docx"))

Dim wb As New XLSXWorkbook(New Invoice)        // or XLSXWorkbook.FromReport(New Invoice)
wb.Data("Customer") = customerDict
wb.Data("Items") = db.SelectSQL("SELECT Name, Price FROM items")
wb.SaveAs(SpecialFolder.Documents.Child("invoice.xlsx"))
```

| Member | Description |
|---|---|
| `Constructor(report As PDFReport)`, `Shared Function FromReport(report As PDFReport)` | `DOCXDocument` and `XLSXWorkbook` from a report of the project |
| `Function Data(name As String) As Variant`, `Sub Data(name As String, Assigns value As Variant)` | the data the report's fields use: a value, Date, Dictionary, JSONItem, array, RowSet or picture, as for `PDFDocument` |

A PDF places every element exactly; Word and Excel work in rows and columns. So the report is
put on a grid: its columns are cut at the left and right edges of the texts, its rows are the
lines of texts in each band.

* **Word**: the bands between page header and footer become one table without borders (a
  detail band adds its rows for every record; Word breaks the table over the pages). The
  page header and footer become the document's header and footer, `[page]` and `[pages]`
  page fields. The page size and margins are those of the report. Paragraphs and tables the
  program adds follow the report.
* **Excel**: the report is on the first sheet, named after the report's `Title` ("Report"
  without one); further sheets can be added with `AddSheet`. The page header and footer
  become the printed header and footer (`[page]` → page number), the paper size, orientation
  and margins those of the report; printed one page wide. A text that is a single field
  keeps its type: numbers are numbers with the field's format (`[Price:#,##0.00] €` → the
  number format `#,##0.00" €"`), dates are dates, Booleans Booleans. The report is put on
  its sheet when the workbook is saved the first time; changing `Data` after that raises an
  `XLSXException`.
* Both: horizontal lines become the top or bottom border of the cells they lie on, vertical
  lines left or right borders, rectangles borders and a fill, `BackgroundColor` of a text a
  fill; fonts, sizes, bold, italic, underline, colours and alignment are kept. Rounded corners
  are not. Texts drawn over each other end up in one cell.
* Both: groups, totals, running totals and [conditions](pdf.md#conditions) work as in the PDF.
  Totals per page (`[pagesum(…)]`) stay empty, because Word and Excel make the pages; for the
  same reason `[page]` in a condition counts as 1, and a running total in the page header or
  footer is empty. A group header without `GroupBy` with `RepeatOnEveryPage` is repeated on
  every printed page in Excel; in Word it comes once.
* Both: pictures and barcodes float at their place (Word: anchored in the first cell of their
  band; Excel: on the sheet). `Scaling = "Fill"` shows the whole picture as `"Fit"` does. The
  text below a barcode is ordinary text. Excel's printed header and footer take one picture
  each on the left, in the middle and on the right.

In the report designer, the buttons **Word** and **Excel** next to **Preview** open the report
with sample data in the program the desktop uses for these files.

## ZIPArchive

Reads, changes and writes .zip archives (the container of .docx, .xlsx, .odt, .epub, … as well).
An opened archive keeps its bytes; an entry is decompressed only when it is read. Added,
replaced and removed entries take effect in `Data` and `Save`, which copy the unchanged entries
as they are (without decompressing and compressing them again).

```basic
Dim z As New ZIPArchive
z.Add("readme.txt", "Hello")
z.AddFile(SpecialFolder.Documents.Child("Reports"))   ' a folder with everything in it
z.Save(SpecialFolder.Desktop.Child("reports.zip"))

Dim r As ZIPArchive = ZIPArchive.Open(SpecialFolder.Desktop.Child("reports.zip"))
For i As Integer = 0 To r.Count - 1
  Print r.Name(i) + " " + Str(r.Size(i))
Next
Dim text As String = DefineEncoding(r.Read("readme.txt"), Encodings.UTF8)
r.ExtractAll(SpecialFolder.Temporary.Child("unpacked"))
```

| Member | Description |
|---|---|
| `Constructor()` | a new, empty archive |
| `Shared Function Open(f As FolderItem) As ZIPArchive`, `Shared Function FromData(data As MemoryBlock) As ZIPArchive`, `Constructor(data As String)` | an existing archive (a file, an upload, a BLOB) |
| `Function Count() As Integer` | the number of entries, files and folders |
| `Function Name(index) As String` | the entry's name with `/` between folders; folder entries end in `/`. Indexes are 0-based |
| `Function Size(index) As Integer` | the uncompressed size in bytes (check it before reading an archive from an unknown source) |
| `Function IsFolder(index) As Boolean`, `Function Modified(index) As String` | `Modified`: `YYYY-MM-DD HH:MM:SS` as stored (local time), "" if none |
| `Function IndexOf(name) As Integer` (−1 if none), `Function Contains(name) As Boolean` | names are compared exactly; `\` counts as `/` |
| `Function Read(index) As String`, `Function Read(name) As String` | the contents (bytes; text with `DefineEncoding`) |
| `Sub Add(name, data As String, compress As Boolean = True)` | adds an entry or replaces the one of that name, with the current local time; `compress` False stores it uncompressed (e.g. `mimetype` of an .epub) |
| `Sub AddFolder(name)`, `Sub AddFile(f As FolderItem, name = "")` | `AddFile`: a file, or a folder with all its contents, under `name` (its own name if empty) |
| `Sub Remove(index)`, `Sub Remove(name)` | |
| `Function Data() As String`, `Sub Save(f As FolderItem)` | the archive with all changes |
| `Sub Extract(name, f As FolderItem)`, `Sub ExtractAll(folder As FolderItem)` | `ExtractAll` creates the folder and the subfolders; if any name would end up outside the folder (`..`, an absolute path, a drive letter: "zip slip"), nothing is written and a `ZIPException` is raised |

Errors (no archive, damaged data, a missing entry) raise `ZIPException`; an index outside
`0 … Count − 1` raises `OutOfBoundsException`. Compression: deflate (and stored). Encrypted
archives and ZIP64 archives larger than memory are not supported; archives are written with
ZIP64 where an entry needs it.

## Notes

* Word documents can only be written. To fill a Word template, keep the text in the program,
  or use `PDFDocument` ([pdf.md](pdf.md)) for documents that should not be edited.
* Charts, pictures and formats are stored as Excel expects them; LibreOffice, Google Sheets
  and Numbers open the files as well.
* A workbook is kept in memory until `SaveAs`.
