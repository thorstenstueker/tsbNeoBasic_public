# tsbZugferd – documentation

Version 27.0.0 (since 2026-12-30, previously 1.0.0), status 2026-12-24, tested with tsbNeoBasic 27.1.0 and the validator Mustang 2.27.0.

## What is a ZUGFeRD invoice?

A PDF file that people read like any other invoice, with an attached XML file that programs read.
Both contain the same data. ZUGFeRD (Germany) and Factur-X (France) are the same format.

```text
invoice data ──► TsbZugferdInvoice ──► factur-x.xml ──┐
                                                       ├─► TsbZugferdPdf.Embed ──► rechnung.pdf (ZUGFeRD)
layout (LibreOffice, PDFDocument) ──► PDF/A-3 ─────────┘
```

| Term | Meaning |
|---|---|
| EN 16931 | European standard: which data an e-invoice contains and how it must fit together |
| BT-1, BG-25 … | numbers of the data items in the standard; they are listed in the [reference](referenz.en.md) next to every property |
| BR-CO-15 … | numbers of the rules; this is how `Validate` and the validator report errors |
| CII | the XML language for it (UN/CEFACT Cross Industry Invoice) |
| profile | scope of the data. This module generates the profile **EN 16931** (formerly COMFORT) |
| PDF/A-3 | PDF for archiving that may contain attachments |
| XRechnung | the pure XML invoice for public authorities in Germany; **not** part of this module |

## Requirements

| What | Requirement |
|---|---|
| tsbNeoBasic | tested with 27.1.0; older versions not tested |
| project type | console, desktop, web |
| PDF template | PDF/A-2 or PDF/A-3 with embedded fonts, see [einbinden.en.md](einbinden.en.md#the-pdf-template) |

## Contents

| File | Content |
|---|---|
| [einbinden.en.md](einbinden.en.md) | adding to a project, first invoice, PDF template |
| [referenz.en.md](referenz.en.md) | all classes, properties, methods |
| [beispiele.en.md](beispiele.en.md) | discount, cancellation, foreign countries, prepayment, reading out, stamp |
| [fehler.en.md](fehler.en.md) | messages and what to do |
| [validator.en.md](validator.en.md) | **checking invoices with the validator** |
| [sicherheit.en.md](sicherheit.en.md) | third-party files, responsibility |
| [architektur.en.md](architektur.en.md) | structure |
| [grenzen.en.md](grenzen.en.md) | what is missing, edge cases |
| [test.en.md](test.en.md) | what has been tested and how |
