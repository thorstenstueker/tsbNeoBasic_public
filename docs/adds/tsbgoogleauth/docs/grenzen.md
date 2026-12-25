# Grenzen

Was das Modul nicht kann oder nicht abnimmt. Die Bewertung steht in `ROADMAP.md`.

| Grenze | Folge | Abhilfe |
|---|---|---|
| QR-Code: ein Modus je Text | Ziffern, Alphanumerik oder Byte (seit 2026-12-14, Datei aus tsbQrCode); kein Kanji, kein ECI, keine gemischten Segmente, kein Micro-QR. Für den `otpauth`-Link ist Byte richtig | – |
| QR-Code mit einer App abgenommen | Geprüft mit einem eigenen, unabhängigen Decoder, den Tabellen der Norm und dem Scan mit Google Authenticator; andere Apps noch nicht | Abnahme mit weiteren Apps (Punkt 1) |
| Keine Speicherung, keine Sperre der Zeile | Ohne Sperre im Programm kann ein Code bei zwei gleichzeitigen Anfragen zweimal gelten | `SELECT … FOR UPDATE` (Punkt 2) |
| Tresor ohne AES | eigene, nicht genormte Zusammensetzung aus HMAC-SHA256; keine fremden Testvektoren | siehe [sicherheit.md](sicherheit.md#tresor) (Punkt 3) |
| Kein Schlüsselwechsel im Tresor | Ein neuer Master-Schlüssel braucht ein Programm, das alle Siegel mit dem alten öffnet und mit dem neuen versiegelt | eigene Wartungsfunktion (Punkt 4) |
| Geheimnisse bleiben im Speicher | Texte lassen sich nicht überschreiben | Core-Dumps abschalten (Punkt 5) |
| Nur TOTP | kein HOTP mit Zähler (Ereignis-Codes), kein Steam-Format, kein Push, kein WebAuthn/Passkey | – |
| Einstellungen fest auf 6/8 Ziffern, 30/60 s | Apps mit anderen Werten gehen nicht | gewollt |
| Sperre pro Benutzer | Ein Angreifer mit dem Passwort kann einen Benutzer blockieren (Verfügbarkeit) | Wiederherstellungscodes, Administrator, Benachrichtigung |
| Uhr | Nur eine Uhr vor 2020 wird erkannt; eine um Minuten falsche Uhr führt zu `ResultWrongCode` | NTP |
| Codes per SMS oder E-Mail | nicht Teil des Moduls | – |
