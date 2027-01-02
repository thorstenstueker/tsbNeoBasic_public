# Integration

## 1. Files into the project

Copy the files from `QrCode/` into the folder of the program project (without `Test/`, `build/`
and `QrCodeTest.tsbnbproj`). You do not need all of them:

| File | Contents | needs |
|---|---|---|
| `TsbQRCode.tsbnb` | QR code | – |
| `TsbDataMatrix.tsbnb` | Data Matrix ECC 200 | – |
| `TsbBarcode.tsbnb` | Code 128, GS1-128, EAN-13/8, UPC-A, Code 39, ITF, ITF-14 | – |
| `TsbGS1.tsbnb` | check and build GS1 element strings (UDI data) | `TsbDataMatrix`, `TsbBarcode` |
| `TsbUdiLabel.tsbnb` | UDI label (accessory) | `TsbGS1`, `TsbDataMatrix`, `TsbBarcode` |

Examples: only QR codes → `TsbQRCode.tsbnb`. Barcodes for articles → `TsbBarcode.tsbnb`.
UDI labels → all except `TsbQRCode.tsbnb`.

The files are compiled firmly into the program. No further file and no library lies next to the
program. They compile without warnings in console, desktop and web projects.

All files of one state belong together (version in `VERSION` of the package). Do not change them
individually: changes belong in this repository, with a test (see [test.en.md](test.en.md)).

## 2. Together with tsbGoogleAuth

Since 2026-12-14 tsbGoogleAuth carries **the same** `TsbQRCode.tsbnb` (maintained here). Whoever uses both
modules copies the file only once; two files with the same class do not compile.
If the states differ, take the newer one from tsbQrCode.

## 3. Displaying and printing

| Target | Call |
|---|---|
| Desktop window | `ImageViewer1.Image = q.ToPicture(6, 4)` |
| Web page | `WebImageViewer1.Picture = q.ToPicture(6, 4)` or place the SVG into a page (`q.ToSVG(6, 4)`) |
| File | `q.ToPicture(8, 4).Save(f, Picture.Formats.PNG)` |
| Console | `Print q.ToText(2, True)` (light console) or `ToText(2, False)` (dark one) |
| Label printer | `label.ToPicture(300)` at 300 dpi; print **without scaling** (100 %), otherwise the modules become unequal |
| Printing in original size | `label.ToSVG` (dimensions in mm) |

Size: for phones, 4–8 pixels per module on screen are enough for the QR code. For printing,
the module size in mm counts: QR at least about 0.4 mm, Data Matrix (GS1 healthcare) mostly
0.255–0.615 mm, EAN-13 nominal 0.33 mm.

## 4. Handling errors

Wrong inputs (too long, wrong check digit, unknown AI, invalid date) throw
`InvalidArgumentException`:

```
Try
  Dim d As TsbGS1 = TsbGS1.Parse(TextField1.Text)
  ImageViewer1.Image = d.ToDataMatrix.ToPicture(6, 2)
Catch e As InvalidArgumentException
  MessageBox("Die GS1-Daten sind ungültig: " + e.Message)
End Try
```

The text of the exception is in English and names the AI and the reason. Show your own
message to users if necessary.
