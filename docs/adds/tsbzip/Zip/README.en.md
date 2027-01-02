# TsbZipArchive – ZIP in tsbNeoBasic programs

Short guide. The detailed documentation is in [`../docs/`](../docs/README.en.md).

Version 27.0.0 (since 2026-12-30, previously 1.0.1; with `TsbAes.tsbnb` from tsbaes 27.0.0). Prerequisite: tsbNeoBasic 27.0.0 or later.

## Integration

Copy these files from this folder into the program project (without `Test/`, `build/` and
`ZipTest.tsbnbproj`):

| File | Content |
|---|---|
| `TsbZipArchive.tsbnb` | the archive: read, modify, write, extract |
| `TsbZipEntry.tsbnb` | one entry (internal) |
| `TsbZipException.tsbnb` | the exception with `ErrorNumber` |
| `TsbZipDeflate.tsbnb`, `TsbZipInflate.tsbnb` | compression (Deflate, RFC 1951) |
| `TsbZipCrc32.tsbnb` | CRC-32 |
| `TsbZipCrypto.tsbnb` | WinZip AES and ZipCrypto |
| `TsbAes.tsbnb` | AES from the tsbaes project – **only once** in the project, if it is already there |

The files run in console, desktop, web and library projects (verified with
`tsbneobasic check`) and are compiled into the program; no further file lies next to the
program.

## Example

```basic
' create, with password (AES-256)
Dim z As New TsbZipArchive
z.Password = passwort
z.Add("liesmich.txt", "Hallo")
z.AddFile(SpecialFolder.Documents.Child("Berichte"))   ' a folder with everything in it
z.Save(SpecialFolder.Desktop.Child("berichte.zip"))

' read and extract
Dim r As TsbZipArchive = TsbZipArchive.Open(SpecialFolder.Desktop.Child("berichte.zip"))
r.Password = passwort
For i As Integer = 0 To r.Count - 1
  Print r.Name(i) + " " + Str(r.Size(i))
Next
Dim text As String = DefineEncoding(r.Read("liesmich.txt"), Encodings.UTF8)
r.ExtractAll(SpecialFolder.Temporary.Child("entpackt"))
```

## Migrating from `ZIPArchive`

`ZIPArchive` → `TsbZipArchive`, `ZIPException` → `TsbZipException`. All members of the built-in
`ZIPArchive` are present and behave the same (`Open`, `FromData`, `Constructor(data)`,
`Count`, `Name`, `Size`, `IsFolder`, `Modified`, `IndexOf`, `Contains`, `Read`, `Add`, `AddFolder`,
`AddFile`, `Remove`, `Data`, `Save`, `Extract`, `ExtractAll`).

**In addition:** `Password`, `Encryption` (AES-256 preset; AES-192, AES-128, ZipCrypto),
`CompressionLevel` (0–9), `Comment`, `CompressedSize`, `IsEncrypted`, `EncryptionOf`, `Method`,
`TsbZipException.ErrorNumber` (`kNotZip`, `kDamaged`, `kNotFound`, `kUnsupported`,
`kPasswordRequired`, `kWrongPassword`, `kUnsafeName`, `kIO`, `kArgument`). Reading encrypted archives
(the built-in `ZIPArchive` cannot do that).

## What is different / limits

- Compression: only **Stored** and **Deflate** (reading and writing). Deflate64, bzip2, LZMA, Zstd
  etc. → `kUnsupported` when reading the entry.
- Encryption: WinZip AES (AE-1 read, AE-2 read/write) and ZipCrypto. Not: PKWARE
  "Strong Encryption" (`kUnsupported`).
- **Passwords for exchange from ASCII characters only**: 7-Zip rejects other characters for ZIP.
  tsbzip takes the password as UTF-8 (like 7-Zip/WinZip with AES).
- The whole archive is held in memory (as with `ZIPArchive`); entries over 4 GB are therefore not
  practical. Multi-volume archives are not supported.
- Speed (release build, Linux x64): Deflate level 6 approx. 5 MB/s, level 1 approx. 15 MB/s,
  extraction approx. 20 MB/s, AES approx. 30 MB/s.
- In addition to `..`, absolute paths and drive letters, `ExtractAll` rejects every name containing
  `:` (Windows: alternate data streams).
