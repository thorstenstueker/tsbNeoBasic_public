# Test

```sh
tests/run-tests.sh
```

Takes about 20 seconds. The parts run simultaneously, each with a time limit. Needed are the compiler,
Mosquitto 2.x with `mosquitto_pub`, `mosquitto_sub`, `mosquitto_passwd`, plus Python 3 and OpenSSL. Paths via
`TSBNEOBASIC` and `MOSQUITTO`; Windows build with `TARGET=windows-x64 RUNNER=wine`.

| Part | Content | Checks |
|---|---|---:|
| `rules` | filters and topics (examples of the standard, 4.7), limits, wrong calls, queue | 57 |
| `broker` | against Mosquitto: QoS 0–2, all 256 byte values, 0 to 3 000 000 bytes including the limits of the length field, 900 messages per QoS in order, upper/lower case, retain, last will, connection loss and reconnection, kept session, duplicate `ClientID`, calls in events, exception in an event, thread | 111 |
| `tls` | own issuer, unknown issuer, wrong host name, wrong password, plain text on the TLS port | 8 |
| `fault` | against `tests/fault_broker.py`: 30 sequences | 43 |
| `cross` | 1.5 MB of random data from and to `mosquitto_pub`/`mosquitto_sub`, byte for byte identical | 2 directions |
| `kinds`, `example` | console, desktop, web and all examples compile without warning; the console example runs | – |

`tests/fault_broker.py` is a small server of its own, using only the Python standard library and no code of the
module. It checks every packet of the client strictly (CONNECT field by field, repetitions with DUP, PUBREL, PING,
order, at most 20 in transit) and deliberately sends wrong things: data byte by byte, 5000 messages in
one piece, duplicate QoS 2 messages, invalid lengths, a 256 MB announcement, wrong identifiers, a
web server response, silence.

## Results on 2026-12-24

| System | Result |
|---|---|
| Linux x64, tsbNeoBasic 27.1.0, Mosquitto 2.1.4 | everything passed |
| Windows x64 under Wine, same state | everything passed |
| Linux arm64, Linux armhf, macOS arm64 | only compiled |

## Found and fixed during development

| Finding | Fix |
|---|---|
| A message above the broker's limit led to a new attempt **every second** | the waiting time is only reset after 30 seconds of stable connection |
| A web server on the port was only recognized after `ConnectTimeout` | the first byte of the answer is checked immediately |
| A dropped client persisted along with its connection (`AddHandler` with `WeakAddressOf` keeps the object alive, tsbNeoBasic B-34) | own classes for socket and timer with `WeakRef` |
