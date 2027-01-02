# Reference

## TsbMqttClient

### Settings

They take effect from the next `Connect` unless stated otherwise.

| Property | Default | Meaning |
|---|---|---|
| `Host As String` | – | name or address of the broker |
| `Port As Integer` | 0 | 0 = 1883, with `UseTLS` 8883 |
| `UseTLS As Boolean` | False | connect encrypted |
| `CertificateFile As FolderItem` | Nil | PEM file with own root certificates instead of those of the system |
| `AcceptUntrustedCertificates As Boolean` | False | True: do not check the certificate, **for testing only** |
| `ClientID As String` | `""` | name of this client at the broker, **must be unique**. Empty: `Connect` creates a random one and enters it here |
| `UserName`, `Password As String` | `""` | login; a password without a user name is not allowed |
| `CleanSession As Boolean` | True | False: the broker keeps subscriptions and messages (QoS 1, 2) while disconnected. Needs a fixed `ClientID` |
| `KeepAlive As Integer` | 60 | seconds without traffic until a PING checks the connection (0–65535, 0 = never) |
| `ConnectTimeout As Integer` | 15 | seconds for connecting, TLS and login together |
| `AutoReconnect As Boolean` | True | reconnect after a loss (takes effect immediately) |
| `ReconnectMin`, `ReconnectMax As Integer` | 1, 60 | seconds until the first attempt; doubled per attempt up to `ReconnectMax`, plus up to a quarter at random (takes effect immediately) |
| `MaxPacketSize As Integer` | 16777216 | larger packets from the broker end the connection (bytes, takes effect immediately) |
| `MaxQueued As Integer` | 1000 | this many messages with QoS 1 and 2 may wait for their acknowledgment (takes effect immediately) |
| `MaxInflight As Integer` | 20 | at most this many of them are in transit at the same time (takes effect immediately) |

### Connection

| Call | Meaning |
|---|---|
| `Connect()` | connect; returns immediately. No effect if already connected or connecting |
| `ConnectAndWait(seconds = 15) As Boolean` | connect and wait. False only means "not yet connected": with `AutoReconnect` it continues in the background until `Disconnect` |
| `Disconnect()` | disconnect properly, no last will. Unacknowledged messages remain for the next `Connect` |
| `Flush(seconds = 15) As Boolean` | wait until everything has been sent and everything with QoS 1 and 2 acknowledged |
| `State() As Integer` | `kDisconnected` 0, `kConnecting` 1, `kConnected` 2, `kWaitingToReconnect` 3 |
| `IsConnected() As Boolean` | logged in at the broker |
| `PendingCount() As Integer` | messages with QoS 1 and 2 not yet acknowledged |
| `ClearPending()` | discard these; only without a connection, otherwise `RuntimeException` |

### Messages

| Call | Meaning |
|---|---|
| `Publish(topic, payload, qos = 0, retain = False) As Integer` | send; result see below |
| `Subscribe(filter, qos = 0)` | subscribe; remains for all later connections. The same filter again replaces the QoS |
| `Unsubscribe(filter)` | end a subscription; the filter must be written exactly the same |
| `SetWill(topic, payload, qos = 0, retain = False)` | last will, applies from the next connection |
| `ClearWill()` | remove the last will |

**Result of `Publish`:**

| Value | Meaning |
|---|---|
| 1 to 65535 | QoS 1 or 2: accepted, even without a connection. The event `Published` later reports the same number |
| 0 | QoS 0: sent, without acknowledgment |
| -1 | **not accepted**: QoS 0 without a connection, or the queue is full (then also `Error` 105) |

`payload` is sent byte for byte. Texts from the source code are UTF-8. Convert texts in other encodings beforehand
with `ConvertEncoding(text, Encodings.UTF8)`. With `retain = True` and an empty `payload`
the broker deletes the retained message.

### Topics (Shared)

| Call | Meaning |
|---|---|
| `TopicMatches(filter, topic) As Boolean` | does the topic match the filter? Upper/lower case matters |
| `IsValidTopic(topic) As Boolean` | valid for sending: 1–65535 bytes, without `+`, `#` and null characters |
| `IsValidFilter(filter) As Boolean` | valid for subscribing |

`#` also covers the level above (`haus/#` matches `haus`). Topics with `$` at the start (status values of the
broker, e.g. `$SYS/…`) do not match filters that begin with `+` or `#`.

### Events

| Event | when |
|---|---|
| `Connected(sessionPresent As Boolean)` | logged in; `sessionPresent`: the broker still knew the session |
| `Disconnected(reason As String, willReconnect As Boolean)` | an existing connection has ended, also after `Disconnect` |
| `MessageReceived(message As TsbMqttMessage)` | message arrived |
| `Published(messageID As Integer)` | the broker has fully acknowledged the message (QoS 1, 2) |
| `Subscribed(filter As String, grantedQoS As Integer)` | subscription confirmed; the QoS may be lower than requested |
| `Unsubscribed(filter As String)` | unsubscribing of the filter confirmed |
| `Error(code As Integer, message As String)` | see [fehler.en.md](fehler.en.md) |

With `AddHandler` the first parameter is the client:
`Sub ShowMessage(sender As TsbMqttClient, message As TsbMqttMessage)`.

All events arrive on the main thread from the event loop, with `ConnectAndWait` and `Flush` also
from these calls.

### Constants

`kVersion` = `"27.0.0"`, the states (see `State`) and the error codes `kErr…` (see
[fehler.en.md](fehler.en.md)).

`SocketConnected`, `SocketError`, `SocketData` and `Tick` exist only for the internal classes.

## TsbMqttMessage

| Member | Meaning |
|---|---|
| `Topic As String` | the topic. For comparison use `StrComp(a, b, 0) = 0` or `TopicMatches`: `=` does not distinguish upper and lower case in tsbNeoBasic |
| `Payload As String` | the content as bytes |
| `Text() As String` | the content as UTF-8 text |
| `QoS As Integer` | 0, 1 or 2 |
| `Retain As Boolean` | True: retained by the broker, i.e. sent before this subscription |
| `Duplicate As Boolean` | True: the broker is repeating the message; with QoS 1 it may have arrived once already |
