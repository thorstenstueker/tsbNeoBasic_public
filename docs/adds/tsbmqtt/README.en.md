# tsbMQTT

MQTT client for tsbNeoBasic: send and receive measured values, switch devices, connect programs.
MQTT 3.1.1 over TCP or TLS, QoS 0, 1 and 2. Pure tsbNeoBasic source code to insert into a
project, without a library next to the program.

| Folder/file | Content |
|---|---|
| `Mqtt/` | the files for the program project, short guide in `Mqtt/README.en.md` |
| `Mqtt/MqttTest.tsbnbproj`, `Mqtt/Test/` | test program (does not belong in the program project) |
| `docs/` | **documentation**, entry point in `docs/README.en.md`; examples in `docs/beispiel/` |
| `tests/run-tests.sh`, `tests/fault_broker.py` | test against Eclipse Mosquitto and against its own test server |
| `ROADMAP.md` | status, decisions, open points |

Version 27.0.0 (since 2026-12-30, previously 1.0.0), status 2026-12-24. Verified with tsbNeoBasic 27.1.0 (Linux x64, Windows x64 under Wine)
and Mosquitto 2.1.4. Released on 2026-12-24.
