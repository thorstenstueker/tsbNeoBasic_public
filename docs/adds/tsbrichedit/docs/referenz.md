# tsbrichedit – Referenz

Alle öffentlichen Klassen und Methoden. Beispiele zum Kopieren: [rezepte.md](rezepte.md). Was die
Dateiformate behalten: [formate.md](formate.md).

## Hinweise für KI-Assistenten

Vor Code mit diesem Add diesen Abschnitt und [rezepte.md](rezepte.md) lesen.

- **Für ein Fenster `TsbRichEditor` nehmen.** `TsbRichView` nur für eine eigene Oberfläche,
  `TsbRichDocument` ohne Fenster. Nur Projektart Desktop.
- **Inhalt speichern:** `Editor1.RTF`. Markdown und PlainText verlieren Formatierung.
- **`Document` lesen liefert eine Kopie.** Änderungen daran wirken erst nach
  `Editor1.Document = d`. Das beginnt ein neues Dokument ohne Rückgängig-Schritte. Änderungen, die der
  Benutzer rückgängig machen kann, gehen über `Editor1.Area` (`SetStyle`, `SetParagraph`,
  `InsertText`, `InsertDocument` …).
- **`CurrentParagraph` und Absätze aus `Paragraphs` nicht direkt ändern:** Sie werden mit den
  Rückgängig-Schritten geteilt. `SetStyle`, `SetParagraph`, `InsertRuns` und `ReplaceAll` benutzen.
- **Formate sind Text und Wert:** `SetStyle("bold", True)`, `SetParagraph("align", 2)`. Ein
  unbekannter Name tut nichts und meldet nichts: Schreibweise mit den Tabellen unten vergleichen.
- **Maße in Punkt** (1 cm = 28,35 Punkt), nicht in Pixel. Positionen zählen ab 0.
- **Word (`.docx`) lässt sich nur schreiben.** `TsbRichDocument.Open` löst dafür
  `UnsupportedFormatException` aus; der Editor zeigt eine Meldung.
- **Methoden mit Ergebnis**, das nicht gebraucht wird, mit `Call` aufrufen: `Call Editor1.Save`.
- Den Ordner unverändert lassen; eine neue Version ersetzt ihn ganz.

## Überblick

| Klasse | Aufgabe |
|---|---|
| `TsbRichEditor` | der ganze Editor als Steuerelement |
| `TsbRichView` | nur die Textfläche |
| `TsbRichDocument` | das Dokument: lesen, ändern, schreiben |
| `TsbRichParagraph`, `TsbRichRun` | Absatz; Textstück mit einem Stil oder Bild |
| `TsbRichTable`, `TsbRichCell`, `TsbRichTableEdit` | Tabelle, Zelle; Umbau von Tabellen |
| `TsbRichRange` | ein Bereich im Dokument |
| `TsbRichFormat` | Namen und Werte der Formate |
| `TsbRichLayout`, `TsbRichLines`, `TsbRichLook`, `TsbRichTableBox`, `TsbRichMeasure` | Umbruch in Zeilen und Seiten, Zeichnen |
| `TsbRichToolbar`, `TsbRichRuler`, `TsbRichDialog`, `TsbRichTexts` | Teile der Oberfläche, Sprache |
| `TsbRichRTF`, `TsbRichRTFReader`, `TsbRichRTFState`, `TsbRichRTFCell`, `TsbRichRTFRow`, `TsbRichMarkdown`, `TsbRichWord`, `TsbRichState` | Inneres; über `TsbRichDocument` benutzen |

## TsbRichEditor

### Eigenschaften

| Name | Typ | Bedeutung |
|---|---|---|
| `RTF`, `Markdown`, `PlainText` | String | Inhalt. Setzen beginnt ein neues Dokument, ohne zu fragen |
| `Document` | TsbRichDocument | Kopie des Inhalts; Setzen wie oben |
| `Modified` | Boolean | geändert seit Öffnen oder Speichern |
| `File` | FolderItem | geöffnete oder gespeicherte Datei, `Nil` bei neuem Dokument |
| `ReadOnly` | Boolean | nur anzeigen, keine Formatleiste |
| `FileButtons` | Boolean | Neu, Öffnen, Speichern samt Strg+N, O, S |
| `ToolbarVisible`, `RulerVisible`, `StatusVisible`, `FindVisible` | Boolean | Teile der Oberfläche |
| `PageView` | Boolean | `True` Seiten, `False` fließend |
| `Zoom` | Double | 1 = 100 % |
| `Area` | TsbRichView | die Textfläche |

### Methoden

| Name | Bedeutung |
|---|---|
| `NewDocument() As Boolean` | leeres Dokument, fragt vorher nach dem Speichern; `False` = abgebrochen |
| `OpenDocument(f As FolderItem = Nil) As Boolean` | öffnet; ohne Datei mit Dialog. Fragt nach ungespeicherten Änderungen und zeigt Fehler selbst an |
| `Save() As Boolean` | speichert, fragt bei neuem Dokument nach dem Namen |
| `SaveAs() As Boolean` | fragt nach dem Namen; die Endung bestimmt das Format |
| `SaveTo(f As FolderItem) As Boolean` | speichert ohne Dialog für den Namen |
| `ConfirmDiscard() As Boolean` | fragt nach dem Speichern; `False` = der Benutzer will bleiben |
| `PrintDocument()` | druckt mit Dialog |
| `Command(id As String)` | wie der Knopf der Leiste, siehe unten |

### Ereignisse

| Name | Wann |
|---|---|
| `DocumentChanged()` | Text oder Format geändert |
| `StateChanged()` | andere Datei, gespeichert oder zum ersten Mal geändert |

### Befehle für `Command`

| Bereich | Namen |
|---|---|
| Datei | `new`, `open`, `save`, `saveas`, `print`, `page` (Menü), `pagesetup` |
| Bearbeiten | `undo`, `redo`, `cut`, `copy`, `paste`, `pastetext`, `selectall`, `find` |
| Text | `bold`, `italic`, `underline`, `strike`, `super`, `sub`, `color`, `marker`, `link`, `clear` |
| Absatz | `left`, `center`, `right`, `justify`, `spacing`, `paragraph`, `indent`, `outdent`, `pagebreak` |
| Listen | `bullets`, `numbers`, `signs` |
| Einfügen | `table`, `picture` |
| Tabelle am Cursor | `rowabove`, `rowbelow`, `columnleft`, `columnright`, `deleterows`, `deletecolumns`, `deletetable`, `merge`, `split`, `cellcolor`, `nofill`, `border`, `noborder`, `top`, `middle`, `bottom` |

## Formate

Für `SetStyle` und `SetParagraph` von `TsbRichView` und `TsbRichDocument`.

| Text | Wert |
|---|---|
| `bold`, `italic`, `underline`, `strike` | Boolean |
| `script` | 1 hoch, −1 tief, 0 normal |
| `font` | Name; `""` = Schrift des Dokuments |
| `size` | Punkt; 0 = Größe des Dokuments |
| `color`, `back` | Color: Schrift, Textmarker |
| `nocolor`, `noback` | entfernt sie; Wert `Nil` |
| `link` | Adresse; `""` = keiner |
| `clear` | entfernt alles außer dem Link; Wert `Nil` |

| Absatz | Wert |
|---|---|
| `align` | 1 links, 2 Mitte, 3 rechts, 4 Blocksatz |
| `left`, `right`, `first` | Einzüge; `first` negativ = hängend |
| `addleft` | ändert den linken Einzug um diesen Wert |
| `before`, `after` | Abstand davor, danach |
| `spacing` | Zeilenabstand, 1 = einfach |
| `heading` | 0 bis 6 (0 = normaler Text) |
| `list` | 0 keine, 1 Aufzählung, 2 Nummerierung |
| `level`, `addlevel` | Ebene 0 bis 8; Änderung der Ebene |
| `start` | Nummer dieses Punktes, 0 = weiterzählen |
| `sign` | Zeichen der Liste, höchstens 8 Buchstaben: `"·"`, `"-"`, `"§"`. In einer Nummerierung steht es vor der Nummer (`- 1.`). `""` = das übliche. Aus normalen Absätzen wird eine Aufzählung |
| `pagebreak` | Boolean: beginnt auf einer neuen Seite |
| `clear` | setzt den Absatz zurück; Wert `Nil` |

## TsbRichView

Eigenschaften: `Document`, `RTF`, `PlainText` (Absätze enden mit `Chr(10)`), `Modified`, `ReadOnly`,
`PageView`, `Zoom` wie oben. `PlainText` lässt sich hier nur lesen.

| Markierung und Zustand | Bedeutung |
|---|---|
| `Select(start As Integer, length As Integer = 0)`, `SelectAll()` | markieren und hinrollen |
| `SelStart()`, `SelLength()`, `SelectedText()`, `HasSelection()` | gezählt wie `PlainText` |
| `SelectedRange() As TsbRichRange` | als Bereich |
| `CurrentStyle() As TsbRichRun`, `CurrentParagraph() As TsbRichParagraph` | Format am Cursor, nur lesen |
| `CurrentLink() As String`, `InTable() As Boolean` | am Cursor |
| `WordCount(ByRef characters As Integer) As Integer` | Wörter; Zeichen über den Parameter |
| `PageCount()`, `CurrentPage()`, `PageLandscape()` | Seiten ab 1; Querformat |
| `CanUndo()`, `CanRedo()`, `Undo()`, `Redo()` | Rückgängig |

| Ändern | Bedeutung |
|---|---|
| `InsertText(s)` | schreibt am Cursor, Zeilenenden werden Absätze |
| `InsertDocument(d)` | fügt ein Dokument anstelle der Markierung ein |
| `SetStyle(key, value)`, `SetParagraph(key, value)` | Formate; ohne Markierung für den nächsten Text |
| `SetParagraphs(keys() As String, values() As Double)` | mehrere Zahlenwerte als ein Rückgängig-Schritt |
| `ToggleStyle(key)`, `ToggleScript(1 oder -1)`, `ToggleList(1 oder 2)` | ein oder aus |
| `ChangeIndent(1 oder -1)` | in Listen die Ebene, sonst den Einzug |
| `ClearFormatting()` | entfernt alle Formate der Markierung |
| `SetLink(address)` | Link setzen, `""` entfernt ihn |
| `InsertPicture(p, width = 0, height = 0)`, `InsertPictureFile(f) As Boolean` | Bild; 0 = eigene Größe |
| `InsertTable(rows, columns)`, `TableCommand(id)`, `SetCellColor(c)` | Tabelle; Namen siehe oben |
| `InsertPageBreak()` | neue Seite |
| `SetPage(width, height, left, top, right, bottom)` | Papier und Ränder |
| `Cut()`, `Copy()`, `Paste()`, `PasteText()`, `Command(id)` | Zwischenablage |
| `Find(text, matchCase = False, backwards = False) As Boolean` | markiert die nächste Stelle |
| `ReplaceNext(text, replacement, matchCase = False) As Boolean` | ersetzt die Fundstelle, geht weiter |
| `ReplaceEverywhere(text, replacement, matchCase = False) As Integer` | alle; Anzahl |

| Ansicht und Druck | Bedeutung |
|---|---|
| `ZoomForWidth() As Double` | Zoom, bei dem die Seite in die Breite passt |
| `StandardSize() As Double` | Größe von Text ohne eigene Größe |
| `PrintDocument(title = "") As Boolean` | mit Dialog; `False` = abgebrochen |
| `PrintTo(g, left = 0, top = 0, paperWidth = 0, paperHeight = 0)` | zeichnet alle Seiten, dazwischen `NextPage` |
| `RulerPlace(ByRef pointSize, ByRef left, ByRef width)` | Lage des Textes für ein eigenes Lineal |
| `TableItems() As String()` | Einträge für ein Tabellenmenü als `id|Text` |
| `Arrange()`, `SetFocus()`, `CommandDown()` | neu anordnen; Fokus; Strg (macOS: Befehl) gedrückt |

Ereignisse: `DocumentChanged()`, `StyleChanged()` (Cursor oder Format), `ViewChanged()` (gerollt,
gezoomt), `KeyPressed(key As String) As Boolean` (`True` = Taste erledigt),
`LinkClicked(address As String) As Boolean` (Strg+Klick; `True` = erledigt, sonst öffnet der Browser
http, https und mailto).

## TsbRichDocument

Es gibt immer mindestens einen Absatz, und der letzte steht nie in einer Tabelle.

| Lesen und Schreiben | Bedeutung |
|---|---|
| `Open(f, format = FormatAuto)` *(Shared)* | liest nach der Endung; `IOException`, bei Word `UnsupportedFormatException` |
| `Save(f, format = FormatAuto)` | schreibt; `IOException`, bei Word auch `DOCXException` |
| `FromRTF(rtf)`, `FromMarkdown(md, baseFolder = Nil)`, `FromText(s)` *(Shared)* | aus Text |
| `ToRTF()`, `ToMarkdown()`, `ToText()`, `ToReadableText()` | als Text; `ToReadableText` mit Listenzeichen, Zellen durch Tabulator getrennt |
| `FormatRTF`, `FormatMarkdown`, `FormatText`, `FormatWord`, `FormatAuto` | die Formate |
| `FormatOf(f)` *(Shared)*, `OpenedFormat` | Format nach der Endung; beim Öffnen erkanntes |
| `Loses(format) As Boolean` | ginge in diesem Format etwas verloren? |
| `LostParts() As String` | was beim Lesen wegfiel, siehe [formate.md](formate.md) |
| `DecodeText(data)`, `IsUTF8(data)`, `WriteFile(f, data)` *(Shared)* | Textdatei entschlüsseln; sicher ersetzen |

| Eigenschaft | Bedeutung |
|---|---|
| `Paragraphs()` | die Absätze, auch die der Zellen |
| `DefaultFont`, `DefaultFontSize` | Schrift ohne eigene Angabe; 12 Punkt |
| `PageWidth`, `PageHeight`, `MarginLeft`, `MarginRight`, `MarginTop`, `MarginBottom` | Seite, Vorgabe A4 |
| `PictureLinks` | Inneres: Bildadressen aus Markdown |

| Ändern | Bedeutung |
|---|---|
| `SetStyle(r, key, value)`, `SetParagraph(r, key, value)` | Formate für einen Bereich |
| `RangeOf(p1, o1, p2, o2)`, `WholeRange()` | Bereich aus Absatz und Zeichen |
| `InsertRuns(p, o, runs As TsbRichParagraph)` | Text in einen Absatz |
| `Insert(ByRef p, ByRef o, other)` | ein ganzes Dokument |
| `InsertTable(ByRef p, ByRef o, rows, columns)` | Tabelle; danach steht `p` in der ersten Zelle |
| `Split(p, o)`, `Delete(r, ByRef p, ByRef o)` | Absatz teilen; Bereich löschen |
| `ReplaceAll(find, replacement, matchCase = False) As Integer` | alle Stellen; Anzahl |
| `Splice(first, last, list())`, `FinishEnd()` | Absätze austauschen; danach das Ende ordnen |

| Abfragen | Bedeutung |
|---|---|
| `Clone()`, `NewLike()`, `Slice(r)` | Kopie; leeres mit gleicher Seite; Ausschnitt |
| `Length()`, `TextWidth()` | Zeichen; Breite zwischen den Rändern |
| `Locate(pos, ByRef p, ByRef o)`, `PositionOf(p, o)` | Position in `ToText` ↔ Absatz und Zeichen |
| `ParagraphsIn(r)`, `PartOf(r, i, ByRef from, ByRef upTo)` | berührte Absätze; Teil eines Absatzes |
| `ListNumbers()`, `ListMarks()` | Nummer und Zeichen je Absatz |
| `BulletText(level)`, `NumberText(n, level)`, `FindIn(s, find, start, matchCase)` *(Shared)* | Hilfen |
| `SameCell(p1, p2)`, `CellStart(p, cell)`, `CellBounds(p, ByRef first, ByRef last)`, `TableBounds(…)` | Zellen und Tabelle zu einem Absatz |

## TsbRichParagraph

| Mitglied | Bedeutung |
|---|---|
| `Runs()`, `Text()`, `Length()`, `IsEmptyText()` | Inhalt |
| `Alignment`, `LeftIndent`, `RightIndent`, `FirstIndent`, `SpaceBefore`, `SpaceAfter`, `LineSpacing`, `PageBreakBefore`, `Heading` | wie die Formate oben |
| `ListType` (`ListNone`, `ListBullet`, `ListNumber`), `ListLevel`, `ListStart`, `ListSign` | Liste |
| `Table`, `CellIndex` | Tabelle und Index in `Table.Cells`; `Nil` = keine |
| `Constructor(content = "")`, `Append(r)`, `AppendAll(other)` | aufbauen |
| `Clone()`, `CloneFormat()`, `TakeFormat(other)`, `Slice(offset, count)`, `Replaced(offset, count, middle)` | Kopien |
| `StyleAt(offset) As TsbRichRun` | Stil an einer Stelle |
| `Measured`, `WordCount` | Zwischenspeicher, nicht benutzen |

## TsbRichRun

| Mitglied | Bedeutung |
|---|---|
| `Text`, `Length()` | Inhalt; ein Bild ist das Zeichen U+FFFC |
| `Bold`, `Italic`, `Underline`, `Strike`, `Script`, `FontName`, `FontSize`, `Link` | wie die Formate |
| `HasColor`, `TextColor`, `HasBack`, `BackColor` | Farbe gilt nur, wenn `Has…` `True` ist |
| `PictureType`, `PictureData`, `PictureWidth`, `PictureHeight` | Bild |
| `FromPicture(p, width = 0, height = 0)`, `FromPictureData(data, type, …)`, `FromFile(f, maxWidth = 0)` *(Shared)* | Bild erzeugen; `FromFile` liefert `Nil`, wenn es keines ist |
| `IsPicture()`, `ToPicture()`, `PictureSize(ByRef w, ByRef h)` | Bild abfragen |
| `Constructor(content = "")`, `WithText(newText)`, `Clone()`, `SameStyle(other)`, `IsMonospace()` | Hilfen |

## Tabellen

| `TsbRichTable` | Bedeutung |
|---|---|
| `RowCount`, `ColumnCount()`, `ColumnWidths()`, `RowHeights()` | Maße; Höhe 0 = nach Inhalt |
| `Cells()`, `CellAt(row, column)` | verbundene Zellen stehen einmal da, oben links |
| `BorderWidth`, `BorderColor`, `LeftIndent` | Linien (0 = keine), Einzug |
| `CellLeft(index)`, `CellWidth(index)`, `Width()`, `GrowToCells(…)`, `Clone()`, `Create(…)` | Hilfen |

`TsbRichCell`: `Row`, `Column`, `RowSpan`, `ColumnSpan`, `HasBack`, `BackColor`,
`VerticalAlignment` (0 oben, 1 Mitte, 2 unten), `Clone()`.

`TsbRichTableEdit` baut eine Tabelle um: mit Dokument und einem Absatz der Tabelle erzeugen, `Row1`,
`Column1`, `Row2`, `Column2` (ab 0) oder `TakeRange(r)` setzen, ändern, zuletzt `Apply`.

| Mitglied | Bedeutung |
|---|---|
| `InsertRow(row)`, `InsertColumn(column)` | davor; Anzahl = am Ende |
| `DeleteRows(first, last)`, `DeleteColumns(first, last)`, `KeepOnly(r)` | entfernen; nur diese behalten |
| `Merge()`, `Unmerge()` | Zellen des Rechtecks verbinden, teilen |
| `SetBack(on, c)`, `SetVerticalAlignment(value)`, `SetBorder(width, c)`, `MoveLine(column, by)` | Aussehen |
| `Apply() As Integer` | schreibt ins Dokument, liefert den ersten Absatz der Tabelle |
| `IsGone()`, `Result()`, `Table()` | Tabelle ganz gelöscht; Ergebnis ohne `Apply` |

`TsbRichRange`: `P1`, `O1`, `P2`, `O2` (Absatz und Zeichen), `Table` mit `Row1` … `Column2` für ganze
Zellen, `IsEmptyRange()`, `HasCell(index)`.

## Oberfläche und Zeichnen

- `TsbRichTexts.Language`: `"de"`, `"en"` oder `""` (Sprache des Systems). Vor dem Fenster setzen.
- `TsbRichToolbar` (Canvas): `AddButton(id, tip)`, `AddSeparator()`, `RemoveAllButtons()`,
  `SetChecked(id, value)`, `SetEnabled(id, value)`, `NeededWidth()`, `LeftOf(index)`, Ereignis
  `ButtonPressed(id)`. Symbole gibt es für die Namen der Befehle oben.
- `TsbRichRuler` (Canvas): `Show(…)`, Ereignis `IndentChanged(left, first, right)`.
- `TsbRichDialog`: `Ask(parent, title, names(), values()) As Boolean`, `NumberOf(s, otherwise)`,
  `TextOf(value)`.
- `TsbRichFormat`: `SetRun`, `SetParagraph`, `CleanSign(s)`, `HangOf(type, sign)`,
  `HeadingSize(level)`, `ListText`, `ListStep`, `ListHang`.
- `TsbRichLayout` zeichnet ein Dokument auf jede `Graphics`, zum Beispiel für eine Vorschau:

```basic
Var layout As New TsbRichLayout(Editor1.Document, True)
Var bild As New Picture(595, 842)
layout.Paint(bild.Graphics, layout.PageTop(0), layout.PageTop(0) + 842)
```

Weitere Mitglieder von `TsbRichLayout`: `PageCount`, `TotalHeight`, `PageAt(y)`, `Hit(…)`,
`Caret(…)`, `LineAt(p, o)`, `BoxOf(p)`, `PictureAt(…)`, `ColumnLineAt(…)`, `LineNextTo(…)`,
`LineHeightOf(line)`, `Printing`. Die Kommentare im Quelltext beschreiben sie.
