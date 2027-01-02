# Error handling

## Two kinds of errors

**Wrong calls** throw `InvalidArgumentException` immediately: empty `Host`, port or `KeepAlive` out of
range, wildcards when sending, invalid filter, QoS outside 0–2, `CleanSession = False` without
`ClientID`, password without user name, texts over 65535 bytes.

**Everything that happens on the network** is reported by the event `Error`:

| Code | Constant | Meaning | new attempt |
|---:|---|---|---|
| 1 | `kErrProtocolVersion` | the broker does not know MQTT 3.1.1 | no |
| 2 | `kErrClientID` | `ClientID` rejected | no |
| 3 | `kErrUnavailable` | service currently unavailable | yes |
| 4 | `kErrBadLogin` | user name or password wrong | no |
| 5 | `kErrNotAuthorized` | not authorized (Mosquitto also reports a wrong password this way) | no |
| 100 | `kErrNetwork` | connection not possible or broken off, also: certificate not accepted | yes |
| 101 | `kErrTimeout` | no answer (`ConnectTimeout`, or to a PING) | yes |
| 102 | `kErrProtocol` | invalid data, or there is no MQTT broker at the other end | yes |
| 103 | `kErrTooLarge` | packet larger than `MaxPacketSize` | yes |
| 104 | `kErrSubscribe` | subscription rejected; the connection stays, the filter is removed | – |
| 105 | `kErrQueueFull` | queue full, `Publish` returned -1; the connection stays | – |

"yes" applies with `AutoReconnect = True`. Other rejections (codes above 5) are reported unchanged, without a
new attempt. The messages are in English and intended for the log.

## What happens on a connection loss

1. `Error`, then `Disconnected` (only if the connection was already established).
2. Waiting: 1, 2, 4, 8 … at most 60 seconds, plus a small random share. Only a connection of
   more than 30 seconds resets the waiting time.
3. Reconnect, `Connected`, send open subscriptions, send waiting messages in their order.

Messages with QoS 0 are lost in the meantime (`Publish` returns -1).

## Troubleshooting

| Observation | Cause |
|---|---|
| no events at all | console: no `App.DoEvents`. Otherwise: the client is in a local variable and has already been released |
| connection constantly alternates between connected and disconnected | **two programs with the same `ClientID`**: the broker disconnects the older one each time |
| the same as soon as a large message is waiting | the broker does not accept it (Mosquitto 2.1: factory setting 2 000 000 bytes per packet). `Disconnect`, `ClearPending`, send smaller or configure the broker differently |
| connected, but no messages | upper/lower case or a `/` at the start of the topic; permissions (ACL) of the broker: it often discards without a message |
| code 100 with TLS | certificate: own issuer without `CertificateFile`, expired, or `Host` is not in the certificate |
| code 101 or 102 on connecting | TLS port without `UseTLS`, plain-text port with `UseTLS`, or a web server on the port |
