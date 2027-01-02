# Test

```sh
tests/run-tests.sh          # -v shows every check
RELEASE=1 tests/run-tests.sh
WINE=1 tests/run-tests.sh   # Windows build under Wine
KEEP=1 tests/run-tests.sh   # keep the temporary folder
```

Procedure:

1. `Zip/TsbAes.tsbnb` must be identical to `../tsbaes/Aes/TsbAes.tsbnb`.
2. `tools/make-refs.py` generates **reference archives** with independent tools: Python `zipfile`
   (stored, Deflate 1/6/9, comment, ZIP64 extra fields, 70 000 entries with
   ZIP64 directory, names in code page 437, prepended data, bzip2, LZMA), Info-ZIP `zip`
   (recursive, ZipCrypto, from a pipe with data descriptor), 7-Zip (stored, Deflate,
   AES-128/192/256, ZipCrypto, Deflate64), raw Deflate streams from zlib (all levels and
   strategies, sync flush) as well as deliberately broken archives (not a ZIP, empty, truncated,
   CRC, central directory out of range, zip bomb, Zip Slip, modified AES data).
3. `Zip/ZipTest.tsbnbproj` checks:
   - units: CRC-32, PBKDF2/HMAC-SHA1 (RFC 6070/2202), `TsbAes.SelfTest`, Deflate/Inflate at
     all levels with various data and all lengths 0–300, AES and ZipCrypto round trips,
     wrong passwords, modified data, hand-built broken Deflate streams;
   - the interface (like the test of the built-in `ZIPArchive`, plus passwords, comment,
     error numbers, Zip Slip variants);
   - the **comparison with the built-in `ZIPArchive`**: the same sequence with both classes yields
     the same log; each reads the archives of the other;
   - every line of the reference archives;
   - **fuzz**: 1500 modified archives (random bytes, truncated) and 1000 modified
     Deflate streams – only `TsbZipException` is allowed;
   - writes archives of all kinds (levels, AES-128/192/256, AES with UTF-8 password, ZipCrypto,
     mixed, modified archives from 7-Zip and Info-ZIP, code page 437 names, 70 000 entries).
4. `tools/verify-out.py` checks these archives with **7-Zip** (`7z t`, `7z x` and comparison),
   **Info-ZIP** (`unzip -t`, without AES), **Python** `zipfile` and its own AES decryption that is
   independent of tsbzip (Python `hashlib`, `hmac`, `cryptography`).

Missing tools are reported and their checks skipped. Exit code 0 and "ALL PASSED" =
everything passed.

## Status 2026-12-14

tsbNeoBasic 27.0.0, Python 3.15, 7-Zip 26.06, Info-ZIP zip/unzip:

| Build | Test program | Cross-check |
|---|---|---|
| Linux x64, test build | 465 checks, 0 errors | 221, 0 errors |
| Linux x64, release build | 465, 0 | 221, 0 |
| Windows x64 under Wine | 465, 0 | 221, 0 |

Speed (release build, Linux x64, text 4.1 MB): Deflate level 6 approx. 5 MB/s (19.5 %),
level 1 approx. 15 MB/s (21.9 %), Inflate approx. 20 MB/s; 2 MB of random data with AES-256: adding approx.
270 ms, reading approx. 60 ms; writing 70 000 entries approx. 0.7 s. `tsbneobasic check` in a desktop,
web and library project: no errors.
