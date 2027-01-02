# Structure

| Class | Task |
|---|---|
| `TsbZugferdInvoice` | data, totals, rules, XML as text |
| `TsbZugferdPdf` | attachment, metadata, directories in the PDF |
| `TsbPdfFile` | finds objects in the PDF, reads and changes dictionaries |
| `TsbPdfMerger` | renumbers the objects of several files and writes a common page tree |

## Embedding

The template is preserved byte for byte; everything new is appended (incremental update):

1. catalogue of the template with the entries `Names/EmbeddedFiles` and `AF`
2. XMP metadata: PDF/A part 3, data and extension schema of Factur-X
3. the XML as `EmbeddedFile`, uncompressed
4. `Filespec` with `AFRelationship` = `Alternative` (for `MINIMUM` and `BASIC WL`: `Data`)
5. cross-reference table and trailer that point to the old ones (`Prev`)

If the metadata of the template already contains an extension schema, that of Factur-X goes into the same list.

## Calculation

| Value | Calculation |
|---|---|
| `GrossAmount` | quantity × price, rounded |
| `DiscountAmount` | `GrossAmount` × discount, rounded |
| `LineTotal` | `GrossAmount` − `DiscountAmount` |
| tax per group | sum of the `LineTotal` × rate, rounded (not per line item) |

## Rounding

Commercial rounding to the cent: 1.554 becomes 1.55 and 1.555 becomes 1.56; negative amounts mirror this. Rounding happens
**exactly once**, from the exact result. For this, `RoundedProduct` calculates in integers: both values are multiples of
1/10000, their product fits into an `Int64` without remainder.

`Round2(Menge * Preis)` would be wrong: `Currency` has four decimal places and already rounds the product, which would mean
rounding twice (0.99495 → 0.9950 → 1.00 instead of 0.99). Anyone who calculates amounts in their own program therefore also uses
`TsbZugferdInvoice.RoundedProduct`.
