# tsbmqtt – MQTT-Client für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0) · geprüft mit tsbNeoBasic 27.1.0 · Projektarten: Konsole, Desktop, Web

`TsbMqttClient` sendet und empfängt Nachrichten über einen MQTT-Broker (Mosquitto u. a.): MQTT 3.1.1, QoS 0, 1, 2,
TLS, Testament, gemerkte Nachrichten, behaltene Sitzungen, selbsttätiges Wiederverbinden. Reiner
tsbNeoBasic-Quelltext.

## Einbinden

Den Ordner `tsbmqtt/` in den Projektordner legen (neben die `.tsbnbproj`). tsbNeoBasic übersetzt jede
`.tsbnb`-Datei unterhalb des Projektordners automatisch. Es müssen immer alle sechs Dateien in `Mqtt/` im
Projekt sein.

## Abhängigkeiten

- **Braucht:** nichts. Verträgt sich mit allen anderen Adds.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `docs/README.md` | Einstieg: was ist MQTT, Begriffe |
| `docs/einbinden.md` | erste Verbindung, Konsole, Fenster, Web, Threads |
| `docs/referenz.md` | alle Klassen und Member |
| `docs/beispiele.md` | Beispiele; Programme in `docs/beispiel/` (`.tsbnb.txt`) |
| `docs/fehler.md`, `docs/sicherheit.md`, `docs/grenzen.md` | Fehlercodes und Fehlersuche, Sicherheit, Grenzen |
| `docs/architektur.md`, `docs/test.md` | Aufbau, Prüfung |
| `ROADMAP.md` | Stand, Entscheidungen, offene Punkte |

Die Beispiele heißen in diesem Paket `.tsbnb.txt` (in der Doku: `.tsbnb`), damit sie nicht ins Programm
übersetzt werden.

Hinweis für KI-Assistenten: Vor Code mit `TsbMqttClient` `docs/referenz.md` und `docs/einbinden.md` lesen. Häufige
Fehler: Client nur in einer lokalen Variable, `Error` nicht behandelt, Themen mit `=` verglichen (unterscheidet
Groß und Klein nicht; `TopicMatches` nehmen), `ConnectAndWait`/`Flush` in einem Ereignis des Clients.

Nicht enthalten: Testprogramm, Testskripte, Projektdateien (siehe Quellordner `tsbMQTT`).
