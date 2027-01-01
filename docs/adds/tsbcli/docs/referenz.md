# tsbcli – Referenz

## TsbCli

| Member | Bedeutung |
|---|---|
| `Constructor(name, description = "", version = "")` | ohne `version` gibt es kein `--version` |
| `Language As String = "de"` | Sprache von Hilfe und Meldungen, `"de"` oder `"en"` |
| `Footer As String` | Text am Ende der Hilfe |
| `AddFlag(name, shortName, description)` | Schalter: `--verbose`, `-v` |
| `AddOption(name, shortName, description, defaultValue, valueName)` | Option mit Wert |
| `AddArgument(name, description, required = True, many = False)` | Argument nach Position; `many` nimmt alle übrigen |
| `AddCommand(name, description) As TsbCli` | Unterbefehl mit eigenen Optionen; die Optionen des Programms gelten auch dort |
| `Parse(args() As String) As Boolean` | wertet `args` von `Run` aus. `False`: Hilfe, Version oder Fehler wurde ausgegeben, mit `ExitCode` enden |
| `ParseValues(values() As String) As Boolean` | dasselbe ohne Programmnamen an erster Stelle |
| `ExitCode`, `ErrorText` | 0 nach Hilfe, 2 nach falschem Aufruf; die Meldung |
| `Has(name)`, `Count(name)` | angegeben? wie oft (`-vvv`)? |
| `Value(name)`, `Values(name) As String()` | Wert oder Vorgabe; alle Werte |
| `ReadInteger(name, ByRef result, min, max) As Boolean` | ganze Zahl; bei `False` ist die Meldung ausgegeben |
| `Command() As String` | Name des Unterbefehls |
| `HelpText() As String` | der Text von `--help` |

Die `Add…`-Methoden geben ein `TsbCliOption` zurück. Darauf lassen sich setzen: `Required` (Option muss angegeben
werden), `Many` (darf mehrfach vorkommen), `Choices` (einzige erlaubte Werte).

```basic
Dim cli As New TsbCli("beispiel")
Dim o As TsbCliOption = cli.AddOption("format", "f", "Ausgabeformat", "csv")
o.Choices = Array("csv", "json")
```

Verstanden werden `--out x`, `--out=x`, `-o x`, `-ox`, `-vq` (mehrere Schalter) und `--` (danach nur Argumente).
Negative Zahlen gelten als Argument. Groß- und Kleinschreibung zählt. Fehler gehen auf die Fehlerausgabe.

## TsbTerminal

| Member | Bedeutung |
|---|---|
| `Paint(text, style) As String` | farbiger Text: `kRed`, `kGreen`, `kYellow`, `kBlue`, `kMagenta`, `kCyan`, `kGray`, `kBold`, verbunden mit `+ ";" +` |
| `ColorsOn()`, `SetColors(on)` | Farben sind aus bei Umleitung in Datei oder Pipe und mit der Umgebungsvariable `NO_COLOR` |
| `IsTerminal()`, `IsErrorTerminal()`, `IsInteractive()` | Ausgabe, Fehlerausgabe, Eingabe ist ein Terminal |
| `Width() As Integer` | Spalten des Terminals, sonst 80 |
| `Ask(question, defaultValue = "")` | Frage mit Vorgabe |
| `Confirm(question, defaultAnswer = False)` | Ja/Nein, versteht j, ja, y, yes, n, nein, no |
| `ReadPassword(question)` | verdeckte Eingabe; aus einer Pipe wird normal gelesen |
| `Wrap(text, columns) As String()`, `Cut(text, columns)`, `CellWidth(text)` | umbrechen, kürzen, Breite im Terminal |

## TsbCliTable und TsbCliProgress

`TsbCliTable(headings…)`: `AddRow(…)`, `RowCount`, `ToText`, `Gap`, `MaxWidth` (z. B. `TsbTerminal.Width`).
`TsbCliProgress(total, caption)`: `Update(done)`, `Finish(message = "")`, `BarWidth`. Der Balken geht auf die
Fehlerausgabe und erscheint nur im Terminal.

## Grenzen

- Wird das Programm während `ReadPassword` mit Strg+C beendet, stellt es die Anzeige der Eingabe nicht wieder her. Die
  üblichen Shells tun das selbst; sonst hilft `stty sane`.
- `CellWidth` ist eine Näherung, zusammengesetzte Emoji können breiter gerechnet werden.
- macOS: übersetzt, nicht ausgeführt.

## Test

`tests/run-tests.sh` (`WINE=1` für Windows): 84 Prüfungen, dazu unter Linux 14 Abläufe im Pseudoterminal und mit
Pipes (Farbe, Breite, verdeckte Eingabe, Wiederherstellung, Rückfragen). Die verdeckte Eingabe und die Farben wurden
unter Windows nicht in einem echten Konsolenfenster geprüft.
