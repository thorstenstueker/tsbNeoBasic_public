# Aufbau

| Klasse | Aufgabe |
|---|---|
| `TsbZugferdInvoice` | Daten, Summen, Regeln, XML als Text |
| `TsbZugferdPdf` | Anhang, Metadaten, Verzeichnisse im PDF |
| `TsbPdfFile` | findet Objekte im PDF, liest und ändert Wörterbücher |
| `TsbPdfMerger` | nummeriert die Objekte mehrerer Dateien um und schreibt einen gemeinsamen Seitenbaum |

## Einbetten

Die Vorlage bleibt Byte für Byte erhalten; alles Neue wird angehängt (inkrementelle Aktualisierung):

1. Katalog der Vorlage mit den Einträgen `Names/EmbeddedFiles` und `AF`
2. XMP-Metadaten: PDF/A-Teil 3, Angaben und Erweiterungsschema von Factur-X
3. die XML als `EmbeddedFile`, unkomprimiert
4. `Filespec` mit `AFRelationship` = `Alternative` (bei `MINIMUM` und `BASIC WL`: `Data`)
5. Querverweistabelle und Trailer, die auf die alten verweisen (`Prev`)

Enthalten die Metadaten der Vorlage schon ein Erweiterungsschema, kommt das von Factur-X in dieselbe Liste.

## Rechnen

| Wert | Rechnung |
|---|---|
| `GrossAmount` | Menge × Preis, gerundet |
| `DiscountAmount` | `GrossAmount` × Rabatt, gerundet |
| `LineTotal` | `GrossAmount` − `DiscountAmount` |
| Steuer je Gruppe | Summe der `LineTotal` × Satz, gerundet (nicht je Position) |

## Runden

Kaufmännisch auf den Cent: 1,554 wird 1,55 und 1,555 wird 1,56; negative Beträge spiegelbildlich. Gerundet wird
**genau einmal**, vom exakten Ergebnis. `RoundedProduct` rechnet dazu in ganzen Zahlen: beide Werte sind Vielfache von
1/10000, ihr Produkt passt ohne Rest in ein `Int64`.

`Round2(Menge * Preis)` wäre falsch: `Currency` hat vier Nachkommastellen und rundet schon das Produkt, das wäre
zweimal gerundet (0,99495 → 0,9950 → 1,00 statt 0,99). Wer im eigenen Programm Beträge rechnet, nimmt deshalb auch
`TsbZugferdInvoice.RoundedProduct`.
