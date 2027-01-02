# QrCode – files for the program project

Copy what is needed (dependencies in brackets):

| File | Contents |
|---|---|
| `TsbQRCode.tsbnb` | QR code |
| `TsbDataMatrix.tsbnb` | Data Matrix ECC 200 |
| `TsbBarcode.tsbnb` | Code 128, GS1-128, EAN-13/8, UPC-A, Code 39, ITF, ITF-14 |
| `TsbGS1.tsbnb` | GS1 data (needs `TsbDataMatrix`, `TsbBarcode`) |
| `TsbUdiLabel.tsbnb` | UDI label (needs `TsbGS1`, `TsbDataMatrix`, `TsbBarcode`) |

Do not copy: `Test/`, `build/`, `QrCodeTest.tsbnbproj` (test program).

Together with tsbGoogleAuth: copy `TsbQRCode.tsbnb` only once (the same file, see
`docs/einbinden.en.md`).

```
Dim q As TsbQRCode = TsbQRCode.Encode("https://example.com")
ImageViewer1.Image = q.ToPicture(6, 4)
```

Documentation: `docs/README.en.md`. Test: `tests/run-tests.sh`.
