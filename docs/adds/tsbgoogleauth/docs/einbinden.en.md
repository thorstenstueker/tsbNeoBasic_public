# Integration

## 1. Files into the project

Copy these files from `Authenticator/` into the folder of the program project (without `Test/`,
`build/` and `AuthenticatorTest.tsbnbproj`):

| File | Contents |
|---|---|
| `TsbAuthenticator.tsbnb` | the class for programs: settings, secret, `otpauth` link, verification, recovery codes |
| `TsbOtpState.tsbnb` | state per user (last used code, failed attempts, lockout, blocking) |
| `TsbSecretVault.tsbnb` | vault: secrets encrypted and bound to the user |
| `TsbRecoveryCode.tsbnb` | generate, hash and find recovery codes |
| `TsbQRCode.tsbnb` | QR code for the setup link (ISO/IEC 18004), as image, SVG or text |
| `TsbOtp.tsbnb` | building blocks: HOTP, Base32, comparison, encodings |

The module is compiled firmly into the program. No further file lies next to the program. It
compiles without warnings in console, desktop and web projects.

All six files belong together and have the same version. Do not replace or change them
individually: changes to these files belong in this repository, with a test (see [test.en.md](test.en.md)).

## 2. Storage per user

The following is stored per user:

| Value | Contents | Length |
|---|---|---|
| Secret | sealed with `TsbSecretVault.Seal`, text `tsv1.…` | approx. 120 characters |
| State | `TsbOtpState.ToString`, text `otps1:…` | at most 60 characters |
| Recovery codes | one hash `rc1$…$…` each, e.g. separated by spaces | 70 characters per code |

Suggestion for PostgreSQL (as in the example):

```sql
CREATE TABLE user_totp (
  user_id   text PRIMARY KEY,
  secret    text NOT NULL DEFAULT '',   -- sealed secret, '' = 2FA off
  pending   text NOT NULL DEFAULT '',   -- sealed secret during setup
  state     text NOT NULL DEFAULT '',   -- TsbOtpState
  recovery  text NOT NULL DEFAULT ''    -- hashes of the recovery codes
);
```

The storage must be able to **lock** a row for the duration of a check (PostgreSQL:
`SELECT … FOR UPDATE` in a transaction; SQLite: `BEGIN IMMEDIATE`). Without a lock, two
concurrent requests with the same code could both get through (see
[sicherheit.en.md](sicherheit.en.md#concurrent-checks)).

## 3. Master key

The vault needs a master key: 32 random bytes as Base64url (43 characters). Generate it
once:

```basic
Print TsbSecretVault.NewMasterKey
```

Do **not** put the key into the database, into the source code or into the repository,
but into the environment of the server (`TOTP_MASTER_KEY`), into a configuration file only for the
service user (permissions 600) or into the key ring of the system. Whoever has the database **and** the key
has all secrets. Without the key they can no longer be read: back up the key
(e.g. printed out in a safe), otherwise all users have to set up again.

## 4. Settings

A `TsbAuthenticator` holds only settings. One is enough for the whole program, also for all
threads and web sessions.

```basic
Dim auth As New TsbAuthenticator
auth.Issuer = "Firma GmbH"      ' name in the app
' everything else is best left at the default:
' Digits 6, Period 30, Algorithm SHA1, Window 1, LockAfter 3, LockSeconds 30,
' MaxLockSeconds 900, BlockAfter 10
```

**Do not change** `Digits`, `Period` and `Algorithm` after the first setup: otherwise the users'
apps show wrong codes. SHA1 is not a security problem (HMAC-SHA1 is not
broken) and the only setting that every app handles; some versions of Google
Authenticator silently ignore `algorithm`, `digits` and `period` in the link.

A value outside the permitted range is an `InvalidArgumentException`, and the setting then stays
unchanged (see [referenz.en.md](referenz.en.md#tsbauthenticator)).

## 5. The four processes

### Setup

1. The user is logged in and has **just entered the password once more**.
2. `secret = auth.NewSecret`, store it sealed as "pending".
3. Show `auth.ProvisioningQR(konto, secret).ToPicture` (or `ToSVG`, `ToText`) and the secret
   for typing in by hand (in groups of four). Do not log or store the link, the image or the secret.
4. The user enters the first code from the app. The secret becomes active only when `auth.Verify`
   accepts it. This proves that the app has it correctly.
5. `auth.NewRecoveryCodes(10, hashes)`: show the codes **once**, store only `hashes`.

The module generates the QR code itself (`TsbQRCode`), within the program. The link contains the secret:
never use a third-party QR service or a third-party library in the browser that could pass the
text on.

### Login

1. Check the password as before. If the user has 2FA enabled, they are **not yet** logged in afterwards:
   the session only remembers "password passed for user X", with a short validity (e.g. 5 min).
2. Ask for the code. Lock the row, load the state, `auth.Verify`, save the state, complete the
   transaction.
3. Only with `ResultOK` is the user logged in. Then assign a new session ID.

### Recovery

Instead of the code, a recovery code: `auth.UseRecoveryCode(code, hashes, state)`. It is valid
once, removes itself from `hashes` and lifts a block. Then save `hashes` and the state.
Offer the user to generate new codes or to set up again.

### Disabling and setting up again

Only with a valid code (or recovery code) and with the password entered again.
The password alone or an existing session alone is not enough (CVE-2025-8850, CVE-2026-45749).
The same applies to "generate new recovery codes" and "change device".

## 6. Platforms

The module uses only functions that exist on all targets. The test was executed on
Linux x64 and as a Windows program under Wine; compiled in console, desktop and web projects.
Not executed: macOS, ARM, real Windows.
