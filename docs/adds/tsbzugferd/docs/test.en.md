# Test

```sh
MUSTANG=/pfad/Mustang-CLI-2.27.0.jar tests/run-tests.sh
```

Takes about 40 seconds. Required are the compiler, LibreOffice, Python 3 with lxml, Poppler, Ghostscript, Java and the
[Mustang CLI](validator.en.md). `NO_VALIDATOR=1` explicitly leaves out the validator.

| Part | Content |
|---|---|
| test program (62 checks) | rounding (200,000 products to the cent), totals, special characters, 24 rules of `Validate` individually, embedding, reading out, rejections, cancellation, all tax categories, merging, 1500 damaged files |
| templates | PDF/A-2 and PDF/A-3 from LibreOffice, PDF/A from `PDFDocument`; PDF/A-1 is rejected |
| `pruefen.py`, without code of the module | order of the XML, totals recalculated, attachment, metadata, cross-references; Poppler and Ghostscript open every file without a message |
| validator, valid | 11 XML files and 4 PDF files |
| validator, counter-check | 5 deliberately wrong files (total, tax, missing seller, wrong unit, not PDF/A) must be invalid |
| once, not in `run-tests.sh` | 200,000 random line items with discount and tax, recalculated with Python `Decimal`: no cent of deviation. 15,000 randomly damaged files: read or `TsbZugferdException`, no hang |
| compiling | console, desktop, web and the example without warnings |

## Results on 2026-12-24

| System | Result |
|---|---|
| Linux x64, tsbNeoBasic 27.1.0, Mustang 2.27.0 | everything passed |
| Windows x64 under Wine | test program passed, generated PDF valid according to the validator |
| Linux arm64, Linux armhf, macOS arm64 | compiled only |

Not tested: import into accounting programs, third-party e-invoices, deliberately malicious PDF files.

Found and fixed during this testing: Z-1 to Z-4, see `ROADMAP.md`.
