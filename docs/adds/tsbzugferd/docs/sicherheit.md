# Sicherheit und Verantwortung

- **Fremde PDF-Dateien** sind nicht vertrauenswürdig. Beschädigte Dateien werden mit `TsbZugferdException` abgelehnt
  oder gelesen, soweit sie lesbar sind; geprüft mit zufällig veränderten Dateien ([test.md](test.md)). Eine gezielte
  Sicherheitsprüfung gab es nicht. Auf Servern die Größe begrenzen, bevor eine Datei gelesen wird, und jede
  `RuntimeException` abfangen.
- **Die XML aus `ExtractXML`** ist Text eines Fremden. IBAN und Beträge vor einer Zahlung mit bekannten Daten
  vergleichen: eine gefälschte Rechnung kann formal gültig sein.
- **Texte in der Rechnung** werden für XML maskiert (`&`, `<`, `>`, `"`), Steuerzeichen entfernt. Kundennamen können
  den Aufbau nicht verändern. `EmbedXML` nimmt fertige XML ungeprüft.
- **Keine Signatur, keine Verschlüsselung.** Das Modul schützt die Datei nicht vor Änderung.
- **Personenbezogene Daten:** Rechnungen enthalten sie. Ablage und Aufbewahrung liegen beim Programm.
- **Steuerrecht:** Das Modul schreibt, was man ihm gibt. Ob Angaben und Steuerkategorie stimmen, entscheidet, wer die
  Rechnung stellt.
