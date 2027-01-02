# tsbzip – documentation

| Page | Content |
|---|---|
| [referenz.en.md](referenz.en.md) | all members of `TsbZipArchive`, `TsbZipException`, helper classes |
| [beispiele.en.md](beispiele.en.md) | create, read, extract, password, upload, modify |
| [sicherheit.en.md](sicherheit.en.md) | passwords, AES vs. ZipCrypto, foreign archives (Zip Slip, zip bombs) |
| [test.en.md](test.en.md) | how it is tested, reference tools, measurements |

## Integration

Copy the files from `Zip/` (without `Test/`, `build/`, `ZipTest.tsbnbproj`) into the project folder;
every `.tsbnb` file below the project folder belongs to the project. `TsbAes.tsbnb` comes from
tsbaes: if it is already in the project (because another product brings it with it), keep only **one**,
the newest.

## Overview

| Task | Call |
|---|---|
| new archive | `Dim z As New TsbZipArchive` |
| open an archive | `TsbZipArchive.Open(f)`, `TsbZipArchive.FromData(mb)`, `New TsbZipArchive(bytes)` |
| entries | `Count`, `Name(i)`, `Size(i)`, `IsFolder(i)`, `Modified(i)`, `IndexOf(name)` |
| read | `Read(i)`, `Read(name)` |
| add | `Add(name, daten)`, `AddFolder(name)`, `AddFile(f)` |
| remove | `Remove(i)`, `Remove(name)` |
| write | `Save(f)`, `Data` |
| extract | `Extract(name, f)`, `ExtractAll(ordner)` |
| password | `Password`, `Encryption`, `IsEncrypted(i)`, `EncryptionOf(i)` |

Data are strings with arbitrary bytes. Text is UTF-8 before `Add`; after `Read`, mark it as text again with
`DefineEncoding(…, Encodings.UTF8)`.

Errors raise a `TsbZipException`; `ErrorNumber` says which kind (see the reference). An index
outside `0 … Count − 1` raises `OutOfBoundsException`.
