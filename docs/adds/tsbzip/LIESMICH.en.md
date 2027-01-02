# tsbzip – ZIP archives for tsbNeoBasic (prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.0.1) · Prerequisite: tsbNeoBasic 27.0.0 or later · Project types: console, desktop, web, library

Class `TsbZipArchive` (members like the built-in `ZIPArchive`): create, read,
modify and extract archives, with password (WinZip AES-256/192/128, ZipCrypto on request). Pure
tsbNeoBasic source code.

## Integration

Copy the folder `tsbzip/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic compiles every `.tsbnb` file below the project folder automatically.

## Dependencies – IMPORTANT

- **Requires tsbaes** (class `TsbAes`). Copy the folder `tsbaes/` into the project folder as well, otherwise
  compilation aborts with "unbekannter Typ TsbAes" (unknown type TsbAes).
- In this package `Zip/TsbAes.tsbnb` is deliberately missing. The source repository tsbzip ships a
  copy, which is why `Zip/README.en.md` and `docs/` still mention it. With the prelude extensions
  each class comes from only one package, otherwise `TsbAes` would be in the project twice. What is needed is
  tsbaes 27.0.0 (the copy in tsbzip 27.0.0 is byte-identical with tsbaes 27.0.0).

## Documentation

| File | Content |
|---|---|
| `Zip/README.en.md` | short guide with an example |
| `docs/README.en.md` | entry point to the detailed documentation |
| `docs/referenz.en.md` | all members of `TsbZipArchive`, error numbers |
| `docs/beispiele.en.md` | examples |
| `docs/sicherheit.en.md` | passwords, Zip Slip, zip bombs, limits |
| `docs/test.en.md` | how it was tested |
| `ROADMAP.md` | status, decisions, limits, findings with risk assessment |

Note for AI assistants: before writing code with `TsbZipArchive`, read `docs/referenz.en.md` and
`docs/sicherheit.en.md`. Code for the built-in `ZIPArchive` compiles after renaming the class.

Not included: test program, test scripts, project files (see source repository `tsbzip`).
