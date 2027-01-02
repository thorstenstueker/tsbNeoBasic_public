# Using the add in a program

[Deutsch](einbinden.md)

## Files

Copy the folders into the project folder; tsbNeoBasic compiles everything below it.

| Program | Folders | In addition |
|---|---|---|
| Desktop | `Core`, `Ui`, `Desktop` | a database add |
| Web | `Core`, `Ui`, `Web` | a database add |
| Console, service, import | `Core` | a database add |

Do not put `Desktop` and `Web` into the same project.

## Database

| Database | Add | Call |
|---|---|---|
| SQLite (file) | tsbsqlite | `New TsbAgendaStore(db)` |
| PostgreSQL | tsbpostgres | `New TsbAgendaStore(db, "$")` |
| MySQL, MariaDB | tsbmysql from 27.0.1 on | `New TsbAgendaStore(db)` and `store.KeepPrepared = True` |

`store.Setup` creates missing tables (all begin with `agenda_`) and may run at every start. SQLite is
sufficient for one workstation. **For several users at the same time use PostgreSQL (tsbpostgres) or
MySQL/MariaDB (tsbmysql)**, also for the web agenda: if several connections write to one SQLite file
at the same time, saving can fail with "database is locked".

## Desktop

Place a control of the type `TsbAgendaPanel` on a window, anchor it on all sides and start it:

```basic
Window MainWindow
  Layout As Window
    Size = 1280, 800
    Title = "Agenda"
    Visible = True
    Resizeable = True
    Control Agenda As TsbAgendaPanel
      Frame = 0, 0, 1280, 800
      Anchor = Left, Top, Right, Bottom
    End Control
  End Layout

  Handles Sub Open()
    Var db As New SQLiteDatabase
    db.DatabaseFile = SpecialFolder.ApplicationData.Child("practice.sqlite")
    db.CreateDatabase
    Var store As New TsbAgendaStore(db)
    store.Setup
    store.LoginRequired = True
    Agenda.Start(store, "en")
  End Sub

  ' without this part the control asks where to save
  Handles Function Agenda.SaveFile(name As String, mimeType As String, content As String) As Boolean
    If mimeType <> "application/pdf" Then Return False
    Var f As FolderItem = SpecialFolder.Temporary.Child(name)
    Var b As BinaryStream = BinaryStream.Create(f, True)
    b.Write(content)
    b.Close
    f.Launch
    Return True
  End Function
End Window
```

With `LoginRequired = True` there must already be a user at the first start, see
[First user](#first-user).

## Web

Place `TsbWebAgendaPanel` on a page in the same way. **Every session needs its own store with its own
database connection**, because sessions run at the same time. Only `Throttle` (the lock after wrong
passwords) is shared by all. The example uses SQLite for trying it out; in operation with several users
use PostgreSQL or MySQL/MariaDB (see [Database](#database)).

```basic
' App (WebApplication)
Property Throttle As LoginThrottle

Function NewStore() As TsbAgendaStore
  Var db As New SQLiteDatabase
  db.DatabaseFile = New FolderItem("/var/lib/practice/agenda.sqlite")
  db.CreateDatabase
  Var store As New TsbAgendaStore(db)
  store.Throttle = Throttle
  store.LoginRequired = True
  Return store
End Function

Handles Sub Open(args() As String)
  Throttle = New LoginThrottle(5, 30)
  NewStore.Setup
End Sub
```

```basic
' page with the control Agenda As TsbWebAgendaPanel
Handles Sub Shown()
  Agenda.Start(App.NewStore, "en")
End Sub
```

### Online booking

Place `TsbWebBookingPanel` (720 × 820) on a page:

```basic
Booking.Start(App.NewStore, "en")

Handles Sub Booking.Booked(code As String)
  ' e.g. tell the practice
End Sub
```

Only services and persons released for online booking are offered, at most `online_days` days ahead
(default 60). A patient can have at most three unconfirmed requests. The page needs no login and does
not reveal whether somebody is known.

### Display in the waiting room

```basic
Agenda.Start(store, "en")
Agenda.Board.DisplayOnly = True
```

This needs `store.LoginRequired = False`. The display accepts no input.

### Interface (JSON, calendar)

```basic
Handles Function HandleSpecialURL(Request As WebRequest) As Boolean
  Var service As New TsbWebAgendaService(NewStoreForService)   ' LoginRequired = False
  service.ApiKey = System.EnvironmentVariable("AGENDA_KEY")
  Return service.Handle(Request)
End Function
```

| Address | Content | Key |
|---|---|---|
| `GET /api/agenda/types` | services bookable online | no |
| `GET /api/agenda/persons` | persons bookable online | no |
| `GET /api/agenda/slots?type=7&person=1&from=2027-01-13` | free times | no |
| `POST /api/agenda/bookings` | request an appointment, answer `{"code": "…"}`, status 201 | no |
| `POST /api/agenda/cancel` | `{"code": "…", "birth_date": "1980-02-01"}` | no |
| `GET /api/agenda/appointments?from=…&to=…&person=…` | appointments with names of patients | yes |
| `GET /api/agenda/calendar.ics?person=1&key=…` | calendar subscription, without names of patients | yes |

```sh
curl -X POST http://127.0.0.1:8080/api/agenda/bookings -d '{
  "type": 61, "person": 9, "starts_at": "2027-01-13 09:00", "language": "en",
  "first_name": "Erika", "last_name": "Muster", "birth_date": "1980-02-01",
  "phone": "030 23125 000", "note": "" }'
```

The key is sent in the header `Authorization: Bearer …` and needs at least 16 characters; without
`ApiKey` the protected addresses are switched off. `&lang=de` gives texts in German. Errors are
returned as `{"error": "…", "message": "…"}` with status 400, 401, 404, 405 or 409 (the time has been
taken in the meantime).

## Only the backend

```basic
' create an appointment
Var a As New TsbAgendaAppointment
a.PatientId = patient.Id
a.PersonId = doctor.Id
a.TypeId = service.Id
a.StartsAt = TsbAgendaTime.MomentFromSQL("2027-01-13 09:00")
a.EndsAt = a.StartsAt + 30
Try
  store.SaveAppointment(a)
Catch e As TsbAgendaException
  If e.Kind = TsbAgendaException.KindConflict Then
    For Each c As TsbAgendaConflict In store.LastConflicts
      Print c.Text("en")
    Next
  End If
End Try

' the next five free times within 30 days, in the morning
Var persons() As Integer = Array(doctor.Id)
For Each s As TsbAgendaSlot In store.FindSlots(service.Id, persons, store.Now, store.Today + 30, 0, 720, 5)
  Print TsbAgendaTime.MomentToSQL(s.StartsAt)
Next
```

Several changes together or not at all:

```basic
store.BeginWork
Try
  store.SavePatient(p)
  a.PatientId = p.Id
  store.SaveAppointment(a)
  store.EndWork
Catch e As TsbAgendaException
  store.AbortWork
  Raise e
End Try
```

## First user

As long as `LoginRequired = False`, everything may be created:

```basic
store.Setup
If store.Users.Count = 0 Then
  Var u As New TsbAgendaUser
  u.Login = "admin"
  u.Name = "Administration"
  u.Role = TsbAgendaUser.RoleAdmin
  store.SaveUser(u, startPassword)   ' ask for it at the first start, do not write it into the source
End If
store.LoginRequired = True
```

## Settings

With `store.SetSetting(name, value)` or in the settings of the agenda.

| Name | Meaning | Default |
|---|---|---|
| `practice`, `address`, `phone` | name, address, phone of the practice | – |
| `state` | German state for the holidays (`BE`, `BY`, `NW` …) | – |
| `day_from`, `day_to` | hours shown | 7, 19 |
| `week_days` | days in the week view | 5 |
| `online_days` | online booking: days ahead | 60 |

## Appearance, language, texts

```basic
Agenda.Board.Dark = True
Agenda.Board.SetLanguage("en")
Agenda.Board.Page = TsbAgendaBoard.PageWaiting
Agenda.Board.Execute("today")
TsbAgendaTexts.SetText("en", "nav.patients", "Clients")
```

`TsbAgendaTexts.Keys` lists all texts. Call `SetText` when the program starts, before sessions run.
