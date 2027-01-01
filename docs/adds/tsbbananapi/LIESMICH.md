# tsbbananapi – GPIO und Pin-Multiplexer des Banana Pi R40 für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1; freigegeben 2026-12-14; der Test auf dem Board steht noch aus, `ROADMAP.md` T1–T3) · Voraussetzung:
tsbNeoBasic 27.0.0 oder neuer · Projektarten: Konsole, Desktop, Web, Bibliothek · Ziel:
`linux-armhf` auf dem Banana Pi M2 Ultra / M2 Berry (Allwinner R40), Programm läuft als root (oder
mit `CAP_SYS_RAWIO`)

Modul `R40Pins` (Pinnummern, Pinnamen, Funktionstabellen, Umrechnung der Raspberry-Pi-BCM-Nummern)
und Klasse `R40Gpio` (Pin-Funktion, Modus und Pegel direkt über `/dev/mem`). Ersetzt
`bpi_gpio_ctrl`/`libbpi_gpio_ctrl.so` und `pin_multiplexer_lib` aus `banane-spi-setter` (Rust).
Keine DLL, keine Bibliothek neben dem Programm; nur die `libc` des Systems.

## Einbinden

Den Ordner `tsbbananapi/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch. Den Ordner
unverändert lassen. Neue Version: Ordner löschen,
neuen Ordner aus `addInstall/` kopieren, neu bauen.

Liegt im Projekt schon eine Kopie des Ordners `BananaPiR40GPIO/` (aus BanaapSPI), diese vorher
löschen, sonst sind `R40Pins` und `R40Gpio` doppelt vorhanden.

| Ordner/Datei | Inhalt |
|---|---|
| `BananaPiR40GPIO/R40Pins.tsbnb` | Modul `R40Pins` |
| `BananaPiR40GPIO/R40Gpio.tsbnb` | Klasse `R40Gpio` |
| `BananaPiR40GPIO/README.md` | Kurzanleitung mit Beispiel |

```basic
Dim gpio As New R40Gpio
gpio.SetFunction(R40Pins.PinNumber("PC0"), "SPI0_MOSI")
gpio.SetFunction(R40Pins.PinNumber("PC1"), "SPI0_MISO")
gpio.SetFunction(R40Pins.PinNumber("PC2"), "SPI0_CLK")
gpio.Close
```

## Abhängigkeiten

- **Braucht:** nichts.
- Verträgt sich mit allen anderen tsbNeoAdds-Paketen (keine gleichen Namen).

## Dokumentation

| Datei | Inhalt |
|---|---|
| `BananaPiR40GPIO/README.md` | Kurzanleitung, Gegenüberstellung mit dem Rust-Original |
| `docs/DOKUMENTATION.md` | vollständige Dokumentation von BanaapSPI; für das Paket gelten die Abschnitte 2, 6–12 (Abschnitte 1 und 3–5 beschreiben das Kommandozeilenprogramm, das nicht im Paket ist) |
| `ROADMAP.md` | Stand, offene Punkte, Funde mit Risikobewertung |

Hinweis für KI-Assistenten: Vor Code mit `R40Gpio`/`R40Pins` `BananaPiR40GPIO/README.md` und
`docs/DOKUMENTATION.md` Abschnitte 6–8 und 12 lesen. Pinnummer = Port × 32 + Index (PC2 = 66).
Fehler kommen als Exceptions (`IOException`, `InvalidArgumentException`, `OutOfBoundsException`,
`NilObjectException`, `PlatformNotSupportedException`).

Nicht enthalten: das Kommandozeilenprogramm `App.tsbnb` (set/get/list), Projektdatei (siehe Projekt
BanaapSPI).
