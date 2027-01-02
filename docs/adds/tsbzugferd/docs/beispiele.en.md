# Examples

Complete program (read the template, fill the invoice, write the result):
beispiel/Rechnung.tsbnb.txt. The excerpts below assume a filled invoice `r`.

## Discount and article number

```basic
Dim l As TsbZugferdLine = r.AddLine("Netzteil 24 V", 3, "C62", 98.55, 19)
l.ArticleNumber = "V-100"
l.DiscountPercent = 7.5
```

## Two tax rates

```basic
Call r.AddLine("Montage", 2, "HUR", 85, 19)
Call r.AddLine("Handbuch", 1, "C62", 10, 7)
For Each t As TsbZugferdTax In r.Taxes
  Print Format(t.Rate, "0.##") + " % auf " + Format(t.Basis, "0.00") + " = " + Format(t.Amount, "0.00")
Next
```

## Cancellation

The whole invoice with **negative quantities**; the price remains positive.

```basic
r.Number = "ST-2026-0001"
r.TypeCode = TsbZugferdInvoice.TypeCorrection
r.PrecedingInvoice = "RE-2026-0001"
r.PrecedingInvoiceDate = New Date(2026, 12, 24)
For Each l As TsbZugferdLine In r.Lines
  l.Quantity = -l.Quantity
Next
```

## Delivery to a company in the EU

```basic
r.Seller.VatID = "DE123456789"
r.Buyer.CountryCode = "AT"
r.Buyer.VatID = "ATU12345678"
r.DeliveryDate = New Date(2026, 12, 22)
Call r.AddLine("Netzteil 24 V", 10, "C62", 98.55, 0, "K")
```

## Seller without a VAT identification number

```basic
r.Seller.TaxNumber = "123/456/7890"
r.Seller.ID = "1"        ' required if the VAT ID is missing (BR-CO-26)
```

Tax-exempt turnover additionally with category `E` and the reason in `ExemptionReason`.

## Prepayment

```basic
r.PrepaidAmount = 100
Print "Noch zu zahlen: " + Format(r.DueTotal, "0.00")
```

## Reading the XML from an invoice

```basic
Try
  Dim xml As String = TsbZugferdPdf.ExtractXML(pdf)
  If xml = "" Then Print "keine E-Rechnung"
Catch e As TsbZugferdException
  Print "nicht lesbar: " + e.Message
End Try
```

The result is text from a stranger: check it before using it, see [sicherheit.en.md](sicherheit.en.md).

## Merging several PDF files

```basic
Dim m As New TsbPdfMerger
m.Add(rechnung1, "BEZAHLT")
m.Add(rechnung2, "OFFEN", &cB3261E)
m.Add(anlage)
Dim alles As String = m.ToString
```

## Web

Give it to the browser as a file, like any other file of a web project. Do not store invoices in a folder that is
reachable without login.
