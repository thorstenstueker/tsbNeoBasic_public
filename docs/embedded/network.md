# Network on the ESP32

Wi-Fi, the usual socket classes, HTTP(S), e-mail, time from the internet, MQTT and Bluetooth LE.
The parts of ESP-IDF that these need (IP stack, Wi-Fi, MQTT, Bluetooth) are only built into the
firmware when the program uses them, so a program without network stays small.

## Wi-Fi

```vb
If EmbeddedWiFi.Connect("Werkstatt", "geheim123") Then
  Print "online as " + EmbeddedNetwork.IPAddress
Else
  ' no network: open an own one (the device is 192.168.4.1)
  EmbeddedWiFi.StartAccessPoint("Gewaechshaus", "12345678")
End If
```

| `EmbeddedWiFi` | |
|---|---|
| `Connect(ssid, password = "", timeoutSeconds = 15) As Boolean` | joins a network (WPA2/WPA3 or open) and waits for an address |
| `StartAccessPoint(ssid, password = "", channel = 1)` | an own network; a password needs at least 8 characters (else open) |
| `Disconnect()` | |
| `Scan() As String()` | the networks in reach, strongest first: `name` + Tab + signal (dBm) + Tab + `1` if secured |
| `RSSI As Integer` | signal of the joined network in dBm |

| `EmbeddedNetwork` | |
|---|---|
| `IsConnected`, `IPAddress` | the device on the network (Wi-Fi or Ethernet) |
| `SyncTime(server = "pool.ntp.org", timeoutSeconds = 10) As Boolean` | sets the clock from a time server; `DateTime.Now` is then correct (UTC, time zones as usual) |

The ESP32 and ESP32-S3 use Wi-Fi 4 (2.4 GHz), the ESP32-C6 Wi-Fi 6 (2.4 GHz). There is no 5 GHz.

## Sockets, HTTP and e-mail

`TCPSocket`, `UDPSocket`, `ServerSocket`, `EasyTCPSocket`, `EasyUDPSocket`, `URLConnection`,
`HTTPSocket`, `HTTPSecureSocket` and `SMTPSocket`/`SMTPSecureSocket` work as on the desktop once
there is a network. HTTPS and SMTP over TLS use ESP-IDF's mbedTLS. Server certificates are
checked against the root certificates built into ESP-IDF (Mozilla's list), unless
`AllowCertificateValidation = False`. A failed check reports "certificate verify failed (…)", as
on the desktop.

Not available on the device: `SSLSocket` with `Secure = True` (as client or server) and
`IPCSocket`.

## MQTT

```vb
Class Sensor Inherits MQTTClient
  Handles Sub Connected()
    Me.Subscribe("haus/heizung/soll")
  End Sub
  Handles Sub MessageReceived(topic As String, payload As String)
    Print topic + " = " + payload
  End Sub
End Class

Mqtt = New Sensor
Mqtt.Connect("mqtts://broker.example.org:8883", "gewaechshaus-1", "user", "password")
Mqtt.Publish("haus/gewaechshaus/temperatur", "21.5")
```

| `MQTTClient` | |
|---|---|
| `Connect(address, clientID = "", user = "", password = "", keepAliveSeconds = 60, cleanSession = True)` | `mqtt://host:1883`, `mqtts://host:8883` (TLS, checked against the root certificates), `ws://`, `wss://` |
| `Publish(topic, payload, qos = 0, retain = False)`, `Subscribe(topic, qos = 0)`, `Unsubscribe(topic)` | |
| `IsConnected`, `Disconnect()` | |
| events `Connected`, `Disconnected`, `MessageReceived(topic, payload)`, `Error(message)` | the client connects again by itself after losing the connection |

MQTT is ESP32-only (the desktop has no `MQTTClient`).

## Bluetooth LE

```vb
Class Phone Inherits EmbeddedBLE
  Handles Sub DataReceived(data As String)
    Me.Send("Temperatur: 21,5 °C")
  End Sub
End Class

BLE = New Phone("Gewaechshaus")   ' the name phones see
BLE.Advertise
```

The device offers a serial service (Nordic UART Service). Phone apps such as "nRF Connect" or a
"BLE terminal" connect to it and exchange text both ways.

| `EmbeddedBLE` | |
|---|---|
| `Constructor(name = "tsbNeoBasic", security = SecurityNone, passkey = "")` | starts Bluetooth; see [Security](#security) |
| `Advertise(onOff = True)` | phones can find and connect to the device |
| `Scan(seconds = 5)` | looks for devices: event `DeviceFound(address, name, rssi)`, then `ScanFinished` |
| `Send(data)` | to the connected phone |
| `IsConnected`, `Disconnect()` | |
| events `Connected`, `Disconnected`, `DataReceived(data)` | |
| `Security`, `IsPaired`, `AllowPairing(seconds)`, `ConfirmPasskey(equal)`, `ClearBonds()` | see [Security](#security) |
| events `PasskeyDisplay(passkey)`, `Paired`, `PairingFailed(reason)` | |

### Security

**Without a security mode (the default) the service is open:** every phone in radio range can
connect, send data to the program and read what it sends, unencrypted. Do not control anything with
it that matters to safety, and do not send personal data over it.

With a security mode the device takes and sends data only over an encrypted connection with a
paired phone:

| `security` | What happens when pairing | Protects against |
|---|---|---|
| `EmbeddedBLE.SecurityNone` (0) | – | nothing |
| `SecurityJustWorks` (1) | the user confirms on the phone | listening; **not** against a stranger who pairs while pairing is allowed, nor against someone in the middle of the connection |
| `SecurityFixedPasskey` (2) | the user types the device's six digits (`passkey`, e.g. on its label) | strangers who do not know the number. Someone who listens to or takes part in several pairings can find out a number that never changes: use one number per device and short pairing times |
| `SecurityPasskeyDisplay` (3) | the device shows six new digits (`PasskeyDisplay`), the user types them on the phone | strangers and someone in the middle |
| `SecurityNumericComparison` (4) | both show six digits (`PasskeyDisplay`), the user compares them; the program answers with `ConfirmPasskey(True)` or `(False)` | strangers and someone in the middle |

```vb
Class Phone Inherits EmbeddedBLE
  Handles Sub PasskeyDisplay(passkey As String)
    CodeLabel.Text = passkey
  End Sub
  Handles Sub Paired()
    Me.Send("ready")          ' from here on data goes both ways, encrypted
  End Sub
  Handles Sub PairingFailed(reason As String)
    CodeLabel.Text = "Pairing failed"
  End Sub
End Class

BLE = New Phone("Pump 12", EmbeddedBLE.SecurityPasskeyDisplay)
BLE.Advertise

' the user pressed "Pair a phone" on the device
BLE.AllowPairing(60)
```

- **Pairing is closed** until the program calls `AllowPairing(seconds)`; it closes again by itself
  after the time or after a new phone has paired. Outside of it a pairing request is refused. Tie it
  to an action on the device (a button), so that only someone at the device can pair.
- **One phone is paired.** A newly paired one replaces it. The pairing is kept in the flash and
  survives a restart; `ClearBonds` forgets it.
- `Connected` only tells that the radio connection exists. `Paired` follows when it is encrypted:
  after pairing and every time the paired phone connects again. Before that `Send` raises an
  exception, and data from the phone is refused.
- A phone that does not get to an encrypted connection is disconnected after 15 seconds (60 seconds
  while pairing is allowed), because the device has only one connection. `PairingFailed` gives the
  reason: `"timeout"`, `"method"` (the phone cannot enter a passkey), `"not authenticated"` or the
  Bluetooth stack's status.
- Only LE Secure Connections are used (Bluetooth 4.2 and newer). Older phones cannot pair.
- iOS and Android show their pairing dialog by themselves. When the device has forgotten the phone,
  the user must also remove the device in the phone's Bluetooth settings.

Bluetooth LE exists on the ESP32, ESP32-S3, ESP32-C3 and ESP32-C6. Bluetooth Classic is not
supported.

## Testing in QEMU

QEMU has no radio, so Wi-Fi and Bluetooth only work on a board (in QEMU the start hangs at the
radio calibration). For tests without a board, `EspNetwork = qemu` uses QEMU's virtual Ethernet
card instead. It is connected before `Run`, and the computer can be reached as `10.0.2.2`. See
`tests/esp/06_network`.
