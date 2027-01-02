# Architecture

```text
Program  ──► TsbMqttClient ──► TsbMqttSocket (SSLSocket) ──► Broker
                │   ▲  └─────► TsbMqttTimer (every 250 ms: deadlines, PING, reconnect)
                │   └── WeakRef from socket and timer: they do not keep the client alive
                ├── TsbMqttOutgoing()      unacknowledged messages, in send order
                └── TsbMqttSubscription()  subscriptions and unsubscriptions
```

## States

```text
Disconnected ──Connect──► Connecting ──login accepted────────► Connected
     ▲                        │                                   │
     │ Disconnect,            │ error                             │ connection lost
     │ login rejected         ▼                                   ▼
     └─────────────── WaitingToReconnect ◄────────────────────────┘
```

## Receiving

The socket delivers chunks of any size. They are collected until the length from the packet header is reached,
and only then joined; this way large messages are not copied over and over. If the program calls
`App.DoEvents` inside an event, new data are only appended; the outer loop then processes them
in the correct order. An exception in the program's event does not stop receiving.

## Delivery

| QoS | Sending | Receiving |
|---|---|---|
| 0 | PUBLISH | event |
| 1 | PUBLISH → PUBACK → `Published` | event, then PUBACK |
| 2 | PUBLISH → PUBREC → PUBREL → PUBCOMP → `Published` | remember the identifier, event, PUBREC; PUBREL → forget the identifier, PUBCOMP. Repetitions of the same identifier do not raise a second event |

The acknowledgment only goes out after the event. If the program ends in the middle of the event, the broker sends
the message again if the session is kept.

**After a new connection:** if the broker still knows the session, messages are repeated with the same identifier and the
DUP flag, after PUBREC only PUBREL. If it no longer knows it, all open
messages are sent anew and all filters are subscribed anew.

## Connection check

After 90 % of `KeepAlive` without traffic in one of the two directions a PING goes out. If no answer arrives
within half the `KeepAlive` time (at least 5, at most 30 seconds), the connection is considered broken.
