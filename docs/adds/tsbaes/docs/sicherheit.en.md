# Security

## Correct use

- **Keys** from `Crypto.GenerateRandomBytes(32)` or from a password with
  `Crypto.PBKDF2(salt, passwort, runden, 32, Crypto.HashAlgorithms.SHA256)` (random salt,
  at least 16 bytes; rounds according to current knowledge ≥ 600 000 with SHA-256). Never use a password
  directly as a key.
- **CBC:** a new, random IV for every message (`Crypto.GenerateRandomBytes(16)`); the
  IV is not secret and is placed in front of the ciphertext.
- **CTR:** **never use** a pair of key and counter block **twice** – otherwise both
  plaintexts can be offset against each other. For every message a new key (e.g. from
  PBKDF2 with a new salt, like WinZip AES) or a random initial counter.
- **Authenticity:** AES alone does not protect against modification. Encrypt, then
  append `Crypto.HMAC(macKey, iv + geheimtext, Crypto.HashAlgorithms.SHA256)`; when reading, first
  verify the MAC, then decrypt. Use a separate key for the MAC. Without a MAC,
  the message "invalid padding" with CBC can reveal the plaintext to an attacker
  (padding oracle).
- **ECB** only for single blocks.

## Limits

1. **Timing side channel (cache).** `TsbAes` works with tables (T-tables, 4 × 256 entries per
   direction). Which entries are read depends on key and data; an attacker who
   runs code **on the same machine** and measures the access times of the processor cache can
   use this to infer parts of the key (known attacks against table-based AES, e.g. Bernstein
   2005, Osvik/Shamir/Tromer 2006). Over a network this is practically not measurable. Who is at risk:
   servers on which foreign code runs (shared machines, VMs on the same core), with many
   encryptions with the same key. Low for files and archives on one's own computer.
   A table-free (bitsliced) variant would be considerably slower; see ROADMAP.
2. **Keys in memory.** Round keys and strings remain in memory until the memory is
   reused; tsbNeoBasic strings cannot be overwritten.
3. **No built-in authentication** (no GCM). See above, form the MAC yourself.

## Verified

Against the examples from FIPS-197 and SP 800-38A and 126 expected values from OpenSSL (via Python
`cryptography`), see [test.en.md](test.en.md).
