# 06 Schwachstellenprüfung

## Verfahren

Alle Pakete aus `Cargo.lock` (Anzahl im Ergebnis) (alle Zielplattformen, Werkzeug und Runtime) werden mit
`cargo-audit` gegen die öffentliche RustSec-Advisory-Datenbank abgeglichen. Die Datenbank
enthält die für Rust-Pakete veröffentlichten Schwachstellen (CVE/GHSA/RUSTSEC) sowie Hinweise
auf nicht mehr gepflegte, fehlerhafte („unsound“) und zurückgezogene Versionen. Der Abgleich
läuft mit `tools/validation-facts.py` vor jeder Version.

Das Ergebnis mit Datum, Werkzeugversion und Stand der Datenbank:
**[generated/audit.md](../generated/audit.md)**.

Nach Version 0.22.1 enthält die Runtime kein OpenSSL mehr: TLS ist rustls mit der
Krypto-Bibliothek ring, `Crypto` verwendet die RustCrypto-Crates. Alle sind Rust-Pakete und
von der Prüfung erfasst; ring enthält C- und Assembler-Code aus BoringSSL, der über das Paket
ring ebenfalls erfasst ist.

## Ergebnis und Bewertung (Stand 09.12.2026, Version 0.43.0)

**Schwachstellen: seit 27.1.2 keine offene. Die zwei Meldungen zu `quick-xml` 0.38 sind behoben (Kopie von `citationberg` mit `quick-xml` 0.42, `third_party/citationberg`), die drei zu `serde_json` seit 27.0.0 (aktuelle Liste: generated/audit.md). Bis 27.1.1:**

| Paket | Meldung | Verwendung | Bewertung | Maßnahme |
|---|---|---|---|---|
| `quick-xml` 0.38.4 | RUSTSEC-2026-0194 (quadratische Laufzeit bei doppelten Attributnamen), RUSTSEC-2026-0195 (unbegrenzter Speicher für Namensraum-Deklarationen im `NsReader`) | nur über Typst → `hayagriva` → `citationberg`: Lesen von CSL-Zitierstilen (XML), wenn der Typst-Text eines `PDFDocument` eine CSL-Datei lädt (`bibliography(…, style: "x.csl")`); die eingebauten Stile werden nicht als XML gelesen. Nur Programme mit `PDFDocument` enthalten den Code | Dienstverweigerung (Rechenzeit, Speicher), nur wenn ein Programm CSL-Dateien aus fremder Quelle verarbeitet. Risiko gering | behoben in 27.1.2: `citationberg` als Kopie mit `quick-xml` 0.42, Quelltext unverändert; mit älteren Versionen keine CSL-Dateien aus fremder Quelle laden |

Die Office-Klassen (0.35.0: `XLSXWorkbook`, `SpreadsheetReader`, `DOCXDocument`) bringen
keinen Befund. Ihr Writer `docx-rs` 0.4.22 hängt an `zip` 8.6 mit acht Meldungen
(RUSTSEC-2026-0367 … -0369, -0429, -0545 … -0548: Entpacken von Archiven, AES-Einträge;
behoben in zip 9.0/9.0.5). docx-rs schreibt Archive nur, die Fehler wären also nicht
erreichbar; trotzdem verwendet die Laufzeit eine Kopie von docx-rs mit `zip` 9
(`third_party/docx-rs`, die Änderung steht in ihrer `README.tsbnb.md`), damit keine
verwundbare Version Teil des Produkts ist. `SpreadsheetReader` liest Dateien aus fremden
Quellen (Uploads): Er verwendet `calamine` mit `zip` 9 und `quick-xml` 0.42, beide ohne
Meldungen.

**`serde_json` 1.0.154 (0.43.0): drei Meldungen vom 06.12.2026, nicht ausnutzbar; in 27.0.0 mit 1.0.157 behoben** (RustSec-Kennungen,
keine CVE-Nummern):

| Meldung | Fehler | Verwendung in tsbNeoBasic | Bewertung | Maßnahme |
|---|---|---|---|---|
| RUSTSEC-2026-0649 | ein aus einer `Map` gelesener `RawValue` kann Text enthalten, der kein einzelner gültiger JSON-Wert ist (z. B. zusätzliche Felder, wenn er in anderes JSON eingebettet wird) | `serde_json` dient für die Berichtsdaten von `PDFDocument`, `XLSXWorkbook`, `DOCXDocument` (JSON-Text → `Value`), im MySQL-Treiber (JSON-Spalten), in Turso, Typst und `docx-rs`; kein Code verwendet `RawValue` | der Fehler liegt in Code, den es nur mit dem Cargo-Feature `raw_value` gibt; kein Produkt (IDE, Compiler, Runtime) schaltet es ein (`cargo tree -e features`): der Code ist nicht im Produkt. Nicht ausnutzbar (09 Abschnitt 2 Regel 1) | in 27.0.0 auf 1.0.157 angehoben (behoben) |
| RUSTSEC-2026-0650 | präparierte Eingabe mit dem Schlüssel `$serde_json::private::RawValue` umgeht beim Einlesen eines `Value` die Verschachtelungsgrenze von 128 → Stack-Überlauf (Dienstverweigerung) | wie oben: Berichtsdaten werden in einen `Value` gelesen | der besondere Schlüssel wird nur mit dem Feature `raw_value` erkannt (`cfg(feature = "raw_value")` im Parser von serde_json), das aus ist; ohne es ist er ein gewöhnlicher Schlüssel und die Grenze gilt. Nicht ausnutzbar | wie oben |
| RUSTSEC-2026-0659 | Einlesen in eine typisierte Map mit `bool`-Schlüsseln (z. B. `HashMap<bool, …>`) liefert einen Fehlertext, der kein UTF-8 ist, wenn ein Schlüssel mit einem Nicht-ASCII-Zeichen beginnt (undefiniertes Verhalten) | – | weder unser Code noch eine Abhängigkeit liest in eine Map mit `bool`-Schlüsseln (Quelltext durchsucht); unser Code verwendet nur `Value`. Nicht ausnutzbar | wie oben |


Die bis 28.11.2026 geführte Meldung RUSTSEC-2023-0071 („Marvin
Attack“, Timing-Seitenkanal bei Operationen mit dem privaten Schlüssel in `rsa` 0.9.10,
betroffen waren nur `Crypto.RSADecrypt`, `RSASign`, `RSAGenerateKeyPair`) ist mit `rsa` 0.10.0
behoben: Die Bibliothek rechnet mit konstanter Laufzeit (`crypto-bigint`), Entschlüsselung und
Signatur laufen mit Blinding. Mit ihr wurden die übrigen RustCrypto-Crates auf die gleiche
Generation gehoben (`sha1`/`sha2` 0.11, `md-5` 0.11, `hmac` 0.13, `pbkdf2` 0.13, `pkcs8` 0.11).

**Hinweise (nicht gepflegt):**

| Paket | Verwendung | Bewertung | Maßnahme |
|---|---|---|---|
| `chrono` 0.4.45 | Runtime: Datum, Zeitzonen-Berechnung (`DateTime`, `TimeZone`) | keine bekannte Schwachstelle; reine Rechenbibliothek ohne Netz- oder Dateizugriff. Risiko gering | Ersatz durch eine gepflegte Bibliothek in einer der nächsten Versionen prüfen; bis dahin Überwachung |
| `chrono-tz` 0.10.4 | Runtime: Zeitzonen-Datenbank (IANA) | wie oben; zusätzlich veralten die eingebauten Zeitzonen-Regeln, wenn Staaten ihre Regeln ändern | mit `chrono` ersetzen; Zeitzonen-Daten mit jeder Version aktualisieren |
| `ttf-parser` 0.25.1 | Runtime: Lesen von Schriftdateien für die Textausgabe in Bildern und Mobile | verarbeitet die Schriftdateien des Systems; die Runtime lädt keine Schriften aus dem Netz. Risiko gering | Ersatz prüfen; keine Schriftdateien aus unsicheren Quellen laden |
| `rustybuzz` 0.20.1 | Runtime und IDE über Typst (PDF): Textsatz mit Schriften | wie `ttf-parser`: verarbeitet nur Schriften des Systems bzw. des `PDFDocument`. Risiko gering | Ersatz mit Typst; keine Schriftdateien aus unsicheren Quellen |
| `bincode` 1.3.3, `yaml-rust` 0.4.5 | Runtime und IDE über Typst → `syntect` (Syntaxfarben in Code-Blöcken) | lesen die in Typst eingebauten Syntax-Definitionen, keine Daten des Programms oder Benutzers. Risiko gering | Ersatz mit Typst |
| `unsafe-libyaml` 0.2.11 (über `serde_yaml`) | Runtime und IDE über Typst → `hayagriva` (Literaturverzeichnisse) | nur erreichbar, wenn Typst-Text über `PDFDocument.FromTypst` ein YAML-Literaturverzeichnis lädt (wie `quick-xml` oben); Berichte und die übrigen PDF-Funktionen laden keines. Risiko gering | keine Literaturverzeichnisse aus fremder Quelle laden; Ersatz mit Typst |
| `paste` 1.0.15 | über Typst → `biblatex`; Makro, das nur beim Übersetzen der Runtime läuft | kein Code im Programm. Kein Risiko | – |

Keine „unsound“-Hinweise. Zurückgezogen („yanked“) war `pin-project-lite` 0.2.18 (über den MSSQL-Treiber `tiberius`); ohne bekannte Schwachstelle, nach 0.37.0 auf 0.2.19 angehoben. Zurückgezogen sind `serde`, `serde_core` und `serde_derive` 1.0.229 (vom Autor zurückgenommen); ohne bekannte Schwachstelle; in 27.0.0 auf 1.0.230 angehoben.

## Überwachung beim Hersteller

Die Prüfung gilt für den Stand der Datenbank am genannten Datum. Nach der Auslieferung
bekannt werdende Schwachstellen erfasst der Hersteller über die SBOM seines Produkts
([05](05-sbom.md)): die mit `runtime` markierten Pakete sind Bestandteil jedes Programms. Eine
erneute Prüfung ist mit `cargo audit` im Quellstand der verwendeten Version jederzeit möglich.
