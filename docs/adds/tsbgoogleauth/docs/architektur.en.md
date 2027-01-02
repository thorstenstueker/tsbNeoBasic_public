# Architecture

## Structure

| File | Kind | Task | State |
|---|---|---|---|
| `TsbOtp.tsbnb` | module | HOTP, time step, Base32, Crockford, comparison, encodings | none |
| `TsbAuthenticator.tsbnb` | class | settings, verification sequence, lockout, blocking | settings only |
| `TsbOtpState.tsbnb` | class | state of one user, text form | per user |
| `TsbRecoveryCode.tsbnb` | module | recovery codes | none |
| `TsbSecretVault.tsbnb` | class | vault | derived keys |
| `TsbQRCode.tsbnb` | class | QR code (ISO/IEC 18004) | the modules of one symbol |

tsbNeoBasic functions used: `Crypto.HMAC` (SHA1, SHA256, SHA512), `Crypto.SHA256`,
`Crypto.GenerateRandomBytes`, `MemoryBlock`, `Bitwise`, `DateTime.Now.SecondsFrom1970`,
`EncodeBase64`/`DecodeBase64`. No network, no files, no events, no threads:
the module therefore runs the same in every project type and on every target.

Texts are always handled **byte by byte** (`LenB`, `MidB`, `AscB`, `ChrB`). A code or
secret with non-ASCII characters is thus never reinterpreted character by character, but rejected.

## HOTP and TOTP

`TsbOtp.HOTP` follows RFC 4226 section 5.3 literally:

1. `HS = HMAC(K, C)` with the counter `C` as 8 bytes, most significant first.
2. Dynamic truncation: `offset` = lower 4 bits of the last byte; 4 bytes from `offset`, the top
   bit cleared (31 bits).
3. `Code = value mod 10^Digits`, padded with zeros on the left.

TOTP (RFC 6238): `C = floor(Unix time / Period)`, `T0 = 0`. With SHA256 and SHA512, `HS` is 32 or
64 bytes long; the truncation stays the same (RFC 6238 section 1.2). The counter is computed as `Int64`;
the time 20000000000 (year 2603) from the RFC test vector works.

## Verification

```
Verify(secret, code, state, t)
  ├─ state.Blocked?             → ResultBlocked            (nothing counted)
  ├─ t < 2020?                  → ResultClockInvalid       (nothing counted)
  ├─ t < state.LockedUntil?     → ResultLockedOut          (nothing counted, code not looked at)
  ├─ secret invalid?            → ResultBadSecret          (nothing counted)
  ├─ code not N digits?         → ResultBadFormat          (failed attempt)
  ├─ for each step s in [C−W, C+W]: HOTP(s) = code?        (all computed, constant time)
  │    highest s > LastStep     → LastStep = s, failed attempts = 0 → ResultOK
  │    only s ≤ LastStep        → ResultReplayed           (failed attempt)
  └─ otherwise                  → ResultWrongCode          (failed attempt)
```

Failed attempt: `Failures + 1`; from `LockAfter` on, locked out for `LockSeconds · 2^(Failures − LockAfter)`,
at most `MaxLockSeconds`; from `BlockAfter` on, additionally blocked.

What is not counted is not a guessing attempt: during a lockout the code is not looked at,
so an attacker learns nothing. An invalid secret and a wrong clock are operational
errors. They would otherwise block users without anyone having guessed.

Why the **highest** matching step: if two steps of the window match at the same time (chance,
probability about 2·10⁻⁶), this marks all codes up to the later one as used. This is
the stricter choice.

## State

```
otps1:<LastStep>:<Failures>:<LockedUntil>:<Blocked 0|1>
```

`Parse` accepts exactly this form only: prefix `otps1`, five parts, numbers only from ASCII digits
(1–15 places, no signs, no whitespace), `Blocked` exactly `0` or `1`. `""` is a new
state (for users without a stored state). Everything else is an exception: a damaged
state must not lift a lockout.

## Base32

Secrets: alphabet RFC 4648 (`A–Z`, `2–7`). Encoding: upper case, without `=`. Decoding accepts
lower and upper case letters, spaces (which are skipped) and correct `=` at the end. The following
are rejected:

- any other character (`0`, `1`, `8`, `-`, end of line …),
- lengths that no encoder produces (1, 3 or 6 characters in the last group of eight),
- bits set after the last byte (so every secret has exactly one spelling),
- wrong number of `=`, data after `=`.

After that the secret must have 16 to 64 bytes.

## Recovery codes

10 random bytes = 80 bits, as 16 characters of Crockford Base32 (`0–9`, `A–Z` without `I L O U`) in
groups of four. On input: upper case, without `-` and spaces, `O → 0`, `I/L → 1`.

Stored: `rc1$<salz>$<hash>`, salt 16 random bytes, hash
`SHA-256("tsbGoogleAuth recovery code v1" ‖ 0x00 ‖ salz ‖ code)`, both Base64url. A slow
hash (PBKDF2) is not necessary: with 80 bits of randomness, 2⁸⁰ attempts cannot be carried out, not even with
a stolen database. `Find` compares every entry, even after a match.

## Vault

```
kEnc = HMAC-SHA256(master, "tsbGoogleAuth vault v1 enc")
kMac = HMAC-SHA256(master, "tsbGoogleAuth vault v1 mac")
nonce = 16 random bytes
key stream block i = HMAC-SHA256(kEnc, nonce ‖ i as 8 bytes)
c   = secret XOR key stream
tag = HMAC-SHA256(kMac, "tsv1" ‖ length(context) as 4 bytes ‖ context ‖ nonce ‖ c)
seal = "tsv1." ‖ b64url(nonce) ‖ "." ‖ b64url(c) ‖ "." ‖ b64url(tag)
```

`Open` first checks form and lengths, then the tag in constant time, and only then decrypts.
The length of the context precedes the context, so that `("ab", "c…")` and `("a", "bc…")` yield different
tags. Two separate keys for encryption and authentication; the master key itself is
only used for derivation.

## QR code

`TsbQRCode.Encode` works in the steps of the standard (ISO/IEC 18004:2015):

1. **Mode and version:** numeric, alphanumeric or byte for the whole text (an `otpauth` link always
   needs byte, because it contains lower-case letters); with it the smallest version of 1–40 whose data
   capacity (table 9) holds mode (4 bits), length (byte: 8 bits up to version 9, otherwise 16) and data.
2. **Data:** mode (byte: `0100`), length, data (groups of three digits to 10 bits, pairs of characters
   to 11 bits, bytes to 8 bits), up to 4 zero bits as terminator, padded to whole bytes, then alternately `0xEC` and `0x11` up to the capacity.
3. **Error correction:** split into blocks (short ones and ones longer by one byte), per block
   Reed-Solomon over GF(2⁸) with the polynomial x⁸+x⁴+x³+x²+1 (0x11D), generator with the roots
   α⁰ … α^(n−1); then the bytes of the blocks interleaved, first the data, then the correction.
4. **Function patterns:** finder patterns with separators, timing patterns, alignment patterns (spacing according to
   annex E; version 32 with the special spacing 26), space for format, version information from version 7 on
   (Golay code, polynomial 0x1F25), the dark module.
5. **Placement:** in a zigzag from the bottom right, two columns at a time, column 6 skipped.
6. **Mask:** all eight masks are tried, each with the matching format bits
   (BCH code, polynomial 0x537, XOR `101010000010010`), and rated by the penalty points: runs of 5 or more
   equal modules (3 + excess length), 2×2 blocks (3), pattern 1:1:3:1:1 with 4 light modules on one
   side (40; outside the symbol counts as light), deviation from the light/dark balance (10 per
   5 %). The mask with the fewest points applies, on a tie the lower number.

The result depends only on the text, the error correction and the mask: the same text always gives
the same symbol. An `otpauth` link with a 32-character secret is about 120–160 bytes long and results in
version 7–9 at error correction M (45–53 modules per side).

## What is not in the module

- No storage, no database: the program decides where state and seal are kept, and takes care
  of locking the row.
- No user interface (the QR code comes as a `Picture`, SVG or text; displaying it is the task of the
  program).
- No HOTP with counter (event codes), no push, no WebAuthn.
