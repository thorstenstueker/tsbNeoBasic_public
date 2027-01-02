# tsbqrcode – QR code, Data Matrix, barcodes, UDI for tsbNeoBasic (prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.0.1) · Requirement: tsbNeoBasic 27.0.0 or newer · Project types: console, desktop, web

Classes `TsbQRCode` (ISO/IEC 18004), `TsbDataMatrix` (ECC 200), `TsbBarcode` (Code 128, GS1-128,
EAN-13/8, UPC-A, Code 39, ITF, ITF-14), `TsbGS1`, `TsbUdiLabel`. Output as image, SVG or text.
Pure tsbNeoBasic source code.

## Integration

Copy the folder `tsbqrcode/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic automatically compiles every `.tsbnb` file below the project folder.

If you only need a part, you can delete files from `QrCode/`. Observe the dependencies within the module
when doing so: `TsbGS1` needs `TsbDataMatrix` and `TsbBarcode`; `TsbUdiLabel` needs `TsbGS1`,
`TsbDataMatrix` and `TsbBarcode`. `TsbQRCode` stands on its own.

## Dependencies

- **Needs:** nothing.
- **Needed by:** **tsbgoogleauth** (QR code for the setup, class `TsbQRCode`). Whoever
  includes tsbgoogleauth must also include tsbqrcode and must then not delete
  `QrCode/TsbQRCode.tsbnb`.

## Documentation

| File | Contents |
|---|---|
| `QrCode/README.en.md` | files and short example |
| `docs/README.en.md` | entry point to the detailed documentation |
| `docs/einbinden.en.md` | integration per project type |
| `docs/referenz.en.md` | all classes and members |
| `docs/beispiele.en.md` | examples; the code is in `docs/beispiel/CodeBeispiele.tsbnb.txt` |
| `docs/architektur.en.md`, `docs/grenzen.en.md`, `docs/sicherheit.en.md`, `docs/test.en.md` | structure, limits, security, testing |
| `ROADMAP.md` | status, decisions, limits, findings with risk assessment |

In this package the example is called `CodeBeispiele.tsbnb.txt` (in the documentation: `CodeBeispiele.tsbnb`)
so that it is not compiled into the program. To use it, copy the parts into your own code.

Note for AI assistants: before writing code with these classes, read `docs/referenz.en.md` and
`docs/beispiele.en.md`.

Not included: test program, test scripts, project files (see the source repository `tsbQrCode`).
