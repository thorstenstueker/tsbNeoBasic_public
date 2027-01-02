# tsbMQTT – documentation

Version 27.0.0 (since 2026-12-30, previously 1.0.0), status 2026-12-24, verified with tsbNeoBasic 27.1.0 (Linux x64, Windows x64 under Wine)
and Eclipse Mosquitto 2.1.4.

## What is MQTT?

MQTT is a simple method by which devices and programs exchange messages. In the middle
there is a **broker** (a server, e.g. Mosquitto). Whoever has something to report sends it under a
**topic** to the broker. Whoever is interested **subscribes** to the topic and gets every
message. Senders and receivers do not need to know each other.

```text
ESP32 in boiler room ── haus/heizraum/temperatur = 21.5 ──► Broker ──► window on the PC
                                                                  ├──► web page
                                                                  └──► database program
```

| Term | Meaning |
|---|---|
| Topic | name with levels, separated by `/`: `haus/heizraum/temperatur`. **Upper and lower case matter** |
| Filter | topic when subscribing, also with wildcards: `+` stands for exactly one level, `#` for all further ones (only at the end) |
| QoS | delivery guarantee: 0 = without acknowledgment, 1 = at least once, 2 = exactly once |
| Retain | the broker remembers the last message of the topic; new subscribers get it immediately |
| Last will | message that the broker sends if the connection breaks off without a disconnect |
| Session | subscriptions and waiting messages that the broker keeps beyond the disconnect on request |

## Prerequisites

| What | Prerequisite |
|---|---|
| tsbNeoBasic | verified with 27.1.0; older versions not verified |
| Project type | console, desktop, web |
| Broker | any with MQTT 3.1.1 (Mosquitto, EMQX, HiveMQ …); verified with Mosquitto 2.1.4 |

For ESP32 projects tsbNeoBasic has its own built-in class `MQTTClient`. tsbMQTT is the
counterpart for the computer; both understand each other via the broker.

## Contents

| File | Content |
|---|---|
| [einbinden.en.md](einbinden.en.md) | integration, first connection, console, window, web, threads |
| [referenz.en.md](referenz.en.md) | all properties, methods, events, constants |
| [beispiele.en.md](beispiele.en.md) | ready examples and common tasks |
| [fehler.en.md](fehler.en.md) | error codes, connection loss, troubleshooting |
| [sicherheit.en.md](sicherheit.en.md) | TLS, login, what the program must observe |
| [architektur.en.md](architektur.en.md) | structure and sequence |
| [grenzen.en.md](grenzen.en.md) | what is missing, behavior in edge cases |
| [test.en.md](test.en.md) | what has been verified and how |
