# Mqtt – files for the program project

Always use all six files together:

| File | Content |
|---|---|
| `TsbMqttClient.tsbnb` | the client; the program uses this class |
| `TsbMqttMessage.tsbnb` | a received message |
| `TsbMqttOutgoing.tsbnb`, `TsbMqttSubscription.tsbnb`, `TsbMqttSocket.tsbnb`, `TsbMqttTimer.tsbnb` | internal |

Do not copy: `Test/`, `build/`, `MqttTest.tsbnbproj` (test program).

```basic
Dim mqtt As New TsbMqttClient
mqtt.Host = "broker.example.com"
AddHandler mqtt.MessageReceived, AddressOf ShowMessage
mqtt.Subscribe("haus/+/temperatur")
mqtt.Connect
```

Documentation: `docs/README.en.md`. Test: `tests/run-tests.sh`.
