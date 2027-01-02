# Reference

## `TsbZipArchive`

An opened archive keeps its bytes; an entry is only decompressed when it is read. Added,
replaced and removed entries take effect in `Data` and `Save`; unchanged entries are thereby
copied unchanged (without decompressing, decrypting and repacking – encrypted entries
are preserved even without a password).

### Creating and opening

| Member | Description |
|---|---|
| `Constructor()` | new, empty archive |
| `Constructor(data As String)` | archive from its bytes; `kNotZip` / `kDamaged` |
| `Shared Function Open(f As FolderItem) As TsbZipArchive` | read an archive file; `kIO` if not readable |
| `Shared Function FromData(content As MemoryBlock) As TsbZipArchive` | archive from a `MemoryBlock` (upload, BLOB) |

When opening, only the central directory is read. Data before the archive (self-extracting
archives) are recognized. ZIP64 (over 65 535 entries, sizes/offsets over 4 GB) is read.

### Entries

| Member | Description |
|---|---|
| `Function Count() As Integer` | number of entries (files and folders) |
| `Function Name(index) As String` | name with `/` between folders; folders end with `/`. Index from 0 |
| `Function Size(index) As Integer` | uncompressed size (check before reading foreign archives) |
| `Function CompressedSize(index) As Integer` | size in the archive (with salt, check value and MAC for AES) |
| `Function IsFolder(index) As Boolean` | |
| `Function Modified(index) As String` | `YYYY-MM-DD HH:MM:SS` as stored (local time, DOS format: 2 s precision), `""` if none |
| `Function Method(index) As Integer` | 0 = stored, 8 = Deflate; others (12 bzip2, 14 LZMA, 9 Deflate64 …) are not readable |
| `Function IsEncrypted(index) As Boolean` | |
| `Function EncryptionOf(index) As Integer` | `kEncryptNone`, `kEncryptAES128`, `kEncryptAES192`, `kEncryptAES256`, `kEncryptZipCrypto` |
| `Function IndexOf(entryName) As Integer` | −1 if none. Names are compared exactly (case matters), `\` counts as `/`. With duplicate names the first one |
| `Function Contains(entryName) As Boolean` | |

Names: with UTF-8 flag or valid UTF-8 → UTF-8; otherwise code page 437 (DOS, as the
ZIP standard provides; the German umlauts are at the same positions in 437 and 850). An
Info-ZIP Unicode path (extra field `0x7075`) takes precedence. When writing, names are always stored as
UTF-8.

### Reading and extracting

| Member | Description |
|---|---|
| `Function Read(index) As String`, `Function Read(entryName) As String` | content (bytes). Folder → `""`. Checks size and CRC-32 (for AE-2 the MAC) |
| `Sub Extract(entryName, f As FolderItem)` | entry into the file `f` (replaces it); a folder entry creates the folder |
| `Sub ExtractAll(folder As FolderItem)` | all entries below `folder` (is created, including subfolders). Checks all names **beforehand**: `..`, absolute paths, drive letters, `:` and NUL → `kUnsafeName`, nothing is written |

Errors when reading: `kPasswordRequired` (encrypted, `Password` empty), `kWrongPassword`,
`kUnsupported` (method), `kDamaged` (structure, CRC, MAC, Deflate data, more data than `Size`),
`kNotFound` (name). When writing files `kIO`.

### Modifying

| Member | Description |
|---|---|
| `Sub Add(entryName, content As String, compress As Boolean = True)` | adds an entry or replaces the one with the same name (in its position), with the current local time. `compress` False: uncompressed (e.g. `mimetype` of an .epub). Data that Deflate does not make smaller are stored uncompressed. Encrypted with `Password` |
| `Sub AddFolder(entryName)` | folder entry (`/` is appended) |
| `Sub AddFile(f As FolderItem, entryName = "")` | a file (with its modification date) or a folder with everything in it, under `entryName` (empty: its own name) |
| `Sub Remove(index)`, `Sub Remove(entryName)` | `kNotFound` for an unknown name |
| `Property Password As String` | password for reading encrypted and for encrypting new entries. `""` = new entries unencrypted. Takes effect at `Add` (the entry is encrypted immediately) |
| `Property Encryption As Integer` | how `Add` with a password encrypts: `kEncryptAES256` (default), `kEncryptAES192`, `kEncryptAES128`, `kEncryptZipCrypto` (weak, see Security), `kEncryptNone` |
| `Property CompressionLevel As Integer` | 0 (store only) … 9 (smallest), default 6 |
| `Property Comment As String` | archive comment (bytes, at most 65 535) |

### Writing

| Member | Description |
|---|---|
| `Function Data() As String` | the archive with all changes |
| `Sub Save(f As FolderItem)` | into the file `f` (replaces it) |

What is written: local header, data (without data descriptor; except for copied
ZipCrypto entries, whose check byte depends on it), central directory, end. ZIP64 automatically
where necessary (entry ≥ 4 GB, offset ≥ 4 GB, ≥ 65 535 entries). Entries with AES: method 99,
extra field `0x9901`, AE-2 (CRC 0, the MAC protects). Unix permissions 644 for files, 755 for folders.

## `TsbZipException`

`Inherits RuntimeException`. `Message` describes the error, `ErrorNumber` the kind:

| Constant | Value | Meaning |
|---|---|---|
| `kNotZip` | 1 | not a ZIP archive (no end of central directory) |
| `kDamaged` | 2 | archive or entry damaged (structure, CRC, MAC, Deflate, size) |
| `kNotFound` | 3 | no entry with this name |
| `kUnsupported` | 4 | compression (bzip2, LZMA, Deflate64 …) or encryption (PKWARE Strong Encryption), multi-volume archive |
| `kPasswordRequired` | 5 | entry encrypted, `Password` empty |
| `kWrongPassword` | 6 | wrong password |
| `kUnsafeName` | 7 | `ExtractAll`: name would end up outside the target folder |
| `kIO` | 8 | reading/writing a file, creating a folder failed |
| `kArgument` | 9 | empty name, name/comment too long, unknown `Encryption` |

## Helper classes (also usable on their own)

| Member | Description |
|---|---|
| `TsbZipDeflate.Deflate(data As String, level = 6) As String` | raw Deflate data (RFC 1951, without zlib/gzip header) |
| `TsbZipInflate.Inflate(data As String, maxSize As Integer) As String` | decompresses raw Deflate data; more than `maxSize` bytes → `kDamaged` |
| `TsbZipCrc32.Compute(data As String) As Integer` | CRC-32 (as in ZIP, gzip, PNG) |
| `TsbZipCrypto.AesEncrypt(data, password, strength)` / `AesDecrypt(…)` | WinZip AES data of an entry (strength 1/2/3) |

## Threads

A `TsbZipArchive` must not be used by two threads at the same time. Different objects are
independent.
