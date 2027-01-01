# Dateiformate und Grenzen

| | RTF | Markdown | Word | Text |
|---|---|---|---|---|
| Endung | `.rtf` | `.md`, `.markdown` | `.docx` | alle anderen |
| Lesen | ja | ja | **nein** | ja |
| Schreiben | ja | ja | ja | ja |
| fett, kursiv, durchgestrichen | ja | ja | ja | – |
| unterstrichen | ja | als `<u>` | ja | – |
| Schrift, Größe, Farbe | ja | – (nur Schrift für Code) | ja | – |
| Textmarker | ja | – | nächste der 15 Farben von Word | – |
| hoch- und tiefgestellt | ja | – | als normaler Text | – |
| Überschriften | ja | ja | ja | – |
| Links | ja | ja | blauer Text **ohne Adresse** | – |
| Ausrichtung, Einzüge, Abstände | ja | nur Ausrichtung von Tabellenspalten | ja | – |
| Listen mit Ebenen | ja | ja | ja; Unterebenen von Nummern heißen 1.1. statt a. | als Zeichen vor dem Text |
| eigenes Listenzeichen, eigene Startnummer | ja | nur Startnummer | als Text, zählt in Word nicht weiter | als Zeichen vor dem Text |
| Tabellen | ja | ja, ohne verbundene Zellen und Farben | ja | Zellen durch Tabulator getrennt |
| Bilder | ja | als Dateien im Ordner `<Name>-bilder` | ja | – |
| Papier und Ränder | ja | – | ja | – |

Im Programm sagt `TsbRichDocument.Loses(format)`, ob ein Dokument in Markdown oder Text etwas
verliert.

## RTF aus anderen Programmen

Nicht übernommen werden Kopf- und Fußzeilen, Fußnoten, Felder (außer Links), Tabellen in Tabellen,
Zeichnungen und Kommentare. `TsbRichDocument.LostParts` nennt, was fehlt (`header`, `footnote`,
`field`, `nested`, `drawing`, `comment`), und der Editor warnt, bevor er so eine Datei überschreibt.

## Markdown

Zitate, Trennlinien (`---`) und Unbekanntes bleiben so stehen, wie sie geschrieben sind. Bilder aus
dem Netz werden nicht geladen, ihr Text bleibt stehen.

## Text

Gelesen werden UTF-8, UTF-16 mit Kennung (BOM) und sonst Windows-1252. Geschrieben wird UTF-8.

## Sicheres Speichern

Eine Datei wird erst ersetzt, wenn die neue vollständig geschrieben ist. Bei einem Fehler bleibt die
alte erhalten.

## Grenzen des Editors

- Fehlt ein Zeichen in der gewählten Schrift (Chinesisch, Japanisch, Emoji), erscheint ein Kästchen.
  Gespeichert wird es richtig.
- Schreibrichtung nur von links nach rechts, keine Silbentrennung, keine Rechtschreibprüfung.
- Markierter Text lässt sich nicht mit der Maus verschieben.
- **Bildschirmleser** können den Text nicht vorlesen, weil er gezeichnet wird.
- Nur Desktop. Auf echtem Windows, macOS, Linux ARM und in Microsoft Word noch nicht geprüft
  (Stand: `ROADMAP.md`).
