# tsbrichedit – Richtext-Editor für tsbNeoBasic

Ein fertiger Editor für formatierten Text zum Einfügen in Desktop-Programme (Linux, Windows,
macOS): anzeigen, öffnen, bearbeiten, speichern, drucken. Reiner tsbNeoBasic-Quelltext, keine
Bibliothek.

![Der Editor](docs/img/richeditor.png)

| Format | Lesen | Schreiben |
|---|---|---|
| RTF (`.rtf`) | ja | ja |
| Markdown (`.md`) | ja | ja |
| Reiner Text (`.txt`) | ja | ja |
| Word (`.docx`) | nein | ja |

- **Text:** fett, kursiv, unterstrichen, durchgestrichen, hoch- und tiefgestellt, Schriftart,
  Größe, Farbe, Textmarker, Links, Bilder (Größe mit der Maus)
- **Absätze:** Einzüge links, rechts und erste Zeile über ein Lineal, Abstände, Zeilenabstand,
  links, zentriert, rechts, Blocksatz, sechs Überschriften, Listen mit neun Ebenen
  und wählbarem Zeichen (•, ·, -, – oder ein eigenes), auch vor Nummern
- **Tabellen:** Zellen verbinden und teilen, Zeilen und Spalten einfügen und löschen,
  Spaltenbreite mit der Maus, Zellenfarbe, Linien, senkrechte Ausrichtung
- **Seiten:** Seitenansicht oder fließende Ansicht, Papier und Ränder, Seitenumbruch, Zoom,
  Drucken
- Suchen und Ersetzen, Rückgängig und Wiederholen, Zwischenablage mit Formaten, Oberfläche
  deutsch oder englisch

## Einbauen

1. Den Ordner `tsbrichedit/` aus `addInstall/` in den Projektordner kopieren, neben die `.tsbnbproj`
   (Projekttyp Desktop). Aus dem Quellordner genügt `RichEdit/`.
2. Das Element auf ein Fenster setzen:

```basic
Control Editor1 As TsbRichEditor
  Frame = 0, 0, 960, 760
  Anchor = Left, Top, Right, Bottom
End Control
```

3. Beim Schließen des Fensters nach ungespeicherten Änderungen fragen:

```basic
Handles Function CancelClose(appQuitting As Boolean) As Boolean
  Return Not Editor1.ConfirmDiscard
End Function
```

Fertiges Programm: `Examples/RichEditor` (im Quellordner `tsbrichtextEdit/` von tsbNeoAdds).

## Dokumentation

| Datei | Für wen | Inhalt |
|---|---|---|
| [docs/anleitung.md](docs/anleitung.md) | Benutzer | Bedienung, Tasten |
| [docs/rezepte.md](docs/rezepte.md) | Entwickler | fertige Beispiele: Datenbank, Serienbrief, Tabellen, nur anzeigen |
| [docs/referenz.md](docs/referenz.md) | Entwickler, KI-Assistenten | alle Klassen, Methoden, Formate und Befehle |
| [docs/formate.md](docs/formate.md) | beide | was RTF, Markdown, Word und Text behalten; Grenzen |
| ROADMAP.md | Entwickler | Stand der Prüfung, offene Punkte |

## Die erste Fassung

Im Quellordner liegt auch `RichText/`, eine kleinere Fassung auf Grundlage der `TextArea` des
Systems: ohne echte Einzüge, Tabellen und Seiten. Sie gehört nicht zum Paket `tsbrichedit`.
