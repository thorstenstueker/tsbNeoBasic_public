# Architektur

Fünf Klassen, jede in einer Datei, ohne gemeinsame Hilfsdatei: Wer nur QR-Codes braucht, nimmt
nur `TsbQRCode.tsbnb`. Die Klassen nutzen nur die Sprache und `Picture`/`Graphics` von
tsbNeoBasic; keine Kryptografie, kein Netz, keine Dateien (Speichern macht das Programm).

```
TsbQRCode        TsbDataMatrix        TsbBarcode
                       ▲                  ▲
                       └──── TsbGS1 ──────┘
                               ▲
                          TsbUdiLabel
```

| Datei | Zeilen | davon Code |
|---|---:|---:|
| `TsbQRCode.tsbnb` | 698 | 579 |
| `TsbDataMatrix.tsbnb` | 503 | 421 |
| `TsbBarcode.tsbnb` | 568 | 481 |
| `TsbGS1.tsbnb` | 277 | 214 |
| `TsbUdiLabel.tsbnb` | 353 | 288 |
| **zusammen** | **2399** | **1983** |

## QR-Code (ISO/IEC 18004)

1. **Modus und Version:** Ziffern, alphanumerisch oder Byte für den ganzen Text; die kleinste
   Version 1–40, deren Datencodewörter (Tabelle 9) Modus, Zählfeld (Tabelle 3: 10/12/14,
   9/11/13, 8/16/16 Bit je Versionsbereich) und Daten fassen.
2. **Bitstrom:** Modus, Anzahl, Daten (Ziffern in Dreiergruppen zu 10 Bit, Zeichenpaare zu
   11 Bit, Bytes zu 8 Bit), Ende-Kennung bis 4 Nullbits, auf Bytegrenze, Füllbytes `EC 11`.
3. **Fehlerkorrektur:** Aufteilen in Blöcke (Tabelle 9), Reed-Solomon über GF(256) mit dem
   Polynom 0x11D, Nullstellen α⁰…αⁿ⁻¹, Daten und Korrektur verschränkt.
4. **Bild:** Suchmuster, Trennlinien, Taktlinien, Ausrichtungsmuster (Positionen aus der Formel
   von Anhang E), dunkles Modul, Versionsinformation (Golay-Code 0x1F25, ab Version 7),
   Datenbits im Zickzack von rechts unten.
5. **Maske:** alle 8 Masken mit den Strafpunkten von 7.8.3 (Reihen, 2×2-Blöcke,
   Suchmuster-ähnliche Folgen, Hell-Dunkel-Verteilung), die beste gewinnt; Formatinformation
   (BCH-Code 0x537, XOR 0x5412) an beiden Stellen.

## Data Matrix ECC 200 (ISO/IEC 16022)

1. **Kodierung ASCII** (5.2.3): Ziffernpaar → 130 + Wert, Zeichen < 128 → Wert + 1, Byte ≥ 128
   → Upper Shift 235 und Wert − 127; GS1: FNC1 232 am Anfang und für jedes GS.
2. **Größe:** die kleinste der gewählten Form (Tabelle 7), deren Datencodewörter reichen.
3. **Auffüllen:** erstes Füllcodewort 129, dann der 253-Zustands-Algorithmus
   (129 + ((149 · Position) mod 253) + 1, über 254 minus 254).
4. **Fehlerkorrektur:** Reed-Solomon über GF(256) mit dem Polynom 0x12D, Nullstellen
   α¹…αⁿ; große Symbole mit 2–10 verschränkten Blöcken (Block j: Codewörter j, j + Blöcke, …).
5. **Platzierung** (Anhang F): die Codewörter als „Utah“-Form diagonal durch die Abbildungsmatrix,
   vier Sonderfälle an den Ecken, unbenutzte Ecke rechts unten mit festem Muster.
6. **Bild:** Abbildungsmatrix auf die Datenbereiche verteilt (1, 4, 16 oder 36 Bereiche; bei
   Rechtecken 1 oder 2), jeder mit durchgezogener L-Kante links/unten und Taktspur oben/rechts.

## Strichcodes

- **Code 128 (ISO/IEC 15417):** Die Codesätze A (Steuerzeichen, Großbuchstaben), B (druckbares
  ASCII) und C (Ziffernpaare) werden durch dynamische Programmierung so gewählt, dass die wenigsten
  Zeichen entstehen (Wechsel CODE A/B/C kostet ein Zeichen, SHIFT für ein einzelnes Zeichen aus
  A/B). Prüfzeichen: (Start + Σ Position · Wert) mod 103. Muster der 107 Zeichen aus Tabelle 1
  der Norm (Breiten Strich/Lücke).
- **GS1-128:** Code 128 mit FNC1 (Wert 102) direkt nach dem Start und als Trennzeichen.
- **EAN-13/EAN-8/UPC-A (ISO/IEC 15420):** Randzeichen 101, Mitte 01010; linke Hälfte in den
  Zeichensätzen A/B (Parität bestimmt die erste Ziffer, Tabelle 3), rechte in C. UPC-A = EAN-13
  mit führender 0.
- **Code 39 (ISO/IEC 16388):** 9 Elemente je Zeichen, 3 breit (Verhältnis 3 : 1), Start/Stopp `*`,
  eine schmale Lücke zwischen den Zeichen.
- **ITF (ISO/IEC 16390):** Ziffernpaare, die erste in den Strichen, die zweite in den Lücken;
  Start 1010, Stopp breit-schmal-schmal; ITF-14 mit Trägerbalken.

## GS1 und UDI-Etikett

`TsbGS1` hält eine Liste von (AI, Wert), geprüft beim Hinzufügen nach einer eingebauten
AI-Tabelle. Die Trennregel richtet sich nach der Tabelle der vordefinierten Längen
(Abb. 7.8.5-2 der GS1 General Specifications), nicht nach der Länge des Werts.

`TsbUdiLabel` legt das Etikett einmal als Liste von Zeichenbefehlen in mm an (Modulreihen,
Striche, Linien, Rahmen, Polygone, Text) und gibt diese Liste als SVG oder als Bild aus. Module
und Striche liegen auf einem Raster: Im Bild wird die Modulgröße auf ganze Pixel gerundet und
jedes Modul an Ursprung + Index × Modulpixel gesetzt; so sind alle Module gleich breit. Polygone
füllt das Bild zeilenweise selbst (keine Abhängigkeit von der Punktzählung von `FillPolygon`).
