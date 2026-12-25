# Rechnungen mit dem Validator prüfen

`Validate` prüft nur einen Teil der Regeln. Ob eine Rechnung wirklich gültig ist, sagt ein Validator. Geprüft wurde
mit **Mustang** 2.27.0, einem freien Programm (Apache-Lizenz). Es enthält:

| Teil | prüft |
|---|---|
| XSD und Schematron von Factur-X/ZUGFeRD | Aufbau der XML, erlaubte Werte |
| Schematron der EN 16931 | die Geschäftsregeln der Norm (BR-…) |
| veraPDF | ob die Datei gültiges PDF/A-3 ist |

Die Regeln sind die veröffentlichten Regeln der Norm; das Programm selbst ist keine Behörde und vergibt kein
Zertifikat. Der KoSIT-Validator der deutschen Verwaltung prüft XRechnungen, die dieses Modul nicht erzeugt.

## Einrichten

Java installieren, dann `Mustang-CLI-2.27.0.jar` (59 MB) laden von
<https://github.com/ZUGFeRD/mustangproject/releases>. Prüfsumme (SHA-256):

```text
731ec37f62048202ca28b0d05c4e66ec96363acd547ae0c39fec1d979a83bb70
```

Das Programm gehört nicht zum Paket und wird nur zum Prüfen gebraucht, nicht im fertigen Programm.

## Benutzen

```sh
java -jar Mustang-CLI-2.27.0.jar --action validate --source rechnung.pdf
```

Geht mit PDF und mit reiner XML. Am Ende des Berichts steht `<summary status="valid"/>` oder `"invalid"`; der
Exit-Code ist 0 bei gültig. Jeder Fehler nennt seine Regel, z. B. `[BR-CO-15]`.

Hinweise (`notice`) mit `BR-DE-…` betreffen nur XRechnung und machen die Rechnung nicht ungültig.

**Der Validator prüft nicht alles:** nicht, ob PDF und XML dasselbe sagen, ob die Preise stimmen oder ob die
Steuerkategorie die richtige ist.
Einen Cent Unterschied zwischen Menge × Preis und dem Betrag einer Position meldete er im Test nicht.
