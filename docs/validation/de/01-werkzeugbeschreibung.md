# 01 Werkzeugbeschreibung

## 1 Zweck

tsbNeoBasic übersetzt Programme in einer objektorientierten BASIC-Sprache (Sprachstand 2019,
kompatibel zu API 1 / Web 1) in native, eigenständige Programme: Konsolen-, Desktop- und
Web-Anwendungen sowie Apps für Android und iOS. Für einen Hersteller von Medizinprodukte-
Software hat tsbNeoBasic **zwei Rollen**, die getrennt bewertet werden müssen:

| Rolle | Bestandteile | Bewertung |
|---|---|---|
| **Software-Werkzeug** | Compiler `tsbneobasic`, IDE `tsbneobasic-ide`, zig als Linker und C-Compiler | Validierung der Software für den Einsatz in Entwicklung und Produktion: ISO 13485 4.1.6 und 7.5.6; FDA Off-the-shelf-Software |
| **SOUP im Produkt** | Laufzeitbibliothek `tsbnb_rt` und Framework-Klassen (Prelude) mit allen darin enthaltenen Bibliotheken (rustls, ring, …) | wird statisch in jedes erzeugte Programm gelinkt und ist damit Teil der Medizinprodukte-Software: IEC 62304 5.3.3, 5.3.4, 7.1.2, 8.1.2 |

Fehler des Werkzeugs können sich auf zwei Wegen auf das Produkt auswirken: durch falsch
übersetzten Code (Compiler) und durch Fehler in mitgelieferter Funktionalität (Runtime,
Framework). Beide Wege werden in den Dokumenten [02](02-anomalien.md),
[03](03-speichersicherheit.md) und [07](07-verifikationsnachweise.md) behandelt.

## 2 Bestandteile

| Bestandteil | Aufgabe | Sprache, Umfang |
|---|---|---|
| `tsbnb_syntax` | Lexer und Parser | Rust, ohne `unsafe` |
| `tsbnb_project` | Projektdateien lesen und schreiben (API 1 / Web 1 Text- und Binärprojekte, eigenes Format) | Rust, ohne `unsafe` |
| `tsbnb_sema` | Typprüfung, Namensauflösung, Übersetzung in eine typisierte Zwischendarstellung; Framework-Klassen in BASIC (`prelude/*.bas`) | Rust, ohne `unsafe` |
| `tsbnb_codegen` | Codeerzeugung: Cranelift (Standard) und C (für ARM 32 Bit und iOS) | Rust, ohne `unsafe` |
| `tsbnb_link` | Ziele, Auswahl der Runtime, Linken, Android-APK, iOS-Bundle | Rust, ohne `unsafe` |
| `tsbnb_mcu`, `tsbnb_mcusim`, `tsbnb_pic` | Mikrocontroller (AVR, PIC, SAM): Chipdefinitionen, Codeerzeugung (PIC), Simulator (AVR, PIC) | Rust, ohne `unsafe` |
| `tsbneobasic` | Compiler (Kommandozeile und Bibliothek) | Rust, `unsafe` nur in `guard.rs`: Beenden eines aus der IDE gestarteten Programms samt allem, was es gestartet hat (Unix-Prozessgruppe, Windows-Job-Objekt) |
| `tsbneobasic-ide` | Entwicklungsumgebung (egui) | Rust, eine `unsafe`-Stelle (Abfrage der Windows-Sprache) |
| `tsbnb_rt` | Laufzeitbibliothek: Objekte, Strings, Arrays, Dateien, Netzwerk, Datenbank, Grafik, GUI, Webserver, Mobile | Rust, `unsafe` für die Schnittstellen zum erzeugten Code und zu Betriebssystem-APIs (siehe [03](03-speichersicherheit.md)) |
| `tsbnb_str`, `tsbnb_office`, `tsbnb_pdf`, `tsbnb_pdfnorm`, `tsbnb_barcode` | Teile der Runtime: Speicherlayout der Strings; `XLSXWorkbook`, `SpreadsheetReader`, `DOCXDocument`, `DOCXTemplate`, `ZIPArchive`; `PDFDocument` (Typst); `tsbnb_pdfnorm`: `PDFSignature.Normalize` (`lopdf`); `Barcode` (ohne Abhängigkeiten, ohne `unsafe`) | Rust, `unsafe` nur an der Schnittstelle zu Strings und Objekten der Runtime (siehe [generated/unsafe-inventory.md](../generated/unsafe-inventory.md)) |
| zig 0.16.0 | Linker und C-Compiler in jedem Paket | mitgeliefert, unverändert |

Die genauen Versionen aller Komponenten stehen in der [Konfigurationsidentifikation](../generated/facts.md)
und der [SBOM](../generated/sbom.md).

Was das für die Sicherheit des Produkts bedeutet: Ins Produkt gelangt nur, was in das Programm
gelinkt wird – die Laufzeitbibliothek mit `tsbnb_str` und, nur wenn das Programm diese Klassen
verwendet, `tsbnb_office` und `tsbnb_pdf`; ihre `unsafe`-Stellen stehen im Inventar von 03. Der
`unsafe`-Code von `tsbneobasic` (`guard.rs`) und der IDE läuft nur auf dem Entwicklungsrechner
und ist nie Teil eines gebauten Programms. `guard.rs` entscheidet nur, wann ein aus der IDE
gestartetes Programm beendet wird (wenn die IDE schließt oder *Stopp* gedrückt wird); ein auf
anderem Weg gestartetes Programm (als Dienst, aus einem Terminal, auf dem Gerät) ist nicht
betroffen. Diese Crates erzeugen nur AVR-, PIC- und SAM-Firmware. Der frühere Eintrag „`tsbneobasic`
ohne `unsafe`“ war falsch; der Code von `guard.rs` hat sich dadurch nicht geändert, frühere
Bewertungen gebauter Programme bleiben gültig.

## 3 Funktionsweise

1. Der Compiler liest das Projekt, prüft Syntax und Typen und meldet Fehler mit Datei, Zeile
   und Spalte. Ein Projekt mit Fehlern wird nicht übersetzt.
2. Das Programm wird zusammen mit den Framework-Klassen in eine typisierte Zwischendarstellung
   übersetzt und daraus Maschinencode erzeugt (Cranelift) oder C-Code, den zig übersetzt.
3. Der Maschinencode wird mit der vorgefertigten Laufzeitbibliothek des Ziels statisch zu einem
   Programm gelinkt. Das Programm braucht zur Laufzeit keine Bestandteile von tsbNeoBasic.
   Es nutzt nur Systembibliotheken des Ziels, die GUI-Bibliotheken werden zur Laufzeit
   geladen.

Deterministische Bauten (wichtig für die Validierung): Dieselben Quellen mit demselben Paket
ergeben dasselbe Programm, Bit für Bit. Kein Bau verwendet Ergebnisse früherer Bauten: Der
Compiler übersetzt jedes Mal das ganze Programm; die Laufzeitbibliothek wird nur an festen
Orten gesucht und muss die Kennung der Quellen des Compilers tragen (A-170); Ordnernamen kommen
nicht ins Programm (C-Code wird mit seinem Ordner als `.` übersetzt); ESP32-Firmware wird in
einem leeren Ordner mit festen Komponentenversionen und der Einstellung für reproduzierbare
Bauten von ESP-IDF gebaut; die Pakete werden aus leeren Bauordnern gebaut. Nur der Cache von zig für die C-Bibliotheken, die es übersetzt, bleibt: Seine Einträge sind nach einem Hash über alle Eingaben benannt, gleiche Eingaben ergeben immer dieselbe Bibliothek. Grund: Ein Bau-Cache
kann aus denselben Quellen je nach übriggebliebenen Dateien andere Programme machen (eine alte
Laufzeit, alter Code), ohne dass es auffällt. Nachweis: `crates/tsbneobasic/tests/reproducible.rs`
(Konsolen-, Desktop- und Webprogramm zweimal in verschiedene Ordner gebaut, beide Backends,
Debug und Release: gleiche Dateien; Linux-Programme) und `crates/tsbneobasic/tests/runtime_id.rs`.
Für die anderen Ziele gelten dieselben Maßnahmen; ihr Bit-für-Bit-Vergleich wird in 07
eingetragen, sobald er gelaufen ist.

## 4 Plattformen und Voraussetzungen (IEC 62304 5.3.4)

| Ziel | Voraussetzung im Betrieb | Teststatus (siehe [02, Abschnitt E](02-anomalien.md#e-teststatus-der-plattformen)) |
|---|---|---|
| Linux x64 | glibc ≥ 2.28; für Desktop-Programme GTK 3 | vollständig getestet |
| Linux ARM64 | glibc ≥ 2.28 | ARM64-Architektur auf Apple Silicon, Android und iOS ausgeführt und getestet; Linux ARM64 auf Raspberry Pi (Raspberry Pi OS 64 Bit) ausgeführt, ohne Befund |
| Linux ARM 32 Bit (Raspberry Pi 2 und neuer, ARMv7) | glibc ≥ 2.28 | ausgeführt und umfassend getestet (Raspberry Pi 3B+ und Pi 5, siehe [02, Abschnitt E](02-anomalien.md#e-teststatus-der-plattformen)) |
| Windows x64 | Windows 10 oder neuer | unter Wine getestet; ausgeführt auf Windows 11 x64 und auf Windows 11 ARM64 (das x64-Programm in der Emulation von Windows) |
| macOS Intel / Apple Silicon | macOS 11 oder neuer | ausgeführt auf Macs mit Apple Silicon (arm64: MacBook Air 15", Mac mini M4) |
| Android | Android 8.0 (API 26) oder neuer, ARM64 oder x86_64 | im Emulator getestet; auf einem Gerät ausgeführt (Poco X8 Pro) |
| iOS | iOS 15 oder neuer; Linken nur auf einem Mac mit Xcode | auf einem Mac mit Xcode gelinkt und auf Geräten ausgeführt (iPhone 11 Pro Max, iPad Pro 12.9", iPad Air 13") |
| Shared Libraries (`Library`-Projekte): `.so`, `.dll`, `.dylib`; statisch `.a` für iOS | wie die Plattform der Library | Linux x64 getestet (aus C und aus tsbNeoBasic), Windows unter Wine (aus C); macOS und Android gebaut und gelinkt (macOS: die Exporte geprüft, genau die Funktionen des Headers); iOS: Archiv per Unit-Test geprüft (ein Programm mit eigenem `main` linkt es), noch nicht in einer App |
| ESP32, ESP32-S3, ESP32-C3, ESP32-C6 (`Embedded`-Projekte) | vom Anwender installiertes ESP-IDF 5.5 (Bauen); auf dem Gerät nichts | ESP32/S3/C3 in Espressifs QEMU getestet; auf einem Board mit ESP32-S3 N8 ausgeführt |
| AVR-8-Bit-Chips: ATmega, ATtiny, tinyAVR 0/1/2, megaAVR 0, AVR Dx/Ex (`Embedded`-Projekte) | nichts (zig mit LLVMs AVR-Backend liegt bei); auf dem Chip nichts | im eigenen AVR-Simulator von tsbNeoBasic auf 18 Chips aller Familien getestet, `hello` auf 235 Chips gebaut und ausgeführt; zwei Firmwares auf einen ATmega328PB geflasht und ausgeführt |
| PIC-8-Bit-Chips: PIC10, PIC12, PIC16, PIC18 (Baseline, Midrange, Enhanced Midrange, PIC18 und PIC18 Q; `Embedded`-Projekte) | nichts (Codegenerator, Assembler und Simulator gehören zu tsbNeoBasic); auf dem Chip nichts | im eigenen PIC-Simulator von tsbNeoBasic auf 29 Chips aller Kerne getestet, ein kleines Programm auf 566 von 590 PIC10/12/16-Chips (den übrigen fehlt RAM oder Flash) und auf allen 517 PIC18-Chips gebaut und ausgeführt; auf einen PIC-Chip geflasht und ausgeführt (Modell nicht festgehalten) |
| SAM-Chips ohne Betriebssystem: SAM D20/D21/D10/D11, L21/L22, C20/C21 (Cortex-M0+), D51/E51/E53/E54 (Cortex-M4F) (`Embedded`-Projekte; neu in 27.1.0) | nichts (zig mit LLVMs ARM-Backend liegt bei); auf dem Chip nichts | **noch nicht auf einem Chip ausgeführt** (C-42): für alle 154 Chips gebaut; Registeradressen und Bits der Laufzeit mit den Herstellerdaten verglichen; die Sprachtests laufen in QEMU auf einem Cortex-M0 und einem Cortex-M4 |

Entwicklungsrechner: Linux x64, Windows x64 oder macOS Apple Silicon (Pakete aus
`tools/package.sh`). Für Android das Android SDK mit NDK, für iOS ein Mac mit Xcode.

## 5 Funktionale Anforderungen an die SOUP (IEC 62304 5.3.3)

Die Laufzeitbibliothek stellt die Sprach- und Framework-Funktionen bereit, die in der
[Sprachreferenz](../../language/README.md) und der
[Framework-Referenz](../../framework/README.md) beschrieben sind. Abweichungen,
Einschränkungen und nicht umgesetzte Funktionen sind vollständig in den
[Anomalien](02-anomalien.md) aufgeführt; was dort steht, gilt vor der Beschreibung in der
Referenz.

Für sicherheitsrelevante Eigenschaften gilt:

- Alle Array-Zugriffe sind bereichsgeprüft, Zugriffe auf Nil-Objekte lösen eine
  `NilObjectException` aus, Typumwandlungen werden geprüft (Details in
  [03](03-speichersicherheit.md)).
- Ganzzahl-Arithmetik läuft bei Überlauf still um, und Ganzzahl-Division durch 0 ergibt 0. Das
  ist bewusst so (kompatibel zum Referenzverhalten) und muss in sicherheitsrelevanten
  Berechnungen vom Anwendungscode abgefangen werden ([02, C-01/C-02](02-anomalien.md#c-bewusste-abweichungen-und-festgelegtes-verhalten)).
- Unbehandelte Exceptions beenden das Programm mit einem Bericht und Exit-Code 1; ein
  Stapelüberlauf wird mit einem Bericht und Exit-Code 1 beendet.

## 6 Einsatzgrenzen

- tsbNeoBasic ist nicht für ein bestimmtes Medizinprodukt entwickelt oder zertifiziert. Es ist
  ein allgemeines Entwicklungswerkzeug.
- Die Laufzeitbibliothek ist SOUP im Sinne der IEC 62304. Sie wurde nicht nach IEC 62304
  entwickelt; ihre Eignung muss der Hersteller anhand dieser Unterlagen und eigener Tests
  bewerten.
- Die Schnittstellen `Ptr`, `MemoryBlock` aus fremdem Speicher und `Declare` umgehen die
  Speichersicherheit der Sprache; sie liegen in der Verantwortung des Anwendungscodes.
- Plattformen, die nicht als getestet aufgeführt sind, müssen vom Hersteller auf der
  Zielhardware verifiziert werden.

## 7 Konfigurationsidentifikation

Jede Version wird durch die Versionsnummer (`tsbneobasic --version`), den Git-Commit und die
SHA-256-Prüfsummen der Pakete (`SHA256SUMS` neben den Paketen) eindeutig bestimmt. Die
Versionen von Rust-Toolchain, zig, Cranelift, rustls und ring stehen in der
[Konfigurationsidentifikation](../generated/facts.md), alle weiteren Komponenten in der
[SBOM](../generated/sbom.md).
