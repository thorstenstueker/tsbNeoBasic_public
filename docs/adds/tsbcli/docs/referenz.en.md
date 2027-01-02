# tsbcli – reference

## TsbCli

| Member | Meaning |
|---|---|
| `Constructor(name, description = "", version = "")` | without `version` there is no `--version` |
| `Language As String = "de"` | language of help and messages, `"de"` or `"en"` |
| `Footer As String` | text at the end of the help |
| `AddFlag(name, shortName, description)` | flag: `--verbose`, `-v` |
| `AddOption(name, shortName, description, defaultValue, valueName)` | option with a value |
| `AddArgument(name, description, required = True, many = False)` | argument by position; `many` takes all remaining ones |
| `AddCommand(name, description) As TsbCli` | subcommand with its own options; the program's options apply there too |
| `Parse(args() As String) As Boolean` | evaluates `args` of `Run`. `False`: help, version or an error has been printed, end with `ExitCode` |
| `ParseValues(values() As String) As Boolean` | the same without the program name in first position |
| `ExitCode`, `ErrorText` | 0 after help, 2 after a wrong invocation; the message |
| `Has(name)`, `Count(name)` | given? how often (`-vvv`)? |
| `Value(name)`, `Values(name) As String()` | value or default; all values |
| `ReadInteger(name, ByRef result, min, max) As Boolean` | integer; on `False` the message has been printed |
| `Command() As String` | name of the subcommand |
| `HelpText() As String` | the text of `--help` |

The `Add…` methods return a `TsbCliOption`. On it you can set: `Required` (the option must be given),
`Many` (may occur several times), `Choices` (the only allowed values).

```basic
Dim cli As New TsbCli("beispiel")
Dim o As TsbCliOption = cli.AddOption("format", "f", "Ausgabeformat", "csv")
o.Choices = Array("csv", "json")
```

Understood are `--out x`, `--out=x`, `-o x`, `-ox`, `-vq` (several flags) and `--` (only arguments after it).
Negative numbers count as arguments. Upper and lower case matter. Errors go to the error output.

## TsbTerminal

| Member | Meaning |
|---|---|
| `Paint(text, style) As String` | colored text: `kRed`, `kGreen`, `kYellow`, `kBlue`, `kMagenta`, `kCyan`, `kGray`, `kBold`, combined with `+ ";" +` |
| `ColorsOn()`, `SetColors(on)` | colors are off when redirected to a file or pipe and with the environment variable `NO_COLOR` |
| `IsTerminal()`, `IsErrorTerminal()`, `IsInteractive()` | output, error output, input is a terminal |
| `Width() As Integer` | columns of the terminal, otherwise 80 |
| `Ask(question, defaultValue = "")` | question with a default |
| `Confirm(question, defaultAnswer = False)` | yes/no, understands j, ja, y, yes, n, nein, no |
| `ReadPassword(question)` | hidden entry; from a pipe it is read normally |
| `Wrap(text, columns) As String()`, `Cut(text, columns)`, `CellWidth(text)` | wrap, shorten, width in the terminal |

## TsbCliTable and TsbCliProgress

`TsbCliTable(headings…)`: `AddRow(…)`, `RowCount`, `ToText`, `Gap`, `MaxWidth` (e.g. `TsbTerminal.Width`).
`TsbCliProgress(total, caption)`: `Update(done)`, `Finish(message = "")`, `BarWidth`. The bar goes to the
error output and appears only in a terminal.

## Limits

- If the program is terminated with Ctrl+C during `ReadPassword`, it does not restore the echo of the input. The
  usual shells do that themselves; otherwise `stty sane` helps.
- `CellWidth` is an approximation; composed emoji may be counted wider.
- macOS: compiled, not run.

## Test

`tests/run-tests.sh` (`WINE=1` for Windows): 84 checks, plus on Linux 14 sequences in a pseudo-terminal and with
pipes (color, width, hidden entry, restoration, prompts). Hidden entry and colors have not been verified on
Windows in a real console window.
