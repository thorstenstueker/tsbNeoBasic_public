# Limits

## Not included

| What | Instead |
|---|---|
| designing a PDF or converting to PDF/A | LibreOffice or `PDFDocument` |
| XRechnung | – |
| allowances and charges on the whole invoice, freight | as a separate line item |
| direct debit, card, several accounts | bank transfer only (code 58) |
| different invoice or delivery recipient | – |
| categories `O`, `L`, `M` | are rejected |
| splitting XML into fields | `ExtractXML` returns the text |
| third-party e-invoices with a compressed attachment or object streams | are rejected with an exception |

## Behaviour in edge cases

| Case | Behaviour |
|---|---|
| quantities and prices with more than four decimal places | `Currency` rounds to four before calculating |
| amount before rounding over 90 billion | `TsbZugferdException` "Betrag zu groß." |
| spaces before and after texts | are omitted in the XML |
| line item without discount | no discount block in the XML |
| `Validate` unknown unit | no message, only the validator reports it |
| size | the file is held entirely in memory; embedding and reading out 625 pages (5.9 MB): about 1 second |
