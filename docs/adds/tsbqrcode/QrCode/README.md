# QrCode – Dateien für das Programm-Projekt

Kopieren, was gebraucht wird (Abhängigkeiten in Klammern):

| Datei | Inhalt |
|---|---|
| `TsbQRCode.tsbnb` | QR-Code |
| `TsbDataMatrix.tsbnb` | Data Matrix ECC 200 |
| `TsbBarcode.tsbnb` | Code 128, GS1-128, EAN-13/8, UPC-A, Code 39, ITF, ITF-14 |
| `TsbGS1.tsbnb` | GS1-Daten (braucht `TsbDataMatrix`, `TsbBarcode`) |
| `TsbUdiLabel.tsbnb` | UDI-Etikett (braucht `TsbGS1`, `TsbDataMatrix`, `TsbBarcode`) |

Nicht kopieren: `Test/`, `build/`, `QrCodeTest.tsbnbproj` (Testprogramm).

Mit tsbGoogleAuth zusammen: `TsbQRCode.tsbnb` nur einmal kopieren (dieselbe Datei, siehe
`docs/einbinden.md`).

```
Dim q As TsbQRCode = TsbQRCode.Encode("https://example.com")
ImageViewer1.Image = q.ToPicture(6, 4)
```

Dokumentation: `docs/README.md`. Test: `tests/run-tests.sh`.
