# tsbaes

AES for tsbNeoBasic: the class `TsbAes` as one BASIC file to insert into a project. Pure
tsbNeoBasic source code without a library (no SOUP), so that it can be used in several products
(e.g. tsbzip).

- AES block cipher according to FIPS-197 with 128-, 192- and 256-bit keys
- Modes of operation ECB, CBC (with or without PKCS#7 padding) and CTR (counter big endian according to
  SP 800-38A or little endian like WinZip AES)
- Self-test `TsbAes.SelfTest` against the examples from FIPS-197 and SP 800-38A

| Folder/file | Content |
|---|---|
| `Aes/TsbAes.tsbnb` | **the** file for the program project, short guide in `Aes/README.en.md` |
| `Aes/AesTest.tsbnbproj`, `Aes/Test/` | test program (does not belong in the program project) |
| `tests/run-tests.sh` | checks the expected values, builds and starts the test |
| `tools/make-vectors.py` | generates the expected values `Aes/Test/Vectors.tsbnb` with Python `cryptography` (OpenSSL) |
| `tools/package.sh` | builds the release packages (zip, tar.gz, SHA256SUMS) in `dist/` |
| `docs/` | **documentation**: entry point in `docs/README.en.md` |
| `ROADMAP.md` | status, decisions, limits and findings with risk assessment |

Version 27.0.0 (since 2026-12-30, previously 1.0.1; 2026-12-14). Packages: `tools/package.sh 27.0.0` → `dist/`.

Status: 2026-12-14, verified with tsbNeoBasic 27.0.0 (Linux x64, Windows x64 under Wine).
