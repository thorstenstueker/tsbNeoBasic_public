# tsbmssql – Microsoft SQL Server für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0) · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer; SQL Server 2012 oder neuer (TLS nur
mit TDS 8.0: SQL Server 2025, 2022 unter Windows, Azure SQL) · Projektarten: Konsole, Desktop, Web

Klasse `MSSQLServerDatabase` mit `MSSQLServerPreparedStatement`: bestehender Code kompiliert
unverändert. TDS-Protokoll direkt über `SSLSocket`, ohne ODBC und FreeTDS.

## Einbinden

Den Ordner `tsbmssql/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch.

## Abhängigkeiten

- **Braucht:** nichts.
- Verträgt sich mit tsbsqlite, tsbmysql und tsbpostgres im selben Projekt.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `Connector/README.md` | Kurzanleitung mit Beispiel |
| `docs/README.md` | Einstieg in die ausführliche Dokumentation |
| `docs/einbinden.md` | Einbinden, Verbinden |
| `docs/referenz.md` | alle Member |
| `docs/werte.md` | Datentypen und Umwandlung |
| `docs/sicherheit.md` | TLS, Anmeldung |
| `docs/architektur.md`, `docs/test.md` | Aufbau, Prüfung |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen, Funde mit Risikobewertung |

Hinweis für KI-Assistenten: Vor Code mit `MSSQLServerDatabase` `docs/einbinden.md`,
`docs/referenz.md` und `docs/sicherheit.md` lesen.

Nicht enthalten: Testprogramm, Testskripte, Projektdateien (siehe Quell-Repository `tsbmssql`).
