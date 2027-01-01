# tsbsepa – Überweisungen, Lastschriften, Kontoauszüge

Erzeugt die Dateien, mit denen eine Bank SEPA-Überweisungen (`pain.001.001.09`) und SEPA-Lastschriften
(`pain.008.001.08`) annimmt, liest Kontoauszüge (`camt.053`) für den Zahlungsabgleich, prüft IBAN, BIC und Gläubiger-ID
und liefert den Inhalt für den GiroCode auf Rechnungen. Das Add erzeugt nur Dateien, es spricht nicht mit der Bank:
hochgeladen und freigegeben wird im Online-Banking oder mit einem EBICS-Programm.

Reiner tsbNeoBasic-Quelltext für alle Projektarten. Braucht kein anderes Add; für das Bild des GiroCodes tsbqrcode.

## Verwendung

Den Ordner `tsbsepa/` in den Projektordner kopieren.

**Überweisungen**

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

**Lastschriften**

```basic
Dim d As New TsbSepaDebit
d.OwnName = "Verein e.V."
d.OwnIban = "DE89370400440532013000"
d.CreditorId = "DE98ZZZ09999999999"                    ' Gläubiger-ID der Bundesbank
Dim p As TsbSepaPayment = d.Add("Erika Mustermann", "DE89370400440532013000", 60, "Beitrag 2026")
p.MandateId = "M-0001"
p.MandateDate = New DateTime(2026, 1, 2)
d.Save(datei)
```

**Kontoauszug**

```basic
For Each s As TsbBankStatement In TsbBankStatement.Read(datei)
  For Each b As TsbBankEntry In s.Entries
    If b.Booked And b.Amount > 0 Then Print b.Name + " " + Format(b.Amount, "0.00") + " " + b.Remittance
  Next
Next
```

**IBAN prüfen und GiroCode**

```basic
If Not TsbIban.IsValid(eingabe) Then MsgBox "Die IBAN stimmt nicht."
Dim inhalt As String = TsbGiroCode.Content("Muster GmbH", "DE89370400440532013000", 119.95, "Rechnung 4711")
```

Den Inhalt mit Fehlerkorrektur M als QR-Code ausgeben, siehe [docs/referenz.md](docs/referenz.md). Dort stehen auch
alle Member und Grenzen. **Vor dem ersten echten Einsatz eine kleine Datei bei der eigenen Bank prüfen lassen.**
