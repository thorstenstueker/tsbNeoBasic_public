# Beispiele

Vollständiges Programm (Vorlage lesen, Rechnung füllen, Ergebnis schreiben):
beispiel/Rechnung.tsbnb.txt. Die Ausschnitte unten gehen von einer gefüllten Rechnung `r` aus.

## Rabatt und Artikelnummer

```basic
Dim l As TsbZugferdLine = r.AddLine("Netzteil 24 V", 3, "C62", 98.55, 19)
l.ArticleNumber = "V-100"
l.DiscountPercent = 7.5
```

## Zwei Steuersätze

```basic
Call r.AddLine("Montage", 2, "HUR", 85, 19)
Call r.AddLine("Handbuch", 1, "C62", 10, 7)
For Each t As TsbZugferdTax In r.Taxes
  Print Format(t.Rate, "0.##") + " % auf " + Format(t.Basis, "0.00") + " = " + Format(t.Amount, "0.00")
Next
```

## Storno

Die ganze Rechnung mit **negativen Mengen**; der Preis bleibt positiv.

```basic
r.Number = "ST-2026-0001"
r.TypeCode = TsbZugferdInvoice.TypeCorrection
r.PrecedingInvoice = "RE-2026-0001"
r.PrecedingInvoiceDate = New Date(2026, 12, 24)
For Each l As TsbZugferdLine In r.Lines
  l.Quantity = -l.Quantity
Next
```

## Lieferung an eine Firma in der EU

```basic
r.Seller.VatID = "DE123456789"
r.Buyer.CountryCode = "AT"
r.Buyer.VatID = "ATU12345678"
r.DeliveryDate = New Date(2026, 12, 22)
Call r.AddLine("Netzteil 24 V", 10, "C62", 98.55, 0, "K")
```

## Verkäufer ohne USt-IdNr.

```basic
r.Seller.TaxNumber = "123/456/7890"
r.Seller.ID = "1"        ' nötig, wenn die USt-IdNr. fehlt (BR-CO-26)
```

Steuerbefreite Umsätze zusätzlich mit Kategorie `E` und dem Grund in `ExemptionReason`.

## Anzahlung

```basic
r.PrepaidAmount = 100
Print "Noch zu zahlen: " + Format(r.DueTotal, "0.00")
```

## XML aus einer Rechnung lesen

```basic
Try
  Dim xml As String = TsbZugferdPdf.ExtractXML(pdf)
  If xml = "" Then Print "keine E-Rechnung"
Catch e As TsbZugferdException
  Print "nicht lesbar: " + e.Message
End Try
```

Das Ergebnis ist Text eines Fremden: vor dem Verwenden prüfen, siehe [sicherheit.md](sicherheit.md).

## Mehrere PDF-Dateien zusammenführen

```basic
Dim m As New TsbPdfMerger
m.Add(rechnung1, "BEZAHLT")
m.Add(rechnung2, "OFFEN", &cB3261E)
m.Add(anlage)
Dim alles As String = m.ToString
```

## Web

Dem Browser als Datei geben, wie jede andere Datei eines Web-Projekts. Rechnungen nicht in einem Ordner ablegen, der
ohne Anmeldung erreichbar ist.
