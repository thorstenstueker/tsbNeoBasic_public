# tsbrichedit – Richtext-Editor für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0) · geprüft mit tsbNeoBasic 27.1.0 und 27.1.1 · Projektart: Desktop (Linux, Windows, macOS)

Fertiger Editor für formatierten Text als ein Steuerelement: Schriften, Absätze mit Einzügen und
Lineal, Listen mit wählbarem Zeichen, Tabellen, Bilder, Links, Seitenansicht, Drucken, Suchen und
Ersetzen. Liest und schreibt RTF, Markdown und Text, schreibt Word (`.docx`). **Stand der Prüfung:**
Linux x64 vollständig, Windows unter Wine, macOS nicht ausgeführt (siehe `ROADMAP.md`).

## Einbinden

Den Ordner `tsbrichedit/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch.

```basic
Control Editor1 As TsbRichEditor          ' im Layout des Fensters
  Frame = 0, 0, 960, 760
  Anchor = Left, Top, Right, Bottom
End Control
```

```basic
Editor1.RTF = gespeichert                 ' Inhalt zeigen
gespeichert = Editor1.RTF                 ' Inhalt holen, zum Beispiel für die Datenbank
```

## Abhängigkeiten

- **Braucht:** kein anderes Modul.
- Verträgt sich mit allen anderen tsbNeoAdds-Modulen für Desktop.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `README.md` | Überblick, Schnellstart |
| `docs/rezepte.md` | **fertige Beispiele**: Fenster, Datenbank, Serienbrief, Tabellen, Listen, nur anzeigen |
| `docs/referenz.md` | alle Klassen, Methoden, Formate und Befehle |
| `docs/formate.md` | was RTF, Markdown, Word und Text behalten; Grenzen |
| `docs/anleitung.md` | Bedienung und Tasten, für die Benutzer des Programms |
| `ROADMAP.md` | Stand, Entscheidungen, offene Punkte |

Hinweis für KI-Assistenten: Vor Code mit tsbrichedit in `docs/referenz.md` den Abschnitt „Hinweise für
KI-Assistenten“ und `docs/rezepte.md` lesen. Für Fenster `TsbRichEditor`, ohne Fenster
`TsbRichDocument`. Unbekannte Formatnamen in `SetStyle` und `SetParagraph` bleiben ohne Meldung
wirkungslos. `Editor1.Document` liefert eine Kopie.

Nicht enthalten: Tests, Beispielprogramm und die ältere Fassung auf Grundlage der `TextArea` (siehe
Quellordner `tsbrichtextEdit/` in tsbNeoAdds).
