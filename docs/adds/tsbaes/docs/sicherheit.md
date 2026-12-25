# Sicherheit

## Richtig einsetzen

- **Schlüssel** aus `Crypto.GenerateRandomBytes(32)` oder aus einem Passwort mit
  `Crypto.PBKDF2(salt, passwort, runden, 32, Crypto.HashAlgorithms.SHA256)` (zufälliges Salz,
  mindestens 16 Bytes; Runden nach heutigem Stand ≥ 600 000 bei SHA-256). Ein Passwort nie direkt
  als Schlüssel nehmen.
- **CBC:** für jede Nachricht einen neuen, zufälligen IV (`Crypto.GenerateRandomBytes(16)`); der
  IV ist nicht geheim und wird vor den Geheimtext gestellt.
- **CTR:** ein Paar aus Schlüssel und Zählerblock **nie zweimal** verwenden – sonst lassen sich
  beide Klartexte gegeneinander aufrechnen. Für jede Nachricht einen neuen Schlüssel (z. B. aus
  PBKDF2 mit neuem Salz, wie WinZip-AES) oder einen zufälligen Anfangszähler.
- **Echtheit:** AES allein schützt nicht vor Veränderung. Verschlüsseln, dann
  `Crypto.HMAC(macKey, iv + geheimtext, Crypto.HashAlgorithms.SHA256)` anhängen; beim Lesen erst
  den MAC prüfen, dann entschlüsseln. Für den MAC einen eigenen Schlüssel nehmen. Ohne MAC kann
  die Meldung „invalid padding“ bei CBC einem Angreifer den Klartext verraten
  (Padding-Oracle).
- **ECB** nur für einzelne Blöcke.

## Grenzen

1. **Zeit-Seitenkanal (Cache).** `TsbAes` arbeitet mit Tabellen (T-Tabellen, 4 × 256 Einträge je
   Richtung). Welche Einträge gelesen werden, hängt von Schlüssel und Daten ab; ein Angreifer, der
   **auf demselben Rechner** Code ausführt und die Zugriffszeiten des Prozessor-Caches misst, kann
   damit Teile des Schlüssels erschließen (bekannte Angriffe gegen Tabellen-AES, z. B. Bernstein
   2005, Osvik/Shamir/Tromer 2006). Über ein Netz ist das praktisch nicht messbar. Wer gefährdet
   ist: Server, auf denen fremder Code läuft (geteilte Rechner, VMs auf demselben Kern), bei vielen
   Verschlüsselungen mit demselben Schlüssel. Für Dateien und Archive auf dem eigenen Rechner
   gering. Eine tabellenfreie Variante (bitsliced) wäre deutlich langsamer; siehe ROADMAP.
2. **Schlüssel im Speicher.** Rundenschlüssel und Strings bleiben im Speicher, bis der Speicher
   wiederverwendet wird; tsbNeoBasic-Strings lassen sich nicht überschreiben.
3. **Keine Authentisierung eingebaut** (kein GCM). Siehe oben, MAC selbst bilden.

## Geprüft

Gegen die Beispiele aus FIPS-197 und SP 800-38A und 126 Sollwerte aus OpenSSL (über Python
`cryptography`), siehe [test.md](test.md).
