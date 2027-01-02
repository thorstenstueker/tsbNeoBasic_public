# User guide for the practice team

[Deutsch](handbuch.md)

The agenda looks the same in the desktop program and in the browser. The areas are on the left; at
the top right are the patient search, the language (DE/EN), light or dark appearance and – with
login – your own user.

## Calendar

![Day view with details](img/desktop-details-en.png)

Views at the top right: **Day**, **Week**, **Month**, **Timeline**, **List**. The day view has one
column per person, with **Rooms** one per room and device. Persons can be shown and hidden on the
left; the small calendar jumps to a day.

| Task | How |
|---|---|
| Create an appointment | click a free place, or drag over a period of time, or **New appointment** |
| Look at an appointment | click it: patient, time, preparation and checklist appear on the right |
| Change it | double click or **Edit** |
| Move it | drag it with the mouse, also to another person |
| Change its length | drag the lower edge |
| Undo (moving, length) | key `z` |
| Copy, set the status, slip | right mouse button on the appointment |
| Series | **Repeat** and **Number of appointments** in the form; days with a conflict are left out and reported |
| Absence, meeting | right mouse button on a free place, then **Enter absence** |

Grey areas are outside of working hours. The red line shows the time, a red triangle an alert of the
patient, the dot the status (legend at the lower left).

### If an appointment does not fit

The agenda names the reason, for example that the doctor already has an appointment from 13:30 to
14:00. **Cancel** leaves everything as it was; **Save anyway** saves the appointment.

### Free times

**Free times** opens the search: service, person (or anybody), earliest day, time of day.
Suggestions take working hours, room, device and buffer into account. Choose one and book it.

![Searching for free times (German)](img/web-find-de.png)

### Week, month, timeline

![Week](img/desktop-week-en.png)

The week is easiest to read with one to three persons shown. The timeline shows rooms and devices
side by side, and so the gaps.

![Timeline](img/desktop-timeline-en.png)

## Waiting room

![Waiting room](img/web-waiting-en.png)

Four columns show the day: **Expected → Waiting → In treatment → Done**. Click a card and choose
**Arrived**, later **Call in** and **Finish**. The agenda remembers the times and shows how long
somebody has been waiting. **Walk-in patient** enters somebody as arrived at once. **Day list
(PDF)** prints the day.

There is a display of its own for a screen in the waiting room; it only shows patient numbers:

![Display in the waiting room](img/web-display-en.png)

## Patients

![Patients](img/desktop-patients-en.png)

Search by name, first name, patient number, phone or date of birth, also with several words;
`sorensen` finds *Sørensen*, `mueller` finds *Müller*. On the right are the data and appointments,
with **New appointment**, **Waiting list**, **Recall** and **Export data**. If name and date of birth
exist already, the agenda says so when a patient is created.

The **alert** (e.g. an allergy) appears in red at every appointment. Medical findings do not belong
in the agenda.

## Beds

![Beds](img/desktop-beds-en.png)

Rows are beds, columns are days. Click a free place to enter a stay, click a bar to open it. States:
planned, admitted, discharged, cancelled. The agenda refuses two stays in one bed at the same time.

## Duty roster

Click a field and choose the shift: early, late, night, on call, day. The week can be copied to the
next one. Absences are shown in the plan.

![Duty roster (German)](img/desktop-roster-de.png)

## Waiting list

Patients who want an earlier appointment are put on the waiting list. When an appointment is
cancelled, the agenda names the patients who match (service, person, time of day).

![Waiting list (German)](img/desktop-waitlist-de.png)

## Reminders and recalls

The list of due reminders with a finished text in the patient's language – only for patients who
have agreed. The texts can be saved to a file and marked as done. The agenda itself does not send
anything. **Recalls** are invitations to check-ups or vaccinations, due after a number of months.

![Reminders (German)](img/desktop-reminders-de.png)

## Tasks

Tasks with a responsible person, patient and due date. Overdue tasks are red; finished ones can be
shown again.

![Tasks (German)](img/desktop-tasks-de.png)

## Statistics

![Statistics](img/desktop-statistics-en.png)

For a week, month or quarter: appointments, utilisation (booked time compared with working hours),
no-shows, average waiting time, cancellations, most frequent services, distribution over days and
hours. **As table (CSV)** saves the appointments of the period.

## Settings

Only for administrators: persons, rooms and beds with working hours; services with duration, buffer,
room, device, preparation, checklist and online booking; absences; users; change log; data of the
practice (name, address, phone, German state for the holidays).

![Settings (German)](img/desktop-settings-de.png)

Working hours are written as `08:00-12:00,14:00-18:00`. Set what is no longer needed to not active
instead of deleting it: old appointments stay complete.

## Online booking (web)

![Online booking](img/web-booking-en.png)

Patients choose service, doctor and a free time and get a code for cancelling. The appointment is
shown in the calendar as **Requested** until the team confirms it (right mouse button →
**Confirmed**).

## Keys

They work while no input field is active.

| Key | Effect |
|---|---|
| `←` `→` | previous, next day (week, month) |
| `↑` `↓` | scroll |
| `t` | today |
| `n` | new appointment |
| `z` | undo moving |
| `1` – `5` | day, week, month, timeline, list |
| `Esc` | close selection and menu |
