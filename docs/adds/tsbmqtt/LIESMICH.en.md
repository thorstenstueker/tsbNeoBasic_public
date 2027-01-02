# tsbmqtt – MQTT client for tsbNeoBasic (prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.0.0) · verified with tsbNeoBasic 27.1.0 · Project types: console, desktop, web

`TsbMqttClient` sends and receives messages via an MQTT broker (Mosquitto and others): MQTT 3.1.1, QoS 0, 1, 2,
TLS, last will, retained messages, persistent sessions, automatic reconnection. Pure
tsbNeoBasic source code.

## Integration

Put the folder `tsbmqtt/` into the project folder (next to the `.tsbnbproj`). tsbNeoBasic compiles every
`.tsbnb` file below the project folder automatically. All six files in `Mqtt/` must always be in the
project.

## Dependencies

- **Requires:** nothing. Gets along with all other Adds.

## Documentation

| File | Content |
|---|---|
| `docs/README.en.md` | entry point: what is MQTT, terms |
| `docs/einbinden.en.md` | first connection, console, window, web, threads |
| `docs/referenz.en.md` | all classes and members |
| `docs/beispiele.en.md` | examples; programs in `docs/beispiel/` (`.tsbnb.txt`) |
| `docs/fehler.en.md`, `docs/sicherheit.en.md`, `docs/grenzen.en.md` | error codes and troubleshooting, security, limits |
| `docs/architektur.en.md`, `docs/test.en.md` | structure, verification |
| `ROADMAP.md` | status, decisions, open points |

In this package the examples are named `.tsbnb.txt` (in the documentation: `.tsbnb`), so that they are not compiled
into the program.

Note for AI assistants: before writing code with `TsbMqttClient`, read `docs/referenz.en.md` and `docs/einbinden.en.md`. Common
mistakes: client only in a local variable, `Error` not handled, topics compared with `=` (does not distinguish
upper and lower case; use `TopicMatches`), `ConnectAndWait`/`Flush` inside an event of the client.

Not included: test program, test scripts, project files (see source folder `tsbMQTT`).
