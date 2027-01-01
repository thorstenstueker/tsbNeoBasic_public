# tsbZugferd – Dateien für das Projekt

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0). Diesen Ordner in den Projektordner kopieren, neben die `.tsbnbproj`. Alle `.tsbnb`-Dateien
gehören zusammen. Konsole, Desktop und Web.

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
Dim fertig As String = TsbZugferdPdf.Embed(pdf, r)   ' pdf: Bytes eines PDF/A-3
```

| Klasse | Aufgabe |
|---|---|
| `TsbZugferdInvoice` | die Rechnung: Angaben, Summen, `Validate`, `ToXML` |
| `TsbZugferdParty`, `TsbZugferdLine`, `TsbZugferdTax` | Beteiligte, Positionen, Steuergruppen |
| `TsbZugferdPdf` | XML einbetten und auslesen |
| `TsbPdfMerger` | PDF-Dateien zusammenführen, mit Stempel |
| `TsbPdfFile` | der PDF-Leser dahinter |
| `TsbZugferdException` | alle Fehler des Moduls |

Vollständige Beschreibung: `docs/`.
