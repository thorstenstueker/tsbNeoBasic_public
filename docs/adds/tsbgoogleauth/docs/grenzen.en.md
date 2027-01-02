# Limits

What the module cannot do or has not been accepted for. The assessment is in `ROADMAP.md`.

| Limit | Consequence | Remedy |
|---|---|---|
| QR code: one mode per text | digits, alphanumeric or byte (since 2026-12-14, file from tsbQrCode); no Kanji, no ECI, no mixed segments, no Micro QR. For the `otpauth` link, byte is correct | – |
| QR code accepted with one app | Tested with our own independent decoder, the tables of the standard and a scan with Google Authenticator; other apps not yet | acceptance with further apps (item 1) |
| No storage, no locking of the row | Without a lock in the program, a code can be valid twice with two concurrent requests | `SELECT … FOR UPDATE` (item 2) |
| Vault without AES | own, non-standardised composition of HMAC-SHA256; no third-party test vectors | see [sicherheit.en.md](sicherheit.en.md#vault) (item 3) |
| No key change in the vault | A new master key needs a program that opens all seals with the old one and seals them with the new one | own maintenance function (item 4) |
| Secrets remain in memory | Texts cannot be overwritten | disable core dumps (item 5) |
| TOTP only | no HOTP with counter (event codes), no Steam format, no push, no WebAuthn/passkey | – |
| Settings fixed to 6/8 digits, 30/60 s | Apps with other values do not work | intentional |
| Lockout per user | An attacker with the password can block a user (availability) | recovery codes, administrator, notification |
| Clock | Only a clock before 2020 is detected; a clock that is wrong by minutes leads to `ResultWrongCode` | NTP |
| Codes by SMS or e-mail | not part of the module | – |
