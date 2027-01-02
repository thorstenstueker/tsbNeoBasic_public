# tsbzip

ZIP archives for tsbNeoBasic: the class `TsbZipArchive` as BASIC files to insert into a
project – create, read, modify, extract, **with password** (WinZip AES-256/192/128, ZipCrypto
on request). Pure tsbNeoBasic source code: Deflate, CRC-32 and AES are written from scratch, no
library (no SOUP). `TsbZipArchive` has the members of the built-in `ZIPArchive` (which is based on the
Rust library `zip`); code written for it compiles after renaming the class.

| Folder/file | Content |
|---|---|
| `Zip/` | the files for the program project, instructions in `Zip/README.en.md` |
| `Zip/ZipTest.tsbnbproj`, `Zip/Test/` | test program (does not belong in the program project) |
| `tests/run-tests.sh` | generates reference archives, builds and starts the test, checks the written archives with 7-Zip, unzip and Python |
| `tools/make-refs.py`, `tools/verify-out.py` | reference archives (Python zipfile, Info-ZIP, 7-Zip) and cross-check |
| `tools/package.sh` | builds the release packages (zip, tar.gz, SHA256SUMS) in `dist/` |
| `docs/` | **documentation**: entry point in `docs/README.en.md` |
| `ROADMAP.md` | status, decisions, limits and findings with risk assessment |

AES comes from the project **tsbaes** (`../tsbaes`, file `TsbAes.tsbnb`); `Zip/TsbAes.tsbnb` is a
copy; `tests/run-tests.sh` and `tools/package.sh` check that it is identical.

Version 27.0.0 (since 2026-12-30, previously 1.0.1; 2026-12-14), contains tsbaes 27.0.0. Packages: `tools/package.sh 27.0.0` → `dist/`.

Status: 2026-12-14, verified with tsbNeoBasic 27.0.0 (Linux x64, Windows x64 under Wine).
