# tsbcsv – CSV-Dateien lesen und schreiben

Liest CSV-Dateien aus Excel, Banken, Shops und Messgeräten und schreibt solche, die Excel ohne Nachfrage richtig
öffnet. Trennzeichen und Kodierung findet das Add selbst. Felder dürfen Trennzeichen, Anführungszeichen und
Zeilenumbrüche enthalten (RFC 4180). Ganze Tabellen gehen mit einem Aufruf in die Datenbank oder aus ihr heraus.

Reiner tsbNeoBasic-Quelltext für Konsole, Desktop, Web, Mobile und Bibliotheken. Braucht kein anderes Add.

## Verwendung

Den Ordner `tsbcsv/` in den Projektordner kopieren, fertig.

**Lesen**

```basic
Dim r As TsbCsvReader = TsbCsvReader.Open(datei)
While r.NextRow
  Print r.Value("Name") + ": " + Str(r.NumberValue("Umsatz"))
Wend
```

**Schreiben** (Semikolon, Dezimalkomma, UTF-8 mit Kennung, also passend für deutsches Excel)

```basic
Dim w As New TsbCsvWriter(datei)
w.WriteRow("Name", "Umsatz", "Datum")
w.WriteRow("Müller; Söhne", 1234.5, DateTime.Now)
w.Close
```

**Datenbank**

```basic
Dim anzahl As Integer = TsbCsvReader.Open(datei).ImportInto(db, "kunde")   ' alles oder nichts

Dim w As New TsbCsvWriter(datei)
Call w.WriteRowSet(db.SelectSQL("SELECT name, ort FROM kunde"))
w.Close
```

**Download in einem Web-Programm:** `w.Bytes` liefert den Inhalt der Datei für `WebFile.Data`.

Passt etwas nicht (Anführungszeichen offen, falsche Zahl von Spalten, keine Zahl), kommt eine `TsbCsvException` mit
der Zeilennummer. Alle Klassen und Grenzen: [docs/referenz.md](docs/referenz.md).
