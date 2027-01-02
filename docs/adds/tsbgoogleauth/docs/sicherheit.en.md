# Security

## Summary

- A TOTP code has 6 digits: one million possibilities. It only becomes secure through the rules
  around it: **usable once, few attempts, strict input, protected secrets.** Almost
  all known vulnerabilities of TOTP implementations are gaps in these rules, not in the
  method itself (see [Known vulnerabilities](#known-vulnerabilities-cves)).
- The module enforces the rules itself and cannot be configured so that they are dropped:
  there is no setting "without lockout", "window 10", "code multiple times" or "4 digits".
- Some rules can only be observed by the program. They are listed under
  [Obligations of the program](#obligations-of-the-program) and belong to secure operation.

## Threats and protection

The assumption is an attacker who **already has the user's password** (that is what the second
factor is for) and can send any number of requests.

| Threat | CWE | Protection in the module |
|---|---|---|
| Brute-force guessing of codes | CWE-307 | lockout from 3 failed attempts (30 s, doubled up to 15 min), blocking after 10. At most 10 attempts, chance of success ≤ 10 · 3 / 10⁶ = 3·10⁻⁵. Wrongly formed inputs and used codes count too |
| Reuse of an observed or intercepted code | CWE-294 | `LastStep`: after an accepted code, this one and all older ones count as used up, even in the window ±1 |
| Two requests with the same code at the same time | CWE-367 | the state is held by the program; **the program locks the row** (see [below](#concurrent-checks)) |
| Timing attack on the comparison | CWE-208 | `ConstantTimeEquals`; all steps of the window are computed and compared, without early exit |
| Bypass by an empty, missing, `Nil` or special value | CWE-287, CWE-697 | empty code → `ResultBadFormat`; `state = Nil` → exception; invalid secret → `ResultBadSecret`; the result is a `Boolean` that is `True` only on success |
| Reinterpreted input (whitespace, Unicode digits, sign, very long) | CWE-20, CWE-1289 | only ASCII digits and spaces; tab, end of line, `١٢٣`, `１２３`, `+`, `-`, `0x` are rejected, never converted; over 64 bytes rejected immediately |
| Time window too large | CWE-1390 | `Window` at most 2, default 1 |
| Weak or predictable secrets | CWE-330, CWE-331 | 160 bits from `Crypto.GenerateRandomBytes` (randomness of the operating system; if it delivers nothing, there is an exception instead of weak bytes); secrets under 128 bits are never used (RFC 4226 R6) |
| Secrets in plain text in the database, in backups, in API responses | CWE-312, CWE-200 | `TsbSecretVault`: encrypted and bound to the user; a secret copied into another row is rejected |
| Recovery codes usable multiple times, in plain text, guessable | CWE-294, CWE-256, CWE-307 | 80 bits, only a salted SHA-256 stored, the hash is removed on use, same lockout as for codes |
| Injected parts in the `otpauth` link (`&secret=`, `#`, `:`) | CWE-74 | all parts percent-encoded; `:` and control characters in issuer and account rejected |
| Secret goes to third parties when the QR code is generated (online QR service, third-party script) | CWE-200 | `TsbQRCode` generates the code within the program, without a network |
| Wrongly set clock | CWE-1254 | clock before 2020 → `ResultClockInvalid`; lockouts continue to apply |
| Damaged or tampered state | CWE-20 | `TsbOtpState.Parse` accepts exactly its own form only, otherwise an exception. A damaged state never counts as a new one |
| Misconfiguration of the settings | CWE-1188 | invalid values → exception, setting unchanged |

## Known vulnerabilities (CVEs)

The following vulnerabilities in other TOTP and 2FA implementations have been published. The
entries were queried on 2026-12-13 via the CVE Services API (the data of cve.org, status PUBLISHED);
numbers and causes come from the entries. For each one it is stated why it has no effect with
tsbGoogleAuth and who takes care of that: the module itself (**M**) or the program according to the
obligations below (**P**).

### Reuse of a code

| CVE | Product | Cause | Here |
|---|---|---|---|
| CVE-2015-7225 | devise-two-factor < 2.0.0 | used code not "burned" | **M**: `LastStep` |
| CVE-2021-43177 | devise-two-factor < 4.0.2 | incomplete fix: code valid again in the next interval | **M**: all steps ≤ `LastStep` count as used (test "same code again (next step, still in window)") |
| CVE-2022-25838 | Laravel Fortify < 1.11.1 | code reusable within the time window | **M** |
| CVE-2024-5658 | Craft CMS Two-Factor Authentication ≤ 3.3.3 | ditto | **M** |
| CVE-2025-6014 | HashiCorp Vault TOTP < 1.20.1 | ditto | **M** |
| CVE-2025-43798 | Liferay DXP | ditto | **M** |
| CVE-2026-33473 | Vikunja < 2.2.1 | ditto | **M** |
| CVE-2026-55370 | Logto < 1.41.0 | stateless check with window 1, step never stored | **M**: there is no check without state (`state` is mandatory) |
| CVE-2026-82470 | Rodauth < 2.47.0 | time of the last code not stored | **M** |
| CVE-2026-57574 | Misskey < 2026.6.0 | used codes not invalidated | **M** |

### Brute-force guessing

| CVE | Product | Cause | Here |
|---|---|---|---|
| CVE-2026-49870 | Snipe-IT < 8.6.1 | no limit, window 1 (3 codes valid) | **M**: lockout and blocking in the state |
| CVE-2025-47951 | Weblate < 5.12 | no limit | **M** |
| CVE-2026-123002 | Gitea < 28.4.0 | unlimited attempts, also via a second path (header) | **M**, **P**: every path to the check must go through `Verify` with the same stored state |

### Comparison, bypass, input

| CVE | Product | Cause | Here |
|---|---|---|---|
| CVE-2022-29185 | totp-rs < 1.1.0 | comparison not in constant time | **M**: `ConstantTimeEquals` |
| CVE-2026-24038 | Horilla HRMS 1.4.0 | missing field = expired code (`None == None`) | **M**: empty → `ResultBadFormat`; no code is compared with a stored code, it is always computed anew |
| CVE-2025-55003 | OpenBao < 2.3.2 | whitespace in the code normalised: limit bypassed, reuse | **M**: only spaces are removed, and only after the lockout and block checks; lockout and `LastStep` are tied to the user, not to the spelling of the code |
| CVE-2025-55000 | OpenBao < 2.3.2 | unexpected normalisation, code used multiple times | **M**: as above; the fix there ("exactly N ASCII digits") corresponds to `NormalizeCode` |

### Secrets

| CVE | Product | Cause | Here |
|---|---|---|---|
| CVE-2024-8796 | devise-two-factor < 6.0.0 | secret only 120 bits | **M**: 160 bits, below 128 bits rejected |
| CVE-2026-46473 | Authen::TOTP < 0.1.1 | secret with predictable `rand` | **M**: randomness of the operating system |
| CVE-2026-46474 | Trog::TOTP < 1.006 | ditto | **M** |
| CVE-2026-91982 | Vikunja < 2.6.0 | secret still retrievable after setup | **P**: show secret and link only during setup; never deliver them again |
| CVE-2026-62988 | Froxlor < 2.3.8 | API returns whole rows including the secret | **M**: stored only sealed (worthless without the master key); **P**: never deliver the columns |
| CVE-2026-45091 | sealed-env < 0.1.0-alpha.4 | secret in logs | **M**: messages and exceptions of the module never contain the secret or code; **P**: do not log them |
| CVE-2026-4927 | Devolutions Server | secrets of other users via the API | **P**; **M**: sealed, bound to the user ID |

### Recovery codes

| CVE | Product | Cause | Here |
|---|---|---|---|
| CVE-2025-67507 | Filament < 4.3.1 | codes reusable without limit | **M**: hash is removed on use |
| CVE-2026-31875 | parse-server < 8.6.33 | codes not consumed | **M** |
| CVE-2022-36071 | SFTPGo < 2.3.4 | codes can be generated before activation | **P**: generate codes only after a confirmed first code (as in the example) |
| CVE-2026-71293 | Statamic CMS ≤ 6.23.0 | codes retrievable in plain text | **M**: only hashes stored |

### Concurrent requests

| CVE | Product | Cause | Here |
|---|---|---|---|
| CVE-2026-107276 | MISP < 2.5.48 | read, check, delete not atomic | **P**: lock the row (see below) |
| CVE-2026-48505 | Filament < 4.11.5 / 5.6.5 | the same recovery code twice at the same time | **P**: lock the row |

### Disabling without a code

| CVE | Product | Cause | Here |
|---|---|---|---|
| CVE-2025-8850 | LibreChat 0.7.9 | disabling without a code | **P**: `TurnOff` in the example requires a valid code |
| CVE-2026-45749, CVE-2026-79763 | Termix | disabling and new codes with the password alone | **P** |
| CVE-2021-39879 | GitLab < 14.1.7 | disabling with another person's session | **P**: require code and password again |

No CVE was found for time windows that are too large as a cause of their own, or for errors in the `otpauth` link.
Both are nevertheless covered (`Window` ≤ 2, percent encoding).

**Limit of this statement:** The tables show that the *causes* of these vulnerabilities are ruled out here
by code and test (module) or by a named obligation of the program
(program). For future vulnerabilities unknown today there can be no such statement. Check the
list again with every version (ROADMAP, item 6).

## Obligations of the program

The module cannot enforce these points. Without them operation is not secure.

1. **Save the state after every check**, also after a rejected one. Whoever saves only on success
   switches off the lockout.
2. **Lock the row**, from loading to saving (see below).
3. **Every path to the check** (login form, API, password reset, header, re-authentication)
   goes through `Verify` or `UseRecoveryCode` with **the same** stored state.
4. **Logged in only after the code.** After the password only a short-lived intermediate stage, no
   session with rights; after the code a new session ID.
5. **Disabling, setting up again, new recovery codes** only with a valid code and the password
   entered again.
6. **Setup becomes active only after the first correct code**, recovery codes only after that.
7. Show **secret, link and recovery codes** only once, never log them, never deliver them via
   an API, never send them to a third-party QR service. On web pages only over HTTPS.
8. **Master key** outside the database and the source code; backed up.
9. Set the **clock** via NTP.
10. **Messages to the user** only distinguish "wrong", "locked out (n s)", "blocked" and
    "malfunction" (example `TwoFactor.Message`), never "almost right" or the expected code.
11. **Web: additionally a limit per IP address** against attacks on many accounts at once
    (the module limits per user).
12. **Log events** (without the code): failed attempts, lockouts, blocks, setup,
    disabling, used recovery codes. Notify the user of a block and of
    disabling.

## Concurrent checks

Loading, checking, saving is a read-modify-write operation. If two requests with the same
code run at the same time, both load the old state and both accept the code. The remedy is a
lock on the row for the duration of the check:

```sql
BEGIN;
SELECT secret, state FROM user_totp WHERE user_id = $1 FOR UPDATE;
-- Verify in the program
UPDATE user_totp SET state = $1 WHERE user_id = $2;
COMMIT;
```

SQLite: `BEGIN IMMEDIATE` instead of `BEGIN` (locks the whole database for writers). Without a database
(file): lock via a lock file or a `Semaphore` in the program if only one process verifies.

A `TsbAuthenticator` object, on the other hand, may be used by all threads without a lock: it does not
change during a check.

## Clock

TOTP compares the server's clock with the phone's clock. With `Window = 1` the difference may be
just under 30 s (up to 59 s depending on the moment). The server must therefore be set via NTP.

- If the server's clock runs ahead and is then set back, codes up to the old point in time are
  already "used": the user has to wait until time has reached it (or the
  administrator resets `LastStep`; the old codes then become valid again).
- The module detects a clock before 2020 and rejects (`ResultClockInvalid`), without a failed attempt.

## Vault

`TsbSecretVault` encrypts with HMAC-SHA256 in counter mode and protects with HMAC-SHA256
(encrypt-then-MAC), because tsbNeoBasic does not offer AES. Both rest only on the property of
HMAC-SHA256 as a pseudorandom function; the construction is standard (CTR mode with PRF,
encrypt-then-MAC according to Bellare/Namprempre). It is, however, not standardised and therefore has no third-party
test vectors (ROADMAP, item 3). The user ID goes into the MAC: a seal that an attacker
with write access to the database copies into another user's row is rejected.

What the vault does not protect: whoever has the master key (e.g. has taken over the running
server) reads all secrets. Whoever has write access to the database can reset the state
or empty a user's 2FA (`secret = ''`). Against the second case: keep database rights
tight, log changes.

## What remains in memory

Texts in tsbNeoBasic are immutable; an opened secret cannot be overwritten
deliberately and remains in memory until it is released. Therefore disable or protect memory dumps
(core dumps) of the server.
