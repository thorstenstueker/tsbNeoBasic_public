# Test

## Invocation

```sh
tests/run-tests.sh          # result: "all tests passed" and exit code 0, otherwise FAIL … and 1
tests/run-tests.sh -v       # shows every single check
CROSS=20000 tests/run-tests.sh   # more codes in the cross-check
```

Requirements: `tsbneobasic`, `python3` with PIL/Pillow (for the QR decoder; otherwise only the
standard library). Environment:

| Variable | Meaning | Default |
|---|---|---|
| `TSBNEOBASIC` | path of the compiler | `tsbneobasic` in PATH, otherwise `~/Schreibtisch/tsbNeoBasic-linux-x64/tsbneobasic` |
| `CROSS` | number of codes in the cross-check | 3000 |

Windows build under Wine (by hand):

```sh
tsbneobasic build --target windows-x64 Authenticator/AuthenticatorTest.tsbnbproj
wine Authenticator/build/windows-x64/AuthenticatorTest.exe
wine Authenticator/build/windows-x64/AuthenticatorTest.exe cross 500 | tr -d '\r' | python3 -I tests/totp_reference.py
```

## What is checked

The script

1. builds `Authenticator/AuthenticatorTest.tsbnbproj` (a build with a **warning** counts as an error),
2. runs the test program (parts A and B),
3. has the test program output codes for random secrets (16–64 bytes), times (up to the year 3237)
   and settings (SHA1/SHA256/SHA512, 6/8 digits, 30/60 s) and compares them with
   `tests/totp_reference.py`, an independent implementation of RFC 4226/6238 with Python's `hmac`,
4. has the test program write 130 QR codes as PNG (`qrpng`: all versions 1–40 up to the
   capacity limit, levels L/M/Q/H, each mask 0–7 forced and the automatic choice, texts with
   all byte values, empty text, umlauts) and checks each one with `tests/qr_reference.py`, its
   own decoder written independently of the encoder: every pixel, finder/timing/alignment patterns
   (positions from the table in annex E, not from the encoder's formula), both format copies
   (BCH), both version copies (Golay), zigzag, blocks according to table 9 (for L and M), all
   Reed-Solomon syndromes zero, byte mode, length, text, terminator and pad bytes,
5. compiles the module files in a new console, desktop and web project
   (`tsbneobasic check`, without errors and warnings) and the example `docs/beispiel/TwoFactor.tsbnb.txt`.

### Part A: test vectors

| Source | Checks |
|---|---|
| RFC 4226 annex D (HOTP, counters 0–9) | 10 |
| RFC 6238 annex B (TOTP, 8 digits, SHA1/SHA256/SHA512, 6 times from 59 to 20000000000) | 18 |
| RFC 4648 section 10 (Base32, without and with `=`) | 35 |
| Base32 beyond that: lower case, spaces, 13 invalid spellings | 17 |

### Part B: rules

| Group | Contents |
|---|---|
| `TestHelpers` | comparison, percent encoding, Base64url (canonical only), time step |
| `TestVerify` | correct code, window 0/1/2 at both edges, 8 digits/60 s/SHA256, counting and resetting the failed attempts |
| `TestReplay` | the same code in the same and in the next step, older after newer, after `Parse`, after `Unblock` |
| `TestInput` | spaces allowed; 15 invalid inputs (empty, short, long, letters, sign, tab, end of line, Arabic-Indic and full-width digits, NUL, `0x`, `1e5000`, decimal point) rejected **and counted**; 1000 digits; `state = Nil` |
| `TestLock` | lockout after 3, doubling up to 900 s, correct code during the lockout rejected and not counted, blocking after 10 (with lockout), recovery code during a block only under lockout, `Unblock`, lockout in the future |
| `TestBadSecretAndClock` | 6 invalid secrets (empty, too short, 10/15 bytes, wrong character, not canonical), not counted; limits 16/65 bytes; clock before 2020; `Verify` with the real clock |
| `TestState` | text form, round trip, 13 damaged states → exception |
| `TestSettings` | default values; 15 invalid settings → exception, setting unchanged |
| `TestSecretsAndURI` | length and randomness of the secrets; `otpauth` link with umlaut, `&`, space; injected parameters encoded; 7 invalid inputs → exception |
| `TestRecovery` | form, hashes without the code, input in lower case/without `-`/with O and l, usable once, failed attempts, block lifted, lockout applies, damaged hashes |
| `TestQRCode` | capacity against ISO/IEC 18004 table 7 (versions 1–5, 10, 40 × L/M/Q/H, each limit and limit + 1 byte), too long, wrong `ecc`/`mask`, structure of version 1 (finder patterns, separators, dark module, timing pattern), same text = same symbol, forced mask, SVG, text, image size, invalid sizes, `ProvisioningQR` |
| `TestVault` | round trip, randomness, other user, other key, altered text, altered tag, truncated, empty, other prefix, 5 invalid master keys, empty context |

## Test record

| Date | Platform | Result |
|---|---|---|
| 2026-12-13 | Linux x64, tsbNeoBasic 27.0.0 (built 2026-12-12) | 362 checks, 0 errors; 3000 codes equal to the reference; 130 QR codes read by the independent decoder; console, desktop, web, example without errors and warnings |
| 2026-12-13 | Windows x64 under Wine | 362 checks, 0 errors; 500 codes equal to the reference; QR code (PNG from the Windows program) read |
| 2026-12-13 | Phone, Google Authenticator | QR code (version 9-M, from the screen) scanned, entry "tsbGoogleAuth Test" created, the app's code equal to the module's code in the current time step |

Not executed: macOS, ARM, real Windows. **Still outstanding:** scan with further apps
(Microsoft Authenticator, Aegis …), from a printout and from `ToText` in the terminal (ROADMAP item 1). The example `TwoFactor` was only compiled, not
executed against a database.

## Adding tests

New checks belong in `Authenticator/Test/App.tsbnb`, in the matching `Test…` method, with
`Check`, `CheckEq` or `CheckResult` (return value **and** `LastResult`). Every change to the module
needs a check that fails without the change. Times in tests always via `VerifyAt` and
the fixed time `T0`, never via the real clock (except for the one check "Verify now").
