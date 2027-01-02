# tsbQrCode – documentation

Version 27.0.0 (since 2026-12-30, previously 1.0.1), released on 2026-12-14. Status: 2026-12-14, tested with tsbNeoBasic 27.0.0
(Linux x64, Windows x64 under Wine).

tsbQrCode generates **2D codes and barcodes** in tsbNeoBasic programs:

| Class | Symbols |
|---|---|
| `TsbQRCode` | QR code (ISO/IEC 18004), versions 1–40, error correction L/M/Q/H, numeric, alphanumeric and byte mode |
| `TsbDataMatrix` | Data Matrix ECC 200 (ISO/IEC 16022), all 30 sizes, GS1 Data Matrix |
| `TsbBarcode` | Code 128, GS1-128, EAN-13, EAN-8, UPC-A, Code 39, ITF, ITF-14 |
| `TsbGS1` | check GS1 data (UDI, logistics) and prepare it for the symbols |
| `TsbUdiLabel` | **Accessory:** ready-made UDI label for medical devices (GS1 Data Matrix, symbols according to ISO 15223-1, human readable text, GS1-128) as SVG in mm or as an image for the label printer |

The module is **pure tsbNeoBasic code** like tsbPostgres and tsbGoogleAuth: source files
that are copied into the program project. No library next to the program, no network traffic,
no third-party services. What it does is written completely in the `.tsbnb` files. It is thereby part
of your own framework and not SOUP.

Output in each case as `Picture` (desktop, web, file), SVG (web, print) or – for QR and Data
Matrix – as text with block characters for the console.

## Requirements

| What | Requirement |
|---|---|
| tsbNeoBasic | 27.0.0 or newer |
| Project type | console, desktop, web (checked with `tsbneobasic check`) |
| Display | `ImageViewer`/`WebImageViewer`, SVG or console |

## Contents

| File | Contents |
|---|---|
| [einbinden.en.md](einbinden.en.md) | which files, together with tsbGoogleAuth, displaying and printing, errors |
| [referenz.en.md](referenz.en.md) | all classes, calls, constants; GS1 AIs |
| [beispiele.en.md](beispiele.en.md) | QR code, console, Wi-Fi, EAN-13, component, UDI label, shipping carton |
| [architektur.en.md](architektur.en.md) | structure and methods of the standards |
| [sicherheit.en.md](sicherheit.en.md) | what the module ensures, obligations of the program |
| [test.en.md](test.en.md) | test with independent readers (ZXing, libdmtx, own QR decoder) |
| [grenzen.en.md](grenzen.en.md) | what is missing, printing, history of findings |
