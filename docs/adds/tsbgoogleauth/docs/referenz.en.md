# Reference

Times are always **seconds since 1970-01-01 00:00:00 UTC** (Unix time). Secrets are
Base32 text (RFC 4648), as the app expects it.

## TsbAuthenticator

Holds only settings; one object can serve all users and threads. Everything that belongs to a
user is in a `TsbOtpState`.

### Settings

A value outside the permitted range is an `InvalidArgumentException`; the setting then stays
unchanged.

| Property | Permitted | Default | Meaning |
|---|---|---|---|
| `Issuer As String` | 1–100 bytes, no `:`, no control characters | `""` | name of the service in the app; mandatory for `ProvisioningURI` |
| `Digits As Integer` | 6, 8 | 6 | digits of a code |
| `Period As Integer` | 30, 60 | 30 | seconds for which a code is valid |
| `Algorithm As Integer` | `AlgorithmSHA1`, `AlgorithmSHA256`, `AlgorithmSHA512` | SHA1 | HMAC method |
| `Window As Integer` | 0, 1, 2 | 1 | time steps before and after the current one that are also valid (1 = ±30 s) |
| `LockAfter As Integer` | 1–10 | 3 | failed attempts in a row until the first lockout |
| `LockSeconds As Integer` | 5–3600 | 30 | first lockout in seconds, doubles with each further failed attempt |
| `MaxLockSeconds As Integer` | `LockSeconds`–86400 | 900 | longest lockout |
| `BlockAfter As Integer` | `LockAfter`–100 | 10 | failed attempts in a row until blocking |

With the default values: failed attempts 1–2 without consequence, 3 → 30 s lockout, 4 → 60 s, 5 → 120 s,
6 → 240 s, 7 → 480 s, 8 and 9 → 900 s, 10 → blocked and locked out for 900 s.

### Constants

| Constant | Value | Meaning | counts as a failed attempt |
|---|---|---|---|
| `ResultOK` | 0 | code accepted | – |
| `ResultWrongCode` | 1 | wrong code | yes |
| `ResultBadFormat` | 2 | not exactly `Digits` digits | yes |
| `ResultReplayed` | 3 | code had already been used | yes |
| `ResultLockedOut` | 4 | locked out for `RetryAfter` seconds; code not looked at | no |
| `ResultBlocked` | 5 | blocked until `TsbOtpState.Unblock` | no (for the failed attempt that blocks: yes) |
| `ResultBadSecret` | 6 | stored secret invalid (error of the program) | no |
| `ResultClockInvalid` | 7 | computer clock before 2020 | no |
| `AlgorithmSHA1`, `AlgorithmSHA256`, `AlgorithmSHA512` | 1, 2, 3 | for `Algorithm` | |

### Methods

| Method | Description |
|---|---|
| `NewSecret() As String` | new secret from the random number generator of the operating system, as many bytes as the HMAC delivers (SHA1: 20 bytes = 32 characters, SHA256: 52, SHA512: 103 characters) |
| `IsValidSecret(secret) As Boolean` | valid Base32 with 16 to 64 bytes |
| `ProvisioningURI(account, secret) As String` | link for the app: `otpauth://totp/<Issuer>:<account>?secret=…&issuer=…&algorithm=…&digits=…&period=…`. `account`: 1–100 bytes, no `:`, no control characters. All parts percent-encoded (RFC 3986), the secret in its one spelling (upper case, without `=`). Invalid values: `InvalidArgumentException`. **Contains the secret.** |
| `ProvisioningQR(account, secret) As TsbQRCode` | the link of `ProvisioningURI` as a QR code (error correction M), generated within the program. Show the image only to this user, do not store or cache it |
| `CodeAt(secret, unixTime) As String` | code for a given time; for tests and for display to the administrator. A login is checked with `Verify` |
| `Verify(secret, code, state) As Boolean` | verifies `code` now. `True` only if the code is correct, has not been used yet and the user is neither locked out nor blocked. Sets `state`; **always save `state` afterwards**. `state = Nil`: `InvalidArgumentException` |
| `VerifyAt(secret, code, state, unixTime) As Boolean` | `Verify` at a given time (for tests) |
| `NewRecoveryCodes(count, hashes()) As String()` | `count` (1–20) new recovery codes `XXXX-XXXX-XXXX-XXXX`; `hashes()` is emptied and receives the hash to store for each code |
| `UseRecoveryCode(code, hashes(), state) As Boolean` | verifies a recovery code under the same lockout as `Verify`. On success its hash is removed from `hashes()` and a block is lifted (`state.Unblock`). **Save `hashes()` and `state` afterwards** |
| `UseRecoveryCodeAt(code, hashes(), state, unixTime) As Boolean` | the same at a given time |

Sequence of `Verify` (in this order):

1. `state.Blocked` → `ResultBlocked`.
2. Clock before 2020-01-01 → `ResultClockInvalid`.
3. Time before `state.LockedUntil` → `ResultLockedOut`, `state.RetryAfter` = remaining seconds.
4. Secret invalid or shorter than 16 / longer than 64 bytes → `ResultBadSecret`.
5. Code not exactly `Digits` ASCII digits (spaces removed) → `ResultBadFormat`, failed attempt.
6. Compute the codes of all time steps `current − Window … current + Window` and compare them in constant
   time. If one matches with a step > `state.LastStep`: accepted, `LastStep` = the highest
   such step, failed attempts and lockout cleared → `ResultOK`.
7. If only a step ≤ `LastStep` matches → `ResultReplayed`, failed attempt; otherwise `ResultWrongCode`,
   failed attempt.

A failed attempt increments `Failures`. With `Failures ≥ LockAfter` the user is locked out, with
`Failures ≥ BlockAfter` additionally blocked (`ResultBlocked`). The lockout also applies during the
block, so that recovery codes too can only be tried at a throttled rate.

`UseRecoveryCode` performs 2. and 3. (a block does not apply here, that is what the codes are for), then checks
the form (`ResultBadFormat`) and the hashes (`ResultWrongCode`).

## TsbQRCode

QR code according to ISO/IEC 18004 (Model 2), pure tsbNeoBasic code. Since 2026-12-14 the file comes
from **tsbQrCode** (maintained there, same file; user decision 2026-12-14): numeric,
alphanumeric or byte mode (UTF-8) for the whole text, versions 1–40, error correction L/M/Q/H,
mask according to the penalty rules of the standard, colours. The `otpauth` link (lower case letters) is encoded in
byte mode. If you also use tsbQrCode, keep only one `TsbQRCode.tsbnb`.
Full description: `docs/referenz.en.md` of tsbQrCode.

| Member | Description |
|---|---|
| `Shared Encode(text, eccLevel = ECCMedium, maskPattern = -1) As TsbQRCode` | QR code in the smallest version that holds the text. `maskPattern` −1: mask with the fewest penalty points; 0–7: this mask (for tests). Too long (over 2953 bytes at L, 2331 at M), wrong `ecc` or `mask`: `InvalidArgumentException` |
| `ECCLow`, `ECCMedium`, `ECCQuartile`, `ECCHigh` | 0–3: error correction approx. 7, 15, 25, 30 % |
| `Version`, `Size`, `ECC`, `Mode`, `Mask` | version (1–40), modules per side (21–177, without quiet zone), error correction, mode (`ModeNumeric` 1, `ModeAlphanumeric` 2, `ModeByte` 4), mask; read-only |
| `IsDark(x, y) As Boolean` | module in column `x`, row `y` is dark; outside `False` |
| `ToPicture(moduleSize = 6, border = 4, foreground, background) As Picture` | image, black on white or in the given colours; `moduleSize` 1–64 pixels per module, `border` 2–20 modules of quiet zone (standard: 4) |
| `ToSVG(moduleSize = 6, border = 4, foreground, background) As String` | SVG document with one path, `shape-rendering="crispEdges"` |
| `ToText(border = 2, dark = True) As String` | text with `█ ▀ ▄` and spaces, two rows per text line, for the console. `dark = False` for dark consoles (the light modules are then drawn as characters) |

## TsbOtpState

What has to be stored per user between two checks.

| Member | Description |
|---|---|
| `LastStep As Int64` | time step of the last accepted code; only later ones are accepted |
| `Failures As Integer` | failed attempts in a row |
| `LockedUntil As Int64` | every check is rejected until this time |
| `Blocked As Boolean` | blocked until `Unblock` |
| `LastResult As Integer` | result of the last check (`TsbAuthenticator.Result…`); not stored |
| `RetryAfter As Integer` | seconds until the next possible check (during a lockout); not stored |
| `ToString() As String` | the state as text, e.g. `otps1:59906080:0:0:0` |
| `Shared Parse(text) As TsbOtpState` | state from text; `""` yields a new state. Anything else that does not have exactly the form of `ToString` is an `UnsupportedFormatException`: a damaged state never counts as a new one |
| `Unblock()` | lifts block and lockout, clears the failed attempts. `LastStep` remains: a used code stays used |

`Unblock` is intended for the administrator (after verifying the person) and is called by
`UseRecoveryCode`.

## TsbSecretVault

Keeps secrets encrypted and bound to a context (the user ID).

| Member | Description |
|---|---|
| `Constructor(master As String)` | master key as Base64url of exactly 32 bytes, otherwise `InvalidArgumentException` |
| `Shared NewMasterKey() As String` | new master key (43 characters) |
| `Seal(secret, context) As String` | seals; `context` must not be empty. A different result every time (random nonce) |
| `Open(sealed, context) As String` | the secret. Wrong key, other context, altered or damaged seal: `UnsupportedFormatException`, never a wrong or empty secret |

Format and method: [architektur.en.md](architektur.en.md#vault).

## TsbRecoveryCode (module)

| Method | Description |
|---|---|
| `NewCode() As String` | new code, 80 bits, `XXXX-XXXX-XXXX-XXXX` (Crockford Base32: digits and upper case letters without I, L, O, U) |
| `Hash(code) As String` | hash for storage, `rc1$<salz>$<sha256>`, random salt. Not a code: `InvalidArgumentException` |
| `Find(code, hashes()) As Integer` | index of the matching hash; −1 none, −2 not a valid spelling. Compares all entries; damaged ones never match |

Input: case does not matter, `-` and spaces are skipped, `O` counts as `0`,
`I` and `L` as `1`.

## TsbOtp (module)

Building blocks, without state. Programs normally do not need them directly.

| Method | Description |
|---|---|
| `HOTP(key, counter, digits, algorithm) As String` | HOTP according to RFC 4226 (key as bytes) |
| `TimeStep(unixTime, period) As Int64` | time step according to RFC 6238 (T0 = 0); −1 before 1970 |
| `NormalizeCode(code, digits) As String` | code without spaces; `""` if not exactly `digits` ASCII digits |
| `ConstantTimeEquals(a, b) As Boolean` | comparison whose duration depends only on the lengths |
| `Base32Encode(data)`, `Base32Decode(text, ByRef ok)` | RFC 4648; strict decoding (see [architektur.en.md](architektur.en.md#base32)) |
| `CrockfordEncode`, `NormalizeCrockford` | for recovery codes |
| `PercentEncode(text)` | RFC 3986, everything except `A–Z a–z 0–9 - . _ ~` |
| `Base64UrlEncode`, `Base64UrlDecode(text, ByRef ok)` | RFC 4648 section 5, without `=`; decoding only in the one spelling |
| `HashOf`, `AlgorithmName`, `HashLength` | for the algorithm constants; unknown values: `InvalidArgumentException` |
| `Int64BE`, `Int32BE`, `XorBytes`, `UnixNow` | helpers |
| Constants | `MinSecretBytes` 16, `MaxSecretBytes` 64, `MinPlausibleTime` 1577836800 (2020-01-01) |
