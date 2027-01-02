# tsbrichedit – rich text editor for tsbNeoBasic (Prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.0.0) · tested with tsbNeoBasic 27.1.0 and 27.1.1 · project type: Desktop (Linux, Windows, macOS)

Ready-made editor for formatted text as one control: fonts, paragraphs with indents and
ruler, lists with a selectable sign, tables, pictures, links, page view, printing, find and
replace. Reads and writes RTF, Markdown and text, writes Word (`.docx`). **State of testing:**
Linux x64 completely, Windows under Wine, macOS not run (see `ROADMAP.md`).

## Including it

Copy the folder `tsbrichedit/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic automatically compiles every `.tsbnb` file below the project folder.

```basic
Control Editor1 As TsbRichEditor          ' in the layout of the window
  Frame = 0, 0, 960, 760
  Anchor = Left, Top, Right, Bottom
End Control
```

```basic
Editor1.RTF = gespeichert                 ' show content
gespeichert = Editor1.RTF                 ' get content, for example for the database
```

## Dependencies

- **Requires:** no other module.
- Gets along with all other tsbNeoAdds modules for Desktop.

## Documentation

| File | Content |
|---|---|
| `README.en.md` | overview, quick start |
| `docs/rezepte.en.md` | **ready-made examples**: window, database, mail merge, tables, lists, view only |
| `docs/referenz.en.md` | all classes, methods, formats and commands |
| `docs/formate.en.md` | what RTF, Markdown, Word and text keep; limits |
| `docs/anleitung.en.md` | operation and keys, for the users of the program |
| `ROADMAP.md` | state, decisions, open points |

Note for AI assistants: before writing code with tsbrichedit, read the section “Notes for AI
assistants” in `docs/referenz.en.md` and `docs/rezepte.en.md`. For windows use `TsbRichEditor`, without a window
`TsbRichDocument`. Unknown format names in `SetStyle` and `SetParagraph` have no effect and give no
message. `Editor1.Document` returns a copy.

Not included: tests, example program and the older version based on the `TextArea` (see
source folder `tsbrichtextEdit/` in tsbNeoAdds).
