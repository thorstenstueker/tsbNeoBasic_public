# tsbzip – ZIP-Archive für tsbNeoBasic (Prelude-Erweiterung)

Version 1.0.1 · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer · Projektarten: Konsole, Desktop, Web, Bibliothek

Klasse `TsbZipArchive` (Member wie das frühere eingebaute `ZIPArchive`): Archive erstellen, lesen,
ändern, entpacken, mit Passwort (WinZip-AES-256/192/128, auf Wunsch ZipCrypto). Reiner
tsbNeoBasic-Quelltext.

## Einbinden

Die Zip im Projektordner (neben der `.tsbnbproj`) entpacken. Es entsteht der Ordner `tsbzip/`.
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch.

## Abhängigkeiten – WICHTIG

- **Braucht tsbaes** (Klasse `TsbAes`). `tsbaes.zip` ebenfalls im Projektordner entpacken, sonst
  bricht das Übersetzen mit „unbekannter Typ TsbAes“ ab.
- In diesem Paket fehlt `Zip/TsbAes.tsbnb` absichtlich. Das Quell-Repository tsbzip liefert eine
  Kopie mit, `Zip/README.md` und `docs/` erwähnen sie deshalb noch. Bei den Prelude-Erweiterungen
  kommt jede Klasse nur aus einem Paket, sonst wäre `TsbAes` doppelt im Projekt. Gebraucht wird
  tsbaes 1.0.1 (die Kopie in tsbzip 1.0.1 ist byte-gleich mit tsbaes 1.0.1).

## Dokumentation

| Datei | Inhalt |
|---|---|
| `Zip/README.md` | Kurzanleitung mit Beispiel |
| `docs/README.md` | Einstieg in die ausführliche Dokumentation |
| `docs/referenz.md` | alle Member von `TsbZipArchive`, Fehlernummern |
| `docs/beispiele.md` | Beispiele |
| `docs/sicherheit.md` | Passwörter, Zip-Slip, Zip-Bomben, Grenzen |
| `docs/test.md` | wie geprüft wurde |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen, Funde mit Risikobewertung |

Hinweis für KI-Assistenten: Vor Code mit `TsbZipArchive` `docs/referenz.md` und
`docs/sicherheit.md` lesen. Code für das alte `ZIPArchive` kompiliert nach Umbenennen der Klasse.

Nicht enthalten: Testprogramm, Testskripte, Projektdateien (siehe Quell-Repository `tsbzip`).
