# tsbcsv – reading and writing CSV files

Reads CSV files from Excel, banks, shops and measuring instruments and writes files that Excel opens correctly
without asking. The Add finds the delimiter and encoding itself. Fields may contain delimiters, quotation marks and
line breaks (RFC 4180). Whole tables go into or out of the database with one call.

Pure tsbNeoBasic source code for console, desktop, web, mobile and libraries. Needs no other Add.

## Usage

Copy the folder `tsbcsv/` into the project folder, done.

**Reading**

```basic
Dim r As TsbCsvReader = TsbCsvReader.Open(datei)
While r.NextRow
  Print r.Value("Name") + ": " + Str(r.NumberValue("Umsatz"))
Wend
```

**Writing** (semicolon, decimal comma, UTF-8 with byte order mark, so suitable for German Excel)

```basic
Dim w As New TsbCsvWriter(datei)
w.WriteRow("Name", "Umsatz", "Datum")
w.WriteRow("Müller; Söhne", 1234.5, DateTime.Now)
w.Close
```

**Database**

```basic
Dim anzahl As Integer = TsbCsvReader.Open(datei).ImportInto(db, "kunde")   ' all or nothing

Dim w As New TsbCsvWriter(datei)
Call w.WriteRowSet(db.SelectSQL("SELECT name, ort FROM kunde"))
w.Close
```

**Download in a web program:** `w.Bytes` delivers the content of the file for `WebFile.Data`.

If something does not fit (open quotation mark, wrong number of columns, not a number), a `TsbCsvException` with
the line number is raised. All classes and limits: [docs/referenz.en.md](docs/referenz.en.md).
