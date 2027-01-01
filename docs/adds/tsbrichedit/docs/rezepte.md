# Rezepte für Entwickler

`Editor1` ist ein `TsbRichEditor` auf dem Fenster. Alle Beispiele sind mit tsbNeoBasic 27.1.0
und 27.1.1 übersetzt. Die vollständige Liste aller Methoden steht in [referenz.md](referenz.md).

## Auf ein Fenster setzen

```basic
Window MainWindow
  Layout As Window
    Size = 960, 760
    Title = "Editor"
    Visible = True
    Resizeable = True
    Control Editor1 As TsbRichEditor
      Frame = 0, 0, 960, 760
      Anchor = Left, Top, Right, Bottom
    End Control
  End Layout

  ' Name und Änderungszustand im Fenstertitel
  Handles Sub Editor1.StateChanged()
    Var name As String = "Unbenannt"
    If Editor1.File <> Nil Then name = Editor1.File.Name
    If Editor1.Modified Then name = name + " *"
    Self.Title = name
  End Sub

  ' vor dem Schließen nach dem Speichern fragen
  Handles Function CancelClose(appQuitting As Boolean) As Boolean
    Return Not Editor1.ConfirmDiscard
  End Function
End Window
```

Die Leisten brauchen etwa 760 Punkte Breite.

## In einer Datenbank ablegen

RTF ist reiner Text und behält alles, auch Bilder. Die Spalte muss groß genug sein (`TEXT`,
`LONGTEXT`, `NVARCHAR(MAX)`).

```basic
Var inhalt As String = Editor1.RTF        ' speichern: inhalt in die Spalte schreiben
Editor1.RTF = inhalt                      ' laden: beginnt ein neues, unverändertes Dokument
If Editor1.Modified Then MsgBox("Noch nicht gespeichert")
```

Liegt der Inhalt nicht in Dateien, die Datei-Knöpfe ausblenden:

```basic
Editor1.FileButtons = False
```

Nach dem eigenen Speichern `Editor1.Area.Modified = False` setzen.

## Dateien ohne Dialog

```basic
If Editor1.OpenDocument(SpecialFolder.Documents.Child("brief.rtf")) Then
  Call Editor1.SaveTo(SpecialFolder.Documents.Child("brief.docx"))
End If
```

`OpenDocument` fragt vorher nach ungespeicherten Änderungen und zeigt Fehler selbst an.

## Nur anzeigen

```basic
Editor1.ReadOnly = True
Editor1.ToolbarVisible = False
Editor1.RulerVisible = False
Editor1.StatusVisible = False
Editor1.PageView = False
Editor1.Markdown = "# Hilfe" + Chr(10) + Chr(10) + "Alles **Wichtige** auf einen Blick."
```

## Text mit Format einfügen

```basic
Editor1.Area.SetStyle("bold", True)
Editor1.Area.InsertText("Achtung: ")
Editor1.Area.SetStyle("bold", False)
Editor1.Area.InsertText("Das Gerät ist heiß.")
```

## Listen mit eigenem Zeichen

```basic
Editor1.Area.SetParagraph("sign", "·")    ' Aufzählung mit Punkt in Zeilenmitte
```

```basic
Editor1.Area.SetParagraph("list", 2)      ' Nummerierung: - 1.  - 2.  - 3.
Editor1.Area.SetParagraph("sign", "-")
```

## Platzhalter ersetzen (Serienbrief)

Die Vorlage ist eine RTF-Datei mit Text wie `{{Name}}`. Der neue Text übernimmt das Format der Stelle.

```basic
Var d As TsbRichDocument = TsbRichDocument.Open(SpecialFolder.Documents.Child("vorlage.rtf"))
Call d.ReplaceAll("{{Name}}", "Muster GmbH")
Call d.ReplaceAll("{{Datum}}", "27.12.2026")
d.Save(SpecialFolder.Documents.Child("brief.rtf"))
```

## Dokument im Programm bauen

Am einfachsten aus Markdown, danach verfeinern:

```basic
Var nl As String = Chr(10)
Var d As TsbRichDocument = TsbRichDocument.FromMarkdown("# Bericht" + nl + nl + "Alles **gut**." + nl + nl + "- eins" + nl + "- zwei")
d.DefaultFont = "Arial"
d.DefaultFontSize = 11
d.SetParagraph(d.WholeRange, "after", 6)
d.SetStyle(d.RangeOf(0, 0, 0, 7), "color", &c1565C0)   ' „Bericht“ in Blau
d.Save(SpecialFolder.Documents.Child("bericht.docx"))
```

## Tabelle im Programm füllen

```basic
Var d As New TsbRichDocument
Var p, o As Integer
d.InsertTable(p, o, 2, 3)                 ' p = erster Absatz der ersten Zelle
For cell As Integer = 0 To 5
  Var here As Integer = d.CellStart(p, cell)
  d.InsertRuns(here, 0, New TsbRichParagraph("Zelle " + Str(cell + 1)))
Next
Var t As New TsbRichTableEdit(d, p)
t.Row1 = 0
t.Row2 = 0
t.Column1 = 0
t.Column2 = 2
t.SetBack(True, &cDDE8F5)                 ' Kopfzeile färben
Call t.Apply
Editor1.Document = d
```

## Bild einfügen

```basic
If Not Editor1.Area.InsertPictureFile(SpecialFolder.Documents.Child("logo.png")) Then MsgBox("Kein Bild")
```

## Eigenes Menü

`Command` macht dasselbe wie der Knopf der Leiste:

```basic
Editor1.Command("bold")
Editor1.Command("print")
```

## Links selbst behandeln

Nur `TsbRichView` meldet Links. Wer eine eigene Oberfläche baut, setzt sie direkt auf das Fenster:

```basic
Window MainWindow
  Layout As Window
    Size = 600, 400
    Visible = True
    Control View1 As TsbRichView
      Frame = 0, 0, 600, 400
      Anchor = Left, Top, Right, Bottom
    End Control
  End Layout

  Handles Function View1.LinkClicked(address As String) As Boolean
    If Not address.BeginsWith("kunde:") Then Return False   ' der Browser öffnet ihn
    MsgBox("Kunde " + address.Middle(6))
    Return True
  End Function
End Window
```

## Sprache festlegen

Vor dem Öffnen des Fensters, zum Beispiel in `App.Open`:

```basic
TsbRichTexts.Language = "de"
```
