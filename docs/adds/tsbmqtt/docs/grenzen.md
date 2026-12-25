# Grenzen

## Nicht enthalten

| Was | Ausweg |
|---|---|
| MQTT 5 (Eigenschaften, Ablaufzeiten, Gründe, geteilte Abonnements) | gängige Broker sprechen auch 3.1.1 |
| MQTT über WebSocket (`ws://`, `wss://`) | TCP oder TLS verwenden |
| Anmeldung mit Client-Zertifikat | Benutzername und Passwort über TLS |
| Warteschlange auf der Platte | wartende Nachrichten gehen verloren, wenn das Programm endet; Wichtiges selbst speichern, bis `Published` kommt |
| ein eigener Broker | Mosquitto o. ä. |

## Verhalten in Grenzfällen

- **Genau einmal (QoS 2)** gilt über einen Verbindungsabbruch hinweg nur mit `CleanSession = False` und
  solange dasselbe Programm läuft. Vergisst der Broker die Sitzung, sendet der Client offene Nachrichten
  neu: Doppelte sind dann möglich, verlorene nicht.
- **Größengrenze des Brokers:** MQTT 3.1.1 kann „zu groß“ nicht melden, der Broker trennt einfach. Eine zu
  große Nachricht mit QoS 1 oder 2 bleibt in der Warteschlange und führt nach jedem Verbinden wieder zum Abbruch,
  mit wachsenden Pausen bis `ReconnectMax`. Abhilfe: `Disconnect` und `ClearPending`.
- **Verstopftes Netz:** Nachrichten mit QoS 0 werden sofort an den Socket gegeben. Wer schneller sendet als
  das Netz überträgt, füllt den Speicher. Bei großen Mengen QoS 1 verwenden (`MaxInflight` bremst).
- **Uhren:** Fristen werden viermal je Sekunde geprüft.
- **Blockiertes Programm:** Läuft lange keine Ereignisschleife, geht kein PING hinaus, und der Broker
  trennt nach dem Eineinhalbfachen von `KeepAlive`.

## Nicht geprüft

macOS, Linux ARM (nur übersetzt); Mobile-Projekte und Bibliotheken (nur mit `check`); andere Broker als
Mosquitto; Dauerbetrieb über Tage.
