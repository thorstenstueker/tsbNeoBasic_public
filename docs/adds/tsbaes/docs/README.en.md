# tsbaes – documentation

| Page | Content |
|---|---|
| [referenz.en.md](referenz.en.md) | all members of `TsbAes` with errors |
| [sicherheit.en.md](sicherheit.en.md) | correct use: IV/counter, MAC, keys; limits (side channel) |
| [test.en.md](test.en.md) | how it is tested, expected values, measurements |

## Integration

Copy `Aes/TsbAes.tsbnb` into the project folder (every `.tsbnb` file below the project folder
belongs to the project). If a project uses several products that bring `TsbAes.tsbnb` with them (e.g.
tsbzip), the file may be in the project **only once** – take the newest version; the
interface stays the same within a major version.

## Overview

```basic
Dim aes As New TsbAes(key)                 ' 16, 24 or 32 bytes
Dim c As String = aes.EncryptCBC(text, iv)  ' PKCS#7
Dim t As String = aes.DecryptCBC(c, iv)
Dim s As String = aes.CTR(daten, zaehler)   ' Big Endian (SP 800-38A)
Dim z As String = aes.CTR(daten, zaehler, True)   ' Little Endian (WinZip-AES)
```

Data, key, IV and counter are strings with arbitrary bytes (as with `Crypto`). Text is UTF-8 before
encryption; after decryption, mark it as text again with `DefineEncoding(…, Encodings.UTF8)`.

For large amounts of data without the detour via strings there are the variants on `UInt8` arrays
(`EncryptBlockAt`, `DecryptBlockAt`, `CTRAt`).
