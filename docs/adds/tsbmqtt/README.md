# tsbMQTT

MQTT-Client für tsbNeoBasic: Messwerte senden und empfangen, Geräte schalten, Programme verbinden.
MQTT 3.1.1 über TCP oder TLS, QoS 0, 1 und 2. Reiner tsbNeoBasic-Quelltext zum Einfügen in ein
Projekt, ohne Bibliothek neben dem Programm.

| Ordner/Datei | Inhalt |
|---|---|
| `Mqtt/` | die Dateien für das Programm-Projekt, Kurzanleitung in `Mqtt/README.md` |
| `Mqtt/MqttTest.tsbnbproj`, `Mqtt/Test/` | Testprogramm (gehört nicht ins Programm-Projekt) |
| `docs/` | **Dokumentation**, Einstieg in `docs/README.md`; Beispiele in `docs/beispiel/` |
| `tests/run-tests.sh`, `tests/fault_broker.py` | Test gegen Eclipse Mosquitto und gegen einen eigenen Prüf-Server |
| `ROADMAP.md` | Stand, Entscheidungen, offene Punkte |

Version 27.0.0 (seit 2026-12-30, vorher 1.0.0), Stand 2026-12-24. Geprüft mit tsbNeoBasic 27.1.0 (Linux x64, Windows x64 unter Wine)
und Mosquitto 2.1.4. Freigegeben am 2026-12-24.
