# Data protection and security

[Deutsch](sicherheit.md)

Appointments in a doctor's practice are health data. The add provides tools for handling them; the
practice remains responsible for lawful operation. This text is not legal advice.

## What is built in

| Subject | Solution |
|---|---|
| Login | `LoginRequired = True`: without login no patients and appointments can be read or changed, only the name of the practice, names of staff and services, free times and online booking. Checked in the backend, not only in the user interface |
| Passwords | PBKDF2-SHA256 with 600,000 rounds and a salt of its own; after 5 wrong attempts the name is locked, for 30 s at first, then longer |
| Change log | creating, changing, deleting, logging in, exporting personal data: who, when, what. Failed logins and mere viewing are not logged |
| Right of access (GDPR article 15) | **Export data** or `PatientData`: everything stored as JSON |
| Right to erasure (GDPR article 17) | `AnonymizePatient` (administrator): personal data and notes are removed, appointments stay for the statistics. Cannot be undone; backups are up to the practice. Not possible while there are open future appointments |
| Consent | reminder and recall per patient; consent for online booking |
| Working at the same time | double booking by two workstations is impossible; whoever tries to save an outdated state gets a message |
| SQL | all values are passed as parameters |
| Online booking | shows no data of other patients, does not reveal whether somebody is known; cancelling only with code and date of birth |
| Calendar subscription | without names of patients, unless `NamesInCalendar = True` |

## Roles

| Role | May |
|---|---|
| Reader (`RoleReader`) | look at everything except users and change log |
| Reception (`RoleReception`) | also edit patients, appointments, beds, shifts, waiting list, tasks |
| Doctor (`RoleDoctor`) | the same as reception |
| Administrator (`RoleAdmin`) | also persons, rooms, services, users, data of the practice, change log, anonymising |

The roles do not distinguish between doctors: whoever may read sees all appointments.

## What you have to set up yourself

- **Encrypted connection**: offer the web program over HTTPS only (`--secureport`, `--certificate`, or
  a proxy in front of it). Without HTTPS patient data is readable in the network.
- **Encrypt the database**: tsbsqlite can encrypt the file; otherwise encrypt the disk. Use TLS for
  PostgreSQL and MySQL.
- **The display for the waiting room** (`#display` in the example) needs no login. Whoever reaches the
  address sees patient numbers, rooms and doctors: offer it only inside the practice, or leave it out.
- **Limit public booking**: online booking and `/api/agenda/` do not limit the requests per sender. On
  the internet, put a proxy with a limit in front. Best run public booking as a program of its own
  without the agenda of the practice.
- **The key of the interface** should be long and random and must not be written into the source. In the
  address of a calendar subscription it can end up in server logs.
- **Backups**, retention periods, records of processing activities, processing agreements.
- **Never run the example program with real data**: its passwords are in this documentation.

## Free text

Note fields are meant for organisation. Findings and diagnoses belong in the medical record. The alert
is health data too, and all users can see it.
