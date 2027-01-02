# Encryption

tsbDBsqlite encrypts database files page by page in its **own format**. Encrypted
files can be opened **only with this library**. Other SQLite programs, the built-in
`SQLiteDatabase` and SQLCipher report "file is not a database". This was the user's decision.
Unencrypted files are normal SQLite files.

## Method

| Part | Method |
|---|---|
| Content | **XChaCha20**: 256-bit key, 192-bit random nonce on every write of a page |
| Authenticity | **HMAC-SHA256** over the page number (4 bytes, big-endian), the page content and the nonce |
| Key from the password | **PBKDF2-HMAC-SHA256**, 600 000 rounds, 16 bytes of salt per file. Two keys are derived from it (encryption, HMAC). |
| Comparison of the HMAC | in constant time |

The functions come from two sources:

- XChaCha20 (ChaCha20 according to RFC 8439 and HChaCha20) is implemented in BASIC (`Engine/SqlCipher.tsbnb`).
- HMAC-SHA256, PBKDF2 and the random numbers come from the `Crypto` module of the framework.

`TsbSQLite.CipherSelfTest` checks everything against published RFC test vectors and the page format.

## File format

- Every page ends with **56 reserved bytes**: 24 bytes of nonce and 32 bytes of HMAC. This is the
  "reserved space" of the SQLite file format (header byte 20 = 56). So
  page size − 56 bytes are usable per page.
- **Page 1:** bytes 0–15 contain the salt instead of "SQLite format 3". Bytes 16–23 remain
  readable and lie outside the HMAC: page size, format versions (journal mode), reserved
  bytes and payload fractions. They are needed before the key can be checked. From
  byte 24 on, everything is encrypted.
- The file, the rollback journal and the WAL log are encrypted. In memory the
  library holds the pages decrypted.
- TEMP databases and `ATTACH ''` of an encrypted connection are encrypted with random keys.
- If a page is modified, swapped or read with a wrong key, the HMAC detects it.
  The library then reports code 26 ("file is not a database" or "wrong encryption key") or,
  when reading a single page, code 11.

## Usage

**Adapter (BASIC):**

```basic
db.DatabaseFile = f
db.EncryptionKey = passwort        ' before Connect / CreateDatabaseFile
If Not db.CreateDatabaseFile Then …  ' new file: encrypted; wrong password: ErrorCode 26
db.Encrypt(neuesPasswort)          ' change the password or encrypt an unencrypted file
db.Decrypt                         ' remove the encryption
```

**Library (BASIC/C):** `SetKey(passwort)` before `Open`/`Create`, then `IsEncrypted`,
`Encrypt(neu)` and `Decrypt`. See [bibliothek-api.en.md](bibliothek-api.en.md#encryption).

**C API:** `sqlite3_key(db, pw, n)` directly after `sqlite3_open`, `sqlite3_rekey(db, pw, n)` to
change it. An empty key decrypts. See [c-api.en.md](c-api.en.md).

**Changing the password, encrypting, decrypting** (`Encrypt`, `Decrypt`, `sqlite3_rekey`):

1. The database is written completely into an auxiliary file (`<Datei>-tsbkey-…`).
2. The old file is renamed (`<Datei>-tsbold-…`).
3. The auxiliary file is renamed to the old name.
4. The old file is deleted.

The following applies:
- If the process aborts between the renames, both files are there. Nothing is
  lost, but the right file has to be renamed back by hand.
- Other connections to the file must be closed. This is **not** checked, as with the
  built-in `SQLiteDatabase`.
- It is not possible within a transaction.
- A temporary database cannot be encrypted.

**Duration:** deriving the keys (600 000 rounds of PBKDF2) takes a noticeable time when opening, depending on
the computer about a tenth of a second to one second (order of magnitude, not measured). After that, only
per-page encryption takes place.

## Taking over existing data

- An **unencrypted** SQLite file can be opened directly and encrypted with `Encrypt`.
- A file that is **encrypted** with the built-in `SQLiteDatabase` or SQLCipher must
  first be decrypted with that program. Then encrypt it with tsbDBsqlite.

## Security properties and limits

In detail in item 56 of the ROADMAP.

- **Remaining visible** are the page size, the journal mode (bytes 18/19), the file size and thus
  the number of pages.
- **Replaying old pages** is not detected by the HMAC: someone who copies an older, genuine version of the same
  page to the same position is not noticed. This is as with SQLCipher; preventing it would require
  a counter outside the file.
- **Password in memory:** the derived keys are overwritten on closing. The
  password itself and the HMAC key are passed as a `String` to the `Crypto` module and cannot be
  securely erased there. This only matters to someone who can read the memory of the running
  program.
- **No `PRAGMA key`/`PRAGMA rekey`.** The key comes only through the API, so it never appears in an
  SQL text.
- **`ATTACH` of an encrypted file is not possible** (no `KEY` with `ATTACH`).
- **Weak passwords** are protected by PBKDF2 only to a limited extent. The strength depends on the password.
- Fuzz test: 1000 + 600 randomly damaged encrypted files. Every change was detected
  or yielded exactly the original data; no crash.
- **Checked:**
  - Linux x64.
  - Windows: `tests/wine.sh` contains the CipherTest. It has not yet been run for 1.0.0.
  - macOS and ARM not on real hardware.
