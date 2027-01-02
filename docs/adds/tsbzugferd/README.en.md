# tsbZugferd

Electronic invoices for tsbNeoBasic: generate invoice data according to EN 16931 as XML (`factur-x.xml`), embed it into a
PDF/A-3 and read it out again (ZUGFeRD 2.x / Factur-X 1.x). In addition, a merger for PDF files with a stamp.
Pure tsbNeoBasic source code, no library next to the program.

| Folder/file | Content |
|---|---|
| `Zugferd/` | the files for the program project, quick guide in `Zugferd/README.en.md` |
| `docs/` | **Documentation**, start at `docs/README.en.md`; example in `docs/beispiel/` |
| `ZugferdTest.tsbnbproj`, `Test/` | test program (does not belong in the program project) |
| `tests/run-tests.sh`, `tests/pruefen.py` | test with validator and independent check |
| `ROADMAP.md` | status, fixed defects, open items |

Version 27.0.0 (since 2026-12-30, previously 1.0.0), status 2026-12-24. Tested with tsbNeoBasic 27.1.0 (Linux x64, Windows x64 under Wine) and the
validator Mustang 2.27.0. Released on 2026-12-24.
