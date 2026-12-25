# Beispiele

Die Beispiele stehen übersetzbar in beispiel/CodeBeispiele.tsbnb.txt
(der Test übersetzt die Datei in einem Konsolenprojekt).

## QR-Code einer Adresse

```
Dim q As TsbQRCode = TsbQRCode.Encode("https://example.com/handbuch", TsbQRCode.ECCMedium)
q.ToPicture(8, 4).Save(New FolderItem("/tmp/handbuch.png", FolderItem.PathModes.Native), Picture.Formats.PNG)
```

Auf einem Gerät, das verschmutzen kann, `ECCQuartile` oder `ECCHigh` nehmen: Das Symbol wird
größer, verträgt aber 25–30 % Schaden.

## QR-Code in der Konsole

```
Print TsbQRCode.Encode("HTTPS://EXAMPLE.COM/A1").ToText(2, True)
```

Großbuchstaben, Ziffern und `$ % * + - . / :` passen in den alphanumerischen Modus, das Symbol
wird kleiner. Adressen in Großbuchstaben öffnen die Telefone genauso.

## WLAN beitreten

```
Dim q As TsbQRCode = CodeBeispiele.WifiQR("Gast", "geheim;123")
```

Der Text hat das Format `WIFI:T:WPA;S:<Name>;P:<Schlüssel>;;`, das Telefon-Kameras kennen. Der
QR-Code zeigt den WLAN-Schlüssel: nicht speichern oder protokollieren.

## Artikel-Strichcode (EAN-13) für eine Web-Seite

```
Dim svg As String = TsbBarcode.Encode(TsbBarcode.TypeEAN13, "400638133393").ToSVG(2, 60, True)
' → Code für 4006381333931, Ziffern darunter
```

## Seriennummer eines Bauteils als Data Matrix

```
Dim d As TsbDataMatrix = TsbDataMatrix.Encode("SN-2026-000417", TsbDataMatrix.ShapeAuto)
ImageViewer1.Image = d.ToPicture(6, 2)
```

## UDI-Etikett eines Medizinprodukts

```
Dim d As New TsbGS1
d.Add("01", "0950600013435")     ' GTIN ohne Prüfziffer: wird zu 09506000134352
d.Add("17", "271231")            ' verwendbar bis 31.12.2027
d.Add("10", "ABC123")            ' Charge
d.Add("21", "SN0001")            ' Seriennummer
Dim label As New TsbUdiLabel(d)
label.Title = "Infusionsbesteck IS-200"
Dim svg As String = label.ToSVG               ' Maße in mm
Dim p As Picture = label.ToPicture(300)       ' für einen 300-dpi-Etikettendrucker
```

Ergebnis (300 dpi):

![UDI-Etikett](beispiel/udi-etikett.png)

Data Matrix und GS1-128 auf dem Etikett enthalten
`0109506000134352` `17271231` `10ABC123` `<GS>` `21SN0001`; ein Scanner liefert
`]d2` bzw. `]C1` und den Inhalt mit GS als Trennzeichen.

Aus der Klammerform, wie sie ein Mensch tippt:

```
Dim d As TsbGS1 = TsbGS1.Parse("(01)09506000134352(17)271231(10)ABC123")
```

## Versandkarton

```
Dim d As New TsbGS1
d.Add("00", "10614141234567890")              ' SSCC, Prüfziffer wird angehängt
Dim b As TsbBarcode = d.ToGS1_128             ' Text darunter: (00)106141412345678908
Dim itf As TsbBarcode = TsbBarcode.Encode(TsbBarcode.TypeITF14, "1540014128876")   ' Umkarton-GTIN
```
