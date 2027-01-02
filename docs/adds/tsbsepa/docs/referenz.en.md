# tsbsepa – reference

## TsbSepaTransfer and TsbSepaDebit

| Member | Meaning |
|---|---|
| `OwnName`, `OwnIban`, `OwnBic` | own account; BIC usually not needed |
| `DueDate As DateTime` | execution date or due date, preset to today |
| `MessageId As String` | number of the file, is generated; a bank rejects a number it already knows |
| `BatchBooking As Boolean = True` | batch booking on one's own statement |
| `Add(name, iban, amount, remittance = "") As TsbSepaPayment` | one payment |
| `PaymentCount()`, `Payment(index)`, `Total() As Currency` | number, access, sum |
| `Validate() As String()` | everything a bank would reject; empty = in order |
| `ToXml() As String`, `Save(f)` | the file; `TsbSepaException` if `Validate` finds something |
| `Shared BankText(text)` | text in the character set of the banks: ä → ae, ß → ss, é → e, & → +, unknown → space |
| credit transfer only: `Instant` | instant credit transfer |
| direct debit only: `CreditorId`, `Scheme` (`CORE`, `B2B`), `Sequence` (`RCUR`, `OOFF`, `FRST`, `FNAL`) | one type per file |

`TsbSepaPayment`: `Name`, `Iban`, `Bic` (only outside the EEA), `Amount As Currency`, `Remittance` (up to 140
characters), `EndToEndId`, address (`Street`, `BuildingNumber`, `PostCode`, `Town`, `Country`), for direct debits
`MandateId` and `MandateDate`. An address is optional; if given, then with town and country, because banks have not
accepted pure address lines since November 2026.

Texts that are too long are reported, not truncated. Amounts are `Currency`, thus exact.

## TsbBankStatement

`Shared Read(f As FolderItem)` and `Read(xml As String)` return all statements of a file (`camt.052`, `camt.053`,
`camt.054`). Banks often deliver a ZIP with several files; extract them first (`ZIPArchive`).

| Member | Meaning |
|---|---|
| `Iban`, `CurrencyCode`, `Id` | account and statement |
| `OpeningBalance`, `ClosingBalance`, `HasOpening`, `HasClosing` | balances, negative when in debit |
| `IsComplete()` | opening balance + booked transactions = closing balance |
| `Entries() As TsbBankEntry` | entries |

`TsbBankEntry`: `Amount` (positive = incoming), `BookingDate`, `ValueDate` (`2026-12-30`), `Booked`, `Reversal`, `Name`,
`Iban`, `Bic`, `Remittance`, `Reference`, `EndToEndId`, `MandateId`, `BankReference`, `Text`, `ReturnReason` (e.g.
`AC04` for a returned direct debit). A batch booking is split into its payments (`Part` of `Parts`) if their
amounts add up exactly to the entry, otherwise it stays whole.

## TsbIban

`IsValid`, `Normalize`, `Pretty`, `CountryLength`, `IsBic`, `IsCreditorId`, `IsReference`, `MakeReference` (turns
an invoice number into an RF reference). Country, length and check digits are verified, not whether the account exists.

## TsbGiroCode

`Content(name, iban, amount, text = "", reference = "", bic = "")`: content according to EPC069-12, version 002. Amount 0 = the
payer enters it. With tsbqrcode as a picture, error correction M:

```basic
Dim q As TsbQRCode = TsbQRCode.Encode(TsbGiroCode.Content("Muster GmbH", "DE89370400440532013000", 119.95, "Rechnung 4711"), TsbQRCode.ECCMedium)
Dim bild As Picture = q.ToPicture(6, 4)
```

## Limits

- Euro only within the SEPA area, no foreign transfer in another currency.
- `Validate` knows no banking days and no lead times.
- Verified against the ISO 20022 schemas, **not submitted to a bank**. Banks may have further rules.
- Account statements were verified with self-created examples, not with real statements.
- The GiroCode has not been read with a banking app.

## Test

`tests/run-tests.sh` (`WINE=1` for Windows): 87 checks; the generated files and the example statements are
checked against the schemas with `xmllint` (downloaded from the net on the first run).
