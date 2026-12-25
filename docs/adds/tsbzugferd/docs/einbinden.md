# Einbinden

1. Den Ordner `Zugferd/` (im Paket: `tsbzugferd/`) in den Projektordner kopieren, neben die `.tsbnbproj`.
2. Bauen. Ein Eintrag in der Projektdatei ist nicht nötig.

Das Modul braucht kein anderes Add und keine Internetverbindung.

## Die erste Rechnung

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

Call r.AddLine("Montage", 2.5, "HUR", 85, 19)       ' 2,5 Stunden zu 85,00
Call r.AddLine("Schraube", 100, "C62", 0.17, 19)    ' 100 Stück zu 0,17

Dim problems() As String = r.Validate
If problems.Ubound >= 0 Then
  ' problems zeigen und abbrechen
End If
Dim fertig As String = TsbZugferdPdf.Embed(pdf, r)
```

`pdf` und `fertig` sind die Bytes der Dateien als `String`. Lesen und schreiben immer mit `BinaryStream`, nie mit
`TextInputStream`/`TextOutputStream`. Ein vollständiges Programm steht in
beispiel/Rechnung.tsbnb.txt.

**Umsatzsteuer und Summen rechnet das Modul.** Für das Layout dieselben Werte nehmen (`l.LineTotal`, `r.NetTotal`,
`r.Taxes`, `r.GrandTotal`), nicht noch einmal selbst rechnen: sonst können PDF und XML um einen Cent abweichen.

## Die PDF-Vorlage

Das Modul hängt die XML an ein vorhandenes PDF an. Es macht aus einem gewöhnlichen PDF **kein** PDF/A.

| Quelle | Einstellung |
|---|---|
| LibreOffice, Fenster | Datei > Exportieren als > Als PDF exportieren, Haken bei „Archiv (PDF/A)“, Version PDF/A-3b |
| LibreOffice, Kommandozeile | siehe unten, `SelectPdfVersion` = 3 |
| tsbNeoBasic `PDFDocument` | `doc.PDFA = True` vor `doc.ToString` |

```sh
soffice --headless --convert-to 'pdf:writer_pdf_Export:{"SelectPdfVersion":{"type":"long","value":"3"}}' rechnung.odt
```

PDF/A-2 geht auch und wird dabei zu PDF/A-3. PDF/A-1 und gewöhnliche PDF-Dateien werden abgelehnt.

## Vor dem ersten echten Einsatz

1. Eine Rechnung je Fall, der bei euch vorkommt (Rabatt, Storno, Ausland), mit dem
   [Validator](validator.md) prüfen.
2. Die [Grenzen](grenzen.md) lesen.
3. Mit Steuerberatung klären, welche Angaben und welche Steuerkategorien für euch gelten.
