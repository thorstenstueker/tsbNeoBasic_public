# Integration

## 1. Files into the project

Put the folder `tsbmqtt/` into the project folder (next to the `.tsbnbproj`). tsbNeoBasic compiles every
`.tsbnb` file below it automatically. Other Adds are not needed.

## 2. Connecting

```basic
Dim mqtt As New TsbMqttClient
mqtt.Host = "broker.example.com"
mqtt.UseTLS = True                     ' port 8883 instead of 1883
mqtt.UserName = "anlage1"
mqtt.Password = passwort               ' from a configuration, not in the source code
AddHandler mqtt.MessageReceived, AddressOf ShowMessage
AddHandler mqtt.Error, AddressOf ShowError
mqtt.Subscribe("haus/+/temperatur", 1)
mqtt.Connect
```

- **The object must be kept alive**, i.e. it must be in a property of the window or the app.
  A local variable disappears at the end of the method, and the connection with it.
- `Subscribe` may come before `Connect`. The client subscribes by itself after every new connection.
- `Connect` returns immediately. The result is reported by the events `Connected` or `Error`.
- **Always handle `Error`.** Without the event a wrong password goes unnoticed.

Instead of `AddHandler`, a subclass also works:

```basic
Class Heizung Inherits TsbMqttClient
  Handles Sub MessageReceived(message As TsbMqttMessage)
    Print message.Topic + " = " + message.Text
  End Sub
End Class
```

## 3. Per project type

**Console:** events only arrive while the program calls `App.DoEvents`. For simple sequences
there are `ConnectAndWait` and `Flush`:

```basic
If mqtt.ConnectAndWait(10) Then
  Call mqtt.Publish("haus/heizraum/temperatur", "21.5", 1)
  If Not mqtt.Flush(10) Then Print "nicht bestätigt"
  mqtt.Disconnect
End If
```

**Desktop:** events arrive on the main thread; windows may be changed directly in them. Call `Disconnect` in the
window's `Close`. Example: `docs/beispiel/Desktop/`.

**Web:** *one* connection for all users, as a property of the app. The events belong to no
session. Therefore only store the value there; every page fetches it with its `WebTimer`. Example:
`docs/beispiel/Web/`.

**Threads:** the client may be created in a thread and used with `ConnectAndWait`, `Publish` and `Flush`.
Do not use the same client from several threads at the same time with `ConnectAndWait` or
`Flush`.

Never call `ConnectAndWait` and `Flush` inside an event of the client: there they wait for data
that are only processed after the event, and end with a timeout.
