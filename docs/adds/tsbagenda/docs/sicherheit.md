# Datenschutz und Sicherheit

[English](sicherheit.en.md)

Termine in einer Arztpraxis sind Gesundheitsdaten. Das Add bringt Werkzeuge dafür mit; verantwortlich
für den rechtmäßigen Betrieb bleibt die Praxis. Dieser Text ist keine Rechtsberatung.

## Was eingebaut ist

| Thema | Lösung |
|---|---|
| Anmeldung | `LoginRequired = True`: ohne Anmeldung sind keine Patienten und Termine les- oder änderbar, nur Praxisname, Namen von Personal und Leistungen, freie Zeiten und die Online-Buchung. Geprüft wird im Backend, nicht nur in der Oberfläche |
| Passwörter | PBKDF2-SHA256 mit 600 000 Runden und eigenem Salz; nach 5 Fehlversuchen wird der Name gesperrt, zuerst 30 s, dann länger |
| Protokoll | Anlegen, Ändern, Löschen, Anmelden, Datenauskunft: wer, wann, was. Fehlgeschlagene Anmeldungen und das bloße Ansehen werden nicht protokolliert |
| Auskunft (Art. 15 DSGVO) | **Datenauskunft** oder `PatientData`: alles Gespeicherte als JSON |
| Löschung (Art. 17 DSGVO) | `AnonymizePatient` (Administrator): Personendaten und Notizen weg, Termine bleiben für die Statistik. Nicht umkehrbar; Sicherungskopien muss die Praxis selbst behandeln. Nicht möglich bei offenen künftigen Terminen |
| Einwilligung | Erinnerung und Recall je Patient; Zustimmung bei der Online-Buchung |
| Gleichzeitige Arbeit | Doppelbuchung durch zwei Arbeitsplätze ausgeschlossen; wer einen veralteten Stand speichern will, bekommt eine Meldung |
| SQL | alle Werte als Parameter |
| Online-Buchung | zeigt keine Daten anderer Patienten, verrät nicht, ob jemand bekannt ist; Absagen nur mit Code und Geburtsdatum |
| Kalender-Abo | ohne Patientennamen, außer `NamesInCalendar = True` |

## Rollen

| Rolle | Darf |
|---|---|
| Lesen (`RoleReader`) | alles ansehen außer Benutzern und Protokoll |
| Empfang (`RoleReception`) | zusätzlich Patienten, Termine, Betten, Dienste, Warteliste, Aufgaben bearbeiten |
| Arzt (`RoleDoctor`) | wie Empfang |
| Administrator (`RoleAdmin`) | zusätzlich Personen, Räume, Leistungen, Benutzer, Praxisdaten, Protokoll, Anonymisieren |

Die Rollen unterscheiden nicht nach einzelnen Ärzten: wer lesen darf, sieht alle Termine.

## Was Sie selbst einrichten müssen

- **Verschlüsselte Verbindung**: das Web-Programm nur über HTTPS anbieten (`--secureport`,
  `--certificate`, oder ein Proxy davor). Ohne HTTPS gehen Patientendaten lesbar durchs Netz.
- **Datenbank verschlüsseln**: tsbsqlite kann die Datei verschlüsseln; sonst die Festplatte.
  PostgreSQL und MySQL über TLS ansprechen.
- **Wartezimmer-Anzeige** (`#display` im Beispiel) braucht keine Anmeldung. Wer die Adresse erreicht,
  sieht Patientennummern, Räume und Ärzte: nur im Praxisnetz anbieten oder weglassen.
- **Öffentliche Buchung begrenzen**: Online-Buchung und `/api/agenda/` haben keine Begrenzung der
  Anfragen je Absender. Im Internet gehört ein Proxy mit Begrenzung davor. Am besten läuft die
  öffentliche Buchung als eigenes Programm ohne die Agenda der Praxis.
- **Schlüssel der Schnittstelle** lang und zufällig wählen und nicht in den Quelltext schreiben. In der
  Adresse eines Kalender-Abos kann er in Protokollen von Servern landen.
- **Sicherungskopien**, Löschfristen, Verzeichnis der Verarbeitungstätigkeiten, Auftragsverarbeitung.
- **Beispielprogramm nie mit echten Daten betreiben**: seine Passwörter stehen in dieser Dokumentation.

## Freitext

Notizfelder sind für Organisatorisches gedacht. Befunde und Diagnosen gehören in die Patientenakte.
Auch der Warnhinweis ist ein Gesundheitsdatum und für alle Benutzer sichtbar.
