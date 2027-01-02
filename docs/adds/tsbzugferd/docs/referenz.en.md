# Reference

"Required" means: `Validate` reports an error if the data item is missing. Empty data items are omitted from the XML.
Amounts, quantities and percentages are `Currency` (four decimal places).

## TsbZugferdInvoice

| Property | Standard | Meaning |
|---|---|---|
| `Number As String` | BT-1 | invoice number. **Required** |
| `TypeCode As Integer = 380` | BT-3 | `TypeInvoice` 380 invoice, `TypeCorrection` 384 correction/cancellation, `TypeCreditNote` 381 credit note |
| `IssueDate As Date` | BT-2 | invoice date. **Required** |
| `DeliveryDate As Date` | BT-72 | date of service or delivery. Required for category K |
| `DueDate As Date` | BT-9 | due date. This or `PaymentTerms` is **required** if something is to be paid |
| `PaymentTerms As String` | BT-20 | payment terms as text |
| `CurrencyCode As String = "EUR"` | BT-5 | currency, three **capital letters** |
| `Seller`, `Buyer As TsbZugferdParty` | BG-4, BG-7 | seller and buyer, already created |
| `BuyerReference As String` | BT-10 | customer's reference or Leitweg-ID |
| `OrderNumber As String` | BT-13 | customer's order number |
| `DeliveryNoteNumber As String` | BT-16 | delivery note number |
| `PrecedingInvoice As String` | BT-25 | number of the original invoice. Required for 384 |
| `PrecedingInvoiceDate As Date` | BT-26 | its date |
| `PaymentReference As String` | BT-83 | payment reference; empty: `Number` |
| `IBAN`, `BIC`, `AccountName As String` | BT-84, 86, 85 | account for the bank transfer; without `IBAN` the block is missing entirely |
| `PrepaidAmount As Currency` | BT-113 | already paid |
| `ExemptionReason As String` | BT-120 | reason for the tax exemption; empty: default text of the category |
| `Notes() As String` | BT-22 | notes |
| `Lines() As TsbZugferdLine` | BG-25 | line items, at least one |

| Method | Meaning |
|---|---|
| `AddLine(name, quantity, unitCode, netPrice, taxRate = 19, taxCategory = "S") As TsbZugferdLine` | append a line item; returns it so that further data can be set |
| `NetTotal() As Currency` | sum of the line items (BT-106, BT-109) |
| `Taxes() As TsbZugferdTax()` | one group per category and rate; the tax is calculated on the sum of the group |
| `TaxTotal() As Currency` | VAT (BT-110) |
| `GrandTotal() As Currency` | gross (BT-112) |
| `DueTotal() As Currency` | gross minus `PrepaidAmount` (BT-115) |
| `Validate() As String()` | list of the errors found, empty = nothing found. **Does not replace the [validator](validator.en.md)** |
| `ToXML() As String` | the XML in UTF-8. If `Validate` finds something: `TsbZugferdException`, one line in `Message` per error |
| `Shared RoundedProduct(a, b As Currency, percent As Boolean = False) As Currency` | a × b, with `percent` a × b / 100, commercially rounded to the cent **once**. For all amounts in program and layout |
| `Shared Round2(c As Currency) As Currency` | rounds a finished value to two places, 0.5 away from zero. **Not for products**, see [Rounding](architektur.en.md#rounding) |
| `Shared Escape(s As String) As String` | escape text for XML |

## TsbZugferdParty

| Property | Seller / Buyer | Meaning |
|---|---|---|
| `Name` | BT-27 / BT-44 | company. **Required** |
| `ID` | BT-29 / BT-46 | supplier or customer number. **Required** for the seller if `VatID` and `RegisterID` are empty |
| `VatID` | BT-31 / BT-48 | VAT identification number with country code; spaces are removed |
| `TaxNumber` | BT-32 / – | tax number. `VatID` or `TaxNumber` is **required** for the seller |
| `RegisterID` | BT-30 / – | commercial register number |
| `Description` | BT-33 / – | legal information |
| `Street`, `AddressLine2`, `PostCode`, `City` | BT-35, 36, 38, 37 / BT-50, 51, 53, 52 | address |
| `CountryCode = "DE"` | BT-40 / BT-55 | two capital letters. **Required** |
| `ContactName`, `Phone`, `EMail` | BT-41, 42, 43 / BT-56, 57, 58 | contact person |
| `ElectronicAddress` | BT-34 / BT-49 | electronic address, usually the e-mail address for invoices |
| `ElectronicScheme = "EM"` | | type of address; `EM` = e-mail |

`TaxNumber`, `RegisterID` and `Description` have an effect only for the seller.

## TsbZugferdLine

| Property | Standard | Meaning |
|---|---|---|
| `Name As String` | BT-153 | designation. **Required** |
| `Description As String` | BT-154 | longer text |
| `ArticleNumber As String` | BT-155 | article number |
| `LineID As String` | BT-126 | line item number; empty: 1, 2, 3 … |
| `Quantity As Currency = 1` | BT-129 | quantity; negative for a cancellation |
| `UnitCode As String = "C62"` | BT-130 | unit as a code, see below. **Required** |
| `NetPrice As Currency` | BT-146 | net unit price, never negative |
| `DiscountPercent As Currency` | BT-138 | discount 0 to 100 % |
| `TaxCategory As String = "S"` | BT-151 | tax category, **capital letters** |
| `TaxRate As Currency = 19` | BT-152 | tax rate in percent |

`GrossAmount`, `DiscountAmount`, `LineTotal` (each `Currency`): quantity × price, discount, net amount of the line item,
each rounded to two places.

### Units

| Code | Unit | Code | Unit |
|---|---|---|---|
| `C62` | piece (one) | `KGM` | kilogram |
| `H87` | piece (piece) | `MTR` | metre |
| `HUR` | hour | `MTK` | square metre |
| `DAY` | day | `LTR` | litre |
| `MON` | month | `KMT` | kilometre |

Complete list: UN/ECE Recommendation 20 and 21. A wrong code is reported only by the validator.

### Tax categories

| Code | Case | `TaxRate` | Also required |
|---|---|---|---|
| `S` | normally taxable | above 0 | – |
| `Z` | zero rate | 0 | – |
| `E` | tax-exempt | 0 | reason in `ExemptionReason` (otherwise "Steuerbefreit") |
| `AE` | tax liability of the recipient (reverse charge) | 0 | VAT ID of both |
| `K` | intra-Community supply | 0 | VAT ID of both, `DeliveryDate` |
| `G` | export to third countries | 0 | VAT ID of the seller |

`Validate` rejects other categories. Which category applies is a tax question, not a technical one.

## TsbZugferdTax

Result of `Taxes`: `Category`, `Rate`, `Basis` (BT-116), `Amount` (BT-117).

## TsbZugferdPdf

| Method | Meaning |
|---|---|
| `Shared Embed(pdf, invoice As TsbZugferdInvoice) As String` | generates the XML and embeds it |
| `Shared EmbedXML(pdf, xml, conformanceLevel = "EN 16931") As String` | embeds finished XML **without checking it**. Levels: `MINIMUM`, `BASIC WL`, `BASIC`, `EN 16931`, `EXTENDED` |
| `Shared ExtractXML(pdf) As String` | the invoice XML, `""` if none is contained. Finds `factur-x.xml`, `zugferd-invoice.xml`, `xrechnung.xml` |

`kFileName` = `factur-x.xml`. All values are bytes as `String`.

## TsbPdfMerger

| Method | Meaning |
|---|---|
| `Add(pdf, stamp = "", stampColor = &c1B7F3B)` | appends a file; `stamp` appears at the top right of its first page |
| `PageCount() As Integer` | pages so far |
| `ToString() As String` | the finished PDF; repeatable. Without `Add`: exception |

The result is an ordinary PDF for reading and printing: **no PDF/A, no e-invoice**. Attachments, bookmarks
and structure information are dropped.

## TsbPdfFile

The PDF reader behind the other classes. Usually not needed for your own programs: `ObjectNumbers`, `ObjectBody(n)`,
`ObjectStream(n)` (bytes as in the file, not decompressed), `HasStream(n)`, `RootNumber`, `Resolve(wert)`, shared
`DictValue(dict, key)`, `SetDictValue(dict, key, value)`, `RefNumber(wert)`.

## TsbZugferdException

Inherits from `RuntimeException`. The reason is given in German in `Message`, see [fehler.en.md](fehler.en.md).
