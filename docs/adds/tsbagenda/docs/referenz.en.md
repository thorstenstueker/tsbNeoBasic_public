# Reference

[Deutsch](referenz.md)

## Basics

**Day** (`DayNo`): number of the day, 0 = 1 January 1970. **Moment**: minutes since 1 January 1970 00:00 in local time, i.e. `day * 1440 + minute`. Both are `Integer`; convert them with `TsbAgendaTime`. `TsbAgendaTime.NoDay` means “no valid day”. Identifiers (`Id`) are `Integer`, 0 means “none” or “new”.

Records carry a version number: if somebody else has changed the record in the meantime, saving raises a `TsbAgendaException` with `KindOutdated`.

## TsbAgendaStore – backend

**General**

| Member | Meaning |
|---|---|
| `Constructor(db As Database, placeholder As String = "?")` | `"$"` for PostgreSQL |
| `Setup()` | creates missing tables |
| `BeginWork(), EndWork(), AbortWork()` | unit of work, completely or not at all; can be nested; locks out other writers |
| `Revision() As Integer` | rises with every change, also of other workstations |
| `Now(), Today() As Integer` | now (moment), today (day) |
| `FixedNow As Integer` | for tests: fixed time, 0 = clock |
| `Setting(name, fallback) As String, SetSetting(name, value)` | settings |
| `LastConflicts() As TsbAgendaConflict` | reasons after `KindConflict` |
| `KeepPrepared As Boolean` | for tsbmysql: keep statements prepared on the server |
| `LogEntries(limit, tableName, recordId) As RowSet` | change log: `at_time`, `who`, `action`, `table_name`, `record_id`, `detail` |

**Login and users**

| Member | Meaning |
|---|---|
| `LoginRequired As Boolean` | `True`: only with login |
| `Login(name, password) As Boolean, Logout()` | `False`: wrong or locked |
| `CurrentUser As TsbAgendaUser` | user logged in, or `Nil` |
| `Allowed(role) As Boolean` | may the user do this? |
| `Throttle As LoginThrottle` | lock after wrong attempts; on the web the same object for all sessions |
| `PasswordRounds As Integer` | rounds for new passwords (600,000) |
| `Users(), SaveUser(u, password), SetPassword(u, password)` | manage users |

**Persons, rooms, devices, beds, services**

| Member | Meaning |
|---|---|
| `Resources(kind = -1, alsoInactive = False)` | list, by kind (`TsbAgendaResource.Kind…`) |
| `Resource(id), ResourceName(id), SaveResource(r)` | read, save |
| `Types(alsoInactive), TypeOf(id), TypeName(id, lang), SaveType(t)` | services |

**Patients**

| Member | Meaning |
|---|---|
| `SearchPatients(text, limit = 200, alsoInactive = False)` | all words must occur; umlauts do not matter |
| `Patient(id), PatientName(id), PatientCount(), SavePatient(p)` | read, count, save; new ones get a number |
| `Duplicates(p)` | others with the same name and date of birth |
| `PatientData(id) As String` | everything stored as JSON |
| `AnonymizePatient(id)` | removes personal data, cannot be undone |
| `Shared Normalize(s) As String` | form for searching: lower case, ä → ae, ø → o |

**Appointments**

| Member | Meaning |
|---|---|
| `Appointment(id), Appointments(fromMoment, toMoment), DayAppointments(dayNo), PatientAppointments(patientId)` | read |
| `Conflicts(a) As TsbAgendaConflict()` | what speaks against the appointment, without saving |
| `SaveAppointment(a, force = False)` | save; `force` in spite of conflicts |
| `DeleteAppointment(a), SetStatus(a, status)` | delete; status with time stamps |
| `CreateSeries(first, count, unit, every) As Integer()` | series, `unit` 0 days, 1 weeks, 2 months; returns the days left out |
| `SeriesAppointments(seriesId), CancelSeriesFrom(a)` | read a series; cancel it from an appointment on |
| `FindSlots(typeId, persons(), fromMoment, lastDay, minuteFrom, minuteTo, limit, stepMinutes, duration)` | free times as `TsbAgendaSlot()` |
| `WaitingRoom()` | today's appointments for the waiting room |
| `DueReminders(hoursAhead = 48), ReminderText(a), MarkReminded(a)` | reminders |

**Beds, absences, shifts, waiting list, recalls, tasks**

| Member | Meaning |
|---|---|
| `Stays(fromMoment, toMoment, bedId, patientId), Stay(id), SaveStay(s), DeleteStay(s), FreeBeds(fromMoment, toMoment)` | bed occupancy |
| `Absences(fromMoment, toMoment), Absence(id), SaveAbsence(b), DeleteAbsence(b)` | `SaveAbsence` returns the appointments affected |
| `Shifts(fromDay, lastDay), SaveShift(s), DeleteShift(s), CopyWeek(mondayNo)` | duty roster |
| `WaitList(alsoDone), SaveWaitEntry(w), DeleteWaitEntry(w), WaitMatches(a)` | `WaitMatches`: who fits the appointment that becomes free |
| `Recalls(untilDay, alsoDone), SaveRecall(c), DeleteRecall(c)` | recalls |
| `Tasks(alsoDone), SaveTask(t), DeleteTask(t)` | tasks |

**Online booking** (without login)

| Member | Meaning |
|---|---|
| `OnlineTypes(), OnlinePersons(), OnlineSlots(typeId, personId, fromDay, limit = 40)` | what is offered; `personId` 0: anybody |
| `BookOnline(slot, typeId, visitor, note) As String` | books as “requested”, returns the code for cancelling |
| `CancelOnline(code, birthDate) As Boolean` | cancels |

## Records

All have `Id`, `Version` and `Clone()`.

| Member | Meaning |
|---|---|
| `TsbAgendaResource` | `Kind` (`KindPerson` 0, `KindRoom` 1, `KindDevice` 2, `KindBed` 3), `Code`, `Name`, `RoleText` (specialty), `ColorHex`, `Hours`, `Station` (ward), `SortOrder`, `Bookable` (online), `Active`; `SetHours(weekday, "08:00-12:00,14:00-18:00")`, `HoursOf`, `WorksAt`, `MinutesOn`; 1 = Monday |
| `TsbAgendaType` | service: `NameDe`, `NameEn`, `Minutes` (5–720), `BufferAfter` (0–120), `ColorHex`, `RoomId`, `DeviceId`, `PrepDe`, `PrepEn`, `Checklist` (separated by `\|`), `Online`, `RecallMonths`, `Active`; `NameIn(lang)`, `Steps()` |
| `TsbAgendaPatient` | `Number`, `LastName`, `FirstName`, `BirthDate` (`YYYY-MM-DD`), `Sex` (f, m, d), `Phone`, `Mobile`, `Email`, `Street`, `Zip`, `City`, `Insurance` (0 statutory, 1 private, 2 self-payer, 3 accident insurance), `Insurer`, `InsuranceNo`, `Alert`, `Language`, `ReminderOk`, `RecallOk`, `Notes`, `Active` |
| `TsbAgendaAppointment` | `PatientId`, `PersonId`, `RoomId`, `DeviceId`, `TypeId`, `StartsAt`, `EndsAt`, `Status`, `Urgent`, `Video`, `Title`, `Notes`, `SeriesId`, `ArrivedAt`, `StartedAt`, `FinishedAt`, `RemindedAt`, `BookingCode`; `DayNo`, `Minutes`, `TimeRange`, `StepDone(i)`, `SetStep(i, done)` |
| … Status | `StatusRequested` 0, `StatusPlanned` 1, `StatusConfirmed` 2, `StatusArrived` 3, `StatusInTreatment` 4, `StatusDone` 5, `StatusNoShow` 6, `StatusCancelled` 7 |
| `TsbAgendaAbsence` | `ResourceId` (0: whole practice), `Kind` (0 vacation, 1 illness, 2 training, 3 meeting, 4 maintenance, 5 closed), `StartsAt`, `EndsAt`, `Note` |
| `TsbAgendaStay` | `BedId`, `PatientId`, `StartsAt`, `EndsAt`, `Status` (0 planned, 1 admitted, 2 discharged, 3 cancelled), `Reason`, `Notes` |
| `TsbAgendaShift` | `PersonId`, `DayNo`, `Kind` (0 early, 1 late, 2 night, 3 on call, 4 day), `Note` |
| `TsbAgendaWaitEntry` | `PatientId`, `TypeId`, `PersonId` (0: any), `DayTime` (0 any, 1 morning, 2 afternoon), `Urgent`, `Since`, `Note`, `Done` |
| `TsbAgendaRecall` | `PatientId`, `TypeId`, `DueDay`, `Status` (0 open, 1 contacted, 2 done), `Note` |
| `TsbAgendaTask` | `Title`, `PersonId`, `PatientId`, `DueDay`, `Urgent`, `Done` |
| `TsbAgendaUser` | `Login`, `Name`, `Role` (`RoleReader` 0, `RoleReception` 1, `RoleDoctor` 2, `RoleAdmin` 3), `PersonId`, `Language`, `Active` |
| `TsbAgendaSlot` | `PersonId`, `RoomId`, `DeviceId`, `StartsAt`, `EndsAt` |
| `TsbAgendaConflict` | `Key`, `Detail`, `Other` (the other appointment), `Text(lang)` |

## TsbAgendaException

| Member | Meaning |
|---|---|
| `Kind` | `KindInvalid` 1 input, `KindForbidden` 2 no permission, `KindOutdated` 3 changed in the meantime, `KindNotFound` 4, `KindConflict` 5, `KindDatabase` 6 |
| `Key As String` | key of the text: `TsbAgendaTexts.T(lang, e.Key)` |

## Helper modules

| Member | Meaning |
|---|---|
| `TsbAgendaTime` | `DayNumber(y, m, d)`, `DayParts`, `Weekday` (1 = Monday), `WeekNumber` (ISO), `AddMonths`, `Moment(day, minute)`, `DayOfMoment`, `MinuteOf`, `DayToSQL`, `MomentToSQL`, `DayFromSQL`, `MomentFromSQL`, `ParseDay`, `ParseTime`, `DayText`, `TimeText`, `AgeOn` |
| `TsbAgendaHolidays` | `HolidayName(dayNo, state, lang)`, empty = no holiday; `EasterSunday(year)` |
| `TsbAgendaTexts` | `T(lang, key)`, `SetText(lang, key, text)`, `Keys()`, `WeekdayName`, `MonthName`, `LongDay` |
| `TsbAgendaExport` | `ICS(store, list(), lang, withNames)`, `CSV(store, list(), lang)`, `DayListPDF(store, dayNo, personId, lang)`, `SlipPDF(store, a)`; the result is the content of the file |
| `TsbAgendaStats` | `New TsbAgendaStats(store, fromDay, toDay)`: `Total`, `Done`, `NoShows`, `Cancelled`, `Online`, `BookedMinutes`, `AvailableMinutes`, `AverageWait` (-1: none), `Utilisation()`, `NoShowRate()`, `PersonIds/PersonBooked/PersonAvailable`, `TypeIds/TypeCounts`, `DayCounts`, `HourCounts(weekday, hour)` |

## Controls

**TsbAgendaPanel** (desktop) and **TsbWebAgendaPanel** (web)

| Member | Meaning |
|---|---|
| `Start(store, lang = "de")` | shows the agenda |
| `Board() As TsbAgendaBoard` | control, see below |
| `Event SaveFile(name, mimeType, content) As Boolean` | `True`: taken care of; otherwise save dialog or download |
| `Event LanguageChanged(lang)` | the language was switched |

**TsbWebBookingPanel** (web)

| Member | Meaning |
|---|---|
| `Start(store, lang = "de"), Event Booked(code)` | online booking for patients |

**TsbWebAgendaService** (web)

| Member | Meaning |
|---|---|
| `Constructor(store), Handle(request) As Boolean` | `True`: the address belongs to the agenda and has been answered |
| `ApiKey As String, NamesInCalendar As Boolean` | key; names of patients in the calendar subscription |

## TsbAgendaBoard – control

| Member | Meaning |
|---|---|
| `Page As Integer` | `PageCalendar`, `PageWaiting`, `PagePatients`, `PageBeds`, `PageRoster`, `PageWaitList`, `PageReminders`, `PageTasks`, `PageStats`, `PageSettings` |
| `Dark, DisplayOnly As Boolean` | dark; only the display for the waiting room |
| `SetLanguage(lang), Notice(text, isError), Search(text)` | language, message at the bottom, patient search |
| `Execute(action, arg, arg2)` | carry out a command: `today`, `move` (±1), `view` (0–4), `day` (day), `new`, `walkin`, `find`, `edit`, `goto`, `status` (appointment, status), `openpatient`, `newpatient`, `daylist`, `slip`, `ics`, `csv`, `undo`, `login`, `logout` |

For a control of your own, for instance for another platform: `Paint`, `MouseDown`, `MouseDrag`, `MouseUp`, `DoubleClick`, `Wheel`, `KeyDown`, `MenuAt` or `OpenMenu`, `HitAt`, `CheckForChanges`, `FormChanged`, `SubmitForm` and the events `Changed`, `ShowForm`, `CloseForm`, `SaveFile`, `LanguageChanged`. Use `Source/Desktop/TsbAgendaPanel.tsbnb` as a model.

## Tables of the database

`agenda_meta` (settings, change counter), `agenda_resource`, `agenda_type`, `agenda_patient`, `agenda_appointment`, `agenda_absence`, `agenda_stay`, `agenda_wait`, `agenda_recall`, `agenda_task`, `agenda_shift`, `agenda_user`, `agenda_log`. Other programs should only read: checks, log and change counter are done by the backend.
