# 09 Cybersicherheits-Risikomanagement nach CRA

Risikobewertung der Cybersicherheit nach der Verordnung (EU) 2024/2847 (Cyber Resilience Act,
CRA) für die IDE, den Compiler und die mit tsbNeoBasic erzeugten Programme (Laufzeitbibliothek
und Framework). Das Dokument ist die Risikobewertung nach Art. 13 Abs. 2 und 3 und Teil der
technischen Dokumentation nach Anhang VII Nr. 3. Es wird bei jeder Version und mindestens
vierteljährlich wiederholt (Abschnitt 8).

| Frist | Pflicht |
|---|---|
| seit 11.09.2026 | Meldepflichten für aktiv ausgenutzte Schwachstellen und schwerwiegende Sicherheitsvorfälle (Art. 14) |
| ab 11.12.2027 | alle übrigen Pflichten, insbesondere die grundlegenden Anforderungen (Anhang I), Konformitätsbewertung, CE-Kennzeichnung |

Die Analyse der Angriffsfläche, das Bedrohungsmodell (T1–T18), die Kryptografie und die sichere
Konfiguration stehen in [04](04-cybersecurity.md), die Bewertung der gefundenen Schwachstellen in
[06](06-schwachstellenpruefung.md). Dieses Dokument bewertet die daraus folgenden Risiken je
Produkt und legt den wiederkehrenden Prozess fest. Die Fakten jeder Prüfung (Schwachstellen je
Produkt, geänderte Abhängigkeiten, Stand des Registers) erzeugt `tools/validation-facts.py` in
[generated/cra-review.md](../generated/cra-review.md).

## 1 Geltungsbereich und Rollen

| Nr. | Produkt | Inhalt | Rolle von tsbSoftware |
|---|---|---|---|
| P1 | IDE `tsbneobasic-ide` | Editor, Designer, Bauen und Starten, Assistent (externes Programm `claude`) | Hersteller |
| P2 | Compiler `tsbneobasic` mit Werkzeugkette | Übersetzer, mitgelieferter Linker/C-Compiler zig, Aufruf von Android SDK und Xcode | Hersteller |
| P3 | Laufzeitbibliothek `tsbnb_rt` und Framework | wird in jedes erzeugte Programm eingebunden (Webserver, Netzwerk, Datenbanken, Dateien, Oberfläche) | Hersteller einer Komponente |

- **Erzeugte Programme:** Wer mit tsbNeoBasic ein Produkt baut und in Verkehr bringt, ist dessen
  Hersteller im Sinne des CRA. Sein eigener Code und die Bewertung des Gesamtprodukts liegen bei
  ihm. P3 ist für ihn eine Komponente eines Dritten (Art. 13 Abs. 5): Er braucht dafür SBOM,
  Schwachstelleninformationen und die sichere Konfiguration. Diese liefert tsbSoftware mit
  [05](05-sbom.md), [06](06-schwachstellenpruefung.md), [04](04-cybersecurity.md) Abschnitt 7/8
  und den Sicherheitsmitteilungen (Abschnitt 5).
- **Produktklasse:** P1–P3 fallen unter keine Kategorie der Anhänge III und IV (wichtige oder
  kritische Produkte). Konformitätsbewertung daher durch interne Kontrolle (Modul A, Anhang VIII).
- **Aktualisierungen der Programme:** P3 wird statisch in die Programme gebunden. Eine
  Sicherheitskorrektur in P3 erreicht ein Produkt erst, wenn sein Hersteller es mit der
  korrigierten Version neu baut und ausliefert. Die Mitteilungen (Abschnitt 5) nennen das
  ausdrücklich.
- **Bestimmungsgemäße und vorhersehbare Verwendung:** Entwicklung von Desktop-, Web-, Mobil-
  und Embedded-Programmen; Betrieb der Web-Programme in den Umgebungen U1 (isoliert), U2
  (Einrichtungsnetz) und vorhersehbar auch U3 (aus dem Internet erreichbar), siehe
  [04](04-cybersecurity.md) Abschnitt 1. Bewertet wird für P3 die ungünstigste bestimmungsgemäße
  Umgebung U2; Abweichungen für U1/U3 stehen in der Spalte „Maßnahmen“.

Medizinprodukte: Ein Programm, das (Teil eines) Medizinprodukt(s) nach Verordnung (EU) 2017/745
(MDR) oder ein In-vitro-Diagnostikum nach Verordnung (EU) 2017/746 (IVDR) ist, ist vom CRA
ausgenommen (Art. 2 Abs. 2); seine Cybersicherheit richtet sich nach MDR/IVDR (Anhang I 17.2/17.4,
Vigilanz, Überwachung nach dem Inverkehrbringen) und IEC 62304 / IEC 81001-5-1. tsbNeoBasic selbst
(P1–P3) bleibt beim Verkauf an den Hersteller eines solchen Geräts ein Produkt im Sinne des CRA;
für den Gerätehersteller ist es Werkzeug und Komponente (SOUP), belegt durch die Dokumente 01–09.

## 2 Methode

**Wahrscheinlichkeit (W)** – dass die Bedrohung im Einsatz eintritt, nach den Maßnahmen:
1 unwahrscheinlich (besondere Voraussetzungen, z. B. Zugang zur Lieferkette) · 2 möglich (setzt
einen Fehler oder eine ungünstige Einstellung beim Anwender voraus) · 3 wahrscheinlich (ohne
besondere Voraussetzungen erreichbar) · 4 häufig (bekannte, aktiv genutzte Angriffsart, ohne Schutz).

**Auswirkung (A)** – auf Vertraulichkeit, Integrität, Verfügbarkeit, Personen und andere Systeme:
1 gering (lästig, ohne Datenverlust) · 2 begrenzt (Ausfall einer Funktion, keine Daten Dritter) ·
3 erheblich (Daten offengelegt oder verändert, Ausfall des Produkts) · 4 schwer (Übernahme des
Systems, Ausbreitung auf andere Systeme, Gefahr für Personen).

**Risiko R = W × A:** 1–3 **gering** · 4–6 **mittel** · 8–9 **hoch** · 12–16 **kritisch**.

**Akzeptanzkriterien:**

| Stufe | Entscheidung |
|---|---|
| gering | akzeptiert |
| mittel | akzeptiert, wenn die Maßnahmen umgesetzt und dem Anwender mitgeteilt sind; Verbesserung im Maßnahmenplan |
| hoch, kritisch | nicht akzeptiert: keine Freigabe der Version, bevor das Risiko gesenkt ist |
| bekannte ausnutzbare Schwachstelle (Anhang I Teil I Nr. 2 a) | keine Freigabe; nicht ausnutzbare Befunde werden in [06](06-schwachstellenpruefung.md) begründet |

**Ausnutzbarkeit.** Ob eine Schwachstelle ausnutzbar ist, weiß man meist nicht sicher, vor
allem in der Laufzeit: Was ein Programm mit ihr macht, entscheidet sein Hersteller. Regeln:

1. *Nicht ausnutzbar* nur, wenn der fehlerhafte Code nachweislich nicht im Produkt ist (Feature
   aus, Ziel ohne diesen Code, nicht gelinkt) oder keine öffentliche Funktion von P1–P3 Daten an
   ihn weitergeben kann. Die Begründung steht in [06](06-schwachstellenpruefung.md) und wird im
   Review gegengelesen.
2. Für P3 zählt die ungünstigste vorhersehbare Verwendung: Kann eine öffentliche Funktion Daten an
   den fehlerhaften Code weitergeben, gilt er als erreichbar; „das machen Programme nicht“ ist kein
   Argument.
3. Voraussetzungen (Anmeldung, Konfiguration, Umgebung U1–U3) senken die Wahrscheinlichkeit, sie
   schließen nicht aus.
4. Bekannte Ausnutzung (CISA-KEV-Liste, öffentlicher Exploit, hoher EPSS-Wert) macht sie sofort
   kritisch (Abschnitt 6).
5. Im Zweifel: ausnutzbar.

**Fähigkeiten, die ein Risiko tragen, aber gebraucht werden** (HTTP ohne TLS, `Shell`, `Declare`,
Verbindungen ohne TLS), werden nicht entfernt. Es gilt die Reihenfolge der ISO 14971: durch Entwurf
beseitigen, wo möglich, sonst Schutzmaßnahmen bereitstellen (sichere Variante vorhanden und
beschrieben), sonst den Anwender informieren. Was bleibt, ist ein akzeptiertes Restrisiko, über
das der Hersteller des Programms für seine Umgebung entscheidet.

## 3 Risikoregister

W, A und R gelten **nach** den genannten Maßnahmen (Restrisiko). Bezüge: T = Bedrohung aus
[04](04-cybersecurity.md), A-/C- = Anomalie aus [02](02-anomalien.md), G = Lücke aus Abschnitt 9.

### 3.1 P1 – IDE

| ID | Risiko | Bezug | W | A | R | Stufe | Maßnahmen | Status |
|---|---|---|---|---|---|---|---|---|
| R-I01 | Ein fremdes Projekt bringt die IDE beim Öffnen zum Absturz oder führt Code aus | 04 §3 | 1 | 1 | 1 | gering | die IDE führt beim Öffnen nichts aus und nutzt dabei kein Netz; Parser in Rust ohne `unsafe` | akzeptiert |
| R-I02 | Bauen und Starten eines fremden Projekts führt dessen Code auf dem Entwicklungsrechner aus | – | 2 | 3 | 6 | mittel | Bauen und Starten nur auf Anweisung; Hinweis in der Dokumentation: fremde Projekte nur in einer VM oder einem eigenen Benutzerkonto bauen; gilt ebenso für *Tests ausführen*, `tsbneobasic test` und `trace --run-tests` (0.43.0), die die `@Test`-Methoden des Projekts ausführen | akzeptiert |
| R-I03 | Inhalte eines fremden Projekts steuern den Assistenten (Prompt-Injection) und lassen ihn Projektdateien ändern | – | 2 | 3 | 6 | mittel | Assistent nur auf Anweisung; Lesemodus wählbar (`plan`); als Befehl ist nur `tsbneobasic …` erlaubt, andere Befehle lehnt `claude` ab; Änderungen sind in der Versionsverwaltung sichtbar; der Assistent listet am Ende seiner Antwort jede Änderung auf, die er gemacht hat, und ein als reguliert markiertes Projekt (`tsbneobasic-regulated.txt`) beginnt jede Sitzung im Lesemodus (A-180). Hinweis: den Assistenten nicht mit fremden Projekten im Schreibmodus verwenden | akzeptiert |
| R-I04 | Manipuliertes Installationspaket (Lieferkette) | T15, C-37 | 1 | 4 | 4 | mittel | Pakete nur über das eigene Repository (HTTPS), `SHA256SUMS`, SBOM; ab dem Verkaufsstart wird das Lieferpaket signiert und mit SHA-256-Prüfsummen geliefert (G3) | akzeptiert, G3 |
| R-I05 | Verwundbare Abhängigkeit in der IDE | T16 | 1 | 2 | 2 | gering | Prüfung je Version; aktuelle Befunde: `quick-xml` seit 27.1.2 behoben (06); `serde_json` RUSTSEC-2026-0649/-0650/-0659 in keinem Produkt ausnutzbar (06), in 27.0.0 auf 1.0.157 angehoben | akzeptiert |
| R-I06 | Zugangsdaten (Datenbank-Passwörter, Signaturschlüssel) im Klartext in Projektdateien gelangen in Versionsverwaltung oder Weitergabe | A-49 | 2 | 3 | 6 | mittel | Signaturschlüssel als Pfad außerhalb des Projekts (`--sign-key`); Hinweis: Passwörter nicht im Quelltext, sondern aus der Umgebung oder einer geschützten Datei | akzeptiert |
| R-I07 | Die IDE öffnet Dateien oder Adressen mit dem System (Vorschau, Hilfe-Links) | – | 1 | 2 | 2 | gering | nur auf Anweisung; Vorschaudateien im Temp-Verzeichnis des Benutzers | akzeptiert |
| R-I08 | Keine Benachrichtigung über Sicherheitsupdates der IDE | Anhang I Teil I 2 c | 2 | 2 | 4 | mittel | die IDE greift absichtlich nicht auf andere Rechner zu (keine Verbindung, keine Daten nach außen; der Debugger nutzt nur `127.0.0.1`, R-I09); über Updates informieren die Webseite und die Sicherheitsmitteilungen (G6), Wartungskunden zusätzlich direkt | akzeptiert |
| R-I09 | Ein anderes Programm auf dem Entwicklungsrechner verbindet sich mit dem Port des Debuggers oder gibt sich als das untersuchte Programm aus | 04 §7 | 1 | 2 | 2 | gering | die IDE lauscht nur auf `127.0.0.1`, nur beim Start eines Programms, für eine Verbindung, mit einem zufälligen Schlüssel je Lauf; alles andere wird getrennt; danach ist der Port zu; das Programm ist der Client; auf einem anderen Computer läuft die Verbindung durch SSH und der Schlüssel über dessen Standardeingabe, unter Android durch `adb` und den privaten Ordner der App | akzeptiert |
| R-I10 | Ein manipuliertes Add wird eingefügt und läuft im Programm mit | R-I02, R-I04 | 1 | 4 | 4 | mittel | Adds sind Quelltext und vorher lesbar; `SHA256SUMS` im Add findet Schäden und Änderungen (nicht eine gefälschte Liste); `addInstall.zip` wird gegen die SHA-256 des Release geprüft; das Einfügen führt nichts aus; Dokumentation: Adds nur aus bekannter Quelle | akzeptiert |

### 3.2 P2 – Compiler und Werkzeugkette

| ID | Risiko | Bezug | W | A | R | Stufe | Maßnahmen | Status |
|---|---|---|---|---|---|---|---|---|
| R-C01 | Fehlübersetzung erzeugt unsicheres Verhalten im Programm (z. B. falsche Grenzprüfung) | 03, 07 | 2 | 3 | 6 | mittel | Golden-Tests mit beiden Codegeneratoren, Laufzeitprüfungen, Anomalieprozess; Speichersicherheit in [03](03-speichersicherheit.md) | akzeptiert |
| R-C02 | Werkzeugkette durch Umgebungsvariablen ersetzt (`TSBNB_CC`, `TSBNB_LINKER`, `TSBNB_RT_DIR`) | 04 §6 | 1 | 4 | 4 | mittel | dokumentiert; Bau-Rechner für Produkte ohne diese Variablen | akzeptiert |
| R-C03 | Manipulierte Werkzeugkette (zig, Android SDK, Xcode) | T15 | 1 | 4 | 4 | mittel | zig im Paket mit Version in der SBOM; Android SDK und Xcode vom Hersteller; Prüfsummen der Pakete | akzeptiert |
| R-C04 | Fremder Quelltext bringt den Compiler zum Absturz oder erschöpft Speicher | – | 2 | 1 | 2 | gering | der Compiler führt keinen Projekt-Code aus; nur Rechenzeit/Speicher | akzeptiert |
| R-C05 | Test- und Diagnose-Einstellungen gelangen in den Betrieb (`TSBNB_WEB_EXIT_AFTER`, `TSBNB_PRINT_FILE`, Debug-Builds) | 04 §7 | 2 | 2 | 4 | mittel | dokumentiert „im Betrieb nicht setzen“; Release-Builds für Produkte | akzeptiert |
| R-C06 | Ausführbare Dateien ohne Härtung des Betriebssystems (PIE, RELRO, Stack-Schutz, CFG) | Anhang I Teil I 2 k | 2 | 2 | 4 | mittel | Rust und Laufzeitprüfungen verhindern die meisten Speicherfehler; Härtungsmerkmale der erzeugten Dateien noch nicht geprüft (G4) | akzeptiert, G4 |

### 3.3 P3 – Laufzeitbibliothek, Framework und erzeugte Programme

| ID | Risiko | Bezug | W | A | R | Stufe | Maßnahmen | Status |
|---|---|---|---|---|---|---|---|---|
| R-L01 | Übernahme einer Web-Sitzung durch Erraten der ID | T1, A-07 | 1 | 3 | 3 | gering | 128-Bit-Zufalls-IDs, `HttpOnly`; HTTPS gegen Mitlesen | akzeptiert |
| R-L02 | Zugriff auf Ressourcen einer anderen Sitzung | T2, A-08 | 1 | 3 | 3 | gering | Ressourcen an die Sitzung gebunden | akzeptiert |
| R-L03 | Manipulierter Client löst gesperrte Aktionen aus oder setzt beliebige Werte | T3, T4, A-10 | 2 | 3 | 6 | mittel | gesperrte Controls serverseitig verworfen; Eingaben validiert die Anwendung (04 §8) | akzeptiert |
| R-L04 | Dienstverweigerung über langsame, große oder viele Anfragen | T5, A-06 | 2 | 2 | 4 | mittel | Fristen, Grenzen, optionale Verbindungs- und Sitzungsgrenzen | akzeptiert |
| R-L05 | Mitlesen oder Verändern im Netz bei HTTP-Betrieb | T6 | 2 | 3 | 6 | mittel | HTTPS mit TLS 1.2/1.3 und HSTS; der Hersteller des Programms legt das Zertifikat bei und schaltet HTTP per Kommandozeile ab (`--secureport`, `--maxsockets=0`). Die Netzkonfiguration ist Teil seiner Anwendung, nicht des Werkzeugs (04 §8) | akzeptiert |
| R-L06 | Anfragen fremder Webseiten an das Gerät (CSRF, DNS-Rebinding) | T7, A-43 | 1 | 3 | 3 | gering | `SameSite`, Token-Kopfzeile, `Origin`-Prüfung, `--allowedhosts` | akzeptiert |
| R-L07 | Skript-Einschleusung über Daten in HTMLViewer, `ExecuteJavaScript`, `PrepareSession`; CSP-Skript-Teil standardmäßig nur gemeldet | T8, C-35, A-44, A-173 | 2 | 3 | 6 | mittel | Text als Text, Sandbox, `javascript:` ignoriert, Content-Security-Policy mit Nonce (durchgesetzt mit `TSBNB_WEB_CSP=enforce`); auf macOS darf eine Seite aus `LoadPage(html, file)` Dateien und andere Adressen lesen (nötig für ihre Bilder und Links; einzugrenzen, offener Punkt der Roadmap); Regel: keine fremden Daten in diese Schnittstellen | akzeptiert |
| R-L08 | Gefälschter Server bei ausgehendem TLS | T11, C-29 | 1 | 3 | 3 | gering | Zertifikats- und Hostnamenprüfung standardmäßig an | akzeptiert |
| R-L09 | Datenbankverbindung ohne TLS bzw. ohne Zertifikatsprüfung | 04 §3 | 2 | 3 | 6 | mittel | TLS mit Zertifikatsprüfung verfügbar (`SSLVerifyFull` + `SSLAuthority`); die Einstellung trifft der Hersteller des Programms für seine Umgebung (04 §3, §8) | akzeptiert |
| R-L10 | Vorhersagbare Schlüssel aus `Rnd`/`Random` | T12, C-30 | 2 | 3 | 6 | mittel | `Crypto.GenerateRandomBytes` aus dem Betriebssystem; Regel in 04 | akzeptiert |
| R-L11 | Befehls- oder Bibliothekseinschleusung über `Shell` / `Declare` | T13, T14, A-48 | 1 | 4 | 4 | mittel | sichere DLL-Suchreihenfolge (A-48); `Shell`-Argumente sind Code der Anwendung: Regel 04 §8 Nr. 8 (feste, geprüfte Argumente, vollständige Pfade) und Hinweis in der Sprachreferenz (G9). Ohne diese Regel W 2 → R 8, hoch | akzeptiert: durch stringenten Benutzungshinweis (Handbuch `system.md` „Warning: Shell is direct access…“, `declares.md` „Warning: Declare is direct access…“, Kontext des Claude-Assistenten der IDE) ist versehentliche Verwendung ausgeschlossen |
| R-L12 | Speicherfehler als Einfallstor | T17, 03 | 1 | 4 | 4 | mittel | Rust, Laufzeitprüfungen, `unsafe`-Inventar (03) | akzeptiert |
| R-L13 | Verwundbare Abhängigkeit in der Runtime | T16, 06 | 1 | 2 | 2 | gering | Prüfung je Version; aktuelle Befunde: `quick-xml` seit 27.1.2 behoben; `serde_json` nicht ausnutzbar (06) | akzeptiert |
| R-L14 | Nicht mehr gepflegte Bibliotheken ohne künftige Korrekturen ihrer Autoren (`chrono`, `chrono-tz`, `ttf-parser`; über Typst `rustybuzz`, `bincode`, `yaml-rust`, `unsafe-libyaml`, `paste`) | 06 | 1 | 2 | 2 | gering | keine bekannte Schwachstelle; Überwachung bei jeder Prüfung (cra-review); wird eine Korrektur nötig, pflegt tsbSoftware die Bibliothek selbst: Quelltext nach `third_party/` übernehmen (wie bei `tiberius`, `docx-rs`), korrigieren, testen, ausliefern; die Korrektur wird den ursprünglichen Autoren gemeldet (Art. 13 Abs. 6); ist niemand mehr erreichbar, an die RustSec-Datenbank (rustsec/advisory-db), die sie für alle Nutzer der Bibliothek veröffentlicht, und an das BSI als Koordinator für Schwachstellenmeldungen (CRA Art. 12 / NIS2 Art. 12); die eigene Sicherheitsmitteilung nennt sie (G6); Ersatz bleibt möglich | akzeptiert: Eigenpflege |
| R-L15 | Datenbank-Engine Turso ist eine Vorabversion | 06 | – | – | – | – | die eingebauten Datenbanktreiber wurden entfernt (C-41, 11.12.2026) | geschlossen |
| R-L16 | Fremde Dateien (Uploads: Tabellen, Bilder, Schriften, ZIP-Archive, Word-Vorlagen) erschöpfen Rechenzeit/Speicher oder bringen das Programm zum Absturz | – | 2 | 2 | 4 | mittel | Leser in Rust (`calamine`, `image`, `zip`), aktuelle Versionen, Upload-Grenzen des Webservers (`--maxupload`); `ZIPArchive` liest einen Eintrag nur bis zu seiner angegebenen Größe und weist „Zip Slip“-Namen ab, hat aber keine eigene Grenze für die entpackte Größe: das Programm prüft `Size`, bevor es ein Archiv unbekannter Herkunft liest (office.md) | akzeptiert |
| R-L17 | Web-Oberfläche reagiert verzögert oder gar nicht (Ereignisstau, viele Tabs) | A-67…A-74 | 1 | 2 | 2 | gering | behoben; Browser-Testsektion `tests/web/e2e` je Version | akzeptiert |
| R-L18 | Daten an Dritte (Karten- und Adressdienste) | T18, A-46 | 1 | 3 | 3 | gering | eigene Server einstellbar, Adresssuche abschaltbar | akzeptiert |
| R-L19 | Sicherheitskorrekturen erreichen ausgelieferte Programme nicht (statisch gebunden) | Abschnitt 1 | 2 | 3 | 6 | mittel | Sicherheitsmitteilungen über den QMS-Prozess mit Hinweis „neu bauen“ (G6); SBOM je Programm beim Hersteller | akzeptiert |
| R-L20 | Keine Protokollierung sicherheitsrelevanter Ereignisse (abgewiesene Herkunft, gesperrte Controls, Grenzen erreicht) | Anhang I Teil I 2 l | 2 | 2 | 4 | mittel | Sicherheitsprotokoll des Servers `--securitylog` (abgewiesene Hostnamen, Herkunft, TLS-Handshakes, Client-Zertifikate, HTTP, verworfene Ereignisse gesperrter Controls, erreichte Grenzen; hash-verkettet), `SecurityLog` und `LoginThrottle` für eigene Ereignisse des Programms (G5) | akzeptiert |
| R-L21 | Typst-Injektion: Text aus fremden Daten, zusammengesetzt in die Quelle von `PDFDocument.FromTypst`, läuft als Typst-Code; er kann Dateien des Arbeitsverzeichnisses ins PDF holen oder lange rechnen | 3.4 | 1 | 3 | 3 | gering | Berichte aus dem Report-Designer und über `Data(name)` übergebene Werte sind nicht betroffen (die Daten werden als Text gesetzt, nie ausgeführt); betroffen ist nur ein Programm, das fremden Text selbst in eine Typst-Quelle einfügt, ein Programmierfehler wie aus Eingaben zusammengesetztes SQL; Werte kommen über `Data(name)` ins Dokument, ohne interpretiert zu werden (wie gebundene SQL-Parameter); keine Pakete aus dem Netz; Dateizugriff nur unterhalb des Arbeitsverzeichnisses; Berichte übergeben ihre Daten ebenso; Regeln im Handbuch ([pdf.md](../../framework/pdf.md#using-reports-and-data-safely)) und im Kontext des Claude-Assistenten der IDE (`ai/assistant-context.md`) | akzeptiert: durch stringenten Benutzungshinweis ist versehentliche Verwendung ausgeschlossen |
| R-L22 | Ein beschädigtes oder präpariertes PDF für `PDFSignature.Sign`/`SignFile` brach in 0.43.0 das Programm ab (A-190, war B-23); ein Web-Programm endete mit allen Sitzungen | A-190, 3.4 | 1 | 3 | 3 | gering | 27.0.0: grenzgeprüfter Parser, beschädigte Dateien ergeben eine `PDFException`, Panic an der Schnittstelle abgefangen; Unit-Test mit > 3000 beschädigten Dateien und ein Fuzz-Ziel (A-190); fremde PDFs seit 27.1.0 über `Normalize` (F4: vollständig gelesen, neu geschrieben, beschädigte abgelehnt) | akzeptiert (tsbSoftware 09.12.2026), gesenkt 12.12.2026 |
| R-L23 | Client-Zertifikate (gegenseitiges TLS, 0.43.0): falsche CA-Datei, fehlende Sperrliste oder falsche Serveruhr lassen Zertifikate durch, die abgewiesen werden müssten, oder weisen gültige ab | 04 | 1 | 3 | 3 | gering | Handshake durch rustls/webpki (Gültigkeit, Kette, CRL mit `--clientcrl`); Dateien werden bei Änderung neu gelesen; abgewiesene Handshakes im Sicherheitsprotokoll; die Konfiguration ist Sache des Programmherstellers (web.md) | akzeptiert |
| R-L24 | `Session.ClientTime` (0.43.0) ist die Angabe des Browsers: ein veränderter Browser sendet jede Zeit; ein Programm, das damit die Geräteuhr stellt, verschiebt Zertifikatsgültigkeit, Protokolle und Zeitstempel | – | 2 | 3 | 6 | mittel | dokumentiert als „Angabe des Browsers“ mit der Regel, sie vor Gebrauch zu prüfen (web.md, Beispiel mit Plausibilitätsprüfung); der Server stellt selbst nie eine Uhr | akzeptiert |
| R-L25 | `@Secret`-Konstanten (0.43.0) werden für geschützte Geheimnisse gehalten; sie sind nur verschleiert und lassen sich aus dem Programm lesen | C-40 | 2 | 3 | 6 | mittel | Compiler-Warnung, Dokumentation (variables.md, C-40): Verschleierung nur gegen beiläufiges Lesen; echte Geheimnisse vom Gerät (Schlüsselbund, Provisionierung) | akzeptiert |
| R-L26 | `EmbeddedBLE` (ESP32) ohne Absicherung: jedes Telefon in Funkreichweite verbindet sich, sendet Daten und liest mit; bei einem Gerät, das darüber gesteuert wird, ohne Maßnahmen W 3 × A 4 = 12 kritisch | T20, A-198 | 1 | 4 | 4 | mittel | seit 27.1.0: vier Verfahren mit LE Secure Connections, Kopplungsfenster, ein gekoppeltes Telefon, Daten nur verschlüsselt; die Voreinstellung bleibt ungesichert und ist so dokumentiert (network.md). Die Einstufung gilt nur für Programme, die ein Verfahren mit Passkey oder Zahlenvergleich wählen | offen: Prüfung auf Hardware, Entscheidung tsbSoftware |
| R-L27 | Eine native Bibliothek ruft mit falschen Daten, aus einem anderen Thread, zu spät oder am Ende ins Programm zurück (27.1.2) | R-L11 | 1 | 4 | 4 | mittel | Texte werden kopiert, NULL ist erlaubt; Zeiger bleiben `Ptr`, nichts Übergebenes gilt als Objekt; andere Threads hinterlassen nur eine Kopie der Argumente (höchstens 100.000); freigegebene Rückrufe, verschwundene Objekte und Aufrufe am Programmende tun nichts; Ausnahmen laufen nicht durch C; Signal-Handler abgelehnt; Regel in der Sprachreferenz: prüfen, was die Bibliothek übergibt. Ohne die Regel: falsche Länge beim Lesen über einen `Ptr` → Zugriff auf fremden Speicher | akzeptiert |

Kein Risiko ist nach den Maßnahmen **hoch** oder **kritisch**. R-L11 wäre ohne die Regel zu
`Shell` und `Declare` hoch; deshalb muss sie auch in der Sprachreferenz stehen (G9).

### 3.4 Stellen, an denen die Laufzeit Daten interpretiert

Die Lehre aus Log4j: Eine Bibliothek, die Daten interpretiert (Lookups, Ersetzungen, Auswertung),
wird zum Einfallstor. Diese Stellen stehen hier und werden bei jeder Prüfung durchgegangen
(Abschnitt 8, Schritt 3); eine neue Laufzeitfunktion, die Daten interpretiert, kommt vor der
Freigabe hinzu.

| Stelle | Interpretiert | Fremde Daten möglich | Begrenzung | Risiko |
|---|---|---|---|---|
| `XMLDocument` / `XMLReader` (eigener Parser) | Entitätsverweise, DOCTYPE | ja | nur die fünf vordefinierten und numerische Entitäten; DOCTYPE wird übersprungen, keine DTD, keine externen Entitäten, keine Entitätsexpansion: kein XXE, kein „Billion Laughs“ | keines bekannt |
| `PDFDocument.FromTypst`, `PDFDocument(source)` | die vollständige Typst-Sprache | wenn das Programm fremden Text in die Quelle setzt | Pakete gesperrt; `Data(name)` übergibt Werte, ohne sie zu interpretieren; Dateizugriff auf das Arbeitsverzeichnis begrenzt | R-L21, G10 |
| `Script` (Interpreter) | die Skriptsprache, absichtlich | wenn das Programm fremde Skripte ausführt | eingebaute Funktionen nur für Text und Zahlen (keine Dateien, kein Netz, kein `Shell`); der `Context` gibt nur, was das Programm freigibt; Rekursion auf 2000 begrenzt; keine Grenze für Schritte | R-L16 (Endlosschleife) |
| `RegEx` (`fancy-regex`) | das Muster | Muster und Text | Backtracking auf 10 Millionen Schritte je Suche begrenzt | R-L16 |
| `JSONItem` (eigener Parser) | Verschachtelung | ja | Tiefe auf 512 begrenzt | keines bekannt |
| Berichtsdaten (`PDFDocument`, `XLSXWorkbook`, `DOCXDocument`; `serde_json`) | JSON-Text → Werte | wenn das Programm fremdes JSON übergibt | Verschachtelung auf 128 begrenzt; Werte werden als Text gesetzt, nie ausgeführt (siehe `PDFDocument` oben) | R-L13 |
| `PDFSignature` (eigener PDF-Parser, 0.43.0) | Querverweistabelle, Trailer, Katalog- und Seiten-Dictionaries des zu signierenden PDFs | wenn das Programm fremde PDFs signiert | liest nur, was die Signatur braucht; Querverweiskette auf 100 begrenzt; beschädigte Dateien ergeben einen Fehler (A-190, seit 27.0.0) | R-L22 |
| `PDFSignature.Normalize` (`lopdf` 0.48, neu) | das ganze fremde PDF | wenn das Programm fremde PDFs signiert | MIT, kein `unsafe`; strenger Modus (beschädigte Dateien abgelehnt), höchstens 256 MB je Datei und 64 MB je entpacktem Objektstrom, Schachtelungstiefe begrenzt, Panic abgefangen; gefuzzt | R-L22 |
| `ZIPArchive`, `DOCXTemplate` (0.43.0) | ZIP-Verzeichnis und Einträge; Word-XML der Vorlage | ja (Uploads) | Namen, die den Zielordner verlassen, abgewiesen (Zip Slip); Einträge bis zu ihrer angegebenen Größe gelesen; Platzhalter `{{Name}}` durch Werte als Text ersetzt, sonst wird in der Vorlage nichts ausgewertet | R-L16 |
| Webserver: Client-Zertifikate und Sperrlisten (0.43.0) | X.509-Zertifikate jedes TLS-Clients, CRL-Dateien | ja (jeder Client im Handshake) | ausgewertet durch rustls/webpki (Rust), bevor die Anwendung etwas sieht | R-L23 |
| `Session.ClientTime` (0.43.0) | Uhr und Zeitzone des Browsers | ja | nur ein Wert; was damit geschieht, entscheidet das Programm | R-L24 |
| Datenbankklassen | SQL | wenn das Programm fremden Text in SQL setzt | gebundene Parameter (`Prepare` / `Bind`) | analog R-L07, in der Sprachreferenz beschrieben |
| `Shell`, `Declare` | Befehle, Bibliotheksnamen | wenn das Programm fremden Text übergibt | Regel in R-L11 | R-L11, G9 |
| Web-Client (`client.js`) | HTML vom Server | Text der Controls | Text über `textContent`; `innerHTML` nur mit festem Markup; `HTMLViewer`, `ExecuteJavaScript` siehe R-L07 | R-L07 |
| `URLConnection` | Weiterleitungen, Adressen | wenn das Programm fremde Adressen abruft | Weiterleitung nie von HTTPS auf HTTP; Zertifikatsprüfung an; welche Adressen erlaubt sind, entscheidet das Programm | R-L08 |
| Decoder für Bilder, Schriften, Tabellen, RTF, EMF | Dateiformate | ja (Uploads) | Rust-Code; die wenigen `unsafe`-Stellen stehen in der unsafe-Inventur (R-L12); keine allgemeine Größengrenze | R-L16 |

## 4 Grundlegende Anforderungen an die Produkte (Anhang I Teil I)

Nr. 1: Die Produkte werden auf Grundlage dieser Risikobewertung entworfen und weiterentwickelt.
Nr. 2 (✓ erfüllt · ◐ teilweise · – nicht anwendbar):

| Nr. 2 | Anforderung | P1 IDE | P2 Compiler | P3 Runtime/Programme |
|---|---|---|---|---|
| a | keine bekannten ausnutzbaren Schwachstellen | ✓ Prüfung je Version (06) | ✓ | ✓ Befunde `quick-xml`, `serde_json` begründet nicht ausnutzbar (06); `serde_json` in 27.0.0 auf 1.0.157 angehoben; eigener Fehler A-190 (Abbruch, kein Speicherfehler) in 27.0.0 behoben |
| b | sichere Standardkonfiguration, Rücksetzen | ✓ kein Netz, nichts wird beim Öffnen ausgeführt | ✓ | ✓ HTTPS-only, Bindung, Hostnamen und Datenbank-TLS sind Einstellungen des Herstellers des Programms; das Werkzeug stellt sie bereit und beschreibt sie (04 §7, §8) |
| c | Sicherheitsupdates, Benachrichtigung | ✓ Updates als neue Version; Information über Webseite und Sicherheitsmitteilungen (G6), da die IDE absichtlich ohne Netzzugriff arbeitet | ✓ wie P1 | ◐ über Neubau durch den Hersteller (R-L19, G6) |
| d | Schutz vor unbefugtem Zugriff | ✓ Rechte des Betriebssystems | ✓ | ✓ Sitzungen, Origin-Prüfung, TLS; Authentifizierung ist Sache der Anwendung |
| e | Vertraulichkeit (Verschlüsselung) | – keine eigenen Daten | – | ✓ TLS 1.2/1.3 |
| f | Integrität von Daten, Programmen, Konfiguration | ◐ `SHA256SUMS`, keine Signatur (G3) | ◐ wie P1 | ✓ AEAD in TLS; eigene Programme signierbar (A-49) |
| g | Datenminimierung | ✓ keine Telemetrie | ✓ kein Netz | ✓ keine Übertragung ohne Anwendung; Kartenserver einstellbar (A-46) |
| h | Verfügbarkeit, Widerstand gegen Dienstverweigerung | – | – | ✓ Grenzen und Fristen (A-06), Ereignisse (A-70…A-74) |
| i | keine negativen Auswirkungen auf andere Geräte/Netze | ✓ | ✓ | ✓ kein ausgehender Verkehr ohne Anwendung |
| j | Begrenzung der Angriffsfläche | ✓ kein lauschender Port | ✓ | ✓ HTTP abschaltbar, `--bind`, `--allowedhosts` |
| k | Abschwächung der Ausnutzung | ✓ Rust | ✓ Rust | ◐ Rust und Laufzeitprüfungen; Härtung der Binärdateien ungeprüft (G4) |
| l | Protokollierung sicherheitsrelevanter Vorgänge | – | – | ✓ Sicherheitsprotokoll des Servers `--securitylog` (Hash-verkettet), `SecurityLog` für eigene Ereignisse des Programms (G5 erledigt) |
| m | sicheres Entfernen von Daten und Einstellungen | ✓ Einstellungen in einer Datei des Benutzers | – | ◐ Sitzungsdaten beim Sitzungsende verworfen; Daten der Anwendung sind ihre Sache |

## 5 Schwachstellenbehandlung (Anhang I Teil II)

| Nr. | Anforderung | Umsetzung | Stand |
|---|---|---|---|
| 1 | Komponenten erfassen, SBOM | [05](05-sbom.md), CycloneDX je Version, Teile `runtime`/`compiler`/`ide` | ✓ |
| 2 | Schwachstellen unverzüglich beheben, Sicherheitsupdates | Bewertung in 06, Korrektur als Anomalie mit Version; Sicherheitskorrekturen als eigene Version, ohne auf Funktionen zu warten | ✓ |
| 3 | regelmäßige Tests und Überprüfungen | Golden-Tests, Browser-Testsektion, Schwachstellenprüfung je Version, diese Bewertung (Abschnitt 8) | ✓ |
| 4 | behobene Schwachstellen veröffentlichen (Beschreibung, Schwere, Abhilfe) | Anomalien und Versionshinweise; Sicherheitsmitteilungen über den QMS-Prozess von tsbSoftware (G6 erledigt) | ✓ |
| 5 | Richtlinie zur koordinierten Offenlegung | [`SECURITY.md`](../../../SECURITY.md) | ✓ |
| 6 | Kontaktadresse für Meldungen | `SECURITY.md`, IDE **Hilfe → Über**, `tsbneobasic --version`: security@stueker.org, Notfallrufnummer | ✓ |
| 7 | sichere Verteilung von Updates | Repository über HTTPS, `SHA256SUMS`; Signatur fehlt (G3) | ◐ |
| 8 | Sicherheitsupdates kostenlos, mit Hinweisen | kostenlos; Hinweise über Mitteilungen (G6) | ◐ |

Schwachstellen in Komponenten Dritter (Rust-Pakete, zig) meldet tsbSoftware deren Betreuern
(Art. 13 Abs. 6) und führt sie in 06, bis eine korrigierte Version eingebunden ist.

## 6 Meldepflichten (Art. 14, seit 11.09.2026)

Gilt für **aktiv ausgenutzte Schwachstellen** in P1–P3 und **schwerwiegende Vorfälle**, die die
Sicherheit von P1–P3 beeinträchtigen (z. B. manipulierte Pakete im Repository).

| Schritt | Frist ab Kenntnis | Inhalt |
|---|---|---|
| Frühwarnung | 24 Stunden | betroffenes Produkt, Hinweis ob ausgenutzt, betroffene Mitgliedstaaten |
| Meldung | 72 Stunden | Art der Schwachstelle/des Vorfalls, ergriffene und empfohlene Maßnahmen, Einschätzung der Schwere |
| Abschlussbericht | 14 Tage nach verfügbarer Korrektur (Schwachstelle) bzw. 1 Monat nach der Meldung (Vorfall) | Beschreibung, Schwere, Ursache, Korrektur |

- **Wohin:** über die einheitliche Meldeplattform der ENISA an das als Koordinator benannte
  CSIRT des Mitgliedstaats der Hauptniederlassung (Deutschland: BSI).
- **Nutzer informieren** (Art. 14 Abs. 8): Sicherheitsmitteilung im Repository mit
  Abhilfe; bei P3 mit dem Hinweis, betroffene Programme neu zu bauen.
- **Ablauf intern:** Meldung oder eigener Befund → Bewertung nach Abschnitt 2 noch am selben
  Tag → bei aktiver Ausnutzung Frühwarnung → Korrektur als eigene Version → Mitteilung →
  Abschlussbericht → Eintrag im Prüfprotokoll (Abschnitt 8).

## 7 Unterstützungszeitraum (Art. 13 Abs. 8)

Festgelegt durch tsbSoftware (06.12.2026, geändert 09.12.2026 und 24.12.2026): **Versionen mit
Langzeitunterstützung (LTS)** für den Bau regulierter Produkte.

- Alle **5 Jahre** erscheint eine neue LTS-Version.
- **Erste LTS-Version: 27.1.0**, erschienen am 24.12.2026.
- Jede LTS-Version bekommt **5 Jahre** lang Updates (Fehlerbehebungen, Sicherheitskorrekturen und
  Anpassungen, die die Werkzeugkette nutzbar halten, z. B. an ein neues Xcode oder Android-SDK) und
  danach **weitere 5 Jahre Sicherheitsupdates**. Ab dem Ende der Wartung bekommt
  der Kunde noch 5 Jahre lang Sicherheitsupdates. Neue Funktionen gehören nicht dazu.
- Neue Funktionen kommen in neuen **Jahresversionen**. Eine Jahresversion hat **ein Jahr**
  Update-Support; danach werden nur noch Sicherheitsupdates veröffentlicht, soweit erforderlich, bis
  zum Erscheinen der nächsten LTS-Version.
- Funktionen, die durch **NeoBasic Adds** hinzukommen (z. B. SQLite), haben eigene
  Sicherheitsupdates, soweit erforderlich. Für Anwender: [Versionen und Support](../../support.md).
- Jede Sicherheitskorrektur bleibt mindestens 10 Jahre nach ihrem Erscheinen verfügbar
  (Art. 13 Abs. 9); die Pakete einer LTS-Version bleiben verfügbar, so dass ein Produkt auch
  später mit dem Paket bitgleich nachgebaut werden kann, mit dem es gebaut wurde.
- Der Unterstützungszeitraum einer LTS-Version im Sinne des CRA beginnt, wenn die Version zum
  ersten Mal angeboten wird: eigenständige Software wird mit dem ersten Angebot einer Version in
  Verkehr gebracht, gleich wann eine Kopie gekauft wird (Leitlinie der Kommission C(2026) 5252,
  Nr. 13–15); er beträgt mindestens 5 Jahre. Updates, die keine wesentliche Änderung sind, verschieben das Datum
  nicht; eine wesentliche Änderung braucht einen eigenen erklärten Unterstützungszeitraum
  (Nr. 128–135), darum bleiben die Ergänzungen innerhalb einer LTS-Version klein.
- Warum 5 Jahre (erwartete Nutzungsdauer, Art. 13 Abs. 8): eine Werkzeugkette bleibt nicht länger
  unverändert nutzbar – die Plattformen ändern sich (ein neues Xcode für iOS-Versionen,
  Android-SDK, Betriebssysteme), und die damit gebauten Produkte bekommen in dieser Zeit aus
  Gründen der Cybersicherheit Softwareänderungen.
- Die Updates einer LTS-Version enden **5 Jahre**, ihre Sicherheitsupdates **10 Jahre nach ihrem
  Erscheinen** (Monat und Jahr): für 27.1.0 **Dezember 2031** und **Dezember 2036**. Die Daten stehen
  in den Versionshinweisen und in `SECURITY.md`.

## 8 Wiederholung

**Wann:**

| Anlass | Umfang |
|---|---|
| vor jeder Version (Pflicht, vor dem Veröffentlichen) | vollständig: Schritte 1–6 |
| mindestens vierteljährlich, auch ohne Version | vollständig |
| neue Meldung in der RustSec-Datenbank zu einem Paket von P1–P3 | Schritte 1, 2, 5; bei Ausnutzbarkeit Abschnitt 6 |
| neue Schnittstelle nach außen, neue Abhängigkeit, neue Plattform | Register um neue Risiken ergänzen |
| gemeldete Schwachstelle oder Vorfall | Abschnitt 6 und Schritte 2–6 |

**Schritte:**

1. `python3 -I tools/validation-facts.py` → [generated/cra-review.md](../generated/cra-review.md):
   Schwachstellen und Hinweise je Produkt, geänderte Abhängigkeiten seit der letzten Prüfung,
   Stufen des Registers, offene Punkte.
2. Neue Schwachstellen in [06](06-schwachstellenpruefung.md) bewerten (ausnutzbar? in welchem
   Produkt erreichbar?); ausnutzbare beheben (Abschnitt 2: keine Freigabe).
3. Register (Abschnitt 3) durchgehen: Gilt jede Bewertung noch? Neue Risiken aus geänderten
   Abhängigkeiten, neuen Schnittstellen und behobenen/neuen Anomalien eintragen.
   Neue Laufzeitfunktionen, die Daten interpretieren, kommen in die Inventur 3.4.
4. Anhang-I-Tabellen (Abschnitte 4 und 5) und Maßnahmenplan (Abschnitt 9) nachführen.
5. Ergebnis im Prüfprotokoll eintragen, in beiden Sprachen.
6. Freigabe: nur ohne hohe/kritische Risiken und ohne ausnutzbare Schwachstelle.

**Prüfprotokoll:**

| Datum | Version | Anlass | Ergebnis | Freigabe |
|---|---|---|---|---|
| 01.01.2027 | 27.2.0 | Version | A-249 (wartende Seiten verbrauchten alle Verbindungen: Verfügbarkeit, mittel), A-257 (viele Anmeldungen zugleich, niedrig) behoben; A-250 bis A-256 ohne Sicherheitsbezug behoben; neue Grenzen `TSBNB_WEB_MAX_WAITING`, `TSBNB_WEB_MAX_WAITING_PER_IP`; neu und nur auf Wunsch: Max-Performance-Modus des Webservers (Aktionen verschiedener Sitzungen gleichzeitig; Restrisiko C-43: Objekte von `App`, die über Funktionsergebnisse in eine Sitzung gelangen, erkennt der Compiler nicht); neu: `JavaScriptMessage` (Text aus dem Browser, vom Programm zu prüfen wie jede Eingabe) | offen (tsbSoftware) |
| 30.12.2026 | 27.1.2 | Korrektur | A-232 (`AddHandler` mit `WeakAddressOf`, Speicherwachstum), A-233 (Cache-Pfad von zig); `quick-xml` 0.38 mit RUSTSEC-2026-0194/-0195 entfällt; A-234 (Delegate aus `WeakAddressOf`: Zugriff auf freigegebenen Speicher, mittel) behoben; A-235, A-236 (`Print` und die Busse auf einigen PIC-Chips, mittel) behoben; **A-237 (PIC-Chips: falsche Zahlen, wenn ein Ergebnis mit 4 Bytes direkt an eine andere Methode geht, hoch) behoben**; **A-238 (Bilder eines Projekts fehlten auf jedem anderen Rechner; das Programm verriet den Projektordner, hoch) behoben**; A-239, A-240 behoben; A-241 bis A-248 (Desktop unter Windows und Linux: Ereignisse, Mausfang, Formatierung, Ordnerdialog, höchstens mittel) behoben, B-22 geschlossen; neu: Debugger und Einfügen von Adds in der IDE (R-I09, R-I10), Rückrufe aus C (R-L27) | offen (tsbSoftware) |
| 26.12.2026 | 27.1.1 | Korrektur | A-231 (Ordner der Mobile-Apps, kein Sicherheitsrisiko); fremde Pakete unverändert; `cargo audit`: keine neue Meldung | offen (tsbSoftware) |
| 24.12.2026 | 27.1.0 | Version | 39 Risiken, nach Maßnahmen keines hoch/kritisch; Schwachstellen unverändert: `quick-xml` (2), bewertet in 06, keine neue Meldung; neue Pakete in der Runtime, darunter `lopdf` für `PDFSignature.Normalize`; beschädigtes XML beendet das Programm nicht mehr (A-225); eigener Befund B-33 (Build bricht ab, kein Sicherheitsrisiko) | offen (tsbSoftware) |
| 12.12.2026 | 27.0.0 | Version | eingebaute Datenbanktreiber entfernt (C-41, kleinere Angriffsfläche); `serde_json` 1.0.157 (3 Meldungen entfallen); R-L22 auf 3 gering gesenkt (A-190 behoben: PDF-Parser grenzgeprüft, gefuzzt); Desktop-Host für Mobile-Apps entfernt (A-191); STARTTLS/ALPN behoben (A-189) | offen (tsbSoftware) |
| 09.12.2026 | 0.43.0 | Version (Bewertung nach Veröffentlichung am 08.12.2026) | 39 Risiken (neu R-L22 … R-L25, R-I02/R-L16 erweitert), keines hoch/kritisch nach Maßnahmen; 5 Schwachstellen: `quick-xml` (2) wie bisher, `serde_json` (3) nicht ausnutzbar (06); eigener Befund B-23 (`PDFSignature`, mittel, R-L22) und B-24 (kein Sicherheitsrisiko); neue Stellen in 3.4; G5, G6, G7 erledigt | 0.43.0 bleibt freigegeben; Korrekturen (B-23, `serde_json`, Entfernen des Mobile-Desktop-Hosts B-24) mit der nächsten Version (Entscheidung tsbSoftware 09.12.2026) |
| 05.12.2026 | 0.37.0 | Erstbewertung | 35 Risiken bewertet, keines hoch/kritisch nach Maßnahmen; 2 Schwachstellen (`quick-xml`) nicht ausnutzbar; Lücken G2–G9 (G1 entfallen) | offen (tsbSoftware) |

## 9 Maßnahmenplan

| Nr. | Lücke | Bezug | Maßnahme | Priorität |
|---|---|---|---|---|
| G1 | – | – | entfallen: HTTPS und Datenbank-TLS konfiguriert der Hersteller des Programms (Zertifikat, Kommandozeile); ein Web-Programm ohne diese Einstellungen ist nicht fertig konfiguriert, kein Mangel des Werkzeugs (Entscheidung tsbSoftware, 05.12.2026) | – |
| G2 | – | – | entfallen: die IDE darf nicht im Netz lesen; Updates werden über die Webseite und die Sicherheitsmitteilungen (G6) bekannt gemacht (Entscheidung tsbSoftware, 05.12.2026) | – |
| G3 | Lieferpaket noch nicht signiert | C-37; R-I04 | Lieferpaket signieren, mit SHA-256-Prüfsummen liefern (`SHA256SUMS`, schon heute) (Entscheidung tsbSoftware, 05.12.2026) | zum Verkaufsstart |
| G4 | Härtung der Binärdateien ungeprüft | Anh. I T. I 2 k; R-C06 | Prüfung der erzeugten Programme (PIE, RELRO, NX, Stack-Schutz, CFG) in `validation-facts.py` | mittel |
| G5 | kein Sicherheitsprotokoll | Anh. I T. I 2 l; R-L20 | abschaltbares Protokoll des Webservers: abgewiesene Herkunft/Hostnamen, verworfene Ereignisse, erreichte Grenzen | erledigt (08.12.2026): `--securitylog`, hash-verkettet; Tests `web_security`, `web_mtls` |
| G6 | Sicherheitsmitteilungen | Anh. I T. II 4, 8; R-L19 | abgedeckt durch den bestehenden Prozess im QMS von tsbSoftware: Mitteilungen an Behörden und Kunden, wo erforderlich; für die Laufzeit immer mit dem Hinweis „Programme neu bauen“ | erledigt (QMS) |
| G7 | Kontaktadresse für Meldungen | Anh. I T. II 5, 6 | security@stueker.org und die Herstellerdaten in `SECURITY.md`, im Über-Fenster der IDE und in `tsbneobasic --version` | erledigt (2026-12-08) |
| G8 | – | – | entfallen: nicht mehr gepflegte Bibliotheken pflegt tsbSoftware bei Bedarf selbst (R-L14) (Entscheidung tsbSoftware, 05.12.2026) | – |
| G9 | Regel zu `Shell`/`Declare` nur in den Validierungsunterlagen | R-L11 | Sicherheitshinweis in der Sprachreferenz bei `Shell` und `Declare` | erledigt (05.12.2026) |
| G10 | Typst-Quelle kann Dateien des Arbeitsverzeichnisses lesen | R-L21 | Benutzungsregel: Daten nur über `Data(name)`, nie in Typst-Quelle zusammengesetzt – im Handbuch (`pdf.md`) und im Kontext des Claude-Assistenten der IDE | erledigt (05.12.2026) |

## 10 Festzulegen durch tsbSoftware

1. Bereitstellung im Rahmen einer Geschäftstätigkeit: ab dem Verkaufsstart (Entscheidung 05.12.2026). Ab dann gilt der CRA für P1–P3.
2. Kontaktadresse für Schwachstellenmeldungen (G7): security@stueker.org, festgelegt 2026-12-08 (`SECURITY.md`, Über-Fenster der IDE, `tsbneobasic --version`).
3. Unterstützungszeitraum: alle 5 Jahre eine LTS-Version, 5 Jahre Updates und weitere 5 Jahre Sicherheitsupdates; Jahresversionen mit neuen Funktionen, ein Jahr Updates, danach Sicherheitsupdates soweit erforderlich bis zur nächsten LTS-Version (Abschnitt 7) (Entscheidung 06.12.2026, geändert 09.12.2026 und 24.12.2026).
4. Verantwortliche Person für die Bewertung und die Freigabe im Prüfprotokoll: Thorsten Stüker, Produktverantwortlicher (festgelegt 25.12.2026).
