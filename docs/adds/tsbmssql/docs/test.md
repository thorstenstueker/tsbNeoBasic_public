# Test

```sh
tests/run-tests.sh          # Linux-Build
tests/run-tests.sh -v       # jede Prüfung anzeigen
WINE=1 tests/run-tests.sh   # Windows-Build unter Wine
KEEP=1 tests/run-tests.sh   # Container danach weiterlaufen lassen
```

Braucht: podman (oder `ENGINE=docker`), openssl, tsbneobasic 27.0.0
(`TSBNEOBASIC=/pfad/tsbneobasic`), die Images `mcr.microsoft.com/mssql/server:2022-latest` und
`:2025-latest`.

Das Skript

1. erzeugt eine Test-CA und ein Server-Zertifikat für `localhost` (nicht für `127.0.0.1`: so
   lässt sich auch ein falscher Hostname prüfen),
2. startet SQL Server 2022 (Port 14339) und SQL Server 2025 (Port 14340), beide nur auf
   127.0.0.1, und richtet beim 2025er TLS ein,
3. baut `Connector/ConnectorTest.tsbnbproj`, führt es aus, entfernt die Container.

Das `sa`-Passwort gilt nur für diese Container.

## Teil A – gleiche Ausgabe wie die eingebaute Klasse

Der Ablauf des Tests der früheren eingebauten `MSSQLServerDatabase` (RCompiler
`tests/db_server/03_mssql`): Tabelle mit allen üblichen Typen, `?`-Parameter, `LastInsertedID`,
Datum als `Date`, vorbereitete Anweisung, Transaktionen, Fehler. Die Ausgabe wird Zeile für Zeile
mit der damaligen Ausgabe der eingebauten Klasse verglichen (`Connector/Test/Expected.tsbnb`):
alle 11 Zeilen gleich.

## Teil B – Prüfungen mit erwarteten Werten

Anmeldung (falsches Passwort → 18456, kein Server, Instanz ohne Port, `host\instanz,port`,
unbekannte Datenbank → 4060, `SSLPrefer` ohne TDS 8.0), alle Datentypen mit Grenzwerten (`bigint`
min, `decimal(38,10)`, `money` min, `date` 0001-01-01, `datetime2` 9999-12-31, `datetimeoffset`
mit negativem Versatz, `varchar` in Latin1/Kyrillisch/UTF-8, `sql_variant`, NULL in jedem Typ),
Parameter (Int64-Grenzen, Double exakt, alle 256 Byte-Werte, 20 000 Zeichen, 40 000 Bytes,
`Date` auch in deutscher Sitzung, `Currency`), Platzhalter in Texten/Namen/Kommentaren, `@P1`,
Fehler (208, 102, 8134, `RAISERROR`, `PRINT`), Transaktionen, `AddRow`/`InsertRecord`,
`SaveRow`/`RemoveRow` (auch geänderte Zeile, Join), `For Each`, `TableSchema`/`FieldSchema`,
vorbereitete Anweisungen, mehrere Ergebnismengen, 100 000 Zeilen, Verbindungsabbruch durch den
Server (Schwere 20).

TLS (gegen SQL Server 2025): `SSLPrefer` und `SSLRequire` verschlüsselt (vom Server bestätigt),
große Werte über TLS, `SSLDisable`, `SSLVerifyFull` ohne CA (abgelehnt), mit CA (verbunden), mit
falschem Hostnamen (abgelehnt), falsches Passwort über TLS.

## Ergebnis 2026-12-12

| Ziel | Server | Ergebnis |
|---|---|---|
| Linux x64 | 2022 (16.0.4325) + 2025 mit TLS | 158 bestanden |
| Linux x64 | 2025 ohne TLS (Teil A + B) | 143 bestanden |
| Windows x64 unter Wine | 2022 + 2025 mit TLS | 158 bestanden |

Am 2026-12-30 mit tsbNeoBasic 27.1.1 wiederholt: Linux x64 und Windows x64 unter Wine, 2022 und 2025 mit TLS, je 158
bestanden.

Geschwindigkeit (Linux x64, Release-Build, Server auf demselben Rechner): 200 000 Zeilen in ca.
0,4 s, 1000 Abfragen mit Parameter in ca. 0,13 s.
