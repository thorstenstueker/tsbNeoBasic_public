# Einbinden

## 1. Dateien ins Projekt

Den Ordner `tsbmqtt/` in den Projektordner legen (neben die `.tsbnbproj`). tsbNeoBasic übersetzt jede
`.tsbnb`-Datei darunter automatisch. Andere Adds sind nicht nötig.

## 2. Verbinden

```basic
Dim mqtt As New TsbMqttClient
mqtt.Host = "broker.example.com"
mqtt.UseTLS = True                     ' Port 8883 statt 1883
mqtt.UserName = "anlage1"
mqtt.Password = passwort               ' aus einer Konfiguration, nicht im Quelltext
AddHandler mqtt.MessageReceived, AddressOf ShowMessage
AddHandler mqtt.Error, AddressOf ShowError
mqtt.Subscribe("haus/+/temperatur", 1)
mqtt.Connect
```

- **Das Objekt muss erhalten bleiben**, also in einer Eigenschaft des Fensters oder der App stehen.
  Eine lokale Variable verschwindet am Ende der Methode, und mit ihr die Verbindung.
- `Subscribe` darf vor `Connect` stehen. Der Client abonniert nach jeder neuen Verbindung selbst.
- `Connect` kehrt sofort zurück. Das Ergebnis melden die Ereignisse `Connected` oder `Error`.
- **`Error` immer behandeln.** Ohne das Ereignis bleibt ein falsches Passwort unbemerkt.

Statt `AddHandler` geht auch eine Unterklasse:

```basic
Class Heizung Inherits TsbMqttClient
  Handles Sub MessageReceived(message As TsbMqttMessage)
    Print message.Topic + " = " + message.Text
  End Sub
End Class
```

## 3. Je Projektart

**Konsole:** Ereignisse kommen nur, während das Programm `App.DoEvents` aufruft. Für einfache Abläufe
gibt es `ConnectAndWait` und `Flush`:

```basic
If mqtt.ConnectAndWait(10) Then
  Call mqtt.Publish("haus/heizraum/temperatur", "21.5", 1)
  If Not mqtt.Flush(10) Then Print "nicht bestätigt"
  mqtt.Disconnect
End If
```

**Desktop:** Ereignisse kommen auf dem Hauptthread; Fenster dürfen darin direkt geändert werden. Im
`Close` des Fensters `Disconnect` aufrufen. Beispiel: `docs/beispiel/Desktop/`.

**Web:** *Eine* Verbindung für alle Benutzer, als Eigenschaft der App. Die Ereignisse gehören zu keiner
Sitzung. Deshalb dort nur den Wert merken; jede Seite holt ihn mit ihrem `WebTimer` ab. Beispiel:
`docs/beispiel/Web/`.

**Threads:** Der Client darf in einem Thread angelegt und mit `ConnectAndWait`, `Publish` und `Flush`
benutzt werden. Denselben Client nicht aus mehreren Threads gleichzeitig mit `ConnectAndWait` oder
`Flush` benutzen.

`ConnectAndWait` und `Flush` nie in einem Ereignis des Clients aufrufen: Sie warten dort auf Daten,
die erst nach dem Ereignis verarbeitet werden, und enden mit Zeitüberschreitung.
