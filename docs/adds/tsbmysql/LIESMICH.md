# tsbmysql – MySQL/MariaDB für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.1 (seit 2027-01-01, vorher 27.0.0) · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer; MySQL 8.0+ oder MariaDB 10.6+ ·
Projektarten: Konsole, Desktop, Web, Bibliothek

Klassen `MySQLCommunityServer` und `MySQLPreparedStatement`, die tsbNeoBasic seit 27.0.0 nicht mehr
eingebaut hat: bestehender Code kompiliert unverändert. Protokoll 4.1 über `SSLSocket` mit TLS,
ohne libmysqlclient.

## Einbinden

Den Ordner `tsbmysql/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch. Es müssen immer
alle acht Dateien in `Connector/` im Projekt sein.

## Abhängigkeiten

- **Braucht:** nichts.
- Verträgt sich mit tsbsqlite, tsbmssql und tsbpostgres im selben Projekt.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `README.md` | **Anleitung:** Verbinden, Abfragen, Transaktionen, Werte, Sicherheit, Grenzen |
| `Connector/README.md` | technische Beschreibung des Connectors |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen, Funde mit Risikobewertung |

Hinweis für KI-Assistenten: Vor Code mit `MySQLCommunityServer` `README.md` lesen, besonders
„Sicherheit“ (Standard ist unverschlüsselt, `SSLMode` setzen) und „Werte“ (`MYSQL_TYPE_…` statt
`SQLITE_…`).

Nicht enthalten: Testprogramm, Testskripte, Projektdateien (siehe Quell-Repository `tsbmysql`).
