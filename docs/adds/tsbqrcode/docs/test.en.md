# Test

```
tests/run-tests.sh [-v]
```

Sequence (about 30 seconds):

1. **Build** `QrCode/QrCodeTest.tsbnbproj`; a compiler warning counts as an error.
2. **Expected values** (test program, 285 checks): capacities from table 7 of
   ISO/IEC 18004 for all modes and levels (versions 1, 2, 10, 40 – each the maximum amount and
   one more), all 30 Data Matrix sizes and their limits (table 7 of ISO/IEC 16022),
   published check digits (GS1 09506000134352, EAN 4006381333931, UPC 036000291452,
   EAN-8 96385074, SSCC 106141412345678908), patterns of start, stop, check and FNC1 characters,
   EAN parity, GS1 rules (separators, date, leap year, character set, brackets in the value),
   all error cases, image and SVG sizes, escaping in the SVG.
3. **Independent check** (`tests/cross.py`), none of it uses the code of the module:

| Symbol | checked by | Count |
|---|---|---:|
| QR code | `tests/qr_reference.py`: own decoder according to ISO/IEC 18004 (every module, format and version bits, Reed-Solomon syndromes, pad bytes, all three modes); in addition the smallest version, computed here from table 9 of the standard | 144 |
| QR code | ZXing (zxing-cpp) reads every symbol, levels L/M/Q/H, masks 0–7, versions 1–40 | 184 |
| Data Matrix | **libdmtx** builds the same data in the same size: every module must be equal (placement, Reed-Solomon, padding, FNC1) – all 30 sizes, digit pairs, Upper Shift | 130 |
| Data Matrix | ZXing reads every symbol (GS1: identifier `]d2`) | 130 |
| GS1 | element string built once again here (separator rule from figure 7.8.5-2), random AIs, orders, values with special characters | 40 |
| GS1-128 | ZXing (identifier `]C1`, content with GS) | 25 |
| EAN-13 (every first digit), EAN-8, UPC-A, ITF, ITF-14, Code 39, Code 128 (digit sequences, control characters, mixed) | ZXing | 140 |
| UDI label (300 dpi) | ZXing: Data Matrix in the cut-out around the symbol (like an aimed handheld scanner), GS1-128 in the whole label | 3 |

4. **Compiling** in new console, desktop and web projects without warnings, and the example
   `docs/beispiel/CodeBeispiele.tsbnb.txt`. (For desktop and web, `check` of tsbNeoBasic 27 only checks
   the syntax; the type check runs in the console project.)

## Requirements

Python 3 with PIL (Pillow), g++, libdmtx 0.7.x (`libdmtx.so.0`), libZXing 2.x with headers.
Fedora: `libdmtx`, `zxing-cpp`, `zxing-cpp-devel`. Without the header package: unpack the source code of the same
version and set `ZXING_INCLUDE=<zxing-cpp-x.y.z>/core/src`. Checked on 2026-12-14
with zxing-cpp 2.2.1 (source archive SHA-256
`02078ae15f19f9d423a441f205b1d1bee32349ddda7467e2c84e8f08876f8635`, only the headers used;
library from Fedora) and libdmtx 0.7.8.

The checking tools are test tools only; they do not go into the program.

## Further checks on 2026-12-14

| Check | Result |
|---|---|
| Windows x64 (build `--target windows-x64`, under Wine) | 285 checks without errors; label from the Windows build: Data Matrix and GS1-128 read by ZXing |
| tsbGoogleAuth with this `TsbQRCode.tsbnb` (in a copy) | 362 checks and 130 QR cross-checks without errors |
| Scan with a phone (user, sample sheet on screen: QR byte/alphanumeric, Data Matrix, EAN-13, Code 128, Code 39, UDI label) | **all readable** |
| Handheld scanner (user, reads from the screen), the same sample sheet | **all readable** |
| Print quality of a printed label (verifier ISO/IEC 15415/15416) | not measured; depends on printer and material, per product if required |
