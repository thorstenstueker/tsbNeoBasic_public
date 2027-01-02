# tsbGoogleAuth – documentation

Version 27.0.0 (since 2026-12-30, previously 1.0.1; released 2026-12-14). Status: 2026-12-13, tested with tsbNeoBasic 27.0.0
(Linux x64, Windows x64 under Wine).

tsbGoogleAuth is the **second factor with one-time codes** for tsbNeoBasic programs: the codes that
Google Authenticator, Microsoft Authenticator, Aegis, FreeOTP, 1Password, Bitwarden and other apps
show every 30 seconds (TOTP according to RFC 6238). The module generates the secrets, provides the
setup link (`otpauth://`) for the app and verifies codes. In doing so it enforces what makes a check
secure: each code is valid only once, brute-force guessing is locked out, the input is checked
strictly. In addition there are recovery codes and a vault that keeps the secrets encrypted in
the database.

The module is **pure tsbNeoBasic code**: six source files that are copied into the program
project. There is no library next to the program, no Rust or C code and no
network traffic (not to Google either). What it does is written completely in the `.tsbnb` files and can
be read and checked there. It is based only on `Crypto.HMAC`, `Crypto.SHA256` and
`Crypto.GenerateRandomBytes` of tsbNeoBasic.

## Requirements

| What | Requirement |
|---|---|
| tsbNeoBasic | 27.0.0 or newer |
| Project type | console, desktop, web (checked with `tsbneobasic check`) |
| Clock | **correctly set system clock** (NTP), deviation at most ±30 s, see [sicherheit.en.md](sicherheit.en.md#clock) |
| Storage | a database or file that holds three texts per user (secret, state, recovery codes) and that can **lock** a row (e.g. `SELECT … FOR UPDATE`) |
| Master key | 32 random bytes outside the database (environment variable, server configuration, key ring) |
| User's app | any TOTP app; the settings SHA1, 6 digits, 30 s work with all of them |
| Image display | for the QR code an `ImageViewer`/`WebImageViewer` (or SVG, or text in the console) |

## The documents

| File | Contents |
|---|---|
| [einbinden.en.md](einbinden.en.md) | adding files to the project, database table, master key, the four processes |
| [referenz.en.md](referenz.en.md) | all classes and modules with all properties, methods and constants |
| [beispiele.en.md](beispiele.en.md) | setup, login, recovery, disabling: desktop, web, console |
| [sicherheit.en.md](sicherheit.en.md) | threats, protective measures, **known CVEs and why they have no effect here**, obligations of the program in operation |
| [architektur.en.md](architektur.en.md) | how the module works internally: HOTP/TOTP, Base32, state, lockout, vault |
| [test.en.md](test.en.md) | the test program, the cross-check with Python, the test record |
| [grenzen.en.md](grenzen.en.md) | what the module cannot do and has not been accepted for |

`ROADMAP.md` in the project folder is the work log with decisions and the assessment of all
open points. The numbers "item N" in these documents refer to it.

## In one minute

```basic
Dim auth As New TsbAuthenticator
auth.Issuer = "Firma GmbH"

' Setup: generate the secret, show the link as a QR code, have the first code confirmed
Dim secret As String = auth.NewSecret
Dim uri As String = auth.ProvisioningURI("mueller@firma.de", secret)

' Login: load the user's state, verify, ALWAYS save the state
Dim st As TsbOtpState = TsbOtpState.Parse(gespeicherterZustand)
If auth.Verify(secret, eingegebenerCode, st) Then
  ' second factor passed
Else
  ' st.LastResult says why: wrong, already used, locked out …
End If
gespeicherterZustand = st.ToString
```

A complete example with database, vault, locking of the row and recovery codes is
in [beispiele.en.md](beispiele.en.md) and as a compilable file in
`beispiel/TwoFactor.tsbnb.txt`.

## What the module enforces

- **Each code only once.** After an accepted code, this one and all older codes count as
  used up, even within the time window (RFC 6238 section 5.2).
- **Lockout and blocking.** After 3 failed attempts in a row the user is locked out for 30 s, the lockout doubles
  up to 15 min. After 10 failed attempts the user is blocked until a recovery code
  or an administrator releases them. An attacker with the password thus has at most 10 attempts,
  chance of success ≤ 3·10⁻⁵.
- **Strict input.** Exactly 6 (or 8) ASCII digits are accepted, spaces in between
  are allowed. Everything else (tab, end of line, other digit characters, sign, too long)
  is rejected and counts as a failed attempt. Nothing is reinterpreted.
- **Comparison in constant time**, every time window is computed completely.
- **Secrets:** 160 bits from the random number generator of the operating system; secrets that are too short (under 128 bits)
  or faulty are never used.
- **Fail-closed.** Wrong settings, a damaged state, a tampered
  encrypted secret and a wrongly set clock lead to rejection or an exception, never to
  a default value and never to "accepted".
- **Recovery codes** with 80 bits, stored only as a salted hash, each only once,
  under the same lockout.
- **Vault:** secrets encrypted and bound to the user in the database.
- **QR code** for the setup, generated within the program (`TsbQRCode`, ISO/IEC 18004): as image, SVG
  or text for the console. The link with the secret never goes to a third-party service.

## What the program must do

The module cannot secure everything on its own. The obligations of the program (save the state after every
check, lock the row, disable 2FA only with a code, set the clock …) are in
[sicherheit.en.md](sicherheit.en.md#obligations-of-the-program). They are part of secure operation.

## Test record

| Test | Result |
|---|---|
| Test vectors RFC 4226 (10), RFC 6238 (18: SHA1, SHA256, SHA512), RFC 4648 Base32 | all equal |
| Rules of the module (reuse, window, input, lockout, blocking, state, settings, URI, recovery codes, vault, QR code) | 362 checks, 0 errors |
| QR code: capacity against ISO/IEC 18004 table 7 (versions 1–5, 10, 40, all levels) | 52 limits equal |
| QR code: independent decoder (`tests/qr_reference.py`: patterns, format BCH, version Golay, blocks according to table 9, Reed-Solomon syndromes, text) | 130 symbols, versions 1–40, L/M/Q/H, masks 0–7, all read |
| Cross-check with an independent implementation (Python `hmac`) | 3000 random codes (all algorithms, 6/8 digits, 30/60 s, secrets 16–64 bytes) equal |
| Compiling in console, desktop and web project, example `TwoFactor` | without errors and without warnings |
| Windows x64 under Wine | 362 checks, 500 codes equal, QR code read |

Not executed: macOS, ARM, real Windows. The QR code was scanned with Google Authenticator, the app's code was correct;
further apps are still outstanding (ROADMAP item 1). Details: [test.en.md](test.en.md).
