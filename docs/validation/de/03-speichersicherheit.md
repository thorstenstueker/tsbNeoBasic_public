# 03 Speichersicherheit

## 1 Zusammenfassung

- **Compiler und IDE** sind in Rust ohne `unsafe` geschrieben (einzige Ausnahme: eine Abfrage
  der Windows-Sprache in der IDE). Speicherfehler im Werkzeug selbst sind damit durch die
  Sprache ausgeschlossen, Fehler zeigen sich als Fehlermeldung oder kontrollierter Abbruch.
- **Erzeugte Programme** verwalten Speicher automatisch durch Referenzzählung. Array-Zugriffe
  sind immer bereichsgeprüft, Nil-Zugriffe und ungültige Typumwandlungen lösen Exceptions aus,
  alle Variablen beginnen mit 0/Nil. Sprachmittel ohne diese Absicherung sind nur `Ptr`,
  `MemoryBlock` aus fremdem Speicher und `Declare`.
- **Die Laufzeitbibliothek** braucht `unsafe` an den Schnittstellen zum erzeugten Code (feste
  Speicherlayouts von Objekten, Strings, Arrays) und zu Betriebssystem-APIs (GUI, Netzwerk,
  Signale, JNI, Objective-C). Das Inventar steht in
  [generated/unsafe-inventory.md](../generated/unsafe-inventory.md).
- Die Analyse fand fünf Speicherfehler in der Runtime und im Codegenerator. Sie sind behoben
  und durch Tests belegt ([02, A-01 bis A-05](02-anomalien.md#a-behobene-anomalien)).
  Restrisiken stehen in Abschnitt 11.

## 2 Architektur und Vertrauensgrenzen

| Schicht | Speichersicherheit durch |
|---|---|
| Quelltext des Anwenders (BASIC) | Sprachregeln: keine Zeiger außer `Ptr`, automatische Speicherverwaltung, Laufzeitprüfungen |
| Codegenerator (Cranelift / C) | erzeugt die Prüfungen; selbst sicheres Rust |
| Erzeugter Maschinencode | ruft für Speicherverwaltung und Bibliotheksfunktionen die Runtime auf |
| Runtime `tsbnb_rt` | sicheres Rust, `unsafe` an begrenzten, dokumentierten Stellen |
| Eingebetteter C-Code | nur die C-/Assembler-Teile von ring (aus BoringSSL: AES, elliptische Kurven, Hashes für TLS); TLS (rustls) und Krypto (RustCrypto) sind in Rust geschrieben ([05](05-sbom.md), [06](06-schwachstellenpruefung.md)) |
| Systembibliotheken | GTK, Win32, AppKit, Android, UIKit – zur Laufzeit geladen |

## 3 Speichermodell erzeugter Programme

| Element | Darstellung | Freigabe |
|---|---|---|
| Objekte | Kopf mit atomarem Referenzzähler und Klasse, danach die Felder; mit 0 initialisiert | Zähler 0: Destruktor, Felder freigeben, Speicher freigeben |
| Strings | unveränderliche UTF-8-Bytes mit Referenzzähler; Literale sind unsterblich | Referenzzählung |
| Arrays | Kopf mit Länge, Kapazität, Dimensionen; Elemente mit 0 initialisiert | Referenzzählung; Elemente werden mit freigegeben |
| `WeakRef` | Tabelle Adresse → Generation | liefert `Nil`, wenn das Objekt freigegeben ist |
| Delegates | Funktion und Ziel (stark oder schwach bei `WeakAddressOf`) | schwaches Ziel weg: `NilObjectException` beim Aufruf |
| Strukturen | Werte, werden bei Zuweisung kopiert | mit dem Besitzer |
| Zyklen | werden von der Referenzzählung nicht erkannt | nur durch `Runtime.CollectCycles` freigegeben (C-36) |

## 4 Laufzeitprüfungen

| Prüfung | Verhalten | Beleg |
|---|---|---|
| Array-Index | jeder Zugriff wird geprüft (auch mehrdimensional); außerhalb: `OutOfBoundsException`. `#Pragma DisableBoundsChecking` wird ignoriert | Tests 03, 04, 11, 22 |
| Array-Größe | `Dim`/`Redim`, die nicht in den Speicher passen: `OutOfMemoryException`, Array unverändert | Test 37 |
| Nil-Objekt | Feld- und Methodenzugriff auf `Nil`: `NilObjectException` | Tests 03, 17, 22, 32 |
| Typumwandlung | Abwärtsumwandlung und `CType` prüfen die Klasse: `IllegalCastException`; Variant falschen Typs: `TypeMismatchException` | Test 03 |
| Ganzzahl-Überlauf | läuft still um (gewollt, [C-02](02-anomalien.md#c-bewusste-abweichungen-und-festgelegtes-verhalten)) – kein Speicherfehler | Test 37 |
| Ganzzahl-Division durch 0 | Ergebnis 0 (gewollt, C-01); `Minimum \ -1` läuft um, kein Prozessor-Trap | Test 37 |
| Gleitkomma → Ganzzahl | sättigend, NaN → 0 (kein undefiniertes Verhalten) | – |
| MemoryBlock (eigener Speicher) | jeder Zugriff geprüft, überlaufsicher: `OutOfBoundsException` | Tests 18, 37 |
| Initialisierung | alle lokalen Variablen, Felder und Array-Elemente beginnen mit 0/Nil/"" | – |
| Stapelüberlauf | Bericht und Exit-Code 1 (Unix: Signal-Handler auf eigenem Stapel; Windows: Vectored Exception Handler); nicht abfangbar | Test 33 |
| Exceptions | ein globaler Platz für die laufende Exception; der erzeugte Code prüft nach jedem Runtime-Aufruf, der eine Exception auslösen kann | alle Tests |

## 5 `unsafe` in der Runtime

Das Inventar je Datei ([generated/unsafe-inventory.md](../generated/unsafe-inventory.md))
zeigt, wo `unsafe` steht. Die Bereiche und ihr Zweck:

| Bereich | Dateien | Warum `unsafe` | Absicherung |
|---|---|---|---|
| Objekte, Strings, Arrays | `object.rs`, `string.rs`, `array.rs` | feste Speicherlayouts, die der erzeugte Code direkt liest | Größen überlaufsicher; Bereichsprüfungen; Tests 02, 03, 37 |
| Exceptions, Threads | `exc.rs`, `gil.rs` | globale Zustände, durch die globale Sperre geschützt | eine BASIC-Ausführung zur Zeit |
| Stapelüberlauf | `stackguard.rs` | Signal-Handler, alternativer Stapel | Test 33 |
| Ptr, MemoryBlock, Declare | `misc.rs`, `mem.rs`, `dl.rs` | Speicher und Funktionen von außen | MemoryBlock geprüft; `Ptr`/`Declare` in der Verantwortung des Anwenders (Abschnitt 6) |
| GUI | `desktop/*` | Win32, GTK, AppKit über C- und Objective-C-Schnittstellen | GUI-Tests (GTK, Wine) |
| Mobile | `mobile/*`, `android.rs`, `ios.rs` | JNI, Objective-C, OpenGL ES (nur Android und iOS; der Desktop-Host aus 0.43.0 ist in 27.0.0 entfernt, A-191) | Emulator-Tests |
| Netzwerk, Datenbank, Web | `net.rs`, `db.rs`, `web/mod.rs` | Übergabe von Objekten und Strings an den erzeugten Code | Tests 06, 09, 15, 16, 19, Web-Tests |

Die Runtime enthält keine `panic!`/`unreachable!`. Ein Rust-Panic (z. B. in einer Bibliothek)
kann eine Schnittstelle `extern "C"` nicht verlassen und beendet das Programm kontrolliert
(Rust ≥ 1.81). Es gibt keinen eigenen Panic-Handler. Ein solcher Abbruch ist das sichere Ende
eines Fehlers, kein Speicherfehler: A-190 (`PDFSignature` mit beschädigtem PDF, 0.43.0) war ein
Beispiel – die Grenzprüfung stoppte den Zugriff, das Programm endete; seit 27.0.0 prüft der
Parser seine Zugriffe und meldet einen Fehler.

**Desktop-Host für Mobile-Apps (nur 0.43.0).** Sein `unsafe`-Code (Fenster, OpenGL, Eingabe über
X11/EGL, Win32/WGL, AppKit) war nur in Programmen eines Mobile-Projekts, die für ein Desktop-Ziel
gebaut wurden; Web-, Desktop- und Konsolenprogramme enthielten ihn nicht. Er ist in 27.0.0
entfernt (A-191).

## 6 Roh-Speicher-Schnittstellen

Diese Sprachmittel umgehen die Speichersicherheit und liegen in der Verantwortung des
Anwendungscodes:

| Schnittstelle | Risiko | Empfehlung |
|---|---|---|
| `Ptr` (Lesen und Schreiben, `p.Int32(off) = v`) | beliebige Adressen ohne Prüfung außer Nil | nicht in sicherheitsrelevantem Code |
| `MemoryBlock` aus einem `Ptr` | Größe unbekannt (−1), keine Bereichsprüfung | Größe mitgeben (`New MemoryBlock(p, size)`) |
| `Ptr` aus einem `MemoryBlock` | wird ungültig, wenn der Block freigegeben wird | den Block so lange halten, wie der `Ptr` genutzt wird |
| `Declare` | falsche Signatur führt zu Absturz; beliebige Bibliotheken | Signaturen gegen die Header prüfen; vollständige Bibliothekspfade (A-48) |
| `Declare … Lib "tsbnb_rt"` | ruft interne Runtime-Funktionen direkt | nicht verwenden |

## 7 Nebenläufigkeit

BASIC-Threads sind Betriebssystem-Threads, aber nur der Halter einer globalen Sperre führt
BASIC-Code aus. Die Sperre wechselt nur an festen Punkten (Schleifenenden, etwa alle 10 ms,
und blockierende Aufrufe). Datenwettläufe zwischen BASIC-Threads sind damit ausgeschlossen.
Hilfs-Threads der Runtime (Socket-Verbindungen, Webserver, Shell-Ausgabe) berühren keine
BASIC-Objekte; sie übergeben Daten über Kanäle und gesperrte Puffer.

Ausnahme: Web-Programme im Max-Performance-Modus (`WebMode = MaxPerformance`, standardmäßig aus;
neu 01.01.2027, nicht veröffentlicht). Dort hat jede Sitzung ihre eigene Sperre und eigene
Moduldaten, und Sitzungen laufen gleichzeitig. Daten von `App` schützt eine zweite Sperre, die der
Compiler setzt, den Zustand der Runtime eine dritte; Referenzzähler sind atomar. Datenwettläufe
sind ausgeschlossen, solange kein Objekt von `App` an eine Sitzung und kein Objekt einer Sitzung an
`App` weitergegeben wird (C-43).

## 8 Fehler- und Abbruchpfade

| Situation | Verhalten |
|---|---|
| Unbehandelte Exception | Bericht mit Klasse, Meldung und Aufrufstapel auf stderr, Exit-Code 1 |
| Unbehandelte Exception in einem Thread | Bericht, der Thread endet, das Programm läuft weiter |
| Kein Speicher bei Objekten oder Strings | Meldung `OutOfMemoryException`, Exit-Code 1 |
| Kein Speicher bei Arrays oder MemoryBlock | abfangbare `OutOfMemoryException` |
| Stapelüberlauf | Bericht, Exit-Code 1 |
| Interner Fehler der Runtime (Panic) | Programmabbruch |

Für Medizinprodukte wird eine Prozessüberwachung empfohlen, die das Programm bei einem
Abbruch in einen sicheren Zustand bringt.

## 9 C-Backend

Für ARM 32 Bit (Raspberry Pi) und iOS erzeugt der Compiler C-Code, den zig (bzw. clang)
übersetzt: `-std=gnu11 -fwrapv -fno-strict-aliasing -O2` (Release). `-fwrapv` macht
vorzeichenbehafteten Überlauf definiert, `-fno-strict-aliasing` erlaubt die
Speicherlayouts der Runtime. Beide Backends verhalten sich in allen Tests gleich; jede
Golden-Test-Datei läuft mit beiden ([07](07-verifikationsnachweise.md)).

## 10 Behobene Befunde

Die Analyse fand und behob ([02, Abschnitt A](02-anomalien.md#a-behobene-anomalien)):
A-01 Prozessor-Trap bei `Minimum \ -1`, A-02 Überlauf bei Array-Größen, A-03 Destruktor mit
`Me`, A-04 MemoryBlock-Grenzen, A-05 Zufallsbytes, A-14 Speicherleck bei Delegates.

## 11 Restrisiken

| Restrisiko | Bewertung |
|---|---|
| Fehler in `unsafe`-Code der Runtime, die die Tests nicht abdecken | mittel – begrenzt auf die Bereiche in Abschnitt 5; Speicherfehler-Werkzeuge (Sanitizer, Miri) wurden nicht eingesetzt |
| Fehler in den C-Teilen von ring | gering – Versionen ohne bekannte Schwachstellen ([06](06-schwachstellenpruefung.md)); Aktualisierung mit jeder Version |
| Roh-Speicher-Schnittstellen im Anwendungscode | hoch, falls genutzt – Verantwortung des Anwenders (Abschnitt 6) |
| Referenzzyklen (C-36) | mittel – Speicherwachstum, kein Speicherfehler; `Runtime.CollectCycles` |

## 12 Empfohlene Codierregeln für Medizinprodukte-Software

1. Keine `Ptr`-Arithmetik und keine `MemoryBlock`s aus fremden Zeigern in sicherheitsrelevantem Code.
2. `Declare` nur mit geprüften Signaturen und vollständigen Bibliothekspfaden.
3. Vor jeder Ganzzahl-Division den Divisor prüfen (C-01), Wertebereiche vor Rechnungen prüfen (C-02).
4. Gleitkomma-Ergebnisse auf NaN und Unendlich prüfen (C-03).
5. Alle Exceptions behandeln; `OutOfMemoryException` bei großen Arrays einplanen.
6. Referenzzyklen vermeiden (Eltern-Verweise als `WeakRef`); `Runtime.ObjectCount` in Langzeittests beobachten.
7. Rekursion begrenzen.
8. Lange Berechnungen nicht in Web-Ereignissen ausführen (C-28).
9. Nur Release-Pakete aus `tools/package.sh` für Produktbuilds verwenden.
