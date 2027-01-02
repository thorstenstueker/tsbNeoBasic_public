# tsbzugferd – electronic invoices (ZUGFeRD / Factur-X) for tsbNeoBasic (prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.0.0) · tested with tsbNeoBasic 27.1.0 · Project types: console, desktop, web

Generates the invoice XML according to EN 16931, embeds it into a PDF/A-3 and reads it out again. In addition, a
merger for PDF files with a stamp. Pure tsbNeoBasic source code.

## Adding it to a project

Put the folder `tsbzugferd/` into the project folder (next to the `.tsbnbproj`). tsbNeoBasic automatically compiles every
`.tsbnb` file below the project folder.

## Dependencies

- **Requires:** nothing. Compatible with all other Adds.
- The PDF template must already be PDF/A-2 or PDF/A-3 (LibreOffice or `PDFDocument` with `PDFA = True`).

## Documentation

| File | Content |
|---|---|
| `docs/README.en.md` | introduction, terms |
| `docs/einbinden.en.md` | first invoice, PDF template |
| `docs/referenz.en.md` | all classes and members, units, tax categories |
| `docs/beispiele.en.md` | discount, cancellation, foreign countries, prepayment; program in `docs/beispiel/` (`.tsbnb.txt`) |
| `docs/validator.en.md` | checking invoices with the validator |
| `docs/fehler.en.md`, `docs/sicherheit.en.md`, `docs/grenzen.en.md` | messages, security, limits |
| `docs/architektur.en.md`, `docs/test.en.md` | structure, testing |
| `ROADMAP.md` | status, open items |

Note for AI assistants: before writing code with these classes, read `docs/referenz.en.md` and `docs/grenzen.en.md`. Common
mistakes: PDF read as text instead of with `BinaryStream`, ordinary PDF as template, totals calculated in the layout
itself, cancellation with a negative price instead of a negative quantity, `Round2(a * b)` instead of `RoundedProduct(a, b)` (rounds
twice, cent errors).

Not included: test program, test scripts, project files (see the source folder `tsbZugferd`), the validator.
