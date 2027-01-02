# Limits

## Not included

| What | Consequence | Way out |
|---|---|---|
| QR: mixed segments (e.g. byte + numeric in one symbol) | a text with lower case letters and long digit sequences is encoded entirely in byte mode, the symbol is slightly larger than necessary | – |
| QR: ECI (character set identifier), Kanji mode, Micro QR, Structured Append, GS1 QR | almost all phones read UTF-8 without ECI correctly, some scanners as Latin-1 | – |
| Data Matrix: encodations C40, Text, X12, EDIFACT, Base 256 | ASCII only (with digit pairs): long text in upper case letters needs a larger symbol than necessary (up to about ⅓ more) | of no significance for UDI (mostly digits) |
| Data Matrix: ECI, Macro, Structured Append, DMRE (rectangular extension ISO 21471) | – | – |
| Code 128: FNC4 (Latin-1 above 127) | characters above 127 are rejected | Data Matrix or QR |
| EAN/UPC: add-on symbols (2/5 digits), UPC-E, EAN-13 with price/weight encoding | – | – |
| Code 39: modulo 43 check character, Full ASCII; HIBC | – | Code 128 |
| Codabar, PDF417, Aztec, DotCode, GS1 DataBar | – | – |
| GS1: only the AIs of the table in [referenz.en.md](referenz.en.md#tsbgs1) | other AIs are rejected (not guessed) | extend the table in `TsbGS1.AIInfo`, with a test |
| GS1: century | check and display assume 2000–2099 (GS1: sliding window of −49/+50 years); a leap year 2100 does not enter the window until 2051 | – |
| Reading codes | the module only generates | – |

## Printing and display

- `TsbUdiLabel.ToPicture` rounds modules to whole dots; the image therefore deviates by a few
  percent from the mm dimensions (300 dpi: 0.5 → 0.508 mm). `ToSVG` has the exact mm dimensions; when
  printing the SVG, the printer determines the rounding.
- Font in the image: the default font of the platform (`Graphics`); in the SVG "DejaVu Sans" with
  fallback fonts. The width of the human readable text in the layout is estimated (0.61 × font size per character).
- ZXing does not always find a Data Matrix in a large image next to text (it reads the same matrix
  on its own or in a cut-out). Aimed handheld scanners and phones read the cut-out;
  the test therefore checks it this way. This is a property of ZXing, not an error of the symbol.

## History

Errors that were found by the independent readers and fixed during development (2026-12-14, before any
release):

| Finding | found by | Fix |
|---|---|---|
| EAN-13 with a leading **6**: parity LGGGLG instead of **LGGGLL** (table 3 of ISO/IEC 15420) – the code was unreadable for scanners | ZXing read all EAN-13 except those with 6 | table corrected; test with the expected parity for 6 and ZXing cases for every first digit |
| `TsbGS1.Parse`: a `(` in the value (permitted in the GS1 character set) was read as the start of a new element | random GS1 values in the cross-test | new element only at `(known AI)`, fixed lengths are counted off; tests with brackets in the value |
| UDI label: modules alternately 5 and 6 dots wide (0.5 mm at 300 dpi) | ZXing did not find the Data Matrix in the label | modules on whole dots (grid); hourglass/factory drawn without `DrawPolygon` |
