# tsbcli – command-line programs

Takes the routine work off a console program: evaluating flags, options, arguments and subcommands, generating `--help` and
`--version`, reporting wrong invocations understandably. Plus colors, tables, progress bars, confirmation prompts and
hidden entry of passwords.

Pure tsbNeoBasic source code, for console projects only. Needs no other Add.

## Usage

Copy the folder `tsbcli/` into the project folder. In `App.Run`, describe first, then evaluate:

```basic
Dim cli As New TsbCli("wandler", "Wandelt CSV-Dateien um.", "1.0")
Call cli.AddFlag("verbose", "v", "mehr ausgeben")
Call cli.AddOption("out", "o", "Zieldatei", "ergebnis.csv", "DATEI")
Call cli.AddArgument("quelle", "die Quelldatei")
If Not cli.Parse(args) Then Return cli.ExitCode      ' help or error has already been printed

If cli.Has("verbose") Then Print "lese " + cli.Value("quelle")
Print "schreibe " + cli.Value("out")
Return 0
```

`wandler --help` shows the finished help, `wandler --aut x` reports "Unbekannte Option: --aut (meinten Sie --out?)"
(unknown option, did you mean --out?) and ends with exit code 2.

**Subcommands**

```basic
Dim cli As New TsbCli("lager")
Dim einlesen As TsbCli = cli.AddCommand("import", "liest Dateien ein")
Call einlesen.AddArgument("datei", "die Dateien", True, True)       ' one or more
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

**Output and prompts**

```basic
Dim t As New TsbCliTable("Artikel", ">Menge")                       ' > = right-aligned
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

All classes and limits: [docs/referenz.en.md](docs/referenz.en.md).
