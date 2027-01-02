# Anomalien: Abweichungen, Grenzen, bekannte Fehler

Stand 2026-12-11. Hier steht alles, worin sich `PostgreSQLDatabase` von der früheren eingebauten Klasse
gleichen Namens (tsbNeoBasic bis 0.43.0) unterscheidet, was der Connector nicht kann und welche Fehler bekannt sind.
Die Nummern verweisen auf `ROADMAP.md`; Risiko als Wahrscheinlichkeit × Auswirkung.

**Grundsatz:** Was fehlt, meldet einen Fehler. Falsche Daten entstehen nicht, und nichts geht still
verloren.

## 1. Offene Fehler des Connectors

Keine bekannt.

Behoben: Nr. 11 (2026-12-11) – unter PostgreSQL 15 lieferte `FieldSchema` `Nil` für Tabellen mit
Leerzeichen im Namen.

## 2. Abweichungen von der früheren eingebauten `PostgreSQLDatabase` (tsbNeoBasic bis 0.43.0)

| Punkt | Eingebaut | Connector | Grund |
|---|---|---|---|
| TLS | vorhanden | ab 1.1.0 vorhanden; `SSLVerifyCA` prüft auch den Hostnamen; keine Client-Zertifikate; `SSLAuthorityDirectory` und `SSLCipher` werden nicht ausgewertet (ohne `SSLAuthority` gelten die Systemzertifikate; rustls nur TLS 1.2/1.3); kein direktes TLS (PostgreSQL 17+), immer `SSLRequest` (bis 1.0.x kein TLS) | `SSLSocket` (B1, B2, in tsbNeoBasic 27.0.0 behoben) |
| `MemoryBlock` als Parameter | speichert den Text „MemoryBlock“ | speichert die Bytes | Fehler der eingebauten Klasse (B6) |
| `AddRow`/`InsertRecord` | Syntaxfehler | funktioniert | B3 |
| `EditRow`/`SaveRow` | Syntaxfehler | funktioniert | B4 |
| `TableSchema`/`FieldSchema` | `Nil` | Ergebnis | B5 |
| `timestamp` mit Bruchteil | `…15.500000` | `…15.5` (wie der Server) | |
| `timestamptz` | ohne Bruchteil, ohne Zone | mit Bruchteil, ohne Zone | |
| `money` | `12.34` | wie der Server, z. B. `$12.34` | |
| Wartet auf den Server | andere Threads laufen weiter | ebenso (Warten mit `SleepCurrentThread`) | |
| Unix-Domain-Socket (`Host` = Pfad) | – (ungeprüft) | nicht möglich | nur TCP (`SSLSocket`) |
| Zusätzlich | – | `SQLState`, `ErrorDetail`, `ErrorHint`, `Notify(name, text)`, `ServerVersion`, `TransactionStatus`, `IsConnected`, `Connection`, `ColumnTypeOid`, `Rows` | |

Gleich (in Teil A des Tests geprüft): Typen und Werte aller anderen Spalten, Parameter ohne Typ,
`ErrorCode` 1, Meldungen des Servers, Verhalten bei mehreren Anweisungen, leere Ergebnisse,
`BeforeFirstRow` bei 0 Zeilen False, Ergebnis ohne Spalten bei `SelectSQL` einer Änderung.

## 3. Grenzen

| Nr. | Grenze | Risiko |
|---|---|---|
| 1 | ~~Kein TLS~~ – ab 1.1.0 TLS. Ohne `SSLMode` (Standard `SSLDisable`) bleibt die Verbindung unverschlüsselt | niedrig × hoch |
| 2 | Kein Abbrechen laufender Abfragen, kein Zeitlimit für Abfragen (Abhilfe: `statement_timeout`) | niedrig × mittel |
| 3 | Ganzes Ergebnis im Speicher | niedrig × mittel |
| 4 | Kein SASLprep: Passwörter mit Zeichen, die NFKC ändert, scheitern | niedrig × gering |
| 5 | PBKDF2-Runden vom Server unbegrenzt | niedrig × mittel |
| 6 | Kein `COPY FROM STDIN` (Fehler), `COPY TO STDOUT` verwirft; kein Kerberos/GSSAPI/SSPI, kein Zertifikat-Login, keine Replikation | niedrig × gering |
| 7 | `SaveRow`/`RemoveRow` suchen ohne Index | niedrig × gering |
| 8 | Eine Verbindung nur von einem Thread zugleich | niedrig × mittel |
| – | ~~`For Each` direkt über ein Ergebnis geht nicht~~ – geht ab tsbNeoBasic 27.0.0; mit 0.43.0 `rs.Rows` benutzen | – |
| – | `SaveRow`/`RemoveRow` nur bei Abfragen auf eine Tabelle mit echten Spalten | – |
| – | `AddRow` mit `schema.tabelle` nimmt den Punkt als Teil des Namens | – |
| 9 | Gleiche Werte in mehreren Zeilen: `SaveRow`/`RemoveRow` treffen die erste mit diesen Werten, nicht unbedingt die gelesene (die Daten sind gleich, aber andere Spalten, die nicht gelesen wurden, können sich unterscheiden). Abhilfe: den Primärschlüssel mit lesen | niedrig × mittel |
| – | `DateStyle` und `client_encoding` dürfen in der Sitzung nicht geändert werden | – |
| – | `TsbPgLargeObject.Position` setzen bewegt nicht; `Length` braucht drei Anweisungen | – |
| – | Kanäle in `Listen`/`Notify` und Namen in `AddRow` werden wie in SQL gefaltet (`Kunde` → `kunde`) | – |
| 10 | Nur UTF-8 auf der Verbindung; unterstützt sind nur `UTF8`-Datenbanken. Alte `SQL_ASCII`-Datenbanken mit Umlauten in einer anderen Kodierung sind nicht lesbar (siehe [werte.md](werte.md#kodierung-der-verbindung)) | niedrig × gering |

## 4. Beobachtungen an tsbNeoBasic

Gefunden beim Bau des Connectors (tsbNeoBasic 0.43.0, Linux x64), eingetragen in
`../RCompiler/frameworkfehler.md` Nr. 4–11 und `../RCompiler/roadmap.md`, dort zu beheben:

| ROADMAP | RCompiler | Fehler | Risiko |
|---|---|---|---|
| B6 | 4 | `PostgreSQLDatabase` speichert `MemoryBlock`-Parameter als Text „MemoryBlock“ | 9 hoch |
| B1 | 5 | `SSLSocket.SSLConnected` True ohne TLS-Handshake – behoben in 27.0.0 (A-189) | 6 mittel |
| B2 | 6 | `SSLSocket` ohne ALPN – behoben in 27.0.0 (A-189) | 4 mittel |
| B3 | 7 | `PostgreSQLDatabase.AddRow`/`InsertRecord` Syntaxfehler | 6 mittel |
| B4 | 8 | `PostgreSQLDatabase.SaveRow` Syntaxfehler | 6 mittel |
| B5 | 9 | `PostgreSQLDatabase.TableSchema`/`FieldSchema` liefern Nil | 6 mittel |
| B7 | 10 | `tsbneobasic api` zeigt keine globalen Funktionen | 2 niedrig |
| B8 | 11 | Windows: Kommandozeilen-Argumente nicht als UTF-8 (Umlaute falsch) | 6 mittel |

(Bewertung dort nach der RCompiler-Methode L × I, Skala 1–16.)

Weitere Eigenheiten, die beim Schreiben von tsbNeoBasic-Code wichtig sind (keine Fehler):

- Namen sind ohne Groß-/Kleinschreibung: Eine lokale Variable `check` verdeckt eine Methode `Check`.
- `Str(Double)` rundet auf 7 Stellen, `Val` hat nur Double-Genauigkeit.
- `Format` kennt keine Exponentenschreibweise (`e+0` wird ignoriert).
- Strings haben keine abfragbare Kodierung; Texte mit Kodierung liegen als UTF-8 vor.
- `DoEvents` gibt es nur in Konsolenprojekten.
- String-Vergleich mit `=` beachtet die Groß-/Kleinschreibung nicht; für Bytes `StrComp(a, b, 0)`.
