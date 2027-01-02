# tsbZugferd – files for the project

Version 27.0.0 (since 2026-12-30, previously 1.0.0). Copy this folder into the project folder, next to the `.tsbnbproj`. All `.tsbnb` files
belong together. Console, desktop and web.

```basic
Dim r As New TsbZugferdInvoice
r.Number = "RE-2026-0001"
r.IssueDate = New Date
r.DeliveryDate = New Date
r.PaymentTerms = "Zahlbar innerhalb von 14 Tagen."
r.Seller.Name = "Musterfirma GmbH"
r.Seller.VatID = "DE123456789"
r.Buyer.Name = "Müller & Söhne GmbH"
Call r.AddLine("Montage", 2.5, "HUR", 85, 19)
Dim fertig As String = TsbZugferdPdf.Embed(pdf, r)   ' pdf: bytes of a PDF/A-3
```

| Class | Task |
|---|---|
| `TsbZugferdInvoice` | the invoice: data, totals, `Validate`, `ToXML` |
| `TsbZugferdParty`, `TsbZugferdLine`, `TsbZugferdTax` | parties, line items, tax groups |
| `TsbZugferdPdf` | embed and read out XML |
| `TsbPdfMerger` | merge PDF files, with a stamp |
| `TsbPdfFile` | the PDF reader behind it |
| `TsbZugferdException` | all errors of the module |

Complete description: `docs/`.
