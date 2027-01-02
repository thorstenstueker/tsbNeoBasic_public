# tsbaes – AES for tsbNeoBasic (prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.0.1) · Prerequisite: tsbNeoBasic 27.0.0 or later · Project types: console, desktop, web, library

Class `TsbAes`: AES-128/192/256 with ECB, CBC (PKCS#7) and CTR. Pure tsbNeoBasic source code, no
library next to the program.

## Integration

Copy the folder `tsbaes/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic compiles every `.tsbnb` file below the project folder automatically; no entry in
the project file is necessary. New version: delete the folder,
copy the new folder from `addInstall/`, rebuild.

## Dependencies

- **Requires:** nothing.
- **Required by:** **tsbzip** (password archives with WinZip AES). Whoever adds tsbzip must
  add tsbaes as well.

## Documentation

| File | Content |
|---|---|
| `Aes/README.en.md` | short guide with an example |
| `docs/README.en.md` | entry point to the detailed documentation |
| `docs/referenz.en.md` | all members of `TsbAes` |
| `docs/sicherheit.en.md` | correct use (IV, MAC), limits |
| `docs/test.en.md` | how it was tested |
| `ROADMAP.md` | status, decisions, limits, findings with risk assessment |

Note for AI assistants: before writing code with `TsbAes`, read `docs/referenz.en.md` and `docs/sicherheit.en.md`.
AES alone does not protect against modification: CBC/CTR need a MAC.

Not included: test program, test scripts, project files (see source repository `tsbaes`).
