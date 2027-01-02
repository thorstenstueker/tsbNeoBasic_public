# tsbPostgres

PostgreSQL-Treiber für tsbNeoBasic (ab 27.0.0, das keinen eigenen mehr hat): die Klasse
`PostgreSQLDatabase`, als BASIC-Dateien zum Einfügen in ein Projekt – Code für `PostgreSQLDatabase`
kompiliert unverändert. Reiner tsbNeoBasic-Quelltext (Protokoll 3.0 über `SSLSocket`, mit TLS),
ohne libpq. Bis 1.0.x hieß die Klasse `TsbPostgreSQLDatabase`.

| Ordner/Datei | Inhalt |
|---|---|
| `Connector/` | die Dateien für das Programm-Projekt, Anleitung in `Connector/README.md` |
| `Connector/ConnectorTest.tsbnbproj`, `Connector/Test/` | Testprogramm (gehört nicht ins Programm-Projekt) |
| `tests/run-tests.sh` | richtet einen eigenen Test-Server ein und führt den Test aus |
| `docs/` | **Dokumentation**: Einstieg in `docs/README.md` |
| `tools/package.sh` | baut die Release-Pakete (zip, tar.gz, SHA256SUMS) in `dist/` |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen und Funde mit Risikobewertung |

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0; 2026-12-11). Pakete: `tools/package.sh 27.0.0` → `dist/`.

Voraussetzung: PostgreSQL 15 oder neuer, Datenbanken in der Kodierung `UTF8`.

Stand: 2026-12-11, geprüft mit tsbNeoBasic 0.43.0 gegen PostgreSQL 15.20 und 18.3 (Linux x64,
Windows x64 unter Wine).

Der Connector braucht keine weitere Datei: keine Shared Library, keine libpq. Er wird beim Bauen
fest in das Programm übersetzt.
