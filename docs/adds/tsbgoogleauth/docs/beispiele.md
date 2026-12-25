# Beispiele

Das vollständige Beispiel ist die Datei `beispiel/TwoFactor.tsbnb.txt`:
ein Modul für den zweiten Faktor mit einer PostgreSQL-Datenbank (tsbPostgres oder jede `Database`
mit Parametern `$1`). `tests/run-tests.sh` übersetzt es mit, damit es richtig bleibt. Es ist nicht
Teil des Moduls: kopieren und anpassen. Gegen eine laufende Datenbank ausgeführt wurde es nicht
(ROADMAP, Punkt 7).

Die Ausschnitte unten zeigen, wie Programme es benutzen.

## Einrichten

Der Benutzer ist angemeldet und hat das Passwort gerade erneut eingegeben.

```basic
' Schritt 1: Geheimnis erzeugen, Link für den QR-Code
Dim secretText As String
Dim uri As String = TwoFactor.StartSetup(db, userId, "mueller@firma.de", secretText)
Dim qr As TsbQRCode = TsbQRCode.Encode(uri, TsbQRCode.ECCMedium)
QRViewer.Image = qr.ToPicture(6, 4)      ' Desktop: ImageViewer; Web: WebImageViewer
' secretText zum Abtippen, z. B. in Vierergruppen:
'   "GEZD GNBV GY3T QOJQ GEZD GNBV GY3T QOJQ"
' Nichts davon protokollieren oder speichern (StartSetup hat das Geheimnis versiegelt gespeichert);
' Bild nach der Einrichtung entfernen: QRViewer.Image = Nil

' Schritt 2: der erste Code aus der App
Dim recovery() As String
Dim result As Integer = TwoFactor.FinishSetup(db, userId, codeField.Text, recovery)
If result = TsbAuthenticator.ResultOK Then
  ' recovery() EINMAL zeigen ("bitte ausdrucken oder im Passwortmanager ablegen")
Else
  MessageBox(TwoFactor.Message(result, 0))
End If
```

`StartSetup` überschreibt ein noch ausstehendes Geheimnis; ein bereits aktives bleibt aktiv, bis
`FinishSetup` mit dem neuen Code gelingt. So sperrt ein abgebrochener Wechsel des Telefons niemanden
aus.

Beim Wechsel des Telefons kann `FinishSetup` den ersten Code mit `ResultReplayed` ablehnen, wenn
sich der Benutzer im selben 30-Sekunden-Schritt mit dem alten Gerät angemeldet hat: Der Zustand
gilt für den Benutzer, nicht für das Geheimnis. Dann den nächsten Code abwarten. Das ist gewollt;
ein eigener Zustand für die Einrichtung hätte keine Sperre.

## Anmelden

```basic
' nach erfolgreicher Prüfung des Passworts:
If TwoFactor.IsOn(db, userId) Then
  ' Sitzung: nur "Passwort bestanden für userId, bis jetzt + 5 min" – noch keine Rechte
  ' … Code abfragen …
  Dim st As Integer = TwoFactor.CheckCode(db, userId, codeField.Text)
  If st <> TsbAuthenticator.ResultOK Then
    MessageBox(TwoFactor.Message(st, 0))
    Return
  End If
End If
' jetzt angemeldet; neue Sitzungs-ID vergeben
```

Für die Meldung bei einer Sperre braucht man `RetryAfter`. `CheckCode` gibt nur das Ergebnis
zurück; wer die Sekunden zeigen will, gibt den `TsbOtpState` mit zurück oder liest `state` und
rechnet `LockedUntil − jetzt`.

`CheckCode` sperrt die Zeile mit `SELECT … FOR UPDATE`, prüft und speichert den Zustand in einer
Transaktion, **auch wenn der Code falsch war**. Das ist der Kern des Schutzes gegen Durchprobieren
und gegen gleichzeitige Anfragen ([sicherheit.md](sicherheit.md#gleichzeitige-prüfungen)).

## Wiederherstellungscode

```basic
Dim r As Integer = TwoFactor.CheckRecoveryCode(db, userId, recoveryField.Text)
If r = TsbAuthenticator.ResultOK Then
  ' angemeldet; der Code ist verbraucht, eine Blockade aufgehoben.
  ' Dem Benutzer anbieten: neu einrichten oder neue Codes erzeugen.
End If
```

## Abschalten

```basic
' Passwort erneut prüfen, dann:
If Not TwoFactor.TurnOff(db, userId, codeField.Text) Then
  MessageBox("Der Code ist nicht gültig.")
End If
```

## Administrator: Blockade aufheben

Nachdem die Person anders geprüft wurde (Ausweis, Rückruf):

```basic
db.BeginTransaction
Dim rs As RowSet = db.SelectSQL("SELECT state FROM user_totp WHERE user_id = $1 FOR UPDATE", userId)
Dim st As TsbOtpState = TsbOtpState.Parse(rs.Column("state").StringValue)
st.Unblock                                   ' benutzte Codes bleiben benutzt
db.ExecuteSQL("UPDATE user_totp SET state = $1 WHERE user_id = $2", st.ToString, userId)
db.CommitTransaction
```

## Web-Projekt

In einem Web-Projekt sind die Funktionen dieselben. Zu beachten:

- Ein `TsbAuthenticator` für die ganze Anwendung (im Beispiel `TwoFactor.Auth`), nicht pro Sitzung.
- Der Zustand gehört in die Datenbank, **nicht in die Sitzung**. Sonst setzt eine neue Sitzung die
  Sperre zurück.
- Den QR-Code auf dem Server erzeugen (`TsbQRCode.ToPicture` für ein `WebImageViewer`, oder
  `ToSVG`), nie über einen fremden Dienst: Der Link enthält das Geheimnis.
- Nur über HTTPS; die Seite mit dem QR-Code nicht zwischenspeichern lassen
  (`Cache-Control: no-store`).
- Zusätzlich eine Begrenzung pro IP-Adresse ([sicherheit.md](sicherheit.md#pflichten-des-programms),
  Punkt 11).

```basic
' im Ereignis des Knopfes "Anmelden" einer WebPage (Ausschnitt)
Dim userId As String = Session.PendingUser       ' nach dem Passwort gesetzt, mit Ablaufzeit
If userId = "" Then Return
Dim r As Integer = TwoFactor.CheckCode(App.DB, userId, CodeField.Text)
If r = TsbAuthenticator.ResultOK Then
  Session.PendingUser = ""
  Session.LoggedInUser = userId
Else
  ErrorLabel.Text = TwoFactor.Message(r, 0)
End If
```

(`Session.PendingUser`, `Session.LoggedInUser` und `App.DB` sind Eigenschaften des eigenen
Programms.)

## Konsole: QR-Code im Terminal

```basic
Dim qr As TsbQRCode = auth.ProvisioningQR("admin@server", secret)
Print qr.ToText(2, False)     ' False: dunkles Terminal; True: helles Terminal
```

Das Terminal braucht eine Schrift mit den Blockzeichen und eine Zeilenhöhe ohne Abstand; sonst
liest das Telefon den Code nicht und der Benutzer tippt das Geheimnis ab.

## Konsole: Code prüfen ohne Datenbank

Ein Werkzeug, das einen Code gegen ein Geheimnis in einer Datei prüft, für einen Benutzer, mit dem
Zustand in einer zweiten Datei. Nur ein Prozess darf zugleich prüfen.

```basic
Dim auth As New TsbAuthenticator
Dim vault As New TsbSecretVault(System.EnvironmentVariable("TOTP_MASTER_KEY"))
Dim secret As String = vault.Open(ReadText(secretFile), "admin")
Dim st As TsbOtpState = TsbOtpState.Parse(ReadText(stateFile))
Dim ok As Boolean = auth.Verify(secret, args(1), st)
WriteText(stateFile, st.ToString)                  ' immer
If ok Then Return 0
Print "abgelehnt (" + Str(st.LastResult) + ")"
Return 1
```

(`ReadText`/`WriteText` sind eigene Hilfsfunktionen mit `TextInputStream`/`TextOutputStream`.)
