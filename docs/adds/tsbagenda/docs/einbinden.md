# Einbinden

[English](einbinden.en.md)

## Dateien

Die Ordner in den Projektordner kopieren; tsbNeoBasic übersetzt alles darunter mit.

| Programm | Ordner | Dazu |
|---|---|---|
| Desktop | `Core`, `Ui`, `Desktop` | ein Datenbank-Add |
| Web | `Core`, `Ui`, `Web` | ein Datenbank-Add |
| Konsole, Dienst, Import | `Core` | ein Datenbank-Add |

`Desktop` und `Web` nicht in dasselbe Projekt legen.

## Datenbank

| Datenbank | Add | Aufruf |
|---|---|---|
| SQLite (Datei) | tsbsqlite | `New TsbAgendaStore(db)` |
| PostgreSQL | tsbpostgres | `New TsbAgendaStore(db, "$")` |
| MySQL, MariaDB | tsbmysql ab 27.0.1 | `New TsbAgendaStore(db)` und `store.KeepPrepared = True` |

`store.Setup` legt fehlende Tabellen an (alle beginnen mit `agenda_`) und darf bei jedem Start
laufen. SQLite genügt für einen Arbeitsplatz. **Für mehrere gleichzeitige Benutzer PostgreSQL
(tsbpostgres) oder MySQL/MariaDB (tsbmysql) verwenden**, auch bei der Web-Agenda: Schreiben mehrere
Verbindungen gleichzeitig in eine SQLite-Datei, kann das Speichern mit „database is locked“ scheitern.

## Desktop

Ein Bedienelement vom Typ `TsbAgendaPanel` auf ein Fenster legen, rundum verankern, starten:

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
    db.DatabaseFile = SpecialFolder.ApplicationData.Child("praxis.sqlite")
    db.CreateDatabase
    Var store As New TsbAgendaStore(db)
    store.Setup
    store.LoginRequired = True
    Agenda.Start(store, "de")
  End Sub

  ' ohne diesen Teil fragt das Bedienelement, wohin gespeichert werden soll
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

Beim ersten Start mit `LoginRequired = True` muss es schon einen Benutzer geben, siehe
[Erster Benutzer](#erster-benutzer).

## Web

`TsbWebAgendaPanel` genauso auf eine Seite legen. **Jede Sitzung braucht ihren eigenen Store mit
eigener Datenbankverbindung**, weil Sitzungen gleichzeitig laufen. Nur `Throttle` (Sperre nach
falschen Passwörtern) teilen sich alle. Das Beispiel nimmt SQLite zum Ausprobieren; im Betrieb mit mehreren
Benutzern PostgreSQL oder MySQL/MariaDB verwenden (siehe [Datenbank](#datenbank)).

```basic
' App (WebApplication)
Property Throttle As LoginThrottle

Function NewStore() As TsbAgendaStore
  Var db As New SQLiteDatabase
  db.DatabaseFile = New FolderItem("/var/lib/praxis/agenda.sqlite")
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
' Seite mit dem Bedienelement Agenda As TsbWebAgendaPanel
Handles Sub Shown()
  Agenda.Start(App.NewStore, "de")
End Sub
```

### Online-Terminbuchung

`TsbWebBookingPanel` (720 × 820) auf eine Seite legen:

```basic
Booking.Start(App.NewStore, "de")

Handles Sub Booking.Booked(code As String)
  ' z. B. die Praxis benachrichtigen
End Sub
```

Angeboten werden nur Leistungen und Personen mit Online-Freigabe, höchstens `online_days` Tage im
Voraus (Vorgabe 60). Ein Patient kann höchstens drei unbestätigte Anfragen haben. Die Seite braucht
keine Anmeldung und verrät nicht, ob jemand bekannt ist.

### Anzeige im Wartezimmer

```basic
Agenda.Start(store, "de")
Agenda.Board.DisplayOnly = True
```

Dafür ist `store.LoginRequired = False` nötig. Die Anzeige nimmt keine Eingaben an.

### Schnittstelle (JSON, Kalender)

```basic
Handles Function HandleSpecialURL(Request As WebRequest) As Boolean
  Var service As New TsbWebAgendaService(NewStoreForService)   ' LoginRequired = False
  service.ApiKey = System.EnvironmentVariable("AGENDA_KEY")
  Return service.Handle(Request)
End Function
```

| Adresse | Inhalt | Schlüssel |
|---|---|---|
| `GET /api/agenda/types` | online buchbare Leistungen | nein |
| `GET /api/agenda/persons` | online buchbare Personen | nein |
| `GET /api/agenda/slots?type=7&person=1&from=2027-01-13` | freie Zeiten | nein |
| `POST /api/agenda/bookings` | Termin anfragen, Antwort `{"code": "…"}`, Status 201 | nein |
| `POST /api/agenda/cancel` | `{"code": "…", "birth_date": "1980-02-01"}` | nein |
| `GET /api/agenda/appointments?from=…&to=…&person=…` | Termine mit Patientennamen | ja |
| `GET /api/agenda/calendar.ics?person=1&key=…` | Kalender-Abo, ohne Namen der Patienten | ja |

```sh
curl -X POST http://127.0.0.1:8080/api/agenda/bookings -d '{
  "type": 61, "person": 9, "starts_at": "2027-01-13 09:00", "language": "de",
  "first_name": "Erika", "last_name": "Muster", "birth_date": "1980-02-01",
  "phone": "030 23125 000", "note": "" }'
```

Der Schlüssel steht im Kopf `Authorization: Bearer …` und muss mindestens 16 Zeichen haben; ohne
`ApiKey` sind die geschützten Adressen abgeschaltet. `&lang=de` gibt Texte auf Deutsch. Fehler kommen
als `{"error": "…", "message": "…"}` mit Status 400, 401, 404, 405 oder 409 (Zeit inzwischen belegt).

## Nur das Backend

```basic
' Termin anlegen
Var a As New TsbAgendaAppointment
a.PatientId = patient.Id
a.PersonId = arzt.Id
a.TypeId = leistung.Id
a.StartsAt = TsbAgendaTime.MomentFromSQL("2027-01-13 09:00")
a.EndsAt = a.StartsAt + 30
Try
  store.SaveAppointment(a)
Catch e As TsbAgendaException
  If e.Kind = TsbAgendaException.KindConflict Then
    For Each c As TsbAgendaConflict In store.LastConflicts
      Print c.Text("de")
    Next
  End If
End Try

' die nächsten fünf freien Zeiten in den nächsten 30 Tagen, vormittags
Var persons() As Integer = Array(arzt.Id)
For Each s As TsbAgendaSlot In store.FindSlots(leistung.Id, persons, store.Now, store.Today + 30, 0, 720, 5)
  Print TsbAgendaTime.MomentToSQL(s.StartsAt)
Next
```

Mehrere Änderungen gemeinsam oder gar nicht:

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

## Erster Benutzer

Solange `LoginRequired = False` ist, darf alles angelegt werden:

```basic
store.Setup
If store.Users.Count = 0 Then
  Var u As New TsbAgendaUser
  u.Login = "admin"
  u.Name = "Administration"
  u.Role = TsbAgendaUser.RoleAdmin
  store.SaveUser(u, startPassword)   ' beim ersten Start abfragen, nicht in den Quelltext schreiben
End If
store.LoginRequired = True
```

## Einstellungen

Mit `store.SetSetting(name, wert)` oder unter **Verwaltung → Praxisdaten**.

| Name | Bedeutung | Vorgabe |
|---|---|---|
| `practice`, `address`, `phone` | Name, Anschrift, Telefon der Praxis | – |
| `state` | Bundesland für Feiertage (`BE`, `BY`, `NW` …) | – |
| `day_from`, `day_to` | gezeigte Stunden | 7, 19 |
| `week_days` | Tage in der Wochenansicht | 5 |
| `online_days` | Online-Buchung: Tage im Voraus | 60 |

## Aussehen, Sprache, Texte

```basic
Agenda.Board.Dark = True
Agenda.Board.SetLanguage("en")
Agenda.Board.Page = TsbAgendaBoard.PageWaiting
Agenda.Board.Execute("today")
TsbAgendaTexts.SetText("de", "nav.patients", "Klienten")
```

`TsbAgendaTexts.Keys` nennt alle Texte. `SetText` beim Programmstart aufrufen, bevor Sitzungen laufen.
