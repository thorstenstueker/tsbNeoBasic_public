# tsbsepa – Referenz

## TsbSepaTransfer und TsbSepaDebit

| Member | Bedeutung |
|---|---|
| `OwnName`, `OwnIban`, `OwnBic` | eigenes Konto; BIC meist nicht nötig |
| `DueDate As DateTime` | Ausführungstag oder Fälligkeit, vorbelegt mit heute |
| `MessageId As String` | Nummer der Datei, wird erzeugt; eine Bank lehnt eine schon bekannte Nummer ab |
| `BatchBooking As Boolean = True` | Sammelbuchung auf dem eigenen Auszug |
| `Add(name, iban, amount, remittance = "") As TsbSepaPayment` | eine Zahlung |
| `PaymentCount()`, `Payment(index)`, `Total() As Currency` | Zahl, Zugriff, Summe |
| `Validate() As String()` | alles, was eine Bank ablehnen würde; leer = in Ordnung |
| `ToXml() As String`, `Save(f)` | die Datei; `TsbSepaException`, wenn `Validate` etwas findet |
| `Shared BankText(text)` | Text im Zeichensatz der Banken: ä → ae, ß → ss, é → e, & → +, Unbekanntes → Leerzeichen |
| nur Überweisung: `Instant` | Echtzeitüberweisung |
| nur Lastschrift: `CreditorId`, `Scheme` (`CORE`, `B2B`), `Sequence` (`RCUR`, `OOFF`, `FRST`, `FNAL`) | je Datei eine Art |

`TsbSepaPayment`: `Name`, `Iban`, `Bic` (nur außerhalb des EWR), `Amount As Currency`, `Remittance` (bis 140
Zeichen), `EndToEndId`, Adresse (`Street`, `BuildingNumber`, `PostCode`, `Town`, `Country`), für Lastschriften
`MandateId` und `MandateDate`. Eine Adresse ist freiwillig; wenn, dann mit Ort und Land, denn reine Adresszeilen
nehmen die Banken seit November 2026 nicht mehr an.

Zu lange Texte werden gemeldet, nicht gekürzt. Beträge sind `Currency`, also exakt.

## TsbBankStatement

`Shared Read(f As FolderItem)` und `Read(xml As String)` geben alle Auszüge einer Datei zurück (`camt.052`, `camt.053`,
`camt.054`). Banken liefern oft eine ZIP mit mehreren Dateien; sie vorher entpacken (`ZIPArchive`).

| Member | Bedeutung |
|---|---|
| `Iban`, `CurrencyCode`, `Id` | Konto und Auszug |
| `OpeningBalance`, `ClosingBalance`, `HasOpening`, `HasClosing` | Salden, negativ im Soll |
| `IsComplete()` | Anfangssaldo + gebuchte Umsätze = Endsaldo |
| `Entries() As TsbBankEntry` | Buchungen |

`TsbBankEntry`: `Amount` (positiv = Eingang), `BookingDate`, `ValueDate` (`2026-12-30`), `Booked`, `Reversal`, `Name`,
`Iban`, `Bic`, `Remittance`, `Reference`, `EndToEndId`, `MandateId`, `BankReference`, `Text`, `ReturnReason` (z. B.
`AC04` bei einer Rücklastschrift). Eine Sammelbuchung wird in ihre Zahlungen zerlegt (`Part` von `Parts`), wenn deren
Beträge zusammen genau die Buchung ergeben, sonst bleibt sie ganz.

## TsbIban

`IsValid`, `Normalize`, `Pretty`, `CountryLength`, `IsBic`, `IsCreditorId`, `IsReference`, `MakeReference` (macht aus
einer Rechnungsnummer eine RF-Referenz). Geprüft werden Land, Länge und Prüfziffern, nicht ob das Konto existiert.

## TsbGiroCode

`Content(name, iban, amount, text = "", reference = "", bic = "")`: Inhalt nach EPC069-12, Version 002. Betrag 0 = der
Zahler trägt ihn ein. Mit tsbqrcode als Bild, Fehlerkorrektur M:

```basic
Dim q As TsbQRCode = TsbQRCode.Encode(TsbGiroCode.Content("Muster GmbH", "DE89370400440532013000", 119.95, "Rechnung 4711"), TsbQRCode.ECCMedium)
Dim bild As Picture = q.ToPicture(6, 4)
```

## Grenzen

- Nur Euro im SEPA-Raum, keine Auslandsüberweisung in anderer Währung.
- `Validate` kennt keine Bankarbeitstage und keine Vorlauffristen.
- Geprüft gegen die Schemas von ISO 20022, **nicht bei einer Bank eingereicht**. Banken können weitere Regeln haben.
- Kontoauszüge wurden mit selbst erstellten Beispielen geprüft, nicht mit echten Auszügen.
- Der GiroCode wurde nicht mit einer Banking-App gelesen.

## Test

`tests/run-tests.sh` (`WINE=1` für Windows): 87 Prüfungen; die erzeugten Dateien und die Beispielauszüge werden mit
`xmllint` gegen die Schemas geprüft (beim ersten Lauf aus dem Netz geladen).
