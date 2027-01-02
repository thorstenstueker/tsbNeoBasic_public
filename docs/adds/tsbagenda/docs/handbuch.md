# Handbuch für das Praxisteam

[English](handbuch.en.md)

Die Agenda sieht im Desktop-Programm und im Browser gleich aus. Links wechselt man zwischen den
Bereichen, oben rechts stehen Patientensuche, Sprache (DE/EN), helle oder dunkle Darstellung und
– mit Anmeldung – der eigene Benutzer.

## Kalender

![Tagesansicht mit Einzelheiten](img/desktop-details-de.png)

Ansichten oben rechts: **Tag**, **Woche**, **Monat**, **Zeitleiste**, **Liste**. In der Tagesansicht
steht je Person eine Spalte, mit **Räume** je Raum und Gerät eine. Links lassen sich Personen
ein- und ausblenden; der kleine Kalender springt zu einem Tag.

| Aufgabe | So geht es |
|---|---|
| Termin anlegen | freie Stelle anklicken, oder mit gedrückter Maustaste einen Zeitraum aufziehen, oder **Neuer Termin** |
| Termin ansehen | anklicken: rechts erscheinen Patient, Zeit, Vorbereitung, Checkliste |
| Termin ändern | doppelklicken oder **Bearbeiten** |
| Verschieben | mit der Maus ziehen, auch zu einer anderen Person |
| Dauer ändern | am unteren Rand ziehen |
| Rückgängig (Verschieben, Dauer) | Taste `z` |
| Kopieren, Status setzen, Terminzettel | rechte Maustaste auf den Termin |
| Serie | im Formular **Wiederholung** und **Anzahl der Termine**; Tage mit Konflikt werden ausgelassen und gemeldet |
| Abwesenheit, Besprechung | rechte Maustaste auf eine freie Stelle: **Abwesenheit eintragen** |

Graue Flächen liegen außerhalb der Arbeitszeit. Die rote Linie zeigt die Uhrzeit, ein rotes Dreieck
einen Warnhinweis beim Patienten, der Punkt den Status (Legende links unten).

### Wenn ein Termin nicht passt

Die Agenda nennt den Grund, zum Beispiel: *„Dr. Jonas Okafor hat zu dieser Zeit schon einen Termin
(13:30 – 14:00).“* **Abbrechen** lässt alles, wie es war; **Trotzdem speichern** übernimmt den Termin.

### Freie Zeiten

![Freie Zeiten suchen](img/web-find-de.png)

**Freie Zeiten** öffnet die Suche: Leistung, Person (oder „Egal wer“), frühester Tag, Tageszeit.
Vorschläge berücksichtigen Arbeitszeit, Raum, Gerät und Puffer. Einen auswählen und **Buchen**.

### Woche, Monat, Zeitleiste

![Woche](img/desktop-week-de.png)

In der Woche ist die Ansicht mit ein bis drei eingeblendeten Personen am besten lesbar. Die
Zeitleiste zeigt Räume und Geräte nebeneinander und damit die Lücken.

![Zeitleiste](img/desktop-timeline-de.png)

## Wartezimmer

![Wartezimmer](img/web-waiting-de.png)

Vier Spalten zeigen den Tag: **Erwartet → Wartet → In Behandlung → Erledigt**. Karte anklicken und
**Eingetroffen** wählen, später **Aufrufen** und **Fertig**. Die Agenda merkt sich die Zeiten und
zeigt, wie lange jemand wartet. **Patient ohne Termin** trägt jemanden sofort als eingetroffen ein.
**Tagesliste (PDF)** druckt den Tag.

Für einen Bildschirm im Wartezimmer gibt es eine eigene Anzeige; sie zeigt nur Patientennummern:

![Anzeige im Wartezimmer](img/web-display-de.png)

## Patienten

![Patienten](img/desktop-patients-de.png)

Suchen nach Name, Vorname, Patientennummer, Telefon oder Geburtsdatum, auch mehrere Wörter;
`sorensen` findet *Sørensen*, `mueller` findet *Müller*. Rechts stehen Daten und Termine, dazu
**Neuer Termin**, **Warteliste**, **Recall** und **Datenauskunft**. Gibt es Name und Geburtsdatum
schon, weist die Agenda beim Anlegen darauf hin.

Der **Warnhinweis** (z. B. eine Allergie) erscheint rot an jedem Termin. Medizinische Befunde
gehören nicht in die Agenda.

## Betten

![Betten](img/desktop-beds-de.png)

Zeilen sind Betten, Spalten Tage. Freie Stelle anklicken trägt eine Belegung ein, ein Balken öffnet
sie. Zustände: geplant, aufgenommen, entlassen, abgesagt. Zwei Belegungen zur gleichen Zeit weist die
Agenda zurück.

## Dienstplan

![Dienstplan](img/desktop-roster-de.png)

Feld anklicken, Dienst wählen: Früh, Spät, Nacht, Bereitschaft, Tag. **Woche kopieren** übernimmt
die Woche in die nächste. Abwesenheiten stehen mit im Plan.

## Warteliste

![Warteliste](img/desktop-waitlist-de.png)

Wer einen früheren Termin möchte, kommt auf die Warteliste. Wird ein Termin abgesagt, nennt die
Agenda passende Wartende (Leistung, Person, Tageszeit).

## Erinnerungen und Recalls

![Erinnerungen](img/desktop-reminders-de.png)

Liste der fälligen Erinnerungen mit fertigem Text in der Sprache des Patienten – nur für Patienten,
die zugestimmt haben. **Texte speichern** schreibt alle in eine Textdatei, **Alle als erinnert
markieren** hakt sie ab. Die Agenda verschickt selbst nichts. **Recalls** sind Einladungen zu
Vorsorge oder Impfung, fällig nach einer Anzahl Monate.

## Aufgaben

![Aufgaben](img/desktop-tasks-de.png)

Aufgaben mit zuständiger Person, Patient und Frist. Überfällige sind rot, erledigte blendet
**Erledigte zeigen** ein.

## Auswertung

![Auswertung](img/desktop-statistics-de.png)

Für Woche, Monat oder Quartal: Termine, Auslastung (gebuchte Zeit im Verhältnis zur Arbeitszeit),
Nichterscheinen, mittlere Wartezeit, Absagen, häufigste Leistungen, Verteilung über Tage und
Stunden. **Als Tabelle (CSV)** speichert die Termine des Zeitraums.

## Verwaltung

![Verwaltung](img/desktop-settings-de.png)

Nur für Administratoren. **Personen, Räume, Betten** mit Arbeitszeiten, **Leistungen** mit Dauer,
Puffer, Raum, Gerät, Vorbereitung, Checkliste und Online-Freigabe, **Abwesenheiten**, **Benutzer**,
**Protokoll** und **Praxisdaten** (Name, Adresse, Telefon, Bundesland für die Feiertage).

Arbeitszeiten schreibt man als `08:00-12:00,14:00-18:00`. Was nicht mehr gebraucht wird, auf
**nicht aktiv** setzen statt löschen: alte Termine bleiben so vollständig.

## Online-Terminbuchung (Web)

![Online-Terminbuchung](img/web-booking-de.png)

Patienten wählen Leistung, Arzt und freie Zeit und erhalten einen Code zum Absagen. Der Termin
erscheint im Kalender als **Angefragt**, bis das Team ihn bestätigt (rechte Maustaste → **Bestätigt**).

## Tasten

Sie gelten, wenn kein Eingabefeld aktiv ist.

| Taste | Wirkung |
|---|---|
| `←` `→` | voriger, nächster Tag (Woche, Monat) |
| `↑` `↓` | blättern |
| `t` | heute |
| `n` | neuer Termin |
| `z` | Verschieben rückgängig |
| `1` – `5` | Tag, Woche, Monat, Zeitleiste, Liste |
| `Esc` | Auswahl und Menü schließen |
