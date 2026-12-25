# BanaapSPI – Dokumentation

Stand: 2026-12-14

BanaapSPI stellt die Pin-Funktionen (Pin-Multiplexer) und die GPIO-Pins des Allwinner R40 ein
(Banana Pi M2 Ultra / M2 Berry). Es ersetzt das Rust-Projekt `banane-spi-setter`:

- das Kommandozeilenprogramm **`BanaapSPI`** ersetzt `pin_multiplexer_cli`,
- der Ordner **`BananaPiR40GPIO/`** ist eine Bibliothek in tsbNeoBasic-Quelltext, die in andere
  Projekte eingelegt wird. Sie enthält die Funktionen von `bpi_gpio_ctrl` und
  `pin_multiplexer_lib`.

Hauptzweck: beim Booten die Pins PC0 … PC2 auf SPI0 umschalten.

---

## Inhalt

1. [Projektaufbau](#1-projektaufbau)
2. [Voraussetzungen](#2-voraussetzungen)
3. [Bauen und Installieren](#3-bauen-und-installieren)
4. [Kommandozeile](#4-kommandozeile)
5. [Start beim Booten (systemd)](#5-start-beim-booten-systemd)
6. [Bibliothek BananaPiR40GPIO](#6-bibliothek-bananapir40gpio)
7. [Pin-Nummern und Pinnamen](#7-pin-nummern-und-pinnamen)
8. [Funktionstabellen](#8-funktionstabellen)
9. [Technischer Hintergrund](#9-technischer-hintergrund)
10. [Umstellung vom Rust-Original](#10-umstellung-vom-rust-original)
11. [Fehlersuche](#11-fehlersuche)
12. [Bekannte Einschränkungen und offene Punkte](#12-bekannte-einschränkungen-und-offene-punkte)

---

## 1. Projektaufbau

```
BanaapSPI/
├── BanaapSPI.tsbnbproj        Projektdatei (Konsolenprogramm)
├── App.tsbnb                  Kommandozeile: set, get, list, help
├── BananaPiR40GPIO/           Bibliothek zum Einlegen in andere Projekte
│   ├── R40Pins.tsbnb          Modul: Pinnummern, Pinnamen, Funktionstabellen, BCM-Umrechnung
│   ├── R40Gpio.tsbnb          Klasse: Registerzugriff über /dev/mem
│   └── README.md              Kurzanleitung der Bibliothek
├── tools/package.sh           baut dist/tsbbananapi.zip (Bibliothek als Prelude-Erweiterung)
├── tools/LIESMICH-tsbbananapi.md  Vorlage der LIESMICH.md im Paket
├── dist/                      tsbbananapi.zip und SHA256SUMS – nicht von Hand ändern
├── DOKUMENTATION.md           diese Datei
├── ROADMAP.md                 offene Punkte, gefundene Fehler mit Bewertung
└── banane-spi-setter/         das alte Rust-Projekt (nur als Referenz)
```

`banane-spi-setter/` gehört nicht zum Programm: Es enthält keine `.tsbnb`-Dateien und wird nicht
mitkompiliert. Es kann nach erfolgreicher Umstellung entfernt werden.

---

## 2. Voraussetzungen

**Zum Bauen** (auf dem Entwicklungsrechner):
- tsbNeoBasic (Kommandozeile `tsbneobasic` oder die IDE)

**Auf dem Board:**
- Banana Pi mit Allwinner R40 (M2 Ultra / M2 Berry), 32-Bit-ARM-Linux (armhf), z. B. Debian 11
- glibc 2.28 oder neuer (Debian 11 hat 2.31)
- **root-Rechte** (oder die Capability `CAP_SYS_RAWIO`) für den Zugriff auf `/dev/mem`
- `/dev/mem` darf vom Kernel nicht gesperrt sein (beim alten Rust-Programm war es das auch nicht)

Weitere Bibliotheken, Laufzeitumgebungen oder Dateien sind **nicht** nötig. Das Programm benutzt
nur die C-Bibliothek des Systems (`libc`), die auf jedem Linux vorhanden ist (siehe
[9.3](#93-warum-declares)).

---

## 3. Bauen und Installieren

### 3.1 Prüfen

```sh
tsbneobasic check BanaapSPI.tsbnbproj
```

### 3.2 Für das Board bauen (Cross-Compiling)

```sh
tsbneobasic build BanaapSPI.tsbnbproj --target linux-armhf
```

Der Code wird für den Cortex-A7 übersetzt (die CPU des R40). Docker, `cross` oder ein
ARM-GCC wie beim Rust-Projekt werden nicht gebraucht.

### 3.3 Auf das Board kopieren

Das erzeugte Programm `BanaapSPI` auf das Board kopieren, z. B. nach `/root/BanaapSPI/`, und
ausführbar machen:

```sh
scp BanaapSPI root@<board>:/root/BanaapSPI/
ssh root@<board> chmod +x /root/BanaapSPI/BanaapSPI
```

Es ist eine einzelne Datei; neben dem Programm muss nichts liegen.

---

## 4. Kommandozeile

```
BanaapSPI set --<pin> <funktion> [--<pin> <funktion> …]
BanaapSPI get [PORT]
BanaapSPI list [PORT]
BanaapSPI help
```

`set` und `get` brauchen root-Rechte, `list` und `help` nicht.

### 4.1 `set` – Pin-Funktionen setzen

```sh
BanaapSPI set --pc0 SPI0_MOSI --pc1 SPI0_MISO --pc2 SPI0_CLK
```

Ausgabe bei Erfolg:

```
Setup Mux Pins: Finished successfully
```

- `--<pin>`: Pinname von `pa0` bis `pi31`, Groß-/Kleinschreibung egal (`--pc0`, `--PC0`).
- `<funktion>`: Name einer Funktion dieses Pins (siehe `list` und [Kapitel 8](#8-funktionstabellen)).
  - Groß-/Kleinschreibung egal: `spi0_mosi` = `SPI0_MOSI`
  - `-` statt `_` erlaubt: `SPI0-MOSI`
  - immer möglich: `INPUT`, `OUTPUT`, `IODisable` (auch `IO_DISABLE`)
  - oder direkt der Moduswert `0` … `7`
- Beliebig viele Pin/Funktion-Paare in einem Aufruf.
- **Erst werden alle Argumente geprüft, dann geschrieben.** Ist ein Argument falsch, wird kein
  einziges Register verändert.

Fehlermeldungen (Exitcode 2, nichts wird geschrieben):

| Meldung | Ursache |
|---|---|
| `expected --<pin>, got: …` | Argument beginnt nicht mit `--` |
| `unknown pin: …` | kein gültiger Pinname (PA0 … PI31) |
| `missing function for …` | nach dem Pin fehlt die Funktion |
| `invalid value '…' for '…'` + `possible values: …` | der Pin hat diese Funktion nicht; die möglichen Werte werden aufgelistet |

### 4.2 `get` – aktuellen Zustand eines Ports anzeigen

```sh
BanaapSPI get C
```

Liest für alle 32 Pins des Ports den eingestellten Modus und den Pegel aus den Registern:

```
PC0: 3 SPI0_MOSI  level 0
PC1: 3 SPI0_MISO  level 0
PC2: 3 SPI0_CLK  level 0
PC3: 1 OUTPUT  level 1
…
PC25: 7 IODisable  level 0
```

Spalten: Pinname, Moduswert (0 … 7), Name des Modus (`Reserved`, wenn für diesen Wert keine
Funktion bekannt ist), Pegel des Datenregisters (0/1).

`PORT` ist ein Buchstabe `A` … `I` (Groß-/Kleinschreibung egal). Ohne Angabe gilt **Port C**.

### 4.3 `list` – mögliche Funktionen eines Ports anzeigen

```sh
BanaapSPI list C
```

```
--pc0: INPUT, OUTPUT, NWE, SPI0_MOSI, IODisable
--pc1: INPUT, OUTPUT, NALE, SPI0_MISO, IODisable
…
```

Liest keine Register, braucht daher kein root. Ohne Angabe gilt Port C.

### 4.4 `help`

`help`, `--help` oder `-h` zeigen die Kurzhilfe. Ein Aufruf ohne Argumente zeigt sie ebenfalls
(mit Exitcode 2).

### 4.5 Exitcodes

| Code | Bedeutung |
|---|---|
| 0 | Erfolg |
| 1 | Laufzeitfehler, z. B. `/dev/mem` nicht zu öffnen (kein root) – Meldung `error: …` auf stderr |
| 2 | Bedienfehler: unbekannter Befehl, Pin, Port oder Funktion; fehlende Argumente |

Fehlermeldungen gehen nach **stderr**, normale Ausgaben nach **stdout**.

---

## 5. Start beim Booten (systemd)

Die vorhandene Datei `spi-mux-pin-setup.service` wird nur im Pfad geändert; die Parameter
bleiben gleich:

```ini
[Unit]
Description=Set Mux Pin on Boot

[Service]
ExecStart=/root/BanaapSPI/BanaapSPI set --pc0 SPI0_MOSI --pc1 SPI0_MISO --pc2 SPI0_CLK
Type=simple
Restart=always
RestartSec=10
User=root

[Install]
WantedBy=multi-user.target
```

Einrichten bzw. nach der Änderung neu laden:

```sh
cp spi-mux-pin-setup.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now spi-mux-pin-setup.service
systemctl status spi-mux-pin-setup.service
journalctl -u spi-mux-pin-setup.service
```

Hinweis: Mit `Type=simple` und `Restart=always` startet systemd das Programm nach dem Beenden
alle 10 Sekunden neu und setzt die Pins jedes Mal erneut. Das war beim Original genauso und
schadet nicht. Wer das nur einmal beim Booten möchte, kann `Type=oneshot` und
`RemainAfterExit=yes` verwenden und `Restart`/`RestartSec` entfernen (Vorschlag, nicht
umgesetzt).

---

## 6. Bibliothek BananaPiR40GPIO

### 6.1 Einbinden

**Als Paket (wie tsbsqlite, tsbpostgres):** `dist/tsbbananapi.zip` im Projektordner (neben der
`.tsbnbproj`) entpacken. Es entsteht der Ordner `tsbbananapi/` mit dem Quelltext, dieser
Dokumentation und `LIESMICH.md`. Neue Version: Ordner löschen, neue Zip entpacken, neu bauen. Das
Paket wird mit `tools/package.sh` neu gebaut.

**Oder von Hand:** den ganzen Ordner `BananaPiR40GPIO/` in den Projektordner eines anderen
tsbNeoBasic-Projekts kopieren. Nicht beides zugleich, sonst sind `R40Pins` und `R40Gpio` doppelt
vorhanden. Alle `.tsbnb`-Dateien in Unterordnern gehören automatisch zum Projekt. Das Projekt muss
für `linux-armhf` gebaut werden und als root laufen.

### 6.2 Modul `R40Pins`

Reine Umrechnungen und Tabellen, **ohne** Hardwarezugriff (läuft auch ohne root).

**Konstanten**

| Name | Wert | Bedeutung |
|---|---|---|
| `ModeInput` | 0 | Eingang |
| `ModeOutput` | 1 | Ausgang |
| `ModeIODisable` | 7 | Pin abgeschaltet |
| `LevelLow` | 0 | Pegel low |
| `LevelHigh` | 1 | Pegel high |
| `PortCount` | 9 | Ports A … I |
| `PinCount` | 288 | 9 × 32 Pinnummern |

**Methoden**

| Methode | Beschreibung |
|---|---|
| `PinNumber(wantedName As String) As Integer` | `"PC2"` → 66. Liefert **-1** bei ungültigem Namen. Groß-/Kleinschreibung und Leerzeichen außen egal. |
| `PinName(pin As Integer) As String` | 66 → `"PC2"`. `OutOfBoundsException` außerhalb 0 … 287. |
| `RpiBcmToBananaPin(bcm As Integer) As Integer` | Raspberry-Pi-BCM-Nummer → R40-Pinnummer (Tabelle in [7.2](#72-raspberry-pi-bcm-nummern)). `InvalidArgumentException` bei nicht unterstützter Nummer. |
| `FunctionNames(pin As Integer) As String()` | Die 8 Modusnamen eines Pins; Index = Moduswert. `""` = reserviert/unbekannt. Index 0 = `INPUT`, 1 = `OUTPUT`, 2 … 6 = Sonderfunktionen, 7 = `IODisable`. |
| `FunctionMode(pin As Integer, pinFunction As String) As Integer` | Moduswert (0 … 7) zu einem Funktionsnamen dieses Pins, sonst **-1**. Groß-/Kleinschreibung egal, `-` statt `_` erlaubt, `"0"` … `"7"` werden direkt übernommen, `IO_DISABLE` = `IODisable`. |

### 6.3 Klasse `R40Gpio`

Greift über `/dev/mem` direkt auf die GPIO-Register zu.

| Mitglied | Beschreibung |
|---|---|
| `Constructor()` | Öffnet `/dev/mem` und blendet den GPIO-Registerblock ein (0x01C20000, 4 KB). `IOException` mit Systemfehlertext, wenn das nicht geht (meist: kein root). `PlatformNotSupportedException` auf anderen Systemen als Linux. |
| `Close()` | Hebt das Einblenden auf und schließt `/dev/mem`. **Die Pins behalten ihre Einstellung.** Wird beim Freigeben des Objekts automatisch aufgerufen; mehrfaches Aufrufen schadet nicht. |
| `IsOpen As Boolean` (nur lesen) | `True` bis `Close` aufgerufen wurde. |
| `SetPinMode(pin As Integer, mode As Integer)` | Setzt den Modus 0 … 7. Andere Pins im selben Register bleiben unverändert. |
| `PinMode(pin As Integer) As Integer` | Liest den Modus 0 … 7. |
| `SetFunction(pin As Integer, pinFunction As String)` | Setzt den Modus über den Namen, z. B. `"SPI0_MOSI"`. Regeln wie `R40Pins.FunctionMode`. |
| `FunctionName(pin As Integer) As String` | Name des aktuellen Modus (`""` bei reserviertem Modus). |
| `SetLevel(pin As Integer, newLevel As Integer)` | Setzt den Pegel 0/1 (wirkt nur, wenn der Pin auf `ModeOutput` steht). |
| `Level(pin As Integer) As Integer` | Liest den Pegel 0/1 aus dem Datenregister. |

**Exceptions**

| Exception | Wann |
|---|---|
| `IOException` | `/dev/mem` lässt sich nicht öffnen oder einblenden (`ErrorNumber` = errno) |
| `PlatformNotSupportedException` | nicht Linux |
| `OutOfBoundsException` | Pinnummer außerhalb 0 … 287 |
| `InvalidArgumentException` | Modus nicht 0 … 7, Pegel nicht 0/1, unbekannter Funktionsname, nicht unterstützte BCM-Nummer |
| `NilObjectException` | Zugriff nach `Close` |

### 6.4 Beispiele

**SPI0 auf PC0 … PC2 legen** (entspricht `BanaapSPI set …`):

```basic
Dim gpio As New R40Gpio
gpio.SetFunction(R40Pins.PinNumber("PC0"), "SPI0_MOSI")
gpio.SetFunction(R40Pins.PinNumber("PC1"), "SPI0_MISO")
gpio.SetFunction(R40Pins.PinNumber("PC2"), "SPI0_CLK")
gpio.Close
```

**Ausgang über die Raspberry-Pi-Nummer schalten** (entspricht `set_gpio.py`):

```basic
Dim gpio As New R40Gpio
Dim pin As Integer = R40Pins.RpiBcmToBananaPin(22)   // BCM 22 = PH25
gpio.SetPinMode(pin, R40Pins.ModeOutput)
gpio.SetLevel(pin, R40Pins.LevelHigh)
gpio.Close
```

**Eingang lesen**:

```basic
Dim gpio As New R40Gpio
Dim pin As Integer = R40Pins.RpiBcmToBananaPin(17)   // BCM 17 = PI20
gpio.SetPinMode(pin, R40Pins.ModeInput)
If gpio.Level(pin) = R40Pins.LevelHigh Then Print "Taster gedrückt"
gpio.Close
```

**Mit Fehlerbehandlung**:

```basic
Try
  Dim gpio As New R40Gpio
  gpio.SetFunction(R40Pins.PinNumber("PC0"), "SPI0_MOSI")
  gpio.Close
Catch e As IOException
  StdErr.WriteLine("kein Zugriff auf die Register (root?): " + e.Message)
Catch e As InvalidArgumentException
  StdErr.WriteLine(e.Message)
End Try
```

---

## 7. Pin-Nummern und Pinnamen

### 7.1 Schema

```
Pinnummer = Port × 32 + Index        Port: A = 0, B = 1, … I = 8
```

Beispiele: PA0 = 0, PB3 = 35, PC0 = 64, PC2 = 66, PH25 = 249, PI20 = 276.

Diese Nummern sind dieselben wie im Linux-Kernel (sysfs/gpiod) und im Rust-Original
(„banana bcm“).

### 7.2 Raspberry-Pi-BCM-Nummern

`R40Pins.RpiBcmToBananaPin` rechnet die BCM-Nummern des Raspberry-Pi-kompatiblen 40-Pin-Steckers
um (Tabelle aus `bpi_gpio_ctrl`). Die Spalte „Stecker-Pin“ ist die physische Position am 40-Pin-
Stecker nach Raspberry-Pi-Belegung.

| BCM | Stecker-Pin | R40-Pin | Nummer |
|---|---|---|---|
| 0 | 27 | PI1 | 257 |
| 1 | 28 | PI0 | 256 |
| 2 | 3 | PB21 | 53 |
| 3 | 5 | PB20 | 52 |
| 4 | 7 | PB3 | 35 |
| 5 | 29 | PH0 | 224 |
| 6 | 31 | PH1 | 225 |
| 7 | 26 | PH24 | 248 |
| 8 | 24 | PC23 | 87 |
| 9 | 21 | PC1 | 65 |
| 10 | 19 | PC0 | 64 |
| 11 | 23 | PC2 | 66 |
| 12 | 32 | PD20 | 116 |
| 13 | 33 | PH2 | 226 |
| 14 | 8 | PI18 | 274 |
| 15 | 10 | PI19 | 275 |
| 16 | 36 | PH7 | 231 |
| 17 | 11 | PI20 | 276 |
| 18 | 12 | PI17 | 273 |
| 19 | 35 | PH3 | 227 |
| 20 | 38 | PH6 | 230 |
| 21 | 40 | PH5 | 229 |
| 22 | 15 | PH25 | 249 |
| 23 | 16 | PI16 | 272 |
| 24 | 18 | PH26 | 250 |
| 25 | 22 | PH27 | 251 |
| 26 | 37 | PH4 | 228 |
| 27 | 13 | PI21 | 277 |

Die SPI0-Pins am Stecker: MOSI = Stecker-Pin 19 (PC0), MISO = 21 (PC1), CLK = 23 (PC2),
CS0 = 24 (PC23).

---

## 8. Funktionstabellen

Jeder Pin hat 8 Modi (3 Bit im Konfigurationsregister):

| Modus | Bedeutung |
|---|---|
| 0 | `INPUT` |
| 1 | `OUTPUT` |
| 2 … 6 | Sonderfunktionen (je nach Pin) |
| 7 | `IODisable` |

Die Sonderfunktionen stehen für die Ports **A, B, C und I** in `R40Pins.tsbnb`
(`AlternateFunctions`); sie sind unverändert aus `banane-spi-setter` übernommen. Für die Ports
D, E, F, G und H sind keine Sonderfunktionen hinterlegt – dort gehen nur `INPUT`, `OUTPUT`,
`IODisable` und die Moduswerte `0` … `7`. Auch PA0 hat keinen Tabelleneintrag.

Vollständige Liste eines Ports: `BanaapSPI list <PORT>`.

### Port C (SPI0)

| Pin | Modus 2 | Modus 3 | Modus 4 | Modus 5 | Modus 6 |
|---|---|---|---|---|---|
| PC0 | NWE | **SPI0_MOSI** | | | |
| PC1 | NALE | **SPI0_MISO** | | | |
| PC2 | NCLE | **SPI0_CLK** | | | |
| PC3 | NCE1 | | | | |
| PC4 | NCE0 | | | | |
| PC5 | NRE | SDC2_DS | | | |
| PC6 | NRB0 | SDC2_CLK | | | |
| PC7 | NRB1 | SDC2_CLK ¹ | | | |
| PC8 … PC15 | NDQ0 … NDQ7 | SDC2_D0 … SDC2_D7 | | | |
| PC16 | NWP | | | | |
| PC17 | NCE2 | | | | |
| PC18 | NCE3 | | | | |
| PC19 | NCE4 | SPI2_CS0 | | | |
| PC20 | NCE5 | SPI2_CLK | | | |
| PC21 | NCE6 | SPI2_MOSI | | | |
| PC22 | NCE7 | SPI2_MISO | | | |
| PC23 | | **SPI0_CS0** | | | |
| PC24 | NDQS | SDC2_RST | | | |

¹ vermutlich Tippfehler im Original (PC6 und PC7 beide `SDC2_CLK`), siehe ROADMAP F5.

SPI0 liegt außerdem auf PI10 … PI14 (Modus 2: `SPI0_CS0`, `SPI0_CLK`, `SPI0_MOSI`,
`SPI0_MISO`, `SPI0_CS1`).

---

## 9. Technischer Hintergrund

### 9.1 Register

| | Adresse |
|---|---|
| GPIO-Block (PIO) | `0x01C20000`, 4 KB eingeblendet |
| Port *n* (A = 0 … I = 8) | Block + `0x800` + *n* × `0x24` |
| Konfigurationsregister 0 … 3 | Port + `0x00`, `0x04`, `0x08`, `0x0C` (je 8 Pins, 4 Bit pro Pin, davon 3 genutzt) |
| Datenregister | Port + `0x10` (1 Bit pro Pin) |

Beispiel PC0: Port C = `0x01C20000 + 0x800 + 2 × 0x24 = 0x01C20848`, Konfigurationsregister 0,
Bits 0 … 3.

Beim Schreiben wird das Register gelesen, nur die Bits des Pins werden ersetzt, dann wird
zurückgeschrieben (Read-Modify-Write). Die anderen Pins im Register bleiben unverändert.

### 9.2 Ablauf

1. `open("/dev/mem", O_RDWR | O_CLOEXEC)`
2. `mmap(…, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0x01C20000)`
3. Registerzugriffe als 32-Bit-Speicherzugriffe (`Ptr.UInt32`)
4. `munmap`, `close` (bei `Close` oder beim Freigeben des Objekts)

### 9.3 Warum Declares?

Das tsbNeoBasic-Framework hat keine Klasse zum Einblenden von physischem Speicher. Deshalb ruft
`R40Gpio` fünf Funktionen der **Standard-C-Bibliothek** über `Declare` auf:

| Declare | libc-Funktion | Zweck |
|---|---|---|
| `c_open` | `open` | `/dev/mem` öffnen |
| `c_mmap` | `mmap64` | Registerblock einblenden |
| `c_munmap` | `munmap` | Einblenden aufheben |
| `c_close` | `close` | Datei schließen |
| `c_errno`, `c_strerror` | `__errno_location`, `strerror` | Systemfehler als Text in die `IOException` |

`libc` ist Teil jedes Linux-Systems; eine zusätzliche Bibliothek wird nicht gebraucht. Die
Declares sind öffentlich, weil der Compiler `Private Declare` nicht annimmt; sie sollen von
außen nicht benutzt werden.

---

## 10. Umstellung vom Rust-Original

### 10.1 Was ersetzt wird

| Rust-Teil | Ersatz | Stand |
|---|---|---|
| `pin_multiplexer_cli` | `BanaapSPI` (gleicher Aufruf) | ersetzt |
| `pin_multiplexer_lib` (Registertabellen) | `R40Pins`, `R40Gpio.SetFunction` | ersetzt |
| `bpi_gpio_ctrl` / `libbpi_gpio_ctrl.so` als Quelltext | `R40Gpio`, `R40Pins.RpiBcmToBananaPin` | ersetzt für tsbNeoBasic-Programme |
| `libbpi_gpio_ctrl.so` als C-Bibliothek für andere Sprachen (z. B. `set_gpio.py`) | – | **nicht ersetzt** (siehe 10.4) |

### 10.2 Gegenüberstellung der Funktionen

| Original (Rust / C-ABI) | tsbNeoBasic |
|---|---|
| `mmap_new()` | `New R40Gpio` |
| `set_pin_mode(mem, pin, mode)` | `gpio.SetPinMode(pin, mode)` |
| `set_level(mem, pin, level)` | `gpio.SetLevel(pin, level)` |
| `rpi_bcm_to_banana_bcm_number(n)` | `R40Pins.RpiBcmToBananaPin(n)` |
| `Multiplexer` + `cfgN.modify(PCx::SPI0_MOSI)` | `gpio.SetFunction(pin, "SPI0_MOSI")` |
| – | `PinMode`, `FunctionName`, `Level`, `Close`, `R40Pins.FunctionNames` |

### 10.3 Unterschiede im Verhalten

- `set` nimmt alle Pins PA0 … PI31 an (Original: nur PC0 … PC24).
- `set` prüft erst alle Argumente und schreibt dann (Original: Fehler mitten im Ablauf möglich).
- `--pc24` wird geschrieben (Original: gelesen, aber ignoriert – ROADMAP F2).
- `get` und `list` zeigen Modi bzw. mögliche Funktionen (im Original leer).
- Funktionsnamen sind unabhängig von Groß-/Kleinschreibung, `-` statt `_` ist erlaubt.
- Ungültige Pins, Modi und Pegel lösen eine Exception aus bzw. ergeben eine Fehlermeldung, statt
  abzustürzen oder benachbarte Pins zu verstellen (Original: ROADMAP F3, F4).
- Port I hat die richtige Registeradresse `0x920` (Original: `0x8FC` = Port H – ROADMAP F1).

### 10.4 Wenn `libbpi_gpio_ctrl.so` noch gebraucht wird

Ein Konsolenprogramm kann nicht per `cdll.LoadLibrary` geladen werden. Möglichkeiten:

1. die alte `.so` behalten (mit den Fehlern F3, F4),
2. eine Shared Library aus tsbNeoBasic bauen (`@Export`, Ziel `linux-armhf`) mit denselben vier
   C-Funktionen – `set_gpio.py` bliebe dann unverändert,
3. `BanaapSPI` um GPIO-Befehle erweitern und aus Skripten aufrufen.

### 10.5 Schritte

1. Bauen (Kapitel 3) und auf das Board kopieren.
2. Vorher-Zustand festhalten: `BanaapSPI get C > vorher.txt`
3. `BanaapSPI set --pc0 SPI0_MOSI --pc1 SPI0_MISO --pc2 SPI0_CLK`
4. `BanaapSPI get C`: PC0 … PC2 müssen Modus 3 mit `SPI0_MOSI`, `SPI0_MISO`, `SPI0_CLK` zeigen.
5. SPI-Gerät an SPI0 testen.
6. Service-Datei umstellen (Kapitel 5), neu starten, nach dem Booten erneut `get C` prüfen.
7. Erst danach `banane-spi-setter` entfernen.

---

## 11. Fehlersuche

| Symptom | Ursache / Abhilfe |
|---|---|
| `error: cannot open /dev/mem: Permission denied` (Exitcode 1) | nicht als root gestartet → `sudo` bzw. `User=root` im Service |
| `error: cannot open /dev/mem: Operation not permitted` | Kernel sperrt `/dev/mem` (z. B. Lockdown) → Kernel-Konfiguration prüfen |
| `error: cannot map the GPIO registers: …` | Kernel erlaubt das Einblenden dieses Bereichs nicht (`CONFIG_STRICT_DEVMEM`) |
| `invalid value '…' for '--pcX'` | der Pin hat diese Funktion nicht; die Meldung listet die möglichen Werte, sonst `BanaapSPI list C` |
| `unknown pin: …` | Schreibweise prüfen: `--pc0`, nicht `--c0` oder `-pc0` |
| `unknown port: …` | Port als einzelner Buchstabe `A` … `I` |
| Programm startet auf dem Board nicht (`cannot execute binary file`) | nicht für `linux-armhf` gebaut |
| `set` meldet Erfolg, SPI geht trotzdem nicht | mit `get C` prüfen; ggf. belegt ein Kernel-Treiber (Device Tree) die Pins und stellt sie zurück |
| Pins sind nach dem Booten wieder falsch | Service aktiv? `systemctl status spi-mux-pin-setup.service`, `journalctl -u …` |

---

## 12. Bekannte Einschränkungen und offene Punkte

- **Noch nicht auf dem Board getestet.** Bisher ist nur der Compiler-Check grün.
- Ob die Registerzugriffe über `Ptr.UInt32` wie `volatile` behandelt werden, ist nicht
  dokumentiert. Bei schnell aufeinanderfolgendem Umschalten desselben Pins am Board prüfen.
- Die Funktionstabellen der Ports B und I sind nicht am Datenblatt geprüft; bestätigt ist nur
  SPI0 auf PC0 … PC2. Vermutete Tippfehler: PC6/PC7 (`SDC2_CLK`), PB15 (`JTAK_CK0`).
- Für die Ports D … H sind keine Sonderfunktionen hinterlegt.
- Keine Pull-up/Pull-down- und Treiberstärke-Einstellung (das Original hatte sie auch nicht).
- Mehrere Programme, die gleichzeitig dieselben Register per Read-Modify-Write ändern, können
  sich gegenseitig überschreiben (wie im Original).

Details, Bewertungen und Status: ROADMAP.md.
