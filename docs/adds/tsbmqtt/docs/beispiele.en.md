# Examples

Complete programs are in `docs/beispiel/`. The test compiles all three.

| Folder | Content |
|---|---|
| `Konsole/` | sends measured values and receives them again (`<programm> [host] [port] [anzahl]`) |
| `Desktop/` | a window shows a measured value and switches a lamp |
| `Web/` | one connection for all users, the page shows the current value |

To try them out you need a broker, e.g. Mosquitto on your own computer. A measured value by hand:
`mosquitto_pub -t haus/heizraum/temperatur -m 21.5`

## Distinguishing several topics

```basic
Sub ShowMessage(sender As TsbMqttClient, message As TsbMqttMessage)
  If TsbMqttClient.TopicMatches("haus/+/temperatur", message.Topic) Then
    Dim room As String = NthField(message.Topic, "/", 2)
    Print room + ": " + message.Text + " °C"
  ElseIf TsbMqttClient.TopicMatches("haus/+/fenster", message.Topic) Then
    Print "Fenster: " + message.Text
  End If
End Sub
```

## Sending and reading numbers

Transfer numbers with a dot, independent of the language of the computer: `Str` for sending, `Val` for reading.

```basic
Call mqtt.Publish("haus/heizraum/temperatur", Str(21.5))
Dim t As Double = Val(message.Text)
```

Check beforehand whether a number really arrived: `Val("defekt")` yields 0, not an error.

## Display with tsbGauges or tsbPlot

In the event `MessageReceived`, pass the value to the instrument:

```basic
Tacho.Value = Val(message.Text)
```

## Showing "device is online"

Last will and retained message together show the correct state at any time:

```basic
mqtt.SetWill("geraete/waage7/status", "offline", 1, True)
AddHandler mqtt.Connected, AddressOf SayOnline
mqtt.Connect

Sub SayOnline(sender As TsbMqttClient, sessionPresent As Boolean)
  Call sender.Publish("geraete/waage7/status", "online", 1, True)
End Sub
```

Before a planned `Disconnect`, send `"offline"` yourself and wait for `Flush`: after an orderly disconnect
the broker does not send the last will.

## Missing nothing while the program is off

```basic
mqtt.ClientID = "archiv-1"          ' fixed and assigned only once
mqtt.CleanSession = False
mqtt.Subscribe("anlage/#", 1)       ' at least QoS 1
mqtt.Connect
```

The broker keeps messages that were sent **and** subscribed with QoS 1 or 2, as many and as
long as it is configured to.

## Files and binary data

```basic
Dim b As BinaryStream = BinaryStream.Open(datei)
Call mqtt.Publish("bilder/kamera1", b.Read(b.Length), 1)
b.Close
```

Observe the size limit of the broker, see [grenzen.en.md](grenzen.en.md).
