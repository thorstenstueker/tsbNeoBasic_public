# tsbrichedit – rich text editor for tsbNeoBasic

A ready-made editor for formatted text to put into desktop programs (Linux, Windows,
macOS): view, open, edit, save, print. Pure tsbNeoBasic source code, no
library.

![The editor](docs/img/richeditor.png)

| Format | Read | Write |
|---|---|---|
| RTF (`.rtf`) | yes | yes |
| Markdown (`.md`) | yes | yes |
| Plain text (`.txt`) | yes | yes |
| Word (`.docx`) | no | yes |

- **Text:** bold, italic, underline, strikethrough, superscript and subscript, font,
  size, color, text marker, links, pictures (size with the mouse)
- **Paragraphs:** left, right and first-line indents via a ruler, spacing, line spacing,
  left, centered, right, justified, six headings, lists with nine levels
  and a selectable sign (•, ·, -, – or your own), also in front of numbers
- **Tables:** merge and split cells, insert and delete rows and columns,
  column width with the mouse, cell color, lines, vertical alignment
- **Pages:** page view or endless view, paper and margins, page break, zoom,
  printing
- Find and replace, undo and redo, clipboard with formats, user interface
  in German or English

## Installing

1. Copy the folder `tsbrichedit/` from `addInstall/` into the project folder, next to the `.tsbnbproj`
   (project type Desktop). From the source folder, `RichEdit/` is enough.
2. Put the element on a window:

```basic
Control Editor1 As TsbRichEditor
  Frame = 0, 0, 960, 760
  Anchor = Left, Top, Right, Bottom
End Control
```

3. Ask about unsaved changes when the window is closed:

```basic
Handles Function CancelClose(appQuitting As Boolean) As Boolean
  Return Not Editor1.ConfirmDiscard
End Function
```

Finished program: `Examples/RichEditor` (in the source folder `tsbrichtextEdit/` of tsbNeoAdds).

## Documentation

| File | For whom | Content |
|---|---|---|
| [docs/anleitung.en.md](docs/anleitung.en.md) | users | operation, keys |
| [docs/rezepte.en.md](docs/rezepte.en.md) | developers | ready-made examples: database, mail merge, tables, view only |
| [docs/referenz.en.md](docs/referenz.en.md) | developers, AI assistants | all classes, methods, formats and commands |
| [docs/formate.en.md](docs/formate.en.md) | both | what RTF, Markdown, Word and text keep; limits |
| ROADMAP.md | developers | state of testing, open points |

## The first version

The source folder also contains `RichText/`, a smaller version based on the system's
`TextArea`: without real indents, tables and pages. It is not part of the package `tsbrichedit`.
