# Test

```sh
tests/run-tests.sh          # -v shows every check
RELEASE=1 tests/run-tests.sh
WINE=1 tests/run-tests.sh   # Windows build under Wine
```

The script first checks whether `Aes/Test/Vectors.tsbnb` still matches what
`tools/make-vectors.py` generates with Python `cryptography` (OpenSSL) (fixed seed, so always
the same values), then builds `Aes/AesTest.tsbnbproj` and starts it. Exit code 0 = all checks
passed.

| Part | Content |
|---|---|
| `SelfTest` | FIPS-197 C.1–C.3, SP 800-38A F.2.1, F.5.1 |
| Expected values | 126 cases from OpenSSL: ECB, CBC with and without padding, CTR big and little endian; 128/192/256 bit each; lengths 0, 1, 15, 16, 17, 31, 32, 33, 100, 255, 1000; counter overflow; each direction |
| NIST | SP 800-38A F.1.1/F.1.3/F.1.5 (ECB) with all three key lengths, number of rounds |
| Errors | wrong key lengths, invalid padding (0, 17, inconsistent), short IV, ECB length, empty CBC, short block, `CTRAt` out of range |
| Stream | `CTRAt` in pieces = `CTR` in one piece, round trips |
| Speed | AES-256-CTR, key setup (output only) |

## Status 2026-12-14

tsbNeoBasic 27.0.0, Linux x64 (test and release build) and Windows x64 under Wine: 272
checks each, 0 errors.
Speed (release build): AES-256-CTR approx. 30 MB/s, key setup approx. 50 µs.
`tsbneobasic check` in a desktop, web and library project: no errors.
