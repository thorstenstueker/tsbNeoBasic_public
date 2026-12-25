# Grenzen

## Nicht enthalten

| Was | Stattdessen |
|---|---|
| PDF gestalten oder in PDF/A umwandeln | LibreOffice oder `PDFDocument` |
| XRechnung | – |
| Zu- und Abschläge auf die ganze Rechnung, Fracht | als eigene Position |
| Lastschrift, Karte, mehrere Konten | nur Überweisung (Code 58) |
| abweichender Rechnungs- oder Lieferempfänger | – |
| Kategorien `O`, `L`, `M` | werden abgelehnt |
| XML in Felder zerlegen | `ExtractXML` liefert den Text |
| fremde E-Rechnungen mit komprimiertem Anhang oder Objektströmen | werden mit Ausnahme abgelehnt |

## Verhalten in Grenzfällen

| Fall | Verhalten |
|---|---|
| Mengen und Preise mit mehr als vier Nachkommastellen | `Currency` rundet auf vier, bevor gerechnet wird |
| Betrag vor dem Runden über 90 Milliarden | `TsbZugferdException` „Betrag zu groß.“ |
| Leerzeichen vor und nach Texten | entfallen in der XML |
| Position ohne Rabatt | kein Rabatt-Block in der XML |
| `Validate` unbekannte Einheit | keine Meldung, nur der Validator meldet sie |
| Größe | Datei liegt ganz im Speicher; 625 Seiten (5,9 MB) einbetten und auslesen: etwa 1 Sekunde |
