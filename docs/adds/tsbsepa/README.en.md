# tsbsepa – credit transfers, direct debits, account statements

Generates the files with which a bank accepts SEPA credit transfers (`pain.001.001.09`) and SEPA direct debits
(`pain.008.001.08`), reads account statements (`camt.053`) for payment reconciliation, checks IBAN, BIC and creditor ID
and supplies the content for the GiroCode on invoices. The Add only generates files, it does not talk to the bank:
uploading and authorizing is done in online banking or with an EBICS program.

Pure tsbNeoBasic source code for all project types. Needs no other Add; for the picture of the GiroCode tsbqrcode.

## Usage

Copy the folder `tsbsepa/` into the project folder.

**Credit transfers**

```basic
Dim t As New TsbSepaTransfer
t.OwnName = "Muster GmbH"
t.OwnIban = "DE89 3704 0044 0532 0130 00"
Dim p As TsbSepaPayment = t.Add("Max Müller", "AT611904300234573201", 119.95, "Rechnung 4711")
p.EndToEndId = "RE-4711"
Dim fehler() As String = t.Validate
If fehler.Ubound >= 0 Then
  MsgBox Join(fehler, EndOfLine)
Else
  t.Save(datei)
End If
```

**Direct debits**

```basic
Dim d As New TsbSepaDebit
d.OwnName = "Verein e.V."
d.OwnIban = "DE89370400440532013000"
d.CreditorId = "DE98ZZZ09999999999"                    ' creditor ID from the Bundesbank
Dim p As TsbSepaPayment = d.Add("Erika Mustermann", "DE89370400440532013000", 60, "Beitrag 2026")
p.MandateId = "M-0001"
p.MandateDate = New DateTime(2026, 1, 2)
d.Save(datei)
```

**Account statement**

```basic
For Each s As TsbBankStatement In TsbBankStatement.Read(datei)
  For Each b As TsbBankEntry In s.Entries
    If b.Booked And b.Amount > 0 Then Print b.Name + " " + Format(b.Amount, "0.00") + " " + b.Remittance
  Next
Next
```

**Checking an IBAN, and GiroCode**

```basic
If Not TsbIban.IsValid(eingabe) Then MsgBox "Die IBAN stimmt nicht."
Dim inhalt As String = TsbGiroCode.Content("Muster GmbH", "DE89370400440532013000", 119.95, "Rechnung 4711")
```

Output the content as a QR code with error correction M, see [docs/referenz.en.md](docs/referenz.en.md). All
members and limits are described there too. **Before the first real use, have a small file checked by your own bank.**
