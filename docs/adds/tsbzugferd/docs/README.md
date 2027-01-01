# tsbZugferd – Dokumentation

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0), Stand 2026-12-24, geprüft mit tsbNeoBasic 27.1.0 und dem Validator Mustang 2.27.0.

## Was ist eine ZUGFeRD-Rechnung?

Eine PDF-Datei, die Menschen wie jede andere Rechnung lesen, mit einer angehängten XML-Datei, die Programme lesen.
Beide enthalten dieselben Angaben. ZUGFeRD (Deutschland) und Factur-X (Frankreich) sind dasselbe Format.

```text
Rechnungsdaten ──► TsbZugferdInvoice ──► factur-x.xml ─┐
                                                       ├─► TsbZugferdPdf.Embed ──► rechnung.pdf (ZUGFeRD)
Layout (LibreOffice, PDFDocument) ──► PDF/A-3 ─────────┘
```

| Begriff | Bedeutung |
|---|---|
| EN 16931 | europäische Norm: welche Angaben eine E-Rechnung enthält und wie sie zusammenpassen müssen |
| BT-1, BG-25 … | Nummern der Angaben in der Norm; sie stehen in der [Referenz](referenz.md) neben jeder Eigenschaft |
| BR-CO-15 … | Nummern der Regeln; so melden `Validate` und der Validator Fehler |
| CII | die XML-Sprache dafür (UN/CEFACT Cross Industry Invoice) |
| Profil | Umfang der Angaben. Dieses Modul erzeugt das Profil **EN 16931** (früher COMFORT) |
| PDF/A-3 | PDF für die Archivierung, das Anhänge enthalten darf |
| XRechnung | die reine XML-Rechnung für Behörden in Deutschland; **nicht** Teil dieses Moduls |

## Voraussetzungen

| Was | Voraussetzung |
|---|---|
| tsbNeoBasic | geprüft mit 27.1.0; ältere Versionen nicht geprüft |
| Projektart | Konsole, Desktop, Web |
| PDF-Vorlage | PDF/A-2 oder PDF/A-3 mit eingebetteten Schriften, siehe [einbinden.md](einbinden.md#die-pdf-vorlage) |

## Inhalt

| Datei | Inhalt |
|---|---|
| [einbinden.md](einbinden.md) | Einbinden, erste Rechnung, PDF-Vorlage |
| [referenz.md](referenz.md) | alle Klassen, Eigenschaften, Methoden |
| [beispiele.md](beispiele.md) | Rabatt, Storno, Ausland, Anzahlung, Auslesen, Stempel |
| [fehler.md](fehler.md) | Meldungen und was zu tun ist |
| [validator.md](validator.md) | **Rechnungen mit dem Validator prüfen** |
| [sicherheit.md](sicherheit.md) | fremde Dateien, Verantwortung |
| [architektur.md](architektur.md) | Aufbau |
| [grenzen.md](grenzen.md) | was fehlt, Grenzfälle |
| [test.md](test.md) | was wie geprüft ist |
