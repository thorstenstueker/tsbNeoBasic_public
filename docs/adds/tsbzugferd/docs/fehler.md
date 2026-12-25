# Fehler

Alle Fehler des Moduls sind `TsbZugferdException`. Dateifehler (`IOException`) kommen aus dem eigenen Lesen und
Schreiben.

## Meldungen von Validate und ToXML

| Meldung beginnt mit | Abhilfe |
|---|---|
| BR-02, BR-03, BR-04, BR-05 | `Number`, `IssueDate`, `TypeCode`, `CurrencyCode` setzen |
| BR-06, BR-07 | `Seller.Name`, `Buyer.Name` |
| BR-09, BR-11 | `CountryCode`: zwei Großbuchstaben, z. B. `DE` |
| BR-CO-26 / § 14 UStG | `Seller.VatID` oder `Seller.TaxNumber` |
| BR-CO-26: Verkäufer ohne USt-IdNr. | zusätzlich `Seller.ID` oder `Seller.RegisterID` setzen |
| „muss groß geschrieben sein“ | `TaxCategory` in Großbuchstaben |
| BR-CO-09 | `VatID` beginnt mit dem Länderkennzeichen: `DE123456789` |
| BR-16 | mindestens eine Position |
| BR-DE-26 | Korrektur braucht `PrecedingInvoice` |
| BR-CO-25 | `DueDate` oder `PaymentTerms` |
| BR-23, BR-25, BR-27 | Einheit, Bezeichnung, kein negativer Preis |
| BR-S-05, „verlangt Steuersatz 0“ | Kategorie und Steuersatz passen nicht zusammen |
| BR-AE-02, BR-IC-02, BR-G-02, BR-IC-11 | USt-IdNr. bzw. Lieferdatum fehlt |

## Meldungen beim PDF

| Meldung | Ursache und Abhilfe |
|---|---|
| Das ist keine PDF-Datei | falsche Datei, oder als Text statt mit `BinaryStream` gelesen |
| … kein PDF/A-2 oder PDF/A-3 | Vorlage ist gewöhnliches PDF oder PDF/A-1: [Einstellung](einbinden.md#die-pdf-vorlage) |
| … kein PDF/A (Metadaten fehlen / sind komprimiert) | ebenso |
| … keine klassische Querverweistabelle | PDF mit Objektströmen: mit LibreOffice oder `PDFDocument` neu erzeugen |
| … ist verschlüsselt | Vorlage ohne Passwort erzeugen |
| … enthält schon eine Rechnungs-XML | Vorlage nehmen, nicht das fertige Ergebnis. Kommt auch, wenn `factur-x.xml` als lesbarer Text in der Datei steht |
| … hat schon Anhänge | Vorlage ohne Anhänge erzeugen |
| Der Anhang ist komprimiert … | `ExtractXML` liest nur unkomprimierte Anhänge |
| … unvollständig, beschädigt, im Kreis | Datei defekt |
| Betrag zu groß | Menge × Preis über 90 Milliarden |

## Der Validator lehnt ab, Validate nicht

| Regel | Ursache |
|---|---|
| BR-CL-04 | `CurrencyCode` hat drei Großbuchstaben, ist aber keine gültige Währung |
| BR-CL-23 | `UnitCode` ist kein gültiger Code |
| Meldungen zum PDF/A | schon die Vorlage ist kein gültiges PDF/A: Vorlage allein prüfen |
