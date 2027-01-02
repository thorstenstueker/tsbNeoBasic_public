# tsbagenda – Backend der Agenda für Arztpraxis und Praxisklinik (Prelude-Erweiterung)

Version 27.0.0 · geprüft mit tsbNeoBasic 27.1.2 · Projektarten: Konsole, Desktop, Web, Bibliothek

Termine, Patienten, Betten, Dienste, Warteliste, Erinnerungen, Auswertung, ohne Oberfläche.

## Einbinden

Den Ordner `tsbagenda/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch.

## Abhängigkeiten

- **Braucht:** eine Datenbank: **tsbsqlite** oder **tsbpostgres** (auch **tsbmysql** ab 27.0.1).
- **Mehrere gleichzeitige Benutzer:** **tsbpostgres** oder **tsbmysql** verwenden, nicht tsbsqlite.
- **Oberfläche:** **tsbagenda_desktop** oder **tsbagenda_web**, nicht beide im selben Projekt.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `README.md` | Überblick |
| `docs/handbuch.md` | Bedienung |
| `docs/einbinden.md` | Einbau, Online-Buchung, Schnittstelle |
| `docs/referenz.md` | alle Klassen und Member |
| `docs/sicherheit.md` | Datenschutz und Sicherheit |
| `ROADMAP.md` | Stand und offene Punkte |

Jede Datei gibt es auch auf Englisch (`….en.md`), außer `ROADMAP.md`.

Hinweis für KI-Assistenten: Vor Code mit diesen Klassen `docs/einbinden.md` und `docs/referenz.md` lesen.

Nicht enthalten: Testprogramm, Beispiele, Skripte (siehe Quell-Repository `Agenda_Desktop`).
