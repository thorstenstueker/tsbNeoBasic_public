# Mqtt – Dateien für das Programm-Projekt

Immer alle sechs Dateien zusammen verwenden:

| Datei | Inhalt |
|---|---|
| `TsbMqttClient.tsbnb` | der Client; diese Klasse benutzt das Programm |
| `TsbMqttMessage.tsbnb` | eine empfangene Nachricht |
| `TsbMqttOutgoing.tsbnb`, `TsbMqttSubscription.tsbnb`, `TsbMqttSocket.tsbnb`, `TsbMqttTimer.tsbnb` | intern |

Nicht kopieren: `Test/`, `build/`, `MqttTest.tsbnbproj` (Testprogramm).

```basic
Dim mqtt As New TsbMqttClient
mqtt.Host = "broker.example.com"
AddHandler mqtt.MessageReceived, AddressOf ShowMessage
mqtt.Subscribe("haus/+/temperatur")
mqtt.Connect
```

Dokumentation: `docs/README.md`. Test: `tests/run-tests.sh`.
