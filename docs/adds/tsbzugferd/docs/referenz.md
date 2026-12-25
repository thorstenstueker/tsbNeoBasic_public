# Referenz

„Pflicht“ heißt: `Validate` meldet einen Fehler, wenn die Angabe fehlt. Leere Angaben werden in der XML weggelassen.
Beträge, Mengen und Prozente sind `Currency` (vier Nachkommastellen).

## TsbZugferdInvoice

| Eigenschaft | Norm | Bedeutung |
|---|---|---|
| `Number As String` | BT-1 | Rechnungsnummer. **Pflicht** |
| `TypeCode As Integer = 380` | BT-3 | `TypeInvoice` 380 Rechnung, `TypeCorrection` 384 Korrektur/Storno, `TypeCreditNote` 381 Gutschrift |
| `IssueDate As Date` | BT-2 | Rechnungsdatum. **Pflicht** |
| `DeliveryDate As Date` | BT-72 | Leistungs- oder Lieferdatum. Pflicht bei Kategorie K |
| `DueDate As Date` | BT-9 | fällig am. Dieses oder `PaymentTerms` ist **Pflicht**, wenn etwas zu zahlen ist |
| `PaymentTerms As String` | BT-20 | Zahlungsbedingungen als Text |
| `CurrencyCode As String = "EUR"` | BT-5 | Währung, drei **Großbuchstaben** |
| `Seller`, `Buyer As TsbZugferdParty` | BG-4, BG-7 | Verkäufer und Käufer, schon angelegt |
| `BuyerReference As String` | BT-10 | Referenz des Kunden oder Leitweg-ID |
| `OrderNumber As String` | BT-13 | Bestellnummer des Kunden |
| `DeliveryNoteNumber As String` | BT-16 | Lieferscheinnummer |
| `PrecedingInvoice As String` | BT-25 | Nummer der ursprünglichen Rechnung. Pflicht bei 384 |
| `PrecedingInvoiceDate As Date` | BT-26 | deren Datum |
| `PaymentReference As String` | BT-83 | Verwendungszweck; leer: `Number` |
| `IBAN`, `BIC`, `AccountName As String` | BT-84, 86, 85 | Konto für die Überweisung; ohne `IBAN` fehlt der Block ganz |
| `PrepaidAmount As Currency` | BT-113 | schon bezahlt |
| `ExemptionReason As String` | BT-120 | Grund der Steuerbefreiung; leer: Standardtext der Kategorie |
| `Notes() As String` | BT-22 | Hinweise |
| `Lines() As TsbZugferdLine` | BG-25 | Positionen, mindestens eine |

| Methode | Bedeutung |
|---|---|
| `AddLine(name, quantity, unitCode, netPrice, taxRate = 19, taxCategory = "S") As TsbZugferdLine` | Position anhängen; gibt sie zurück, um weitere Angaben zu setzen |
| `NetTotal() As Currency` | Summe der Positionen (BT-106, BT-109) |
| `Taxes() As TsbZugferdTax()` | je Kategorie und Satz eine Gruppe; die Steuer wird auf die Summe der Gruppe gerechnet |
| `TaxTotal() As Currency` | Umsatzsteuer (BT-110) |
| `GrandTotal() As Currency` | brutto (BT-112) |
| `DueTotal() As Currency` | brutto minus `PrepaidAmount` (BT-115) |
| `Validate() As String()` | Liste der gefundenen Fehler, leer = nichts gefunden. **Ersetzt den [Validator](validator.md) nicht** |
| `ToXML() As String` | die XML in UTF-8. Findet `Validate` etwas: `TsbZugferdException`, je Fehler eine Zeile in `Message` |
| `Shared RoundedProduct(a, b As Currency, percent As Boolean = False) As Currency` | a × b, mit `percent` a × b / 100, **einmal** kaufmännisch auf den Cent gerundet. Für alle Beträge in Programm und Layout |
| `Shared Round2(c As Currency) As Currency` | rundet einen fertigen Wert auf zwei Stellen, 0,5 weg von der Null. **Nicht für Produkte**, siehe [Runden](architektur.md#runden) |
| `Shared Escape(s As String) As String` | Text für XML maskieren |

## TsbZugferdParty

| Eigenschaft | Verkäufer / Käufer | Bedeutung |
|---|---|---|
| `Name` | BT-27 / BT-44 | Firma. **Pflicht** |
| `ID` | BT-29 / BT-46 | Lieferanten- bzw. Kundennummer. Beim Verkäufer **Pflicht**, wenn `VatID` und `RegisterID` leer sind |
| `VatID` | BT-31 / BT-48 | USt-IdNr. mit Länderkennzeichen; Leerzeichen werden entfernt |
| `TaxNumber` | BT-32 / – | Steuernummer. `VatID` oder `TaxNumber` ist beim Verkäufer **Pflicht** |
| `RegisterID` | BT-30 / – | Handelsregisternummer |
| `Description` | BT-33 / – | rechtliche Angaben |
| `Street`, `AddressLine2`, `PostCode`, `City` | BT-35, 36, 38, 37 / BT-50, 51, 53, 52 | Anschrift |
| `CountryCode = "DE"` | BT-40 / BT-55 | zwei Großbuchstaben. **Pflicht** |
| `ContactName`, `Phone`, `EMail` | BT-41, 42, 43 / BT-56, 57, 58 | Ansprechpartner |
| `ElectronicAddress` | BT-34 / BT-49 | elektronische Adresse, meist die Mailadresse für Rechnungen |
| `ElectronicScheme = "EM"` | | Art der Adresse; `EM` = E-Mail |

`TaxNumber`, `RegisterID` und `Description` wirken nur beim Verkäufer.

## TsbZugferdLine

| Eigenschaft | Norm | Bedeutung |
|---|---|---|
| `Name As String` | BT-153 | Bezeichnung. **Pflicht** |
| `Description As String` | BT-154 | längerer Text |
| `ArticleNumber As String` | BT-155 | Artikelnummer |
| `LineID As String` | BT-126 | Positionsnummer; leer: 1, 2, 3 … |
| `Quantity As Currency = 1` | BT-129 | Menge; bei Storno negativ |
| `UnitCode As String = "C62"` | BT-130 | Einheit als Code, siehe unten. **Pflicht** |
| `NetPrice As Currency` | BT-146 | Einzelpreis netto, nie negativ |
| `DiscountPercent As Currency` | BT-138 | Rabatt 0 bis 100 % |
| `TaxCategory As String = "S"` | BT-151 | Steuerkategorie, **Großbuchstaben** |
| `TaxRate As Currency = 19` | BT-152 | Steuersatz in Prozent |

`GrossAmount`, `DiscountAmount`, `LineTotal` (jeweils `Currency`): Menge × Preis, Rabatt, Nettobetrag der Position,
jeweils auf zwei Stellen gerundet.

### Einheiten

| Code | Einheit | Code | Einheit |
|---|---|---|---|
| `C62` | Stück (eins) | `KGM` | Kilogramm |
| `H87` | Stück (piece) | `MTR` | Meter |
| `HUR` | Stunde | `MTK` | Quadratmeter |
| `DAY` | Tag | `LTR` | Liter |
| `MON` | Monat | `KMT` | Kilometer |

Vollständige Liste: UN/ECE Recommendation 20 und 21. Einen falschen Code meldet nur der Validator.

### Steuerkategorien

| Code | Fall | `TaxRate` | Zusätzlich nötig |
|---|---|---|---|
| `S` | normal steuerpflichtig | über 0 | – |
| `Z` | Nullsatz | 0 | – |
| `E` | steuerbefreit | 0 | Grund in `ExemptionReason` (sonst „Steuerbefreit“) |
| `AE` | Steuerschuld beim Empfänger (Reverse Charge) | 0 | USt-IdNr. beider |
| `K` | innergemeinschaftliche Lieferung | 0 | USt-IdNr. beider, `DeliveryDate` |
| `G` | Ausfuhr in Drittländer | 0 | USt-IdNr. des Verkäufers |

Andere Kategorien lehnt `Validate` ab. Welche Kategorie gilt, ist eine steuerliche Frage, keine technische.

## TsbZugferdTax

Ergebnis von `Taxes`: `Category`, `Rate`, `Basis` (BT-116), `Amount` (BT-117).

## TsbZugferdPdf

| Methode | Bedeutung |
|---|---|
| `Shared Embed(pdf, invoice As TsbZugferdInvoice) As String` | erzeugt die XML und bettet sie ein |
| `Shared EmbedXML(pdf, xml, conformanceLevel = "EN 16931") As String` | bettet fertige XML ein, **ohne sie zu prüfen**. Stufen: `MINIMUM`, `BASIC WL`, `BASIC`, `EN 16931`, `EXTENDED` |
| `Shared ExtractXML(pdf) As String` | die Rechnungs-XML, `""` wenn keine enthalten ist. Findet `factur-x.xml`, `zugferd-invoice.xml`, `xrechnung.xml` |

`kFileName` = `factur-x.xml`. Alle Werte sind Bytes als `String`.

## TsbPdfMerger

| Methode | Bedeutung |
|---|---|
| `Add(pdf, stamp = "", stampColor = &c1B7F3B)` | hängt eine Datei an; `stamp` erscheint oben rechts auf ihrer ersten Seite |
| `PageCount() As Integer` | Seiten bisher |
| `ToString() As String` | das fertige PDF; wiederholbar. Ohne `Add`: Ausnahme |

Das Ergebnis ist ein gewöhnliches PDF zum Lesen und Drucken: **kein PDF/A, keine E-Rechnung**. Anhänge, Lesezeichen
und Strukturangaben entfallen.

## TsbPdfFile

Der PDF-Leser hinter den anderen Klassen. Für eigene Programme meist nicht nötig: `ObjectNumbers`, `ObjectBody(n)`,
`ObjectStream(n)` (Bytes wie in der Datei, nicht entpackt), `HasStream(n)`, `RootNumber`, `Resolve(wert)`, geteilt
`DictValue(dict, key)`, `SetDictValue(dict, key, value)`, `RefNumber(wert)`.

## TsbZugferdException

Erbt von `RuntimeException`. Der Grund steht auf Deutsch in `Message`, siehe [fehler.md](fehler.md).
