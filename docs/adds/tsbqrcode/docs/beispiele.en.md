# Examples

The examples are available in compilable form in beispiel/CodeBeispiele.tsbnb.txt
(the test compiles the file in a console project).

## QR code of an address

```
Dim q As TsbQRCode = TsbQRCode.Encode("https://example.com/handbuch", TsbQRCode.ECCMedium)
q.ToPicture(8, 4).Save(New FolderItem("/tmp/handbuch.png", FolderItem.PathModes.Native), Picture.Formats.PNG)
```

On a device that can get dirty, use `ECCQuartile` or `ECCHigh`: the symbol becomes
larger, but tolerates 25–30 % damage.

## QR code in the console

```
Print TsbQRCode.Encode("HTTPS://EXAMPLE.COM/A1").ToText(2, True)
```

Upper case letters, digits and `$ % * + - . / :` fit into the alphanumeric mode, and the symbol
becomes smaller. Phones open addresses in upper case just the same.

## Joining a Wi-Fi network

```
Dim q As TsbQRCode = CodeBeispiele.WifiQR("Gast", "geheim;123")
```

The text has the format `WIFI:T:WPA;S:<Name>;P:<Schlüssel>;;`, which phone cameras know. The
QR code shows the Wi-Fi key: do not store or log it.

## Article barcode (EAN-13) for a web page

```
Dim svg As String = TsbBarcode.Encode(TsbBarcode.TypeEAN13, "400638133393").ToSVG(2, 60, True)
' → code for 4006381333931, digits below
```

## Serial number of a component as Data Matrix

```
Dim d As TsbDataMatrix = TsbDataMatrix.Encode("SN-2026-000417", TsbDataMatrix.ShapeAuto)
ImageViewer1.Image = d.ToPicture(6, 2)
```

## UDI label of a medical device

```
Dim d As New TsbGS1
d.Add("01", "0950600013435")     ' GTIN without check digit: becomes 09506000134352
d.Add("17", "271231")            ' usable until 31.12.2027
d.Add("10", "ABC123")            ' batch
d.Add("21", "SN0001")            ' serial number
Dim label As New TsbUdiLabel(d)
label.Title = "Infusionsbesteck IS-200"
Dim svg As String = label.ToSVG               ' dimensions in mm
Dim p As Picture = label.ToPicture(300)       ' for a 300 dpi label printer
```

Result (300 dpi):

![UDI label](beispiel/udi-etikett.png)

Data Matrix and GS1-128 on the label contain
`0109506000134352` `17271231` `10ABC123` `<GS>` `21SN0001`; a scanner delivers
`]d2` or `]C1` and the content with GS as separator.

From the bracket form, as a person types it:

```
Dim d As TsbGS1 = TsbGS1.Parse("(01)09506000134352(17)271231(10)ABC123")
```

## Shipping carton

```
Dim d As New TsbGS1
d.Add("00", "10614141234567890")              ' SSCC, check digit is appended
Dim b As TsbBarcode = d.ToGS1_128             ' text below: (00)106141412345678908
Dim itf As TsbBarcode = TsbBarcode.Encode(TsbBarcode.TypeITF14, "1540014128876")   ' outer carton GTIN
```
