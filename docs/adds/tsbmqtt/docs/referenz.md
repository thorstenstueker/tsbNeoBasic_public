# Referenz

## TsbMqttClient

### Einstellungen

Sie gelten ab dem nächsten `Connect`, wenn nichts anderes dabeisteht.

| Eigenschaft | Vorgabe | Bedeutung |
|---|---|---|
| `Host As String` | – | Name oder Adresse des Brokers |
| `Port As Integer` | 0 | 0 = 1883, mit `UseTLS` 8883 |
| `UseTLS As Boolean` | False | verschlüsselt verbinden |
| `CertificateFile As FolderItem` | Nil | PEM-Datei mit eigenen Stammzertifikaten statt denen des Systems |
| `AcceptUntrustedCertificates As Boolean` | False | True: Zertifikat nicht prüfen, **nur zum Testen** |
| `ClientID As String` | `""` | Name dieses Clients beim Broker, **muss eindeutig sein**. Leer: `Connect` erzeugt einen zufälligen und trägt ihn hier ein |
| `UserName`, `Password As String` | `""` | Anmeldung; ein Passwort ohne Benutzername ist nicht erlaubt |
| `CleanSession As Boolean` | True | False: Der Broker behält Abonnements und Nachrichten (QoS 1, 2) während der Trennung. Braucht eine feste `ClientID` |
| `KeepAlive As Integer` | 60 | Sekunden ohne Verkehr, bis ein PING die Verbindung prüft (0–65535, 0 = nie) |
| `ConnectTimeout As Integer` | 15 | Sekunden für Verbinden, TLS und Anmeldung zusammen |
| `AutoReconnect As Boolean` | True | nach einem Abbruch neu verbinden (wirkt sofort) |
| `ReconnectMin`, `ReconnectMax As Integer` | 1, 60 | Sekunden bis zum ersten Versuch; je Versuch verdoppelt bis `ReconnectMax`, dazu bis ein Viertel zufällig (wirkt sofort) |
| `MaxPacketSize As Integer` | 16777216 | größere Pakete des Brokers beenden die Verbindung (Bytes, wirkt sofort) |
| `MaxQueued As Integer` | 1000 | so viele Nachrichten mit QoS 1 und 2 dürfen auf ihre Bestätigung warten (wirkt sofort) |
| `MaxInflight As Integer` | 20 | so viele davon sind höchstens gleichzeitig unterwegs (wirkt sofort) |

### Verbindung

| Aufruf | Bedeutung |
|---|---|
| `Connect()` | verbinden; kehrt sofort zurück. Ohne Wirkung, wenn schon verbunden oder im Aufbau |
| `ConnectAndWait(seconds = 15) As Boolean` | verbinden und warten. False heißt nur „noch nicht verbunden“: Mit `AutoReconnect` geht es im Hintergrund weiter, bis `Disconnect` |
| `Disconnect()` | ordentlich abmelden, kein Testament. Unbestätigte Nachrichten bleiben für das nächste `Connect` |
| `Flush(seconds = 15) As Boolean` | warten, bis alles gesendet und alles mit QoS 1 und 2 bestätigt ist |
| `State() As Integer` | `kDisconnected` 0, `kConnecting` 1, `kConnected` 2, `kWaitingToReconnect` 3 |
| `IsConnected() As Boolean` | angemeldet beim Broker |
| `PendingCount() As Integer` | noch nicht bestätigte Nachrichten mit QoS 1 und 2 |
| `ClearPending()` | diese verwerfen; nur ohne Verbindung, sonst `RuntimeException` |

### Nachrichten

| Aufruf | Bedeutung |
|---|---|
| `Publish(topic, payload, qos = 0, retain = False) As Integer` | senden; Ergebnis siehe unten |
| `Subscribe(filter, qos = 0)` | abonnieren; bleibt für alle späteren Verbindungen. Derselbe Filter noch einmal ersetzt die QoS |
| `Unsubscribe(filter)` | Abonnement beenden; der Filter muss genauso geschrieben sein |
| `SetWill(topic, payload, qos = 0, retain = False)` | Testament, gilt ab der nächsten Verbindung |
| `ClearWill()` | Testament entfernen |

**Ergebnis von `Publish`:**

| Wert | Bedeutung |
|---|---|
| 1 bis 65535 | QoS 1 oder 2: angenommen, auch ohne Verbindung. Das Ereignis `Published` meldet später dieselbe Nummer |
| 0 | QoS 0: gesendet, ohne Bestätigung |
| -1 | **nicht angenommen**: QoS 0 ohne Verbindung, oder die Warteschlange ist voll (dann auch `Error` 105) |

`payload` wird Byte für Byte gesendet. Texte aus dem Quelltext sind UTF-8. Texte anderer Kodierung vorher
mit `ConvertEncoding(text, Encodings.UTF8)` umwandeln. Mit `retain = True` und leerem `payload` löscht
der Broker die gemerkte Nachricht.

### Themen (Shared)

| Aufruf | Bedeutung |
|---|---|
| `TopicMatches(filter, topic) As Boolean` | passt das Thema zum Filter? Groß-/Kleinschreibung zählt |
| `IsValidTopic(topic) As Boolean` | gültig zum Senden: 1–65535 Bytes, ohne `+`, `#` und Nullzeichen |
| `IsValidFilter(filter) As Boolean` | gültig zum Abonnieren |

`#` umfasst auch die Ebene darüber (`haus/#` passt auf `haus`). Themen mit `$` am Anfang (Statuswerte des
Brokers, z. B. `$SYS/…`) passen nicht auf Filter, die mit `+` oder `#` beginnen.

### Ereignisse

| Ereignis | wann |
|---|---|
| `Connected(sessionPresent As Boolean)` | angemeldet; `sessionPresent`: Der Broker kannte die Sitzung noch |
| `Disconnected(reason As String, willReconnect As Boolean)` | eine bestehende Verbindung ist beendet, auch nach `Disconnect` |
| `MessageReceived(message As TsbMqttMessage)` | Nachricht eingetroffen |
| `Published(messageID As Integer)` | der Broker hat die Nachricht (QoS 1, 2) vollständig bestätigt |
| `Subscribed(filter As String, grantedQoS As Integer)` | Abonnement bestätigt; die QoS kann kleiner sein als gewünscht |
| `Unsubscribed(filter As String)` | Abmeldung des Filters bestätigt |
| `Error(code As Integer, message As String)` | siehe [fehler.md](fehler.md) |

Mit `AddHandler` steht als erster Parameter der Client:
`Sub ShowMessage(sender As TsbMqttClient, message As TsbMqttMessage)`.

Alle Ereignisse kommen auf dem Hauptthread aus der Ereignisschleife, bei `ConnectAndWait` und `Flush` auch
aus diesen Aufrufen.

### Konstanten

`kVersion` = `"27.0.0"`, die Zustände (siehe `State`) und die Fehlercodes `kErr…` (siehe
[fehler.md](fehler.md)).

`SocketConnected`, `SocketError`, `SocketData` und `Tick` sind nur für die internen Klassen da.

## TsbMqttMessage

| Member | Bedeutung |
|---|---|
| `Topic As String` | das Thema. Zum Vergleichen `StrComp(a, b, 0) = 0` oder `TopicMatches` nehmen: `=` unterscheidet in tsbNeoBasic Groß und Klein nicht |
| `Payload As String` | der Inhalt als Bytes |
| `Text() As String` | der Inhalt als UTF-8-Text |
| `QoS As Integer` | 0, 1 oder 2 |
| `Retain As Boolean` | True: vom Broker gemerkt, also vor diesem Abonnement gesendet |
| `Duplicate As Boolean` | True: Der Broker wiederholt die Nachricht; bei QoS 1 kann sie schon einmal gekommen sein |
