# 08 Validierung beim Anwender

Empfohlene Schritte für die Validierung von tsbNeoBasic als Software-Werkzeug (ISO 13485 4.1.6)
und für den Einsatz der Runtime als SOUP. Der Umfang richtet sich nach dem Risiko, das vom
Werkzeug für das Produkt ausgeht; die Schritte sind ein Vorschlag, den der Hersteller an sein
Qualitätsmanagementsystem anpasst.

## 1 Festlegung des Verwendungszwecks

Dokumentieren Sie:

- welche Teile genutzt werden (Compiler, IDE, Zielplattformen, Codegenerator; z. B. ARM 32 Bit
  über das C-Backend);
- welche Framework-Funktionen das Produkt nutzt, insbesondere sicherheitsrelevante (Webserver,
  Netzwerk, Datenbank, Krypto, `Shell`, `Declare`, `Ptr`);
- die Einsatzumgebung des Produkts ([04, Abschnitt 1](04-cybersecurity.md#1-einsatzumgebungen)).

## 2 Bewertung

1. Die [Anomalien](02-anomalien.md) mit den genutzten Funktionen abgleichen; für jede
   zutreffende Anomalie Auswirkung und Maßnahme im Risikomanagement des Produkts festhalten
   (besonders C-01 bis C-03, C-32, C-28 bis C-30 und C-35 in vernetzten Produkten).
2. Die [Codierregeln](03-speichersicherheit.md#12-empfohlene-codierregeln-für-medizinprodukte-software)
   und die [Empfehlungen zur Inbetriebnahme](04-cybersecurity.md#8-empfehlungen-zur-sicheren-inbetriebnahme)
   in die eigenen Entwicklungs- und Installationsvorgaben übernehmen.
3. Die `runtime`-Pakete der [SBOM](05-sbom.md) in die SBOM des Produkts übernehmen.

## 3 Installationsqualifizierung (IQ)

| Schritt | Erwartung |
|---|---|
| Paket gegen `SHA256SUMS` prüfen (`sha256sum -c SHA256SUMS`) | „OK“ für das verwendete Paket |
| Prüfsumme mit der in [generated/packages.md](../generated/packages.md) der freigegebenen Version vergleichen | identisch |
| `tsbneobasic --version` | erwartete Version |
| Build-Rechner ohne die Variablen `TSBNB_CC`, `TSBNB_LINKER`, `TSBNB_RT_DIR` | nicht gesetzt |
| Paket und Prüfsummen archivieren | im Konfigurationsmanagement abgelegt |

## 4 Funktionsqualifizierung (OQ)

1. **Testsuite des Herstellers von tsbNeoBasic:** im Quellstand der Version
   `cargo test --release --workspace` ausführen (oder `python3 -I tools/validation-facts.py --tests`)
   und das Ergebnis mit [generated/tests.md](../generated/tests.md) vergleichen.
2. **Eigene Referenzprogramme:** kleine Programme, die die vom Produkt genutzten Funktionen mit
   festen Eingaben ausführen (Berechnungen, Datenbank, Netzwerk), mit dem Paket für die
   Zielplattform bauen und ihre Ausgaben gegen festgelegte Sollwerte prüfen. Grenzfälle
   einschließen: Division durch 0, Überlauf, leere und sehr große Eingaben. Sie lassen sich als
   Unit-Tests im Projekt selbst schreiben (`@Test`-Methoden mit `Assert`, ausgeführt mit
   `tsbneobasic test` oder *Tests ausführen* in der IDE, siehe
   [cli.md](../../cli.md#test-run-the-projects-tests)); Exit-Code und ok/FAIL-Zeilen sind der
   Nachweis.
3. **Rückverfolgbarkeit:** `tsbneobasic trace <Projekt> --run-tests --requirements <Datei> --risks <Datei> --strict`
   schreibt die Matrix Anforderung → Code → Test → Risiko aus den Attributen `@Requirement` und
   `@Risk` im Code des Produkts, mit dem Ergebnis jedes Tests; mit `--strict` endet es mit
   Exit-Code 1, wenn es Befunde gibt (Anforderung ohne Code oder Test, fehlgeschlagener Test,
   Risiko ohne getestete Maßnahme) ([cli.md](../../cli.md#trace-traceability-matrix)). Das ist
   ein Nachweis der V&V des Produkts, nicht des Werkzeugs.
4. **Plattform:** die Referenzprogramme auf der Zielhardware ausführen (z. B. Raspberry Pi),
   besonders für Plattformen, die in [02, Abschnitt E](02-anomalien.md#e-teststatus-der-plattformen)
   nicht als vollständig getestet geführt sind.

## 5 Leistungsqualifizierung (PQ)

Die Verifikation und Validierung des Medizinprodukts selbst (Systemtests auf der
Zielhardware, Langzeitbetrieb, Lastverhalten, Verhalten bei Netzwerkausfall,
Wiederanlauf nach Abbruch) bestätigt das Werkzeug im tatsächlichen Gebrauch. Empfohlen sind
insbesondere:

- Langzeitlauf mit Beobachtung des Speichers (`Runtime.ObjectCount`, `Runtime.MemoryUsed`);
- Abbruch der Verbindung zwischen Client und Gerät während eines Ablaufs;
- Prozessüberwachung: Neustart oder sicherer Zustand nach unerwartetem Programmende.

## 6 Versionswechsel

Bei jeder neuen Version von tsbNeoBasic:

1. Änderungen bewerten: neue und geschlossene Einträge der [Anomalien](02-anomalien.md),
   Änderungen der SBOM und der Schwachstellenprüfung.
2. IQ und OQ wiederholen (Abschnitte 3 und 4).
3. Das Produkt mit der neuen Version neu bauen und die Regressionstests des Produkts ausführen.
4. Erst danach die neue Version für Produktbuilds freigeben.

Ein Produkt bleibt an die Version gebunden, mit der es freigegeben wurde; für Wartungsbuilds
wird das archivierte Paket derselben Version verwendet.
