# Security

## Passwords and methods

| Method | Setting | Strength | Opens with |
|---|---|---|---|
| WinZip AES-256 | `kEncryptAES256` (default) | strong | 7-Zip, WinZip, PeaZip, bsdtar/libarchive, tsbzip; **not** Windows Explorer, not Info-ZIP `unzip`, not the macOS Archive Utility |
| WinZip AES-192/-128 | `kEncryptAES192`/`kEncryptAES128` | strong | as above |
| ZipCrypto | `kEncryptZipCrypto` | **broken** | all, including Windows Explorer |

- **AES (AE-2):** key from the password with PBKDF2-HMAC-SHA1 and 1000 rounds (this is what the
  format prescribes), random salt per entry, AES-CTR, HMAC-SHA1 over the encrypted data. The
  MAC detects every modification (`kDamaged`). Because the format provides only 1000 rounds,
  security depends above all on the **length of the password**: at least 12 characters, better a
  passphrase; a short password can be tried out offline.
- **ZipCrypto** can be broken in minutes with known plaintext (e.g. 12 bytes of a known file in the
  archive) (tool bkcrack). Only for recipients who cannot open anything else, and
  never for confidential data.
- **What is not encrypted:** file names, sizes, date, number of entries and the
  archive comment are always openly readable in ZIP archives. If names must also be hidden: build the archive
  without a password and pack it as a whole once more, encrypted (inner archive as one
  entry).
- **Characters in the password:** tsbzip takes the password as UTF-8. For ZIP, 7-Zip rejects passwords with
  characters outside ASCII; use only ASCII for exchange.
- **Password in the program:** a password as text in the source code can be found in the program with `strings`
  (the compiler warns). Ask the user for passwords or fetch them from a key store.

## Foreign archives

- **Zip Slip:** `ExtractAll` checks all names before it writes anything (`..`, absolute paths,
  drive letters, `:`, NUL → `kUnsafeName`). With `Extract` the program chooses the target file
  itself. Symbolic links in the archive are written as normal files with the link target as content,
  never as a link.
- **Zip bombs:** an entry is never decompressed larger than `Size(i)` states (otherwise `kDamaged`).
  Check `Size` and `Count` before extracting foreign archives (example in `beispiele.en.md`); memory
  is allocated at most up to `Size`.
- **Damaged data:** every access to the archive data is checked against its end; all errors
  end as `TsbZipException`. Verified with 2500 modified archives and Deflate streams (fuzz,
  see `test.en.md`).
- The whole archive is held in memory: a very large foreign archive can fill the memory. Check the
  file size before `Open`.

## Limits

- AES from tsbaes works with tables (cache side channel, see tsbaes `docs/sicherheit.en.md`); of no
  significance for archives on one's own computer.
- Strings with password and plaintext remain in memory until it is reused.
