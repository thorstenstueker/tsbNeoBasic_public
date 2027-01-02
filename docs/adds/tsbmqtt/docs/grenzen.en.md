# Limits

## Not included

| What | Way around |
|---|---|
| MQTT 5 (properties, expiry times, reason codes, shared subscriptions) | common brokers also speak 3.1.1 |
| MQTT over WebSocket (`ws://`, `wss://`) | use TCP or TLS |
| Login with a client certificate | user name and password over TLS |
| Queue on disk | waiting messages are lost when the program ends; store important things yourself until `Published` arrives |
| A broker of its own | Mosquitto or similar |

## Behavior in edge cases

- **Exactly once (QoS 2)** holds across a connection loss only with `CleanSession = False` and
  as long as the same program is running. If the broker forgets the session, the client sends open messages
  anew: duplicates are then possible, lost ones not.
- **Size limit of the broker:** MQTT 3.1.1 cannot report "too large", the broker simply disconnects. A message that is too
  large with QoS 1 or 2 stays in the queue and causes the disconnect again after every connect,
  with growing pauses up to `ReconnectMax`. Remedy: `Disconnect` and `ClearPending`.
- **Congested network:** messages with QoS 0 are handed to the socket immediately. Whoever sends faster than
  the network transmits fills the memory. For large volumes use QoS 1 (`MaxInflight` throttles).
- **Clocks:** deadlines are checked four times per second.
- **Blocked program:** if no event loop runs for a long time, no PING goes out, and the broker
  disconnects after one and a half times `KeepAlive`.

## Not verified

macOS, Linux ARM (only compiled); mobile projects and libraries (only with `check`); brokers other than
Mosquitto; continuous operation over days.
