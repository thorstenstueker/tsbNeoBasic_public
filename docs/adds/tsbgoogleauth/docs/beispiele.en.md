# Examples

The complete example is the file `beispiel/TwoFactor.tsbnb.txt`:
a module for the second factor with a PostgreSQL database (tsbPostgres or any `Database`
with parameters `$1`). `tests/run-tests.sh` compiles it along with the rest so that it stays correct. It is not
part of the module: copy and adapt it. It has not been executed against a running database
(ROADMAP, item 7).

The excerpts below show how programs use it.

## Setup

The user is logged in and has just entered the password again.

```basic
' Step 1: generate the secret, link for the QR code
Dim secretText As String
Dim uri As String = TwoFactor.StartSetup(db, userId, "mueller@firma.de", secretText)
Dim qr As TsbQRCode = TsbQRCode.Encode(uri, TsbQRCode.ECCMedium)
QRViewer.Image = qr.ToPicture(6, 4)      ' Desktop: ImageViewer; Web: WebImageViewer
' secretText for typing in by hand, e.g. in groups of four:
'   "GEZD GNBV GY3T QOJQ GEZD GNBV GY3T QOJQ"
' Do not log or store any of this (StartSetup has stored the secret sealed);
' remove the image after setup: QRViewer.Image = Nil

' Step 2: the first code from the app
Dim recovery() As String
Dim result As Integer = TwoFactor.FinishSetup(db, userId, codeField.Text, recovery)
If result = TsbAuthenticator.ResultOK Then
  ' show recovery() ONCE ("please print out or store in the password manager")
Else
  MessageBox(TwoFactor.Message(result, 0))
End If
```

`StartSetup` overwrites a secret that is still pending; an already active one stays active until
`FinishSetup` succeeds with the new code. This way an aborted phone change does not lock
anyone out.

When changing phones, `FinishSetup` may reject the first code with `ResultReplayed` if
the user logged in with the old device within the same 30-second step: the state
applies to the user, not to the secret. Then wait for the next code. This is intentional;
a separate state for the setup would have no lockout.

## Login

```basic
' after the password has been checked successfully:
If TwoFactor.IsOn(db, userId) Then
  ' session: only "password passed for userId, until now + 5 min" – no rights yet
  ' … ask for the code …
  Dim st As Integer = TwoFactor.CheckCode(db, userId, codeField.Text)
  If st <> TsbAuthenticator.ResultOK Then
    MessageBox(TwoFactor.Message(st, 0))
    Return
  End If
End If
' now logged in; assign a new session ID
```

For the message during a lockout you need `RetryAfter`. `CheckCode` returns only the result;
if you want to show the seconds, return the `TsbOtpState` as well or read `state` and
compute `LockedUntil − now`.

`CheckCode` locks the row with `SELECT … FOR UPDATE`, verifies and saves the state in one
transaction, **even if the code was wrong**. This is the core of the protection against brute-force guessing
and against concurrent requests ([sicherheit.en.md](sicherheit.en.md#concurrent-checks)).

## Recovery code

```basic
Dim r As Integer = TwoFactor.CheckRecoveryCode(db, userId, recoveryField.Text)
If r = TsbAuthenticator.ResultOK Then
  ' logged in; the code is used up, a block is lifted.
  ' Offer the user: set up again or generate new codes.
End If
```

## Disabling

```basic
' check the password again, then:
If Not TwoFactor.TurnOff(db, userId, codeField.Text) Then
  MessageBox("Der Code ist nicht gültig.")
End If
```

## Administrator: lifting a block

After the person has been verified in another way (ID card, call-back):

```basic
db.BeginTransaction
Dim rs As RowSet = db.SelectSQL("SELECT state FROM user_totp WHERE user_id = $1 FOR UPDATE", userId)
Dim st As TsbOtpState = TsbOtpState.Parse(rs.Column("state").StringValue)
st.Unblock                                   ' used codes stay used
db.ExecuteSQL("UPDATE user_totp SET state = $1 WHERE user_id = $2", st.ToString, userId)
db.CommitTransaction
```

## Web project

In a web project the functions are the same. Note the following:

- One `TsbAuthenticator` for the whole application (in the example `TwoFactor.Auth`), not one per session.
- The state belongs in the database, **not in the session**. Otherwise a new session resets the
  lockout.
- Generate the QR code on the server (`TsbQRCode.ToPicture` for a `WebImageViewer`, or
  `ToSVG`), never via a third-party service: the link contains the secret.
- Only over HTTPS; do not let the page with the QR code be cached
  (`Cache-Control: no-store`).
- In addition, a limit per IP address ([sicherheit.en.md](sicherheit.en.md#obligations-of-the-program),
  item 11).

```basic
' in the event of the "Log in" button of a WebPage (excerpt)
Dim userId As String = Session.PendingUser       ' set after the password, with expiry time
If userId = "" Then Return
Dim r As Integer = TwoFactor.CheckCode(App.DB, userId, CodeField.Text)
If r = TsbAuthenticator.ResultOK Then
  Session.PendingUser = ""
  Session.LoggedInUser = userId
Else
  ErrorLabel.Text = TwoFactor.Message(r, 0)
End If
```

(`Session.PendingUser`, `Session.LoggedInUser` and `App.DB` are properties of your own
program.)

## Console: QR code in the terminal

```basic
Dim qr As TsbQRCode = auth.ProvisioningQR("admin@server", secret)
Print qr.ToText(2, False)     ' False: dark terminal; True: light terminal
```

The terminal needs a font with the block characters and a line height without spacing; otherwise
the phone cannot read the code and the user types in the secret by hand.

## Console: verifying a code without a database

A tool that checks a code against a secret in a file, for one user, with the
state in a second file. Only one process may verify at a time.

```basic
Dim auth As New TsbAuthenticator
Dim vault As New TsbSecretVault(System.EnvironmentVariable("TOTP_MASTER_KEY"))
Dim secret As String = vault.Open(ReadText(secretFile), "admin")
Dim st As TsbOtpState = TsbOtpState.Parse(ReadText(stateFile))
Dim ok As Boolean = auth.Verify(secret, args(1), st)
WriteText(stateFile, st.ToString)                  ' always
If ok Then Return 0
Print "abgelehnt (" + Str(st.LastResult) + ")"
Return 1
```

(`ReadText`/`WriteText` are your own helper functions with `TextInputStream`/`TextOutputStream`.)
