# Sicherheit

## Was das Modul sicherstellt

| Thema | Maßnahme |
|---|---|
| TLS | mit `UseTLS` wird das Zertifikat samt Rechnername geprüft; ein unbekannter Aussteller oder falscher Name beendet die Verbindung (im Test geprüft) |
| Übergroße Pakete | werden an der Längenangabe erkannt, bevor Speicher belegt wird (`MaxPacketSize`) |
| Ungültige Daten | jedes Paket wird auf Länge, Kennung und erlaubte Werte geprüft; Verstöße beenden die Verbindung |
| Wartende Nachrichten | begrenzt durch `MaxQueued` |
| Falsches Passwort | keine weiteren Versuche, damit kein Konto gesperrt wird |
| Zufällige `ClientID` | aus dem kryptografischen Zufallsgenerator |

## Was das Programm beachten muss

1. **Ohne `UseTLS` geht alles offen über das Netz, auch das Passwort.** Außerhalb eines abgeschotteten
   Netzes immer TLS verwenden.
2. **`AcceptUntrustedCertificates` nur zum Testen.** Für eigene Zertifikate `CertificateFile` setzen.
3. **Passwörter nicht in den Quelltext.** Sie lassen sich aus dem Programm auslesen.
4. **Empfangene Nachrichten sind fremde Eingaben.** Wer auf das Thema senden darf, bestimmt den Inhalt.
   Werte prüfen, bevor sie schalten, in eine Datenbank (`?`-Parameter) oder auf eine Webseite kommen.
5. **Rechte am Broker einrichten:** je Gerät eigene Anmeldung und nur die Themen, die es braucht.
6. **Schaltbefehle nicht mit Retain senden**, wenn ein späteres Wiederholen gefährlich wäre: Jedes Gerät, das
   sich neu verbindet, bekommt den letzten Befehl noch einmal.
7. **QoS ist keine Ende-zu-Ende-Quittung.** `Published` heißt: Der Broker hat die Nachricht. Ob das Gerät sie
   bekommen und ausgeführt hat, muss das Gerät selbst zurückmelden.
