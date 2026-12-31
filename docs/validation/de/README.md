# Validierungsunterlagen tsbNeoBasic

Diese Sammlung unterstützt Hersteller, die tsbNeoBasic zur Entwicklung von Medizinprodukte-
Software einsetzen. Sie liefert die Angaben, die für die Validierung des Werkzeugs und die
Bewertung der mitgelieferten Laufzeitbibliothek als SOUP gebraucht werden: Beschreibung und
Konfiguration, Anomalien, Speichersicherheit, Cybersecurity, Stückliste (SBOM),
Schwachstellenprüfung und Verifikationsnachweise.

## Geltungsbereich

| | |
|---|---|
| Produkt | tsbNeoBasic (Compiler `tsbneobasic`, IDE `tsbneobasic-ide`, Laufzeitbibliothek `tsbnb_rt`, Framework-Klassen) |
| Version | die in der [Konfigurationsidentifikation](../generated/facts.md) genannte; welche Anomalie in welcher Version behoben ist, steht in [02](02-anomalien.md) |
| Genauer Stand | siehe [Konfigurationsidentifikation](../generated/facts.md) (Commit, Toolchain, Versionen der eingebetteten Bibliotheken) |
| Hersteller | tsbSoftware |

Die erzeugten Tabellen in [`../generated/`](../generated/facts.md) stammen direkt aus dem
Quellcode und den Werkzeugen (`tools/validation-facts.py`). Sie werden bei jeder Version neu
erzeugt und sind die maßgebliche Quelle für Zahlen und Versionen.

## Verantwortung

tsbSoftware stellt diese Angaben als Werkzeughersteller bereit. Die Validierung für den
eigenen Verwendungszweck, die Risikobewertung im Medizinprodukt und die Freigabe liegen beim
Hersteller des Medizinprodukts (ISO 13485 Abschnitt 4.1.6 und 7.5.6, IEC 62304 Abschnitt 7
und 8). Die Dokumente nennen Einschränkungen und Restrisiken ausdrücklich, damit diese
Bewertung möglich ist; sie ersetzen sie nicht.

## Dokumente

| Nr. | Dokument | Inhalt | Normbezug |
|---|---|---|---|
| 01 | [Werkzeugbeschreibung](01-werkzeugbeschreibung.md) | Bestandteile, Werkzeug und SOUP, Plattformen, Einsatzgrenzen, Konfigurationsidentifikation | ISO 13485 4.1.6, 7.5.6; IEC 62304 5.3.3, 5.3.4, 8.1.2; FDA OTS |
| 02 | [Anomalien](02-anomalien.md) | behobene und offene Fehler, bewusste Abweichungen, nicht umgesetzte Funktionen, Teststatus der Plattformen | IEC 62304 7.1.2, 7.1.3, 9.8; FDA OTS |
| 03 | [Speichersicherheit](03-speichersicherheit.md) | Speichermodell, Laufzeitprüfungen, `unsafe`-Code, Roh-Speicher-Schnittstellen, Nebenläufigkeit, Restrisiken, Codierregeln | IEC 62304 5.5; IEC 81001-5-1 5.4/5.5 |
| 04 | [Cybersecurity](04-cybersecurity.md) | Einsatzumgebungen, Angriffsfläche, Bedrohungsmodell, Kryptografie, Lieferkette, sichere Konfiguration, Schwachstellenmanagement | IEC 81001-5-1; FDA Premarket Cybersecurity |
| 05 | [Stückliste (SBOM)](05-sbom.md) | alle Komponenten mit Version und Lizenz, maschinenlesbar als CycloneDX | FDA SBOM; IEC 81001-5-1 |
| 06 | [Schwachstellenprüfung](06-schwachstellenpruefung.md) | Abgleich aller Abhängigkeiten mit der RustSec-Datenbank und Bewertung | IEC 81001-5-1 7.3; FDA |
| 07 | [Verifikationsnachweise](07-verifikationsnachweise.md) | Testsuiten, Ergebnisse, Nachverfolgbarkeit Befund → Test, Lücken | IEC 62304 5.6, 5.7 |
| 08 | [Validierung beim Anwender](08-anwendervalidierung.md) | empfohlene Schritte für IQ, OQ, PQ und für Versionswechsel | ISO 13485 4.1.6 |
| 09 | [CRA-Risikomanagement](09-cra-risikomanagement.md) | Risikobewertung der Cybersicherheit je Produkt (IDE, Compiler, Runtime/Programme), Anforderungen des Anhangs I, Schwachstellenbehandlung, Meldepflichten, wiederkehrende Prüfung | Verordnung (EU) 2024/2847 (CRA) Art. 13, 14, Anhang I, VII |

## Nachweise neu erzeugen

```sh
python3 -I tools/validation-facts.py --tests     # Fakten, SBOM, Schwachstellenprüfung, CRA-Prüfung, Tests
tools/package.sh                                  # Pakete und out/dist/SHA256SUMS
python3 -I tools/validation-facts.py             # danach: Prüfsummen der Pakete übernehmen
```

Die Schwachstellenprüfung braucht `cargo-audit` (`cargo install cargo-audit --locked`) und lädt
die öffentliche RustSec-Datenbank aus dem Internet; aus dem Projekt wird nichts übertragen.
