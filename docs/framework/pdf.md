# PDF documents

`PDFDocument` creates PDF files. The layout is described in **Typst**, a modern typesetting
language; Typst is built into the runtime as a library – no external program, no license, no
network access. PDF documents work in desktop, console and web programs and in mobile apps;
not on ESP32.

`PDFDocument` is an addition of tsbNeoBasic; API 1 has no PDF class. A program that does not
use it carries none of it (the linker leaves the PDF engine out).

```
Dim doc As PDFDocument = PDFDocument.FromTypst( _
  "#set page(paper: ""a4"")" + EndOfLine + _
  "= Invoice #sys.inputs.Number" + EndOfLine + _
  "Customer: #sys.inputs.Customer.Name" + EndOfLine + _
  "#table(columns: 2, ..sys.inputs.Items.map(i => (i.Name, str(i.Price))).flatten())")
doc.Data("Number") = 4711
doc.Data("Customer") = customerDict          // Dictionary: Customer.Name, Customer.City …
doc.Data("Items") = db.SelectSQL("SELECT Name, Price FROM items")   // one entry per row
doc.Title = "Invoice 4711"
doc.SaveAs(SpecialFolder.Documents.Child("invoice.pdf"))
```

The Typst language is documented at typst.app/docs (the reference of the functions, the
tutorial). The text of a `PDFDocument` can use everything of Typst's standard library: text,
headings, lists, tables, grids, images, shapes, page settings, headers and footers, page
numbers, footnotes, formulas, bibliographies.

## PDFDocument

| Member | Description |
|---|---|
| `Constructor()` / `Constructor(typstSource As String)` | a new document, empty or with Typst text |
| `Shared Function FromTypst(source As String) As PDFDocument` | the same as `New PDFDocument(source)` |
| `Source As String` | the Typst text |
| `Data(name As String) As Variant` (get/assign) | data for the text, under `sys.inputs.<name>` |
| `Sub AddFile(name As String, data As MemoryBlock)` | a file the text uses by name: an image (`#image("logo.png")`), a Typst file (`#include "part.typ"`), data (`#json("x.json")`), a font |
| `Sub AddFile(f As FolderItem, name As String = "")` | the same from a file (under its own name unless `name` is given) |
| `Title`, `Author`, `Subject`, `Keywords As String` | document properties in the PDF; several authors or keywords separated by commas. Empty: what the text sets with `#set document(…)` |
| `Language As String` | the language of the text (`"de"`, `"en-GB"`, `"de_CH"`): hyphenation, quotation marks, the language entry of the PDF |
| `PDFA As Boolean` | the file conforms to **PDF/A-2b** (long-term archiving): fonts embedded, metadata as XMP; content PDF/A does not allow is an error |
| `Function PageCount() As Integer` | number of pages |
| `Sub SaveAs(f As FolderItem)` | writes the PDF file |
| `Function ToString() As String` / `ToMemoryBlock() As MemoryBlock` | the PDF file as bytes (for HTTP, e-mail, a web download, a database field) |
| `Function PageImage(index As Integer, resolution As Double = 144) As Picture` | page `index` (0-based) as a picture with `resolution` pixels per inch, e.g. for a preview |

The document is laid out when a result is needed (`PageCount`, `ToString`, `SaveAs`,
`PageImage`) and kept until the text, the data or a property changes; several results of the
same document cost one layout.

### Data

`Data(name)` passes a value to the text; the text reads it as `sys.inputs.<name>`:

| BASIC value | in Typst |
|---|---|
| String | string |
| Integer types, Boolean | integer, boolean |
| Double, Single, Currency | floating-point number |
| `Date`, `DateTime` | string `"YYYY-MM-DD HH:MM:SS"` |
| `Dictionary` | dictionary (`sys.inputs.Customer.Name`; keys as text) |
| `JSONItem` | dictionary or array, as in the JSON text |
| array of any element type | array (`#for t in sys.inputs.Tags [...]`) |
| `RowSet` / `RecordSet` | array with one dictionary per row (`row.Name`, `row.Price`) |
| `Nil` | `none` |

Data is set as text and never run as Typst, whatever it contains – see
[Using reports and data safely](#using-reports-and-data-safely).

Values inside dictionaries, arrays and JSONItems are converted the same way. Other objects
raise a `PDFException`.

### Files and fonts

Files the text names (`image`, `include`, `read`, `json`, `csv`) are looked up first among the
files added with `AddFile`, then relative to the current folder of the program. Typst packages
from the network (`#import "@preview/…"`) are not available; add the files of a package with
`AddFile` and import them by name instead.

Fonts: built in are Libertinus Serif (text, the default), DejaVu Sans Mono (code) and New
Computer Modern Math (formulas); the fonts installed on the computer can be used as well (`#set text(font: "Arial")`). Every
font used is embedded in the PDF. A font file added with `AddFile` is not used as a font yet.

### Barcodes and QR codes

Typst text gets the function `barcode` from the built-in file `/tsbneobasic.typ`:

```typst
#import "/tsbneobasic.typ": barcode
#barcode("EAN13", "4006381333931", width: 40mm, height: 20mm)
#barcode("QRCode", sys.inputs.Link, width: 25mm, level: "Q")
```

| Argument | Meaning |
|---|---|
| type | `"EAN13"`, `"EAN8"`, `"UPCA"`, `"Code128"`, `"Code39"`, `"ITF"`, `"QRCode"`, `"DataMatrix"` |
| data | the contents as text; what the types can hold: see [Barcode](graphics.md#barcode) |
| `width`, `height` | size including the light margin; QR code and Data Matrix stay square (default 40 mm wide) |
| `show-text` | the text below the bars (default `true`) |
| `level` | error correction of QR codes: `"L"`, `"M"` (default), `"Q"`, `"H"` |
| `fill` | color of the bars (default `black`) |
| `quiet` | leave the light margin that readers need (default `true`) |

They are vector graphics, sharp at every size. Data the type cannot hold (a wrong check digit)
raises a `PDFException`.

### Errors

An error in the text or the data raises a `PDFException`:

| Member | Description |
|---|---|
| `Message As String` | Typst's message with hints, starting with `line N:` |
| `Line As Integer` | the line in the Typst text (1-based), 0 if the error has no position |

```
Try
  doc.SaveAs(f)
Catch e As PDFException
  MsgBox("The invoice layout has an error in line " + Str(e.Line) + ": " + e.Message)
End Try
```

`PageImage` with a page that does not exist raises a `PDFException` as well.

## Reports

A **report** is a project item drawn in the IDE's report designer (**Insert → New project
item → Report (PDF)**): a page with bands and the elements in them. The compiler turns it into
Typst text; the program creates the document from it and passes the data:

```
Dim doc As New PDFDocument(New Invoice)        // or PDFDocument.FromReport(New Invoice)
doc.Data("Customer") = customerDict
doc.Data("Items") = db.SelectSQL("SELECT Name, Price FROM items")
doc.SaveAs(f)
```

| Band (`ReportBand.Kind`) | Where it appears |
|---|---|
| `PageHeader`, `PageFooter` | on every page, exactly where it is drawn; the content of the pages lies between them |
| `ReportHeader`, `ReportFooter` | once, at the start / at the end of the content |
| `Detail` | once for every record of `DataSource` – the name of an array or `RowSet` passed with `Data` – or once without one; the records flow over the pages, a record is never split |
| `GroupHeader`, `GroupFooter` | directly above / below a detail band: before / after every group of records with the same value in the field `GroupBy`; without `GroupBy` once before / after the whole list (a table header / footer) |

The bands between page header and footer follow each other in the order in which they are
drawn, with the space drawn between them; the content of every page starts where the first of
them is drawn. Between the records of a detail band there is no space (the band's height is
the distance); a space drawn between a group header and the detail band comes once per group,
one at the top of a page is left out.

### Groups and totals

Group bands belong to the detail band they are drawn against: the group headers directly above
it, the group footers directly below it. A group is a run of consecutive records with the same
`GroupBy` value, so the data comes **sorted** by the group fields (`ORDER BY Category`).
Several group headers are nested groups, the top one is the outermost; the footers go the
other way, the lowest one closes the outermost group. In a group header or footer, the fields
of the records (`[Category]`) show the group's first record.

`RepeatOnEveryPage = True` repeats a group header on every page its group continues on – a
group header without `GroupBy` with it is a table header on every page. A group header is
never left alone at the bottom of a page.

```
Columns       GroupHeader  RepeatOnEveryPage = True     Article          Price
CategoryHead  GroupHeader  GroupBy = "Category"         [Category]
Lines         Detail       DataSource = "Items"         [Name]           [Price:#,##0.00]
CategoryFoot  GroupFooter  GroupBy = "Category"         [count()] articles: [sum(Price):#,##0.00]
Total         ReportFooter                              Total: [sum(Items.Price):#,##0.00]
```

**Totals** are fields with a function, in any text; a format works as with other fields:

| Field | Value |
|---|---|
| `[sum(Price)]` | the sum of the field (records without a number in it are left out; no records: 0) |
| `[avg(Price)]`, `[min(Price)]`, `[max(Price)]` | average, smallest, largest value (empty without records) |
| `[count()]`, `[count(Price)]` | the number of records / of records that have the field |

Which records they count: in a group header or footer the group's, in a detail band the
records of its innermost group (or all), in the other bands (report and page header/footer)
all records of the first detail band. `[sum(Items.Price)]` names the data source.

**Per page and running**: the same functions with `page` or `run` in front.

| Field | Value |
|---|---|
| `[pagesum(Price)]`, `[pagecount()]`, `[pageavg(…)]` … | over the records on this page |
| `[runsum(Price)]`, `[runcount()]` … | over the records up to here: in a detail band up to its record (a running balance), in the page footer up to the end of the page, in the **page header** up to the end of the previous page – the amount carried over |

```
Head  PageHeader   Carried over: [runsum(Price):#,##0.00]
Foot  PageFooter   This page: [pagesum(Price):#,##0.00]   Carried forward: [runsum(Price):#,##0.00]
```

| Element | Properties |
|---|---|
| `ReportText` | `Text` with fields, `FontName`, `FontSize` (points), `Bold`, `Italic`, `Underline`, `TextColor`, `BackgroundColor`, `Alignment` (`"Left"`, `"Center"`, `"Right"`) |
| `ReportLine` | `LineWidth`, `LineColor`; horizontal if wider than high, else vertical |
| `ReportRectangle` | `BorderWidth`, `BorderColor`, `FillColor`, `CornerRadius` |
| `ReportBarcode` | `BarcodeType` (`"EAN13"`, `"EAN8"`, `"UPCA"`, `"Code128"`, `"Code39"`, `"ITF"`, `"QRCode"`, `"DataMatrix"`), `Data` with fields as in a text (`[EAN]`; empty: no barcode), `ErrorCorrection` of QR codes (`"L"`, `"M"`, `"Q"`, `"H"`), `ShowText`, `BarColor`. The frame includes the light margin |
| `ReportImage` | a picture: `Image` (a picture of the project, `Image = Logo`) or `DataField` (the name of a field with a picture, see below); `Scaling`: `"Fit"` (the whole picture, proportions kept), `"Fill"` (the frame filled, the rest cut off), `"Stretch"`. A record without a picture shows nothing |

Pictures in the data are a `Picture`, or the bytes of a PNG, JPEG or GIF file in a `String` or
`MemoryBlock` – so a BLOB column of a `RowSet` works as it is. JPEG files go into the PDF
unchanged. In Typst text such a value is `bytes`: `#image(sys.inputs.Photo)`.

### Conditions

Every element and every band has a `Condition`: it is shown only if the condition holds.

```
Condition = "[Amount] = 0"                         ' sold out
Condition = "[Discount] > 0 And [Customer.Country] <> ""DE"""
Condition = "[page] > 1"                           ' not on the first page
Condition = "[Photo]"                              ' only records with a photo
```

- Fields stand in square brackets as in texts, also totals (`[sum(Price)] > 1000`), `[page]`,
  `[pages]` and `[date]` (as `YYYY-MM-DD`, so it can be compared with dates of the data).
- `=`, `<>`, `<`, `<=`, `>`, `>=`, `And`, `Or`, `Not`, parentheses, numbers, texts in quotes,
  `True`, `False`. Texts are compared without regard to case. A missing field is like an empty
  text and is neither larger nor smaller than a number.
- A field alone holds if it has a value that is not `False`, 0 or empty.
- A flowing band whose condition does not hold takes no room. **Totals count its records all the
  same**; to leave records out of the totals, leave them out of the data.
- A condition that cannot be read is an error when the project is compiled. The designer marks
  elements with a condition with a `?`; its preview with sample data shows them all.

Fields in texts, in square brackets:

| Field | Value |
|---|---|
| `[Name]` | a field of the current record (in a detail band), else the data `Name` |
| `[Customer.City]` | a value inside a Dictionary / JSONItem (dots go deeper) |
| `[Price:#,##0.00]` | a number with a format: digits after the point as in the pattern, `,` groups thousands; decimal comma and thousands point for German and other languages (`Language` of the report) |
| `[sum(Price)]`, `[count()]`, `[pagesum(Price)]`, `[runsum(Price)]` … | totals, see [Groups and totals](#groups-and-totals) |
| `[page]`, `[pages]` | page number, number of pages |
| `[date]`, `[date:[day].[month].[year]]` | today's date (Typst's date format) |
| `[[` | a `[` |

The page (`PDFReport`): `Width`/`Height` in points, `Title`, `Language`.

### Using reports and data safely

A report is safe by construction: its layout is fixed when the program is compiled, and the
data arrives only through `Data(name)`. Data is always set as **text** – it is never run as
Typst, whatever it contains (`#`, `[`, `]`, `$`, `#read(...)`). Records from a database, input
of users, imported files: all of it may be passed this way.

Rules:

- Fetch the data in the program (in SQL with bound parameters, `Prepare` / `Bind`) and pass it
  with `Data(name)`. Let the report – or your own Typst text – read it (`[Customer.Name]`,
  `sys.inputs.Customer.Name`).
- Your own Typst text (`FromTypst`, `New PDFDocument(source)`) is code: write it yourself, as a
  constant or a file of the program. **Never put data together into it** that the program did not
  write itself (input, database fields, files, network), and never pass such data to Typst's
  `eval`.

```
// wrong: the customer name becomes Typst code
Dim doc As PDFDocument = PDFDocument.FromTypst("Customer: " + rs.Column("Name").StringValue)

// right: the text is fixed, the name is data
Dim doc As PDFDocument = PDFDocument.FromTypst("Customer: #sys.inputs.Name")
doc.Data("Name") = rs.Column("Name").StringValue
```

Text put together into the source is run: a name such as `#read("settings.ini")` would put that
file of the program's folder (see [Files and fonts](#files-and-fonts)) into the PDF, a loop
could keep the program busy. With `Data` the same name is printed as it is.

The same report can also be written as a Word document or an Excel workbook, with the same
data: `New DOCXDocument(New Invoice)`, `New XLSXWorkbook(New Invoice)` – see
[office.md](office.md#reports-as-word-and-excel-files).

## PDFSignature

Signs a PDF so that PDF readers (Adobe Acrobat Reader, Poppler, …) show the signature and check
that the file has not changed since: PAdES baseline B-B, or B-T with a time stamp (`/SubFilter /ETSI.CAdES.detached`,
CMS with SHA-256 and the signing-certificate-v2 attribute). An addition of tsbNeoBasic.

**PDFs made by the program itself** (with `PDFDocument`, including reports) are signed as they
are. **PDFs of other programs** go through `Normalize` first:

```basic
Dim signed As String = sig.Sign(PDFSignature.Normalize(foreignPDF))
```

`Normalize` reads the file completely and writes it again in a clean form. Pages, text, form
fields and attachments stay the same, the bytes do not: the signature covers the **rewritten**
file, so keep that one. It refuses, with a `PDFException`, files that are damaged, encrypted
(also those that open without a password), already signed (rewriting would break that
signature) or larger than 256 MB. A large file needs several times its size in memory.

`Normalize` checks that a file is sound, not what it says. A signature states that the signer
stands behind the contents: a program should not sign unseen what users upload.

```basic
Dim doc As New PDFDocument
doc.Source = "= Delivery note" + EndOfLine + "…"
doc.PDFA = True

Dim sig As New PDFSignature
sig.Certificate = certificatePEM      ' the signer's certificate, then its chain
sig.PrivateKey = keyPEM
sig.Password = keyPassword            ' for an encrypted key
sig.SignerName = "Quality assurance"
sig.Reason = "Released"
sig.Location = "Hamburg"
Dim signed As String = sig.Sign(doc.ToString)
```

| Member | Meaning |
|---|---|
| `Certificate As String` | PEM text: the signer's certificate first, then the certificates of its chain (they are put into the signature) |
| `PrivateKey As String` | PEM text of the private key: PKCS#8 (`PRIVATE KEY`, also `ENCRYPTED PRIVATE KEY`), PKCS#1 (`RSA PRIVATE KEY`) or SEC1 (`EC PRIVATE KEY`); RSA or ECDSA with the curve P-256. Empty: the key is in `Certificate` |
| `Password As String` | the password of an encrypted key |
| `SignerName`, `Reason`, `Location`, `ContactInfo As String` | shown by the reader with the signature (optional) |
| `ShowOnPage(page As Integer, left, top, width, height As Double)` | shows the signature on a page: 1 is the first page, -1 the last; points (1/72 inch) from the top left corner. Page 0: invisible again |
| `Appearance As Picture` | what a visible signature shows, for example a company stamp; `Nil`: name, reason, location and time as text |
| `TimeStampURL As String` | address of a time stamp authority (RFC 3161), `http://…` or `https://…`; empty: no time stamp |
| `TimeStampTimeout As Integer` | seconds to wait for the time stamp (30) |
| `Sign(pdf As String) As String` | the PDF (its bytes) with the signature |
| `Shared Normalize(pdf As String) As String` | a PDF of another program, written again in the form `Sign` needs (see above) |
| `SignFile(source As FolderItem, destination As FolderItem)` | signs a file into another (or the same) file |

The signature is **appended** to the file (an incremental update): the bytes of the original
file stay as they were, a PDF/A file stays PDF/A, and a signed file can be signed again (both
signatures stay valid; the reader shows what each one covers). Without `ShowOnPage` the signature
is invisible: the reader lists it in its signature panel.

```basic
sig.ShowOnPage(-1, 340, 700, 200, 60)            ' last page, bottom right on A4
sig.TimeStampURL = "https://tsa.example.com"     ' the address your authority gives you
```

The signing time in the file (`/M`) is the computer's clock. With `TimeStampURL` the signature also
gets a **trusted time stamp** (PAdES B-T), which proves that it existed at that time, even after the
certificate has expired. Only a hash of the signature is sent to the authority, never the document.
`Sign` checks that the answer belongs to this signature; it does **not** judge the authority's
certificate, the PDF reader does that. If no time stamp comes, `Sign` raises a `PDFException` and
nothing is signed.

Whether the reader calls the signature *valid* depends on the certificate: a certificate of a
trusted authority (for Adobe: the AATL list) is accepted at once; for a certificate of your own
– for example of the company's own authority – the reader shows that the document is unchanged
and asks to trust the certificate (Acrobat: *Signature properties → Show signer's certificate →
Trust*), after which it is shown as valid.

Errors raise a `PDFException`: no certificate, a key that does not fit or cannot be read
(wrong password), a file that is not a PDF. `Sign` itself needs a classic
cross-reference table, as `PDFDocument` writes it; PDFs with compressed cross-reference
streams (PDF 1.5 object streams) are refused with a message that names `Normalize`.

Keep the private key out of the program: read it from a file with restricted rights or from
the key store at run time, not from a constant (see
[language/variables.md](../language/variables.md#secret-constants-secret)).

## Planned

Images and conditions in reports, objects as data, project
fonts and the web/mobile integration follow; see the roadmap.
