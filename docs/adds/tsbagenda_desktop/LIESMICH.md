# tsbagenda_desktop – Oberfläche der Agenda für Desktop-Programme (Prelude-Erweiterung)

Version 27.0.0 · geprüft mit tsbNeoBasic 27.1.2 · Projektart: Desktop

Enthält die Oberfläche der Agenda (TsbAgendaPanel).

## Einbinden

Die Ordner `tsbagenda/` und `tsbagenda_desktop/` aus `addInstall/` in den Projektordner kopieren, dazu ein
Datenbank-Add. tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch.

## Abhängigkeiten

- **Braucht:** **tsbagenda** (Backend) und **tsbsqlite** oder **tsbpostgres**.
- **Mehrere gleichzeitige Benutzer:** **tsbpostgres** oder **tsbmysql** verwenden, nicht tsbsqlite.
- **Nicht zusammen mit** `tsbagenda_web` im selben Projekt (gleiche Klassen).

## Dokumentation

Überblick in `tsbagenda/README.md`; Handbuch, Einbau, Referenz und Sicherheit in `tsbagenda/docs/`.
