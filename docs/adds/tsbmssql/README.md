# tsbMSSQL

Microsoft-SQL-Server-Treiber für tsbNeoBasic (ab 27.0.0, das keinen eigenen mehr hat): die Klasse
`MSSQLServerDatabase` als BASIC-Dateien zum Einfügen in ein Projekt. Code für
`MSSQLServerDatabase` kompiliert unverändert. Reiner tsbNeoBasic-Quelltext (TDS 7.4 über
`SSLSocket`, TLS über TDS 8.0), ohne ODBC, FreeTDS oder Shared Library.

| Ordner/Datei | Inhalt |
|---|---|
| `Connector/` | die Dateien für das Programm-Projekt, Anleitung in `Connector/README.md` |
| `Connector/ConnectorTest.tsbnbproj`, `Connector/Test/` | Testprogramm (gehört nicht ins Programm-Projekt) |
| `tests/run-tests.sh` | startet zwei Test-Server in Containern und führt den Test aus |
| `docs/` | **Dokumentation**: Einstieg in `docs/README.md` |
| `tools/package.sh` | baut die Release-Pakete (zip, tar.gz, SHA256SUMS) in `dist/` |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen und Funde mit Risikobewertung |

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0; 2026-12-12). Pakete: `tools/package.sh 27.0.0` → `dist/`.

Voraussetzung: tsbNeoBasic 27.0.0, SQL Server 2012 oder neuer (geprüft: 2022 und 2025). **Verschlüsselt nur mit TDS 8.0**
(SQL Server 2025, SQL Server 2022 unter Windows, Azure SQL); ältere Server nur unverschlüsselt,
siehe `docs/sicherheit.md`.

Stand: 2026-12-12, geprüft mit tsbNeoBasic 27.0.0 gegen SQL Server 2022 (16.0.4325, ohne TLS) und
SQL Server 2025 (17.0, mit TLS) unter Linux x64 und Windows x64 unter Wine: 158 Prüfungen
bestanden.
