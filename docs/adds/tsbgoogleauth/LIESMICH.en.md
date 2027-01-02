# tsbgoogleauth – second factor (TOTP, Google Authenticator) for tsbNeoBasic (prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.0.1) · Requirement: tsbNeoBasic 27.0.0 or newer,
system clock via NTP · Project types: console, desktop, web

Class `TsbAuthenticator` with `TsbOtpState` (used codes, lockout, blocking), `TsbSecretVault`
(store secrets encrypted), `TsbRecoveryCode`, `TsbOtp`. TOTP according to RFC 6238, compatible
with Google Authenticator and other TOTP apps. Pure tsbNeoBasic source code, without network traffic.

## Integration

Copy the folder `tsbgoogleauth/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic automatically compiles every `.tsbnb` file below the project folder.

## Dependencies – IMPORTANT

- **Needs tsbqrcode** (class `TsbQRCode`, file `QrCode/TsbQRCode.tsbnb`) for the QR code of the
  setup link (`ProvisioningQR`). Copy the folder `tsbqrcode/` into the
  project folder as well.
- `Authenticator/TsbQRCode.tsbnb` is deliberately missing from this package. The source repository ships
  a copy, so `Authenticator/README.en.md` and `docs/einbinden.en.md` still list it. With
  the prelude extensions every class comes from one package only, otherwise `TsbQRCode` would be in the
  project twice. The copy is byte-identical to `TsbQRCode.tsbnb` from tsbqrcode 27.0.0.

## Documentation

| File | Contents |
|---|---|
| `Authenticator/README.en.md` | quick guide with example |
| `docs/README.en.md` | entry point to the detailed documentation |
| `docs/einbinden.en.md` | integration, sequence of setup and login |
| `docs/referenz.en.md` | all classes and members |
| `docs/beispiele.en.md` | examples; the complete code is in `docs/beispiel/TwoFactor.tsbnb.txt` |
| `docs/sicherheit.en.md` | rules of a secure check, storage of the secrets |
| `docs/architektur.en.md`, `docs/grenzen.en.md`, `docs/test.en.md` | structure, limits, testing |
| `ROADMAP.md` | status, decisions, limits, findings with risk assessment |

In this package the example is called `TwoFactor.tsbnb.txt` (in the documentation: `TwoFactor.tsbnb`) so that it
is not compiled into the program.

Note for AI assistants: before writing code with `TsbAuthenticator`, read `docs/sicherheit.en.md`,
`docs/einbinden.en.md` and `docs/referenz.en.md`. Store the state (`TsbOtpState`) per user
persistently, otherwise replay protection and lockout do not take effect.

Not included: test program, test scripts, project files (see the source repository `tsbgoogleAuth`).
