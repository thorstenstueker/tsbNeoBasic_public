# tsbcli – Kommandozeilenprogramme

Nimmt einem Konsolenprogramm die Routine ab: Schalter, Optionen, Argumente und Unterbefehle auswerten, `--help` und
`--version` erzeugen, falsche Aufrufe verständlich melden. Dazu Farben, Tabellen, Fortschrittsbalken, Rückfragen und
die verdeckte Eingabe von Passwörtern.

Reiner tsbNeoBasic-Quelltext, nur für Konsolenprojekte. Braucht kein anderes Add.

## Verwendung

Den Ordner `tsbcli/` in den Projektordner kopieren. In `App.Run` erst beschreiben, dann auswerten:

```basic
Dim cli As New TsbCli("wandler", "Wandelt CSV-Dateien um.", "1.0")
Call cli.AddFlag("verbose", "v", "mehr ausgeben")
Call cli.AddOption("out", "o", "Zieldatei", "ergebnis.csv", "DATEI")
Call cli.AddArgument("quelle", "die Quelldatei")
If Not cli.Parse(args) Then Return cli.ExitCode      ' Hilfe oder Fehler ist schon ausgegeben

If cli.Has("verbose") Then Print "lese " + cli.Value("quelle")
Print "schreibe " + cli.Value("out")
Return 0
```

`wandler --help` zeigt die fertige Hilfe, `wandler --aut x` meldet „Unbekannte Option: --aut (meinten Sie --out?)“
und endet mit Exit-Code 2.

**Unterbefehle**

```basic
Dim cli As New TsbCli("lager")
Dim einlesen As TsbCli = cli.AddCommand("import", "liest Dateien ein")
Call einlesen.AddArgument("datei", "die Dateien", True, True)       ' eine oder mehrere
Call cli.AddCommand("liste", "zeigt den Bestand")
If Not cli.Parse(args) Then Return cli.ExitCode
Select Case cli.Command
Case "import"
  Print Str(cli.Values("datei").Ubound + 1) + " Dateien"
Case "liste"
  Print "…"
End Select
Return 0
```

**Ausgabe und Rückfragen**

```basic
Dim t As New TsbCliTable("Artikel", ">Menge")                       ' > = rechtsbündig
t.AddRow("Schraube", "1200")
Print t.ToText
Print TsbTerminal.Paint("fertig", TsbTerminal.kGreen)

Dim balken As New TsbCliProgress(200, "Kopieren")
For i As Integer = 1 To 200
  balken.Update(i)
Next
balken.Finish

If TsbTerminal.Confirm("Wirklich löschen?") Then
  Dim kennwort As String = TsbTerminal.ReadPassword("Kennwort:")
End If
```

Alle Klassen und Grenzen: [docs/referenz.md](docs/referenz.md).
