# Beispiele

Vollständige Programme in `docs/beispiel/`. Der Test übersetzt alle drei.

| Ordner | Inhalt |
|---|---|
| `Konsole/` | sendet Messwerte und empfängt sie wieder (`<programm> [host] [port] [anzahl]`) |
| `Desktop/` | Fenster zeigt einen Messwert und schaltet eine Lampe |
| `Web/` | eine Verbindung für alle Benutzer, die Seite zeigt den aktuellen Wert |

Zum Ausprobieren braucht es einen Broker, z. B. Mosquitto auf dem eigenen Rechner. Ein Messwert von Hand:
`mosquitto_pub -t haus/heizraum/temperatur -m 21.5`

## Mehrere Themen unterscheiden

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

## Zahlen senden und lesen

Zahlen mit Punkt übertragen, unabhängig von der Sprache des Rechners: `Str` zum Senden, `Val` zum Lesen.

```basic
Call mqtt.Publish("haus/heizraum/temperatur", Str(21.5))
Dim t As Double = Val(message.Text)
```

Vorher prüfen, ob wirklich eine Zahl ankam: `Val("defekt")` ergibt 0, nicht einen Fehler.

## Anzeige mit tsbGauges oder tsbPlot

Im Ereignis `MessageReceived` den Wert an das Instrument geben:

```basic
Tacho.Value = Val(message.Text)
```

## „Gerät ist online“ anzeigen

Testament und gemerkte Nachricht zusammen zeigen jederzeit den richtigen Zustand:

```basic
mqtt.SetWill("geraete/waage7/status", "offline", 1, True)
AddHandler mqtt.Connected, AddressOf SayOnline
mqtt.Connect

Sub SayOnline(sender As TsbMqttClient, sessionPresent As Boolean)
  Call sender.Publish("geraete/waage7/status", "online", 1, True)
End Sub
```

Vor einem geplanten `Disconnect` selbst `"offline"` senden und `Flush` abwarten: Nach ordentlichem Abmelden
verschickt der Broker das Testament nicht.

## Nichts verpassen, während das Programm aus ist

```basic
mqtt.ClientID = "archiv-1"          ' fest und nur einmal vergeben
mqtt.CleanSession = False
mqtt.Subscribe("anlage/#", 1)       ' mindestens QoS 1
mqtt.Connect
```

Der Broker hebt Nachrichten auf, die mit QoS 1 oder 2 gesendet **und** abonniert wurden, so viele und so
lange, wie er eingestellt ist.

## Dateien und Binärdaten

```basic
Dim b As BinaryStream = BinaryStream.Open(datei)
Call mqtt.Publish("bilder/kamera1", b.Read(b.Length), 1)
b.Close
```

Auf die Größengrenze des Brokers achten, siehe [grenzen.md](grenzen.md).
