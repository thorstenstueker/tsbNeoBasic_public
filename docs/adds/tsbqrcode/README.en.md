# tsbQrCode

QR codes, Data Matrix and barcodes for tsbNeoBasic – as BASIC files to be inserted into a
project, pure tsbNeoBasic source code without a library and without network traffic:

- `TsbQRCode` – QR code (ISO/IEC 18004), versions 1–40, L/M/Q/H, numeric/alphanumeric/byte mode
- `TsbDataMatrix` – Data Matrix ECC 200 (ISO/IEC 16022), all 30 sizes, GS1
- `TsbBarcode` – Code 128, GS1-128, EAN-13, EAN-8, UPC-A, Code 39, ITF, ITF-14
- `TsbGS1` – check and prepare GS1 data (UDI-DI/UDI-PI, SSCC)
- `TsbUdiLabel` – accessory: UDI label for medical devices (SVG in mm, image for 300 dpi printers)

| Folder/file | Contents |
|---|---|
| `QrCode/` | the files for the program project, instructions in `QrCode/README.en.md` |
| `QrCode/QrCodeTest.tsbnbproj`, `QrCode/Test/` | test program (does not belong in the program project) |
| `tests/run-tests.sh`, `tests/cross.py`, `tests/qr_reference.py`, `tests/zxread.cpp` | test: expected values of the standards, then every symbol checked by independent readers (ZXing, libdmtx, own QR decoder) |
| `docs/` | **Documentation**: start at `docs/README.en.md`; example `docs/beispiel/CodeBeispiele.tsbnb` |
| `tools/package.sh` | builds the release packages (zip, tar.gz, SHA256SUMS) in `dist/` |
| `ROADMAP.md` | status, decisions, open points with assessment |

Version 27.0.0 (since 2026-12-30, previously 1.0.1), released on 2026-12-14 (package: `tools/package.sh 27.0.0` → `dist/`).

Requirement: tsbNeoBasic 27.0.0 or newer.

Status: 2026-12-14, tested with tsbNeoBasic 27.0.0 (Linux x64, Windows x64 under Wine).
