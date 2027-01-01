# tsbpostgres – PostgreSQL für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.1.1) · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer; PostgreSQL 15 oder neuer, Datenbank in
der Kodierung `UTF8` · Projektarten: Konsole, Desktop, Web, Bibliothek

Klasse `PostgreSQLDatabase` (bis 1.0.x `TsbPostgreSQLDatabase`) mit vorbereiteten Anweisungen, Large
Objects, Benachrichtigungen (LISTEN/NOTIFY), SCRAM-SHA-256 und TLS. Bestehender Code kompiliert
unverändert. Protokoll 3.0 direkt über `SSLSocket`, ohne libpq.

## Einbinden

Den Ordner `tsbpostgres/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch.

## Abhängigkeiten

- **Braucht:** nichts.
- Verträgt sich mit tsbsqlite, tsbmysql und tsbmssql im selben Projekt.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `Connector/README.md` | Kurzanleitung mit Beispiel |
| `docs/README.md` | Einstieg in die ausführliche Dokumentation |
| `docs/einbinden.md` | Einbinden, Verbinden, je Projektart |
| `docs/referenz.md` | alle Member |
| `docs/beispiele.md` | Beispiele |
| `docs/werte.md` | Datentypen und Umwandlung |
| `docs/fehler.md` | Fehlercodes |
| `docs/sicherheit.md` | TLS, Anmeldung |
| `docs/anomalien.md` | Abweichungen von der früheren eingebauten Klasse |
| `docs/architektur.md`, `docs/test.md` | Aufbau, Prüfung |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen, Funde mit Risikobewertung |

Hinweis für KI-Assistenten: Vor Code mit `PostgreSQLDatabase` `docs/einbinden.md`,
`docs/referenz.md` und `docs/anomalien.md` lesen.

Nicht enthalten: Testprogramm, Testskripte, Projektdateien (siehe Quell-Repository `tsbPostgres`).
