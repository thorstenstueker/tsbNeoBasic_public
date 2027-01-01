# tsbmultimedia – Ton für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0) · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer · Projektarten: Konsole, Desktop, Web (Ton auf dem Server) · Linux, Windows x64, macOS

Abspielen, Aufnehmen, Durchleiten, Geräteauswahl, Pegel, Töne und WAV-Dateien, auf allen drei
Systemen mit denselben Klassen. **Stand der Prüfung:** Linux vollständig, Windows unter Wine, macOS
nur gebaut (siehe `ROADMAP.md`).

## Einbinden

Den Ordner `tsbmultimedia/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch.

```basic
Property Player As AudioPlayer            ' als Eigenschaft, nicht lokal

Player = New AudioPlayer
If Not Player.Play(ToneGenerator.Note(880, 400)) Then MsgBox(Player.LastError)
```

## Abhängigkeiten

- **Braucht:** kein anderes Modul. Linux: `libpulse` und `pactl` (Paket `pulseaudio-utils`).
- Nicht zusammen mit `lib/tsbMultimedia` aus tsbAndroidPhone (dieselben Klassennamen).
- Verträgt sich mit allen anderen tsbNeoAdds-Modulen.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `README.md` | Überblick, Schnellstart |
| `docs/referenz.md` | alle Klassen, Unterschiede der Systeme |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen, offene Punkte |

Hinweis für KI-Assistenten: Vor Code mit tsbmultimedia `docs/referenz.md` lesen (Abschnitt „Hinweise
für KI-Assistenten“).

Nicht enthalten: Tests (siehe Quellordner `tsbMultimedia/` in tsbNeoAdds).
