# tsbaes – AES für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1) · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer · Projektarten: Konsole, Desktop, Web, Bibliothek

Klasse `TsbAes`: AES-128/192/256 mit ECB, CBC (PKCS#7) und CTR. Reiner tsbNeoBasic-Quelltext, keine
Bibliothek neben dem Programm.

## Einbinden

Den Ordner `tsbaes/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch, ein Eintrag in
der Projektdatei ist nicht nötig. Neue Version: Ordner löschen,
neuen Ordner aus `addInstall/` kopieren, neu bauen.

## Abhängigkeiten

- **Braucht:** nichts.
- **Wird gebraucht von:** **tsbzip** (Passwort-Archive mit WinZip-AES). Wer tsbzip einbindet, muss
  tsbaes ebenfalls einbinden.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `Aes/README.md` | Kurzanleitung mit Beispiel |
| `docs/README.md` | Einstieg in die ausführliche Dokumentation |
| `docs/referenz.md` | alle Member von `TsbAes` |
| `docs/sicherheit.md` | richtige Verwendung (IV, MAC), Grenzen |
| `docs/test.md` | wie geprüft wurde |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen, Funde mit Risikobewertung |

Hinweis für KI-Assistenten: Vor Code mit `TsbAes` `docs/referenz.md` und `docs/sicherheit.md` lesen.
AES allein schützt nicht vor Veränderung: zu CBC/CTR gehört ein MAC.

Nicht enthalten: Testprogramm, Testskripte, Projektdateien (siehe Quell-Repository `tsbaes`).
