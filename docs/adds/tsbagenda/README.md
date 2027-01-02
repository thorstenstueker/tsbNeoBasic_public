# tsbagenda – Agenda für Arztpraxis und Praxisklinik

[English](README.en.md)

Add für tsbNeoBasic: Termine, Wartezimmer, Patienten, Betten, Dienstplan, Warteliste, Erinnerungen,
Aufgaben und Auswertung – als fertiges Bedienelement für **Desktop-Programme** und für
**Web-Programme**, mit gemeinsamem **Backend**. Oberfläche deutsch und englisch, im Betrieb
umschaltbar. Reiner tsbNeoBasic-Quelltext, Version 27.0.0.

![Tagesansicht](docs/img/desktop-day-de.png)

| Desktop | Web |
|---|---|
| ![Termin im Desktop](docs/img/desktop-appointment-de.png) | ![Termin im Web](docs/img/web-appointment-de.png) |
| ![Wartezimmer](docs/img/desktop-waiting-de.png) | ![Online-Terminbuchung](docs/img/web-booking-de.png) |
| ![Betten](docs/img/desktop-beds-de.png) | ![Auswertung](docs/img/web-statistics-de.png) |

Alle Bilder zeigen das mitgelieferte Beispiel mit erfundenen Personen; weitere in `docs/img/`.

## Was das Add kann

| Bereich | Funktionen |
|---|---|
| Kalender | Tag, Woche, Monat, Zeitleiste, Liste; nach Personen oder Räumen und Geräten; Farben nach Person, Leistung oder Status; verschieben und verlängern mit der Maus; Rückgängig; Serien; Kopieren und Einfügen; Folgetermin; Feiertage je Bundesland |
| Terminprüfung | Doppelbelegung von Person, Raum, Gerät und Patient, Arbeitszeiten, Abwesenheiten, Puffer, Feiertage; begründete Warnung, „Trotzdem speichern“ möglich |
| Freie Zeiten | Suche nach Leistung, Person, Tageszeit; berücksichtigt Raum, Gerät und Puffer |
| Wartezimmer | Erwartet, Wartet, In Behandlung, Erledigt; Wartezeit in Minuten; Patient ohne Termin; Anzeige für das Wartezimmer nur mit Patientennummern |
| Patienten | Suche ohne Rücksicht auf Umlaute, Warnhinweis, Dublettenprüfung, Terminverlauf, Datenauskunft, Anonymisieren |
| Betten | Belegungsplan, geplante Aufnahme, Entlassung, freie Betten |
| Dienstplan | Früh, Spät, Nacht, Bereitschaft, Tag; Woche kopieren; Abwesenheiten |
| Warteliste und Recall | passende Wartende beim Absagen eines Termins; Wiedereinbestellung nach Monaten |
| Erinnerungen | fällige Erinnerungen mit fertigem Text in der Sprache des Patienten; Ausgabe als Textdatei |
| Aufgaben | für Personen, mit Patient und Frist |
| Auswertung | Termine, Auslastung, Nichterscheinen, Wartezeit, häufigste Leistungen, Verteilung über die Woche; CSV |
| Ausgabe | Tagesliste und Terminzettel (PDF), Kalenderdatei (ICS), CSV, JSON |
| Web zusätzlich | Online-Terminbuchung und -absage für Patienten, Schnittstelle mit JSON und Kalender-Abo |
| Mehrere Arbeitsplätze | gleichzeitiges Arbeiten, Änderungen erscheinen nach wenigen Sekunden bei allen; Anmeldung mit vier Rollen; Änderungsprotokoll; dafür PostgreSQL oder MySQL/MariaDB verwenden |

## In fünf Minuten

Das Beispiel legt beim ersten Start eine Datenbank mit erfundenen Daten an.

```sh
tools/build-examples.sh /tmp/agenda
/tmp/agenda/desktop/build/linux-x64/Praxis                                    # Desktop
AGENDA_LOGIN=0 /tmp/agenda/web/build/linux-x64/PraxisWeb --bind=127.0.0.1     # Web, Port 8080
```

Im Browser: `http://127.0.0.1:8080/` (Praxis), `/#booking` (Patienten), `/#display` (Wartezimmer).
Mit Anmeldung (ohne `AGENDA_LOGIN=0`): `admin`, `empfang`, `arzt`, `gast`, Passwort `agenda-demo`.

Im eigenen Programm, hier ein Desktop-Fenster mit dem Bedienelement `Agenda As TsbAgendaPanel`:

```basic
Handles Sub Open()
  Var db As New SQLiteDatabase
  db.DatabaseFile = SpecialFolder.ApplicationData.Child("praxis.sqlite")
  db.CreateDatabase
  Var store As New TsbAgendaStore(db)
  store.Setup
  Agenda.Start(store, "de")
End Sub
```

## Dokumentation

| Datei | Inhalt |
|---|---|
| [docs/handbuch.md](docs/handbuch.md) | Bedienung für das Praxisteam |
| [docs/einbinden.md](docs/einbinden.md) | Einbau in Desktop- und Web-Programme, Datenbanken, Online-Buchung, Schnittstelle |
| [docs/referenz.md](docs/referenz.md) | alle Klassen und Member |
| [docs/sicherheit.md](docs/sicherheit.md) | Datenschutz, Rollen, Betrieb im Netz |
| ROADMAP.md | Stand, Prüfungen, offene Punkte |

## Aufbau

| Ordner | Inhalt | Nötig für |
|---|---|---|
| `Source/Core/` | Backend: Daten, Prüfungen, Ausgabe; ohne Oberfläche | immer |
| `Source/Ui/` | gemeinsame Oberfläche (zeichnet und steuert die Agenda) | Desktop, Web |
| `Source/Desktop/` | `TsbAgendaPanel` und Formularfenster | Desktop |
| `Source/Web/` | `TsbWebAgendaPanel`, `TsbWebBookingPanel`, `TsbWebAgendaService` | Web |
| `Examples/`, `Tests/`, `tools/` | Beispiele, Prüfungen, Skripte | – |

## Grenzen

- Nur Planung: keine Patientenakte, keine Befunde, keine Abrechnung, keine Kartenlesung, keine
  Anbindung an Praxisverwaltung oder Telematikinfrastruktur. Kein Medizinprodukt.
- Erinnerungen werden vorbereitet, aber nicht verschickt (kein E-Mail- oder SMS-Dienst enthalten).
- „Videosprechstunde“ ist ein Kennzeichen am Termin, keine Videotechnik.
- Die Web-Agenda ist ein Bild: Bildschirmleseprogramme können sie nicht vorlesen. Formulare und
  Online-Buchung sind normale Felder.
- Für Bildschirme ab etwa 1000 Punkten Breite gedacht, nicht für Telefone.
- Mit MySQL/MariaDB tsbmysql ab 27.0.1 verwenden; 27.0.0 ist langsam (ROADMAP.md, A-2).
