# Adding it to a project

1. Copy the folder `Zugferd/` (in the package: `tsbzugferd/`) into the project folder, next to the `.tsbnbproj`.
2. Build. No entry in the project file is necessary.

The module needs no other Add and no Internet connection.

## The first invoice

```basic
Dim r As New TsbZugferdInvoice
r.Number = "RE-2026-0001"
r.IssueDate = New Date(2026, 12, 24)
r.DeliveryDate = New Date(2026, 12, 22)
r.DueDate = New Date(2027, 1, 7)

r.Seller.Name = "Musterfirma GmbH"
r.Seller.Street = "Musterweg 1"
r.Seller.PostCode = "12345"
r.Seller.City = "Musterstadt"
r.Seller.VatID = "DE123456789"

r.Buyer.Name = "Müller & Söhne GmbH"
r.Buyer.Street = "Kundenstraße 5"
r.Buyer.PostCode = "54321"
r.Buyer.City = "Kundenstadt"

Call r.AddLine("Montage", 2.5, "HUR", 85, 19)       ' 2.5 hours at 85.00
Call r.AddLine("Schraube", 100, "C62", 0.17, 19)    ' 100 pieces at 0.17

Dim problems() As String = r.Validate
If problems.Ubound >= 0 Then
  ' show problems and abort
End If
Dim fertig As String = TsbZugferdPdf.Embed(pdf, r)
```

`pdf` and `fertig` are the bytes of the files as `String`. Always read and write with `BinaryStream`, never with
`TextInputStream`/`TextOutputStream`. A complete program is in
beispiel/Rechnung.tsbnb.txt.

**The module calculates VAT and totals.** Use the same values for the layout (`l.LineTotal`, `r.NetTotal`,
`r.Taxes`, `r.GrandTotal`), do not calculate them again yourself: otherwise PDF and XML can differ by one cent.

## The PDF template

The module appends the XML to an existing PDF. It does **not** turn an ordinary PDF into PDF/A.

| Source | Setting |
|---|---|
| LibreOffice, window | File > Export As > Export as PDF, tick "Archive (PDF/A)", version PDF/A-3b |
| LibreOffice, command line | see below, `SelectPdfVersion` = 3 |
| tsbNeoBasic `PDFDocument` | `doc.PDFA = True` before `doc.ToString` |

```sh
soffice --headless --convert-to 'pdf:writer_pdf_Export:{"SelectPdfVersion":{"type":"long","value":"3"}}' rechnung.odt
```

PDF/A-2 works too and becomes PDF/A-3 in the process. PDF/A-1 and ordinary PDF files are rejected.

## Before the first real use

1. Check one invoice for each case that occurs in your business (discount, cancellation, foreign countries) with the
   [validator](validator.en.md).
2. Read the [limits](grenzen.en.md).
3. Clarify with your tax adviser which data and which tax categories apply to you.
