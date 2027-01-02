# tsbGoogleAuth

Second factor with one-time codes (Google Authenticator and compatible apps, TOTP according to RFC 6238) for
tsbNeoBasic: the class `TsbAuthenticator` with state, vault, recovery codes and
QR code generator (`TsbQRCode`, ISO/IEC 18004) for the setup, as
BASIC files to be inserted into a project. Pure tsbNeoBasic source code, without a library and without
network traffic. The module itself enforces the rules of a secure check: each code only once,
lockout and blocking against brute-force guessing, strict input, comparison in constant time.

| Folder/file | Contents |
|---|---|
| `Authenticator/` | the files for the program project, instructions in `Authenticator/README.en.md` |
| `Authenticator/AuthenticatorTest.tsbnbproj`, `Authenticator/Test/` | test program (does not belong in the program project) |
| `tests/run-tests.sh`, `tests/totp_reference.py`, `tests/qr_reference.py`, `tests/qr_cross.py` | test with a cross-check against an independent Python implementation (TOTP) and an independent QR decoder |
| `docs/` | **Documentation**: start at `docs/README.en.md`; example `docs/beispiel/TwoFactor.tsbnb` |
| `tools/package.sh` | builds the release packages (zip, tar.gz, SHA256SUMS) in `dist/` |
| `ROADMAP.md` | status, decisions, limits and findings with risk assessment |

Version 27.0.0 (since 2026-12-30, previously 1.0.1; released 2026-12-14). Packages: `tools/package.sh 27.0.0` → `dist/`.

Requirement: tsbNeoBasic 27.0.0 or newer, system clock via NTP.

Status: 2026-12-13, tested with tsbNeoBasic 27.0.0 (Linux x64, Windows x64 under Wine).
