# Fehlerbehandlung

## Zwei Arten von Fehlern

**Falsche Aufrufe** werfen sofort `InvalidArgumentException`: leerer `Host`, Port oder `KeepAlive` außerhalb
des Bereichs, Platzhalter beim Senden, ungültiger Filter, QoS außerhalb 0–2, `CleanSession = False` ohne
`ClientID`, Passwort ohne Benutzername, Texte über 65535 Bytes.

**Alles, was im Netz passiert**, meldet das Ereignis `Error`:

| Code | Konstante | Bedeutung | neuer Versuch |
|---:|---|---|---|
| 1 | `kErrProtocolVersion` | der Broker kennt MQTT 3.1.1 nicht | nein |
| 2 | `kErrClientID` | `ClientID` abgelehnt | nein |
| 3 | `kErrUnavailable` | Dienst gerade nicht verfügbar | ja |
| 4 | `kErrBadLogin` | Benutzername oder Passwort falsch | nein |
| 5 | `kErrNotAuthorized` | nicht berechtigt (Mosquitto meldet so auch ein falsches Passwort) | nein |
| 100 | `kErrNetwork` | Verbindung nicht möglich oder abgerissen, auch: Zertifikat nicht anerkannt | ja |
| 101 | `kErrTimeout` | keine Antwort (`ConnectTimeout`, oder auf einen PING) | ja |
| 102 | `kErrProtocol` | ungültige Daten, oder am anderen Ende ist kein MQTT-Broker | ja |
| 103 | `kErrTooLarge` | Paket größer als `MaxPacketSize` | ja |
| 104 | `kErrSubscribe` | Abonnement abgelehnt; die Verbindung bleibt, der Filter ist entfernt | – |
| 105 | `kErrQueueFull` | Warteschlange voll, `Publish` gab -1 zurück; die Verbindung bleibt | – |

„ja“ gilt bei `AutoReconnect = True`. Andere Ablehnungen (Code über 5) werden unverändert gemeldet, ohne
neuen Versuch. Die Meldungen sind englisch und für das Protokoll gedacht.

## Was bei einem Abbruch passiert

1. `Error`, danach `Disconnected` (nur, wenn die Verbindung schon stand).
2. Warten: 1, 2, 4, 8 … höchstens 60 Sekunden, dazu ein kleiner Zufallsanteil. Erst eine Verbindung von
   mehr als 30 Sekunden setzt die Wartezeit zurück.
3. Neu verbinden, `Connected`, offene Abonnements senden, wartende Nachrichten in ihrer Reihenfolge senden.

Nachrichten mit QoS 0 gehen in der Zwischenzeit verloren (`Publish` gibt -1 zurück).

## Fehlersuche

| Beobachtung | Ursache |
|---|---|
| gar keine Ereignisse | Konsole: kein `App.DoEvents`. Sonst: Der Client steht in einer lokalen Variable und ist schon freigegeben |
| Verbindung wechselt ständig zwischen verbunden und getrennt | **zwei Programme mit derselben `ClientID`**: Der Broker trennt jeweils das ältere |
| dasselbe, sobald eine große Nachricht wartet | der Broker nimmt sie nicht an (Mosquitto 2.1: ab Werk 2 000 000 Bytes je Paket). `Disconnect`, `ClearPending`, kleiner senden oder den Broker anders einstellen |
| verbunden, aber keine Nachrichten | Groß-/Kleinschreibung oder ein `/` am Anfang des Themas; Rechte (ACL) des Brokers: er verwirft oft ohne Meldung |
| Code 100 bei TLS | Zertifikat: eigener Aussteller ohne `CertificateFile`, abgelaufen, oder `Host` steht nicht im Zertifikat |
| Code 101 oder 102 beim Verbinden | TLS-Port ohne `UseTLS`, Klartext-Port mit `UseTLS`, oder ein Webserver auf dem Port |
