# Referenz

[English](referenz.en.md)

## Grundbegriffe

**Tag** (`DayNo`): Nummer des Tages, 0 = 1.1.1970. **Moment**: Minuten seit 1.1.1970 00:00 in Ortszeit, also `Tag * 1440 + Minute`. Beides sind `Integer`; umrechnen mit `TsbAgendaTime`. `TsbAgendaTime.NoDay` heißt „kein gültiger Tag“. Kennungen (`Id`) sind `Integer`, 0 heißt „keine“ oder „neu“.

Gespeichert wird mit Versionsnummer: Hat jemand anders den Datensatz inzwischen geändert, löst das Speichern `TsbAgendaException` mit `KindOutdated` aus.

## TsbAgendaStore – Backend

**Allgemein**

| Member | Bedeutung |
|---|---|
| `Constructor(db As Database, placeholder As String = "?")` | `"$"` für PostgreSQL |
| `Setup()` | legt fehlende Tabellen an |
| `BeginWork(), EndWork(), AbortWork()` | Arbeitsschritt, ganz oder gar nicht; schachtelbar; sperrt andere Schreibende |
| `Revision() As Integer` | steigt mit jeder Änderung, auch von anderen Arbeitsplätzen |
| `Now(), Today() As Integer` | jetzt (Moment), heute (Tag) |
| `FixedNow As Integer` | für Tests: fester Zeitpunkt, 0 = Uhr |
| `Setting(name, fallback) As String, SetSetting(name, value)` | Einstellungen |
| `LastConflicts() As TsbAgendaConflict` | Gründe nach `KindConflict` |
| `KeepPrepared As Boolean` | für tsbmysql: Anweisungen auf dem Server vorbereitet halten |
| `LogEntries(limit, tableName, recordId) As RowSet` | Änderungsprotokoll: `at_time`, `who`, `action`, `table_name`, `record_id`, `detail` |

**Anmeldung und Benutzer**

| Member | Bedeutung |
|---|---|
| `LoginRequired As Boolean` | `True`: nur mit Anmeldung |
| `Login(name, password) As Boolean, Logout()` | `False`: falsch oder gesperrt |
| `CurrentUser As TsbAgendaUser` | angemeldeter Benutzer oder `Nil` |
| `Allowed(role) As Boolean` | darf der Benutzer das? |
| `Throttle As LoginThrottle` | Sperre nach Fehlversuchen; im Web für alle Sitzungen dieselbe |
| `PasswordRounds As Integer` | Runden für neue Passwörter (600 000) |
| `Users(), SaveUser(u, password), SetPassword(u, password)` | Benutzer verwalten |

**Personen, Räume, Geräte, Betten, Leistungen**

| Member | Bedeutung |
|---|---|
| `Resources(kind = -1, alsoInactive = False)` | Liste, nach Art (`TsbAgendaResource.Kind…`) |
| `Resource(id), ResourceName(id), SaveResource(r)` | lesen, speichern |
| `Types(alsoInactive), TypeOf(id), TypeName(id, lang), SaveType(t)` | Leistungen |

**Patienten**

| Member | Bedeutung |
|---|---|
| `SearchPatients(text, limit = 200, alsoInactive = False)` | alle Wörter müssen vorkommen; Umlaute egal |
| `Patient(id), PatientName(id), PatientCount(), SavePatient(p)` | lesen, zählen, speichern; neue erhalten eine Nummer |
| `Duplicates(p)` | andere mit gleichem Namen und Geburtsdatum |
| `PatientData(id) As String` | alles Gespeicherte als JSON |
| `AnonymizePatient(id)` | entfernt Personendaten, nicht umkehrbar |
| `Shared Normalize(s) As String` | Suchform: klein, ä → ae, ø → o |

**Termine**

| Member | Bedeutung |
|---|---|
| `Appointment(id), Appointments(fromMoment, toMoment), DayAppointments(dayNo), PatientAppointments(patientId)` | lesen |
| `Conflicts(a) As TsbAgendaConflict()` | was gegen den Termin spricht, ohne zu speichern |
| `SaveAppointment(a, force = False)` | speichern; `force` trotz Konflikten |
| `DeleteAppointment(a), SetStatus(a, status)` | löschen; Status mit Zeitstempeln |
| `CreateSeries(first, count, unit, every) As Integer()` | Serie, `unit` 0 Tage, 1 Wochen, 2 Monate; liefert ausgelassene Tage |
| `SeriesAppointments(seriesId), CancelSeriesFrom(a)` | Serie lesen; ab einem Termin absagen |
| `FindSlots(typeId, persons(), fromMoment, lastDay, minuteFrom, minuteTo, limit, stepMinutes, duration)` | freie Zeiten als `TsbAgendaSlot()` |
| `WaitingRoom()` | heutige Termine für das Wartezimmer |
| `DueReminders(hoursAhead = 48), ReminderText(a), MarkReminded(a)` | Erinnerungen |

**Betten, Abwesenheiten, Dienste, Warteliste, Recalls, Aufgaben**

| Member | Bedeutung |
|---|---|
| `Stays(fromMoment, toMoment, bedId, patientId), Stay(id), SaveStay(s), DeleteStay(s), FreeBeds(fromMoment, toMoment)` | Bettenbelegung |
| `Absences(fromMoment, toMoment), Absence(id), SaveAbsence(b), DeleteAbsence(b)` | `SaveAbsence` liefert betroffene Termine |
| `Shifts(fromDay, lastDay), SaveShift(s), DeleteShift(s), CopyWeek(mondayNo)` | Dienstplan |
| `WaitList(alsoDone), SaveWaitEntry(w), DeleteWaitEntry(w), WaitMatches(a)` | `WaitMatches`: wer passt auf den frei werdenden Termin |
| `Recalls(untilDay, alsoDone), SaveRecall(c), DeleteRecall(c)` | Wiedereinbestellung |
| `Tasks(alsoDone), SaveTask(t), DeleteTask(t)` | Aufgaben |

**Online-Buchung** (ohne Anmeldung)

| Member | Bedeutung |
|---|---|
| `OnlineTypes(), OnlinePersons(), OnlineSlots(typeId, personId, fromDay, limit = 40)` | was angeboten wird; `personId` 0: egal wer |
| `BookOnline(slot, typeId, visitor, note) As String` | bucht als „angefragt“, liefert den Code zum Absagen |
| `CancelOnline(code, birthDate) As Boolean` | sagt ab |

## Datensätze

Alle haben `Id`, `Version` und `Clone()`.

| Member | Bedeutung |
|---|---|
| `TsbAgendaResource` | `Kind` (`KindPerson` 0, `KindRoom` 1, `KindDevice` 2, `KindBed` 3), `Code`, `Name`, `RoleText` (Fachgebiet), `ColorHex`, `Hours`, `Station`, `SortOrder`, `Bookable` (online), `Active`; `SetHours(weekday, "08:00-12:00,14:00-18:00")`, `HoursOf`, `WorksAt`, `MinutesOn`; 1 = Montag |
| `TsbAgendaType` | Leistung: `NameDe`, `NameEn`, `Minutes` (5–720), `BufferAfter` (0–120), `ColorHex`, `RoomId`, `DeviceId`, `PrepDe`, `PrepEn`, `Checklist` (mit `\|` getrennt), `Online`, `RecallMonths`, `Active`; `NameIn(lang)`, `Steps()` |
| `TsbAgendaPatient` | `Number`, `LastName`, `FirstName`, `BirthDate` (`JJJJ-MM-TT`), `Sex` (f, m, d), `Phone`, `Mobile`, `Email`, `Street`, `Zip`, `City`, `Insurance` (0 gesetzlich, 1 privat, 2 Selbstzahler, 3 Unfallkasse), `Insurer`, `InsuranceNo`, `Alert`, `Language`, `ReminderOk`, `RecallOk`, `Notes`, `Active` |
| `TsbAgendaAppointment` | `PatientId`, `PersonId`, `RoomId`, `DeviceId`, `TypeId`, `StartsAt`, `EndsAt`, `Status`, `Urgent`, `Video`, `Title`, `Notes`, `SeriesId`, `ArrivedAt`, `StartedAt`, `FinishedAt`, `RemindedAt`, `BookingCode`; `DayNo`, `Minutes`, `TimeRange`, `StepDone(i)`, `SetStep(i, done)` |
| … Status | `StatusRequested` 0 angefragt, `StatusPlanned` 1, `StatusConfirmed` 2, `StatusArrived` 3, `StatusInTreatment` 4, `StatusDone` 5, `StatusNoShow` 6, `StatusCancelled` 7 |
| `TsbAgendaAbsence` | `ResourceId` (0: ganze Praxis), `Kind` (0 Urlaub, 1 Krankheit, 2 Fortbildung, 3 Besprechung, 4 Wartung, 5 geschlossen), `StartsAt`, `EndsAt`, `Note` |
| `TsbAgendaStay` | `BedId`, `PatientId`, `StartsAt`, `EndsAt`, `Status` (0 geplant, 1 aufgenommen, 2 entlassen, 3 abgesagt), `Reason`, `Notes` |
| `TsbAgendaShift` | `PersonId`, `DayNo`, `Kind` (0 Früh, 1 Spät, 2 Nacht, 3 Bereitschaft, 4 Tag), `Note` |
| `TsbAgendaWaitEntry` | `PatientId`, `TypeId`, `PersonId` (0: egal), `DayTime` (0 egal, 1 vormittags, 2 nachmittags), `Urgent`, `Since`, `Note`, `Done` |
| `TsbAgendaRecall` | `PatientId`, `TypeId`, `DueDay`, `Status` (0 offen, 1 kontaktiert, 2 erledigt), `Note` |
| `TsbAgendaTask` | `Title`, `PersonId`, `PatientId`, `DueDay`, `Urgent`, `Done` |
| `TsbAgendaUser` | `Login`, `Name`, `Role` (`RoleReader` 0, `RoleReception` 1, `RoleDoctor` 2, `RoleAdmin` 3), `PersonId`, `Language`, `Active` |
| `TsbAgendaSlot` | `PersonId`, `RoomId`, `DeviceId`, `StartsAt`, `EndsAt` |
| `TsbAgendaConflict` | `Key`, `Detail`, `Other` (der andere Termin), `Text(lang)` |

## TsbAgendaException

| Member | Bedeutung |
|---|---|
| `Kind` | `KindInvalid` 1 Eingabe, `KindForbidden` 2 Recht fehlt, `KindOutdated` 3 inzwischen geändert, `KindNotFound` 4, `KindConflict` 5, `KindDatabase` 6 |
| `Key As String` | Schlüssel des Textes: `TsbAgendaTexts.T(lang, e.Key)` |

## Hilfsmodule

| Member | Bedeutung |
|---|---|
| `TsbAgendaTime` | `DayNumber(y, m, d)`, `DayParts`, `Weekday` (1 = Montag), `WeekNumber` (ISO), `AddMonths`, `Moment(day, minute)`, `DayOfMoment`, `MinuteOf`, `DayToSQL`, `MomentToSQL`, `DayFromSQL`, `MomentFromSQL`, `ParseDay`, `ParseTime`, `DayText`, `TimeText`, `AgeOn` |
| `TsbAgendaHolidays` | `HolidayName(dayNo, state, lang)`, leer = kein Feiertag; `EasterSunday(year)` |
| `TsbAgendaTexts` | `T(lang, key)`, `SetText(lang, key, text)`, `Keys()`, `WeekdayName`, `MonthName`, `LongDay` |
| `TsbAgendaExport` | `ICS(store, list(), lang, withNames)`, `CSV(store, list(), lang)`, `DayListPDF(store, dayNo, personId, lang)`, `SlipPDF(store, a)`; Ergebnis ist der Inhalt der Datei |
| `TsbAgendaStats` | `New TsbAgendaStats(store, fromDay, toDay)`: `Total`, `Done`, `NoShows`, `Cancelled`, `Online`, `BookedMinutes`, `AvailableMinutes`, `AverageWait` (-1: keine), `Utilisation()`, `NoShowRate()`, `PersonIds/PersonBooked/PersonAvailable`, `TypeIds/TypeCounts`, `DayCounts`, `HourCounts(Wochentag, Stunde)` |

## Bedienelemente

**TsbAgendaPanel** (Desktop) und **TsbWebAgendaPanel** (Web)

| Member | Bedeutung |
|---|---|
| `Start(store, lang = "de")` | zeigt die Agenda |
| `Board() As TsbAgendaBoard` | Steuerung, siehe unten |
| `Event SaveFile(name, mimeType, content) As Boolean` | `True`: selbst erledigt; sonst Speicherdialog oder Download |
| `Event LanguageChanged(lang)` | Sprache wurde umgeschaltet |

**TsbWebBookingPanel** (Web)

| Member | Bedeutung |
|---|---|
| `Start(store, lang = "de"), Event Booked(code)` | Online-Buchung für Patienten |

**TsbWebAgendaService** (Web)

| Member | Bedeutung |
|---|---|
| `Constructor(store), Handle(request) As Boolean` | `True`: Adresse gehört zur Agenda und ist beantwortet |
| `ApiKey As String, NamesInCalendar As Boolean` | Schlüssel; Patientennamen im Kalender-Abo |

## TsbAgendaBoard – Steuerung

| Member | Bedeutung |
|---|---|
| `Page As Integer` | `PageCalendar`, `PageWaiting`, `PagePatients`, `PageBeds`, `PageRoster`, `PageWaitList`, `PageReminders`, `PageTasks`, `PageStats`, `PageSettings` |
| `Dark, DisplayOnly As Boolean` | dunkel; nur Wartezimmer-Anzeige |
| `SetLanguage(lang), Notice(text, isError), Search(text)` | Sprache, Meldung am unteren Rand, Patientensuche |
| `Execute(action, arg, arg2)` | Befehl ausführen: `today`, `move` (±1), `view` (0–4), `day` (Tag), `new`, `walkin`, `find`, `edit`, `goto`, `status` (Termin, Status), `openpatient`, `newpatient`, `daylist`, `slip`, `ics`, `csv`, `undo`, `login`, `logout` |

Für ein eigenes Bedienelement, etwa für eine andere Plattform: `Paint`, `MouseDown`, `MouseDrag`, `MouseUp`, `DoubleClick`, `Wheel`, `KeyDown`, `MenuAt` oder `OpenMenu`, `HitAt`, `CheckForChanges`, `FormChanged`, `SubmitForm` und die Ereignisse `Changed`, `ShowForm`, `CloseForm`, `SaveFile`, `LanguageChanged`. Vorlage ist `Source/Desktop/TsbAgendaPanel.tsbnb`.

## Tabellen der Datenbank

`agenda_meta` (Einstellungen, Änderungszähler), `agenda_resource`, `agenda_type`, `agenda_patient`, `agenda_appointment`, `agenda_absence`, `agenda_stay`, `agenda_wait`, `agenda_recall`, `agenda_task`, `agenda_shift`, `agenda_user`, `agenda_log`. Andere Programme sollten nur lesen: Prüfungen, Protokoll und Änderungszähler laufen im Backend.
