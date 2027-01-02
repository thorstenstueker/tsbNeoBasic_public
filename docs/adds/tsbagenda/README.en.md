# tsbagenda – agenda for doctors' practices and practice clinics

[Deutsch](README.md)

Add for tsbNeoBasic: appointments, waiting room, patients, beds, duty roster, waiting list,
reminders, tasks and statistics – as a ready-made control for **desktop programs** and for
**web programs**, with a shared **backend**. The user interface is German and English and can be
switched at any time. Pure tsbNeoBasic source code, version 27.0.0.

![Day view](docs/img/desktop-day-en.png)

| Desktop | Web |
|---|---|
| ![Appointment on the desktop](docs/img/desktop-appointment-en.png) | ![Appointment on the web](docs/img/web-appointment-en.png) |
| ![Waiting room](docs/img/desktop-waiting-en.png) | ![Online booking](docs/img/web-booking-en.png) |
| ![Beds](docs/img/desktop-beds-en.png) | ![Statistics](docs/img/web-statistics-en.png) |

All pictures show the example that comes with the add, with invented people; more in `docs/img/`.

## What the add can do

| Area | Functions |
|---|---|
| Calendar | day, week, month, timeline, list; by person or by room and device; colours by person, service or status; move and extend with the mouse; undo; series; copy and paste; follow-up appointment; public holidays of each German state |
| Checks | double booking of person, room, device and patient, working hours, absences, buffers, holidays; a warning with the reason, “save anyway” is possible |
| Free times | search by service, person, time of day; takes room, device and buffer into account |
| Waiting room | expected, waiting, in treatment, done; waiting time in minutes; patients without appointment; display for the waiting room with patient numbers only |
| Patients | search that ignores umlauts, alert, duplicate check, history of appointments, export of personal data, anonymising |
| Beds | occupancy plan, planned admission, discharge, free beds |
| Duty roster | early, late, night, on call, day; copy a week; absences |
| Waiting list and recall | matching patients when an appointment is cancelled; recall after a number of months |
| Reminders | due reminders with a finished text in the patient's language; export as text file |
| Tasks | for persons, with patient and due date |
| Statistics | appointments, utilisation, no-shows, waiting time, most frequent services, distribution over the week; CSV |
| Output | day list and appointment slip (PDF), calendar file (ICS), CSV, JSON |
| Web only | online booking and cancelling for patients, interface with JSON and calendar subscription |
| Several workstations | work at the same time, changes appear everywhere within seconds; login with four roles; change log; use PostgreSQL or MySQL/MariaDB for this |

## In five minutes

The example creates a database with invented data when it is started for the first time.

```sh
tools/build-examples.sh /tmp/agenda
AGENDA_LANG=en /tmp/agenda/desktop/build/linux-x64/Praxis                                  # desktop
AGENDA_LANG=en AGENDA_LOGIN=0 /tmp/agenda/web/build/linux-x64/PraxisWeb --bind=127.0.0.1   # web, port 8080
```

In the browser: `http://127.0.0.1:8080/` (practice), `/#booking` (patients), `/#display` (waiting
room). With login (without `AGENDA_LOGIN=0`): `admin`, `empfang`, `arzt`, `gast`, password
`agenda-demo`.

In your own program, here a desktop window with the control `Agenda As TsbAgendaPanel`:

```basic
Handles Sub Open()
  Var db As New SQLiteDatabase
  db.DatabaseFile = SpecialFolder.ApplicationData.Child("practice.sqlite")
  db.CreateDatabase
  Var store As New TsbAgendaStore(db)
  store.Setup
  Agenda.Start(store, "en")
End Sub
```

## Documentation

| File | Content |
|---|---|
| [docs/handbuch.en.md](docs/handbuch.en.md) | user guide for the practice team |
| [docs/einbinden.en.md](docs/einbinden.en.md) | use in desktop and web programs, databases, online booking, interface |
| [docs/referenz.en.md](docs/referenz.en.md) | all classes and members |
| [docs/sicherheit.en.md](docs/sicherheit.en.md) | data protection, roles, operation in a network |
| ROADMAP.md | state, tests, open points (German) |

## Structure

| Folder | Content | Needed for |
|---|---|---|
| `Source/Core/` | backend: data, checks, output; no user interface | always |
| `Source/Ui/` | shared user interface (draws and controls the agenda) | desktop, web |
| `Source/Desktop/` | `TsbAgendaPanel` and the form window | desktop |
| `Source/Web/` | `TsbWebAgendaPanel`, `TsbWebBookingPanel`, `TsbWebAgendaService` | web |
| `Examples/`, `Tests/`, `tools/` | examples, tests, scripts | – |

## Limits

- Planning only: no medical record, no findings, no billing, no card reader, no connection to
  practice management systems or the German telematics infrastructure. Not a medical device.
- Reminders are prepared but not sent (no e-mail or text message service is included).
- “Video consultation” is a mark on the appointment, not video technology.
- The web agenda is a picture: screen readers cannot read it. Forms and online booking are normal
  fields.
- Made for screens of about 1000 points width and more, not for phones.
- With MySQL/MariaDB use tsbmysql 27.0.1 or newer; 27.0.0 is slow (ROADMAP.md, A-2).
