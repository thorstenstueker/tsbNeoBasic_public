# Sicherheit

Ein Code-Generator verarbeitet keine Anmeldedaten. Trotzdem gibt es Punkte, auf die ein Programm
achten muss.

## Was das Modul selbst sicherstellt

| Thema | Maßnahme |
|---|---|
| Kein fremder Dienst | Alle Symbole entstehen im Programm. Daten gehen nie an einen Online-Generator (der sähe z. B. WLAN-Schlüssel, TOTP-Geheimnisse, Seriennummern) |
| Keine fremde Bibliothek | reiner tsbNeoBasic-Quelltext; keine SOUP im Programm, lesbar und prüfbar |
| Begrenzte Größen | alle Eingaben sind begrenzt (QR: Version 40; Data Matrix: 1558 Codewörter; Code 128: 80 Zeichen; Bildgrößen: Modul ≤ 64 Pixel, Strichhöhe ≤ 2000 Pixel, Etikett ≤ 1200 dpi). Riesige Bilder, die den Speicher füllen, entstehen nicht |
| Kein stilles Abändern | ungültige Daten (falsche Prüfziffer, unbekannte GS1-AI, Datum 31.02., Zeichen außerhalb des Zeichensatzes) werfen eine Ausnahme. Das Modul „korrigiert“ nichts und rät keine Längen: Auf einem Medizinprodukt darf kein Code mit anderen Daten stehen als verlangt |
| SVG-Einschleusung | Text im SVG (Titel, Klarschrift) wird mit `&amp; &lt; &gt; &quot;` maskiert. Ein Titel wie `<script>…` erscheint als Text, nicht als Element. Die Codes selbst sind nur Pfade |
| Determinismus | gleiche Eingabe → gleiches Symbol (keine Zufallswerte); Bit für Bit gleich mit libdmtx geprüft |

## Pflichten des Programms

1. **Geheimnisse im Code:** Ein QR-Code mit `otpauth://…` (tsbGoogleAuth) oder WLAN-Schlüssel
   zeigt das Geheimnis. Bild nicht speichern, nicht zwischenspeichern, nicht protokollieren;
   nur so lange anzeigen wie nötig.
2. **Inhalt gescannter Codes ist fremde Eingabe:** Das Modul liest keine Codes. Wer Codes mit
   einem Scanner einliest, prüft den Inhalt wie jede Eingabe (Länge, Zeichen; GS1-Daten mit
   `TsbGS1.Parse`).
3. **Adressen in QR-Codes:** Nur eigene Adressen kodieren. Ein QR-Code mit fremder, vom Benutzer
   eingegebener Adresse kann Menschen auf eine betrügerische Seite führen („Quishing“).
4. **UDI:** Die GTIN muss von der eigenen GS1-Organisation (oder einer anderen Zuteilungsstelle)
   stammen und in der Datenbank (EUDAMED, GUDID) gemeldet sein. Das Modul prüft nur die Form.
   Die Etikettengestaltung (Lage, Größe, Druckqualität nach ISO/IEC 15415/15416) bewertet der
   Hersteller; ein Prüfgerät (Verifier) misst die Druckqualität.
5. **Druck:** Etiketten ohne Skalierung drucken. Skalierte Bilder haben ungleich breite Module
   und werden schlecht gelesen (siehe [referenz.md](referenz.md#tsbudilabel-zubehör)).

## Lesbarkeit ist Teil der Sicherheit

Ein unlesbarer UDI-Code ist ein Fehler am Produkt. Deshalb prüft der Test jedes Symbol mit
unabhängigen Lesern (ZXing, libdmtx, eigener QR-Decoder) und nicht mit dem eigenen Code (siehe
[test.md](test.md)). Ein Fehler, den nur ein unabhängiger Leser findet, ist in der Entwicklung
schon aufgetreten (EAN-13 mit führender 6, siehe [grenzen.md](grenzen.md#verlauf)).
