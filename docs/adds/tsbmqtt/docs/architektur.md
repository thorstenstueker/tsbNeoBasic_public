# Architektur

```text
Programm ──► TsbMqttClient ──► TsbMqttSocket (SSLSocket) ──► Broker
                │   ▲  └─────► TsbMqttTimer (alle 250 ms: Fristen, PING, neu verbinden)
                │   └── WeakRef von Socket und Timer: sie halten den Client nicht am Leben
                ├── TsbMqttOutgoing()      unbestätigte Nachrichten, in Sendereihenfolge
                └── TsbMqttSubscription()  Abonnements und Abmeldungen
```

## Zustände

```text
Disconnected ──Connect──► Connecting ──Anmeldung angenommen──► Connected
     ▲                        │                                   │
     │ Disconnect,            │ Fehler                            │ Abbruch
     │ Anmeldung abgelehnt    ▼                                   ▼
     └─────────────── WaitingToReconnect ◄────────────────────────┘
```

## Empfang

Der Socket liefert Stücke beliebiger Größe. Sie werden gesammelt, bis die Länge aus dem Paketkopf erreicht
ist, und erst dann verbunden; große Nachrichten werden so nicht immer wieder kopiert. Ruft das Programm in
einem Ereignis `App.DoEvents` auf, werden neue Daten nur angehängt; die äußere Schleife arbeitet sie danach
in der richtigen Reihenfolge ab. Eine Ausnahme im Ereignis des Programms hält den Empfang nicht an.

## Zustellung

| QoS | Senden | Empfangen |
|---|---|---|
| 0 | PUBLISH | Ereignis |
| 1 | PUBLISH → PUBACK → `Published` | Ereignis, danach PUBACK |
| 2 | PUBLISH → PUBREC → PUBREL → PUBCOMP → `Published` | Kennung merken, Ereignis, PUBREC; PUBREL → Kennung vergessen, PUBCOMP. Wiederholungen derselben Kennung lösen kein zweites Ereignis aus |

Die Bestätigung geht erst nach dem Ereignis hinaus. Endet das Programm mitten im Ereignis, schickt der Broker
die Nachricht bei behaltener Sitzung noch einmal.

**Nach einer neuen Verbindung:** Kennt der Broker die Sitzung noch, wird mit derselben Kennung und dem
DUP-Merkmal wiederholt, nach PUBREC nur noch PUBREL. Kennt er sie nicht mehr, werden alle offenen
Nachrichten neu gesendet und alle Filter neu abonniert.

## Verbindungsprüfung

Nach 90 % von `KeepAlive` ohne Verkehr in einer der beiden Richtungen geht ein PING hinaus. Kommt keine Antwort
in der halben `KeepAlive`-Zeit (mindestens 5, höchstens 30 Sekunden), gilt die Verbindung als abgerissen.
