# tsbMQTT – Dokumentation

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0), Stand 2026-12-24, geprüft mit tsbNeoBasic 27.1.0 (Linux x64, Windows x64 unter Wine)
und Eclipse Mosquitto 2.1.4.

## Was ist MQTT?

MQTT ist ein einfaches Verfahren, mit dem Geräte und Programme Nachrichten austauschen. In der Mitte
steht ein **Broker** (ein Server, z. B. Mosquitto). Wer etwas mitzuteilen hat, schickt es unter einem
**Thema** (Topic) an den Broker. Wer sich dafür interessiert, **abonniert** das Thema und bekommt jede
Nachricht. Sender und Empfänger müssen einander nicht kennen.

```text
ESP32 im Heizraum ── haus/heizraum/temperatur = 21.5 ──► Broker ──► Fenster am PC
                                                               ├──► Webseite
                                                               └──► Datenbank-Programm
```

| Begriff | Bedeutung |
|---|---|
| Thema (Topic) | Name mit Ebenen, getrennt durch `/`: `haus/heizraum/temperatur`. **Groß- und Kleinschreibung zählt** |
| Filter | Thema beim Abonnieren, auch mit Platzhaltern: `+` steht für genau eine Ebene, `#` für alle weiteren (nur am Ende) |
| QoS | Zustellgarantie: 0 = ohne Bestätigung, 1 = mindestens einmal, 2 = genau einmal |
| Retain | Der Broker merkt sich die letzte Nachricht des Themas; neue Abonnenten bekommen sie sofort |
| Testament (Will) | Nachricht, die der Broker verschickt, wenn die Verbindung ohne Abmeldung abreißt |
| Sitzung (Session) | Abonnements und wartende Nachrichten, die der Broker auf Wunsch über das Trennen hinaus behält |

## Voraussetzungen

| Was | Voraussetzung |
|---|---|
| tsbNeoBasic | geprüft mit 27.1.0; ältere Versionen nicht geprüft |
| Projektart | Konsole, Desktop, Web |
| Broker | jeder mit MQTT 3.1.1 (Mosquitto, EMQX, HiveMQ …); geprüft mit Mosquitto 2.1.4 |

Für ESP32-Projekte hat tsbNeoBasic eine eigene eingebaute Klasse `MQTTClient`. tsbMQTT ist das
Gegenstück für den Computer; beide verstehen sich über den Broker.

## Inhalt

| Datei | Inhalt |
|---|---|
| [einbinden.md](einbinden.md) | Einbinden, erste Verbindung, Konsole, Fenster, Web, Threads |
| [referenz.md](referenz.md) | alle Eigenschaften, Methoden, Ereignisse, Konstanten |
| [beispiele.md](beispiele.md) | fertige Beispiele und häufige Aufgaben |
| [fehler.md](fehler.md) | Fehlercodes, Verbindungsabbruch, Fehlersuche |
| [sicherheit.md](sicherheit.md) | TLS, Anmeldung, was das Programm beachten muss |
| [architektur.md](architektur.md) | Aufbau und Ablauf |
| [grenzen.md](grenzen.md) | was fehlt, Verhalten in Grenzfällen |
| [test.md](test.md) | was wie geprüft ist |
