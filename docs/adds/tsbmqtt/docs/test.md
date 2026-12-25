# Test

```sh
tests/run-tests.sh
```

Dauer etwa 20 Sekunden. Die Teile laufen gleichzeitig, jeder mit Zeitlimit. Gebraucht werden der Compiler,
Mosquitto 2.x mit `mosquitto_pub`, `mosquitto_sub`, `mosquitto_passwd`, dazu Python 3 und OpenSSL. Pfade über
`TSBNEOBASIC` und `MOSQUITTO`; Windows-Build mit `TARGET=windows-x64 RUNNER=wine`.

| Teil | Inhalt | Prüfungen |
|---|---|---:|
| `rules` | Filter und Themen (Beispiele der Norm, 4.7), Grenzen, falsche Aufrufe, Warteschlange | 57 |
| `broker` | gegen Mosquitto: QoS 0–2, alle 256 Bytewerte, 0 bis 3 000 000 Bytes samt den Grenzen des Längenfelds, 900 Nachrichten je QoS in Reihenfolge, Groß/Klein, Retain, Testament, Abbruch und Wiederverbinden, behaltene Sitzung, doppelte `ClientID`, Aufrufe in Ereignissen, Ausnahme im Ereignis, Thread | 111 |
| `tls` | eigener Aussteller, unbekannter Aussteller, falscher Rechnername, falsches Passwort, Klartext auf dem TLS-Port | 8 |
| `fault` | gegen `tests/fault_broker.py`: 30 Abläufe | 43 |
| `cross` | 1,5 MB Zufallsdaten von und zu `mosquitto_pub`/`mosquitto_sub`, Byte für Byte gleich | 2 Richtungen |
| `kinds`, `example` | Konsole, Desktop, Web und alle Beispiele übersetzen ohne Warnung; das Konsolenbeispiel läuft | – |

`tests/fault_broker.py` ist ein eigener kleiner Server, nur mit der Python-Standardbibliothek und ohne Code des
Moduls. Er prüft jedes Paket des Clients streng (CONNECT Feld für Feld, Wiederholungen mit DUP, PUBREL, PING,
Reihenfolge, höchstens 20 unterwegs) und schickt absichtlich Falsches: Daten Byte für Byte, 5000 Nachrichten in
einem Stück, doppelte QoS-2-Nachrichten, ungültige Längen, 256-MB-Ankündigung, falsche Kennungen, eine
Webserver-Antwort, Schweigen.

## Ergebnisse am 2026-12-24

| System | Ergebnis |
|---|---|
| Linux x64, tsbNeoBasic 27.1.0, Mosquitto 2.1.4 | alles bestanden |
| Windows x64 unter Wine, gleicher Stand | alles bestanden |
| Linux arm64, Linux armhf, macOS arm64 | nur übersetzt |

## In der Entwicklung gefunden und behoben

| Fund | Behebung |
|---|---|
| Eine Nachricht über der Grenze des Brokers führte zu einem neuen Versuch **jede Sekunde** | Wartezeit wird erst nach 30 Sekunden stabiler Verbindung zurückgesetzt |
| Ein Webserver auf dem Port wurde erst nach `ConnectTimeout` erkannt | das erste Byte der Antwort wird sofort geprüft |
| Ein fallengelassener Client blieb samt Verbindung bestehen (`AddHandler` mit `WeakAddressOf` hält das Objekt fest, tsbNeoBasic B-34) | eigene Klassen für Socket und Timer mit `WeakRef` |
