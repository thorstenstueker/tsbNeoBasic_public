# Recipes for developers

`Editor1` is a `TsbRichEditor` on the window. All examples were compiled with tsbNeoBasic 27.1.0
and 27.1.1. The complete list of all methods is in [referenz.en.md](referenz.en.md).

## Putting it on a window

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

  ' Name and modification state in the window title
  Handles Sub Editor1.StateChanged()
    Var name As String = "Unbenannt"
    If Editor1.File <> Nil Then name = Editor1.File.Name
    If Editor1.Modified Then name = name + " *"
    Self.Title = name
  End Sub

  ' ask about saving before closing
  Handles Function CancelClose(appQuitting As Boolean) As Boolean
    Return Not Editor1.ConfirmDiscard
  End Function
End Window
```

The toolbars need a width of about 760 points.

## Storing in a database

RTF is plain text and keeps everything, including pictures. The column must be large enough (`TEXT`,
`LONGTEXT`, `NVARCHAR(MAX)`).

```basic
Var inhalt As String = Editor1.RTF        ' save: write inhalt into the column
Editor1.RTF = inhalt                      ' load: starts a new, unmodified document
If Editor1.Modified Then MsgBox("Noch nicht gespeichert")
```

If the content is not kept in files, hide the file buttons:

```basic
Editor1.FileButtons = False
```

After your own saving, set `Editor1.Area.Modified = False`.

## Files without a dialog

```basic
If Editor1.OpenDocument(SpecialFolder.Documents.Child("brief.rtf")) Then
  Call Editor1.SaveTo(SpecialFolder.Documents.Child("brief.docx"))
End If
```

`OpenDocument` asks about unsaved changes first and shows errors itself.

## View only

```basic
Editor1.ReadOnly = True
Editor1.ToolbarVisible = False
Editor1.RulerVisible = False
Editor1.StatusVisible = False
Editor1.PageView = False
Editor1.Markdown = "# Hilfe" + Chr(10) + Chr(10) + "Alles **Wichtige** auf einen Blick."
```

## Inserting formatted text

```basic
Editor1.Area.SetStyle("bold", True)
Editor1.Area.InsertText("Achtung: ")
Editor1.Area.SetStyle("bold", False)
Editor1.Area.InsertText("Das Gerät ist heiß.")
```

## Lists with your own sign

```basic
Editor1.Area.SetParagraph("sign", "·")    ' bulleted list with a middle dot
```

```basic
Editor1.Area.SetParagraph("list", 2)      ' numbering: - 1.  - 2.  - 3.
Editor1.Area.SetParagraph("sign", "-")
```

## Replacing placeholders (mail merge)

The template is an RTF file with text such as `{{Name}}`. The new text takes over the format of the position.

```basic
Var d As TsbRichDocument = TsbRichDocument.Open(SpecialFolder.Documents.Child("vorlage.rtf"))
Call d.ReplaceAll("{{Name}}", "Muster GmbH")
Call d.ReplaceAll("{{Datum}}", "27.12.2026")
d.Save(SpecialFolder.Documents.Child("brief.rtf"))
```

## Building a document in the program

The easiest way is from Markdown, then refine:

```basic
Var nl As String = Chr(10)
Var d As TsbRichDocument = TsbRichDocument.FromMarkdown("# Bericht" + nl + nl + "Alles **gut**." + nl + nl + "- eins" + nl + "- zwei")
d.DefaultFont = "Arial"
d.DefaultFontSize = 11
d.SetParagraph(d.WholeRange, "after", 6)
d.SetStyle(d.RangeOf(0, 0, 0, 7), "color", &c1565C0)   ' “Bericht” in blue
d.Save(SpecialFolder.Documents.Child("bericht.docx"))
```

## Filling a table in the program

```basic
Var d As New TsbRichDocument
Var p, o As Integer
d.InsertTable(p, o, 2, 3)                 ' p = first paragraph of the first cell
For cell As Integer = 0 To 5
  Var here As Integer = d.CellStart(p, cell)
  d.InsertRuns(here, 0, New TsbRichParagraph("Zelle " + Str(cell + 1)))
Next
Var t As New TsbRichTableEdit(d, p)
t.Row1 = 0
t.Row2 = 0
t.Column1 = 0
t.Column2 = 2
t.SetBack(True, &cDDE8F5)                 ' color the header row
Call t.Apply
Editor1.Document = d
```

## Inserting a picture

```basic
If Not Editor1.Area.InsertPictureFile(SpecialFolder.Documents.Child("logo.png")) Then MsgBox("Kein Bild")
```

## Your own menu

`Command` does the same as the toolbar button:

```basic
Editor1.Command("bold")
Editor1.Command("print")
```

## Handling links yourself

Only `TsbRichView` reports links. If you build your own user interface, put it directly on the window:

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
    If Not address.BeginsWith("kunde:") Then Return False   ' the browser opens it
    MsgBox("Kunde " + address.Middle(6))
    Return True
  End Function
End Window
```

## Setting the language

Before opening the window, for example in `App.Open`:

```basic
TsbRichTexts.Language = "de"
```
