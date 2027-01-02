# Errors

All errors of the module are `TsbZugferdException`. File errors (`IOException`) come from your own reading and
writing.

## Messages from Validate and ToXML

| Message starts with | Remedy |
|---|---|
| BR-02, BR-03, BR-04, BR-05 | set `Number`, `IssueDate`, `TypeCode`, `CurrencyCode` |
| BR-06, BR-07 | `Seller.Name`, `Buyer.Name` |
| BR-09, BR-11 | `CountryCode`: two capital letters, e.g. `DE` |
| BR-CO-26 / § 14 UStG | `Seller.VatID` or `Seller.TaxNumber` |
| BR-CO-26: Verkäufer ohne USt-IdNr. | additionally set `Seller.ID` or `Seller.RegisterID` |
| "muss groß geschrieben sein" | `TaxCategory` in capital letters |
| BR-CO-09 | `VatID` starts with the country code: `DE123456789` |
| BR-16 | at least one line item |
| BR-DE-26 | a correction needs `PrecedingInvoice` |
| BR-CO-25 | `DueDate` or `PaymentTerms` |
| BR-23, BR-25, BR-27 | unit, designation, no negative price |
| BR-S-05, "verlangt Steuersatz 0" | category and tax rate do not match |
| BR-AE-02, BR-IC-02, BR-G-02, BR-IC-11 | VAT ID or delivery date is missing |

## Messages concerning the PDF

| Message | Cause and remedy |
|---|---|
| Das ist keine PDF-Datei | wrong file, or read as text instead of with `BinaryStream` |
| … kein PDF/A-2 oder PDF/A-3 | the template is an ordinary PDF or PDF/A-1: [setting](einbinden.en.md#the-pdf-template) |
| … kein PDF/A (Metadaten fehlen / sind komprimiert) | likewise |
| … keine klassische Querverweistabelle | PDF with object streams: create it again with LibreOffice or `PDFDocument` |
| … ist verschlüsselt | create the template without a password |
| … enthält schon eine Rechnungs-XML | take the template, not the finished result. Also occurs if `factur-x.xml` is in the file as readable text |
| … hat schon Anhänge | create the template without attachments |
| Der Anhang ist komprimiert … | `ExtractXML` reads only uncompressed attachments |
| … unvollständig, beschädigt, im Kreis | file defective |
| Betrag zu groß | quantity × price over 90 billion |

## The validator rejects, Validate does not

| Rule | Cause |
|---|---|
| BR-CL-04 | `CurrencyCode` has three capital letters but is not a valid currency |
| BR-CL-23 | `UnitCode` is not a valid code |
| messages about PDF/A | the template is already not a valid PDF/A: check the template on its own |
