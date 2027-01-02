# Reference

All classes throw `InvalidArgumentException` with an English
reason on wrong input (for the log; show the user your own message). They never silently produce
a symbol other than the one requested.

Common outputs of the 2D codes (`TsbQRCode`, `TsbDataMatrix`):

| Call | Result |
|---|---|
| `IsDark(x, y) As Boolean` | module in column x, row y (0-based, top left) is dark; outside `False` |
| `ToPicture(moduleSize, border, foreground, background) As Picture` | image, `moduleSize` pixels per module (1–64), `border` modules of quiet zone, colours (default black on white) |
| `ToSVG(moduleSize, border, foreground, background) As String` | SVG document (one path, `crispEdges`) |
| `ToText(border, dark) As String` | text with `█ ▀ ▄` (two module rows per text line) for the console; `dark = False` for dark consoles |

Colours: readers need **dark modules on a light background** with strong contrast. Many phones read
light modules on a dark background (inverted), but not every scanner does.

## TsbQRCode

QR code according to ISO/IEC 18004 (Model 2), versions 1–40.

| Call | Meaning |
|---|---|
| `Shared Encode(text, eccLevel = ECCMedium, maskPattern = -1) As TsbQRCode` | smallest version that holds `text` with the error correction `eccLevel`. `maskPattern` −1: mask with the fewest penalty points (standard 7.8.3), 0–7: this mask (for tests). Too long for version 40: exception |
| `Shared ModeOf(text) As Integer` | the mode that `Encode` takes |
| `Version`, `Size`, `ECC`, `Mode`, `Mask` | version (1–40), modules per side (21–177), error correction, mode, mask |
| `ToPicture(6, 4)`, `ToSVG(6, 4)`, `ToText(2, True)` | defaults; quiet zone at least 2, standard: 4 |

| Constant | Value | |
|---|---|---|
| `ECCLow`, `ECCMedium`, `ECCQuartile`, `ECCHigh` | 0–3 | about 7 %, 15 %, 25 %, 30 % of the symbol may be damaged |
| `ModeNumeric` | 1 | digits only: 3 digits in 10 bits |
| `ModeAlphanumeric` | 2 | `0–9 A–Z`, space, `$ % * + - . / :`: 2 characters in 11 bits |
| `ModeByte` | 4 | everything else: the bytes of the text (UTF-8) |

The mode applies to the whole text (one segment): an address in upper case letters
(`HTTPS://EXAMPLE.COM/A1`) fits into the more compact alphanumeric mode, otherwise it becomes byte.
Maximum amounts (version 40, L): 7089 digits, 4296 alphanumeric characters, 2953 bytes.

Since 2026-12-14 tsbGoogleAuth carries the same file (all 362 checks there passed). Whoever uses both
modules copies it only once.

## TsbDataMatrix

Data Matrix ECC 200 according to ISO/IEC 16022: 24 square sizes (10×10 to 144×144) and
6 rectangular ones (8×18 to 16×48).

| Call | Meaning |
|---|---|
| `Shared Encode(text, shape = ShapeSquare) As TsbDataMatrix` | smallest size of the shape that holds the text; exception if too long (1558 codewords; 49 for rectangular) |
| `Shared EncodeGS1(elementString, shape = ShapeSquare)` | GS1 Data Matrix: FNC1 at the beginning, every `Chr(29)` becomes FNC1; ASCII only. The string is built by `TsbGS1` |
| `Rows`, `Columns`, `DataCapacity` | size in modules (without quiet zone), data codewords of the symbol |
| `ToPicture(6, 2)`, `ToSVG(6, 2)`, `ToText(2, True)` | defaults; quiet zone at least 1 module (standard) |
| `PathData(x0, y0) As String` | SVG path of the dark modules (one module = one unit), for placing the code into a larger SVG |

| Constant | Value | |
|---|---|---|
| `ShapeSquare` | 0 | square only (default, every device reads it) |
| `ShapeRectangle` | 1 | rectangular only (narrow labels) |
| `ShapeAuto` | 2 | the smallest symbol by area; on a tie square |

Encodation: ASCII, two digits in one codeword, bytes above 127 with "Upper Shift" (two
codewords). Text with umlauts is stored as UTF-8 bytes. Readers only show it correctly
if they read the data as UTF-8; phones mostly do, industrial scanners often do not (then
Latin-1). Pure ASCII is safe.

## TsbBarcode

Barcodes (one row of bars and spaces). Check digits are appended or, if
supplied, verified.

| Call | Meaning |
|---|---|
| `Shared Encode(barcodeKind, content, displayText = "") As TsbBarcode` | barcode of the kind `barcodeKind`; `displayText`: text below the code, "" = from the data |
| `Shared CheckDigit(digits) As Integer` | GS1 check digit (modulo 10, weights 3 and 1 from the right) |
| `Kind`, `Data`, `HumanReadable` | kind; data with check digit; text below the code |
| `ModuleCount`, `QuietZoneLeft`, `QuietZoneRight` | modules from the first to the last bar; quiet zone of the standard left/right |
| `IsBar(i)`, `Pattern` | module i dark; all modules as "1"/"0" |
| `ToPicture(moduleWidth = 2, height = 60, showText = True, foreground, background)` | image; module width 1–20 pixels, bar height 10–2000 pixels, with quiet zones, text below |
| `ToSVG(…)` | the same as SVG |
| `SVGContent(x0, y0, moduleWidth, height, showText, color)` | only the SVG elements, for placing the code into a larger SVG |

| Kind (`kind`) | Data | Quiet zone | Use |
|---|---|---|---|
| `TypeCode128` (1) | ASCII 0–127, 1–80 characters; code sets A/B/C are chosen so that the code becomes shortest | 10 | industry, warehouse, documents |
| `TypeGS1_128` (2) | GS1 element string (`TsbGS1`), at most 48 characters; FNC1 at the beginning and for every `Chr(29)` | 10 | logistics, linear UDI |
| `TypeEAN13` (3) | 12 digits (13 with check digit) | 11/7 | retail (GTIN-13) |
| `TypeEAN8` (4) | 7 (8) digits | 7/7 | small packages |
| `TypeUPCA` (5) | 11 (12) digits | 9/9 | retail USA/Canada (GTIN-12) |
| `TypeCode39` (6) | 1–40 of `0–9 A–Z - . space $ / + %`; text below the code with `*` | 10 | older industrial/government systems |
| `TypeITF` (7) | even number of digits, 2–80 | 10 | Interleaved 2 of 5 |
| `TypeITF14` (8) | 13 (14) digits; in the image with bearer bars top and bottom | 10 | outer cartons (GTIN-14) |

Width ratio for Code 39 and ITF: 3 : 1. With EAN/UPC the guard patterns are longer in the image,
the digits stand in groups below (first digit to the left of the code).

## TsbGS1

GS1 element strings: the data of a UDI (GTIN as UDI-DI; batch, serial number, dates as UDI-PI)
and of logistics.

| Call | Meaning |
|---|---|
| `Add(ai, aiValue)` | add an element. Checks length, characters, check digit, date. GTIN/SSCC without check digit: it is appended. Unknown AI, duplicate AI, wrong value: exception |
| `Shared Parse(text) As TsbGS1` | reads the bracket form `(01)09506000134352(17)271231(10)ABC123` and checks like `Add` |
| `Count`, `AIAt(i)`, `ValueAt(i)`, `Value(ai)` | read elements; `Value` returns "" without the AI |
| `ElementString` | string for the symbol: AI and value one after another, `Chr(29)` after every value without a predefined length, except at the end |
| `HumanReadable` | bracket form for people |
| `ToDataMatrix(shape = 0)` | GS1 Data Matrix |
| `ToGS1_128()` | GS1-128 with the bracket form below; more than 48 characters: exception |
| `Shared AIInfo(ai)`, `Shared AIName(ai)` | rule of the AI (`kind;F/V;length;check;name`) and its short name, "" if unknown |

Known AIs (length F = fixed, V = at most):

| AI | Contents | Format | Check |
|---|---|---|---|
| 00 | SSCC (shipping unit) | 18 digits F | check digit |
| 01 | GTIN (UDI-DI) | 14 digits F | check digit |
| 02 | GTIN of the content | 14 digits F | check digit |
| 10 | batch/lot (LOT) | up to 20 characters V | character set 82 |
| 11, 12, 13, 15, 16, 17 | production, due, packaging, best-before, sell-by, **expiry date** | YYMMDD F | date; DD = 00 allowed (without day) |
| 20 | variant | 2 digits F | – |
| 21 | serial number (SN) | up to 20 characters V | character set 82 |
| 22, 235, 240, 241, 250, 400, 7240 | further identifiers, customer part number, order number, protocol | up to 20/28/30 characters V | character set 82 |
| 30, 37 | count | up to 8 digits V | – |
| 422 | country of origin | 3 digits F | – |
| 7003 | expiry with time | YYMMDDHHMM F | date with day, hour ≤ 23, minute ≤ 59 |
| 8200 | product URL | up to 70 characters V | character set 82 |

Character set 82 (GS1): `A–Z a–z 0–9` and `! " % & ' ( ) * + , - . / : ; < = > ? _`; no
space, no umlauts.

Separators: after AIs with a **predefined length** (beginning with 00–04, 11–20, 31–36, 41;
GS1 General Specifications figure 7.8.5-2) no separator follows, after all others it does (also
after 422 and 7003, although of fixed length). The order stays as added. Recommendation: values
of fixed length first, variable ones last (saves separators).

Bracket form with brackets in the value: a new element begins only at `(` + known AI + `)`.
A variable value that itself contains something like this (e.g. `A(17)B`) is ambiguous in the bracket
form; pass such data with `Add`.

## TsbUdiLabel (accessory)

UDI label from GS1 data: GS1 Data Matrix on the left, on the right the "UDI" symbol and every element as
human readable text with a symbol according to ISO 15223-1 (LOT and SN framed, hourglass for the expiry date,
factory for the production date, otherwise the short name), dates additionally as YYYY-MM-DD, below it
GS1-128 of the same data if they fit into 48 characters.

| Call | Meaning |
|---|---|
| `Constructor(data As TsbGS1)` | `Nil` or empty: exception |
| `Title` | product name at the top ("" = none) |
| `DataMatrixModule` (0.5) | module size of the Data Matrix in mm (0.25–1.5) |
| `BarModule` (0.33), `BarHeight` (10) | module width and height of the GS1-128 in mm (0.25–1.0; 5–40) |
| `ShowLinear` (True), `ShowFrame` (True) | draw GS1-128; thin frame (cutting line) |
| `Width`, `Height` | size in mm |
| `ToSVG() As String` | SVG with width and height in mm (for printing in original size) |
| `ToPicture(dpi = 300) As Picture` | image for a label printer with `dpi` (150–1200) |

`ToPicture` rounds every module size to **whole printer dots** (300 dpi: 0.5 mm → 6 dots =
0.508 mm, 0.33 mm → 4 dots = 0.339 mm), as GS1 requires for printing. Modules of unequal
width (5 and 6 dots alternating) made the code hard to read for readers; through the
rounding the image becomes larger by a few dots.

Whether a label meets the UDI rules of a market (EU MDR annex VI, FDA 21 CFR 801.20,
requirements of the issuing entity) is decided by the manufacturer. The module draws what the data
say.
