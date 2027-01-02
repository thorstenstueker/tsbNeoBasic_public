# TsbAuthenticator – one-time codes (Google Authenticator) in tsbNeoBasic programs

Quick guide. The detailed documentation is in [`../docs/`](../docs/README.en.md).

Version 27.0.0 (since 2026-12-30, previously 1.0.1). Requirement: tsbNeoBasic 27.0.0 or newer, correctly set
system clock.

The module is pure tsbNeoBasic source code: TOTP according to RFC 6238, compatible with Google
Authenticator and all other TOTP apps, without a library next to the program and without network traffic.

## Integration

Copy these files from this folder into the program project (without `Test/`, `build/` and
`AuthenticatorTest.tsbnbproj`):

| File | Contents |
|---|---|
| `TsbAuthenticator.tsbnb` | settings, secret, `otpauth` link, verification, recovery codes |
| `TsbOtpState.tsbnb` | state per user: used codes, failed attempts, lockout, blocking |
| `TsbSecretVault.tsbnb` | store secrets encrypted and bound to the user |
| `TsbRecoveryCode.tsbnb` | recovery codes |
| `TsbQRCode.tsbnb` | QR code for the setup link (image, SVG, text) |
| `TsbOtp.tsbnb` | building blocks (HOTP, Base32, comparison in constant time) |

Runs in console, desktop and web projects.

## Usage

```basic
Dim auth As New TsbAuthenticator
auth.Issuer = "Firma GmbH"

' Setup
Dim secret As String = auth.NewSecret
Dim qr As TsbQRCode = auth.ProvisioningQR("mueller@firma.de", secret)
QRViewer.Image = qr.ToPicture                      ' or qr.ToSVG, console: Print qr.ToText
' what gets stored: vault.Seal(secret, userId)

' Verification – lock the row, load the state, verify, ALWAYS save the state
Dim st As TsbOtpState = TsbOtpState.Parse(gespeicherterZustand)
Dim ok As Boolean = auth.Verify(vault.Open(siegel, userId), code, st)
gespeicherterZustand = st.ToString
```

`Verify` returns `True` only if the code is correct, **has not been used yet** and the user is
neither locked out nor blocked. `st.LastResult` says why not. After 3 failed attempts the user is
locked out (30 s, doubled up to 15 min), after 10 blocked (release with a recovery code or
by the administrator).

## Obligations of the program

Save the state after **every** check, lock the row while doing so (`SELECT … FOR UPDATE`), activate 2FA only after
the first correct code, disable it only with a code, never log the secret and the link,
keep the master key outside the database, set the clock via NTP. Complete list:
[`../docs/sicherheit.en.md`](../docs/sicherheit.en.md#obligations-of-the-program).

## Test

```sh
tests/run-tests.sh        # -v shows every check
```

RFC test vectors, 362 checks of the rules, 3000 codes against an independent Python implementation,
130 QR codes read by an independent decoder, compiling in console, desktop and web.
