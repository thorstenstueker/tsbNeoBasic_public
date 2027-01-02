# Reference: `TsbAes`

All lengths in bytes. Strings contain arbitrary bytes. Errors in the arguments raise an
`InvalidArgumentException` (the message starts with `TsbAes:`), range errors in the
array variants an `OutOfBoundsException`.

## Creating

| Member | Description |
|---|---|
| `Constructor(key As String)` | key with 16, 24 or 32 bytes (AES-128/-192/-256); otherwise `InvalidArgumentException`. Computes tables and round keys (approx. 50 µs) |
| `Const kBlockSize = 16` | block size |
| `Function KeySize() As Integer` | 16, 24 or 32 |
| `Function Rounds() As Integer` | 10, 12 or 14 |

## Single blocks

| Member | Description |
|---|---|
| `Function EncryptBlock(block As String) As String` | encrypts exactly 16 bytes |
| `Function DecryptBlock(block As String) As String` | decrypts exactly 16 bytes |
| `Sub EncryptBlockAt(buf() As UInt8, offset As Integer)` | encrypts `buf(offset)` … `buf(offset + 15)` in place |
| `Sub DecryptBlockAt(buf() As UInt8, offset As Integer)` | decrypts in place |

## ECB

| Member | Description |
|---|---|
| `Function EncryptECB(data As String) As String` | every block on its own, without padding; the length must be a multiple of 16 |
| `Function DecryptECB(data As String) As String` | the same in reverse |

ECB shows equal blocks as equal blocks. Suitable only for single blocks (e.g. wrapping keys),
not for data.

## CBC

| Member | Description |
|---|---|
| `Function EncryptCBC(data As String, iv As String, pad As Boolean = True) As String` | `iv` 16 bytes. `pad` True: PKCS#7 (1 to 16 bytes are appended, the result is 1 to 16 bytes longer); False: the length must be a multiple of 16 |
| `Function DecryptCBC(data As String, iv As String, pad As Boolean = True) As String` | `pad` True: checks and removes the padding, invalid padding → `InvalidArgumentException` "TsbAes: invalid padding"; empty data → exception |

## CTR

| Member | Description |
|---|---|
| `Function CTR(data As String, counter As String, littleEndian As Boolean = False) As String` | encrypts and decrypts (the same operation). `counter`: first counter block (16 bytes). Any length, the result has the same length. `littleEndian` False: the block counts up as a 128-bit big-endian number (SP 800-38A, like OpenSSL `aes-*-ctr`); True: little endian (WinZip AES, the counter starts at 1 there). Overflow wraps around (FF…FF → 00…00) |
| `Sub CTRAt(buf() As UInt8, offset, length, counter() As UInt8, littleEndian As Boolean)` | the same in place; `counter` (16 bytes) points to the next block afterwards. Several consecutive calls yield the same stream as one call if every length except the last is a multiple of 16 |

## Helpers

| Member | Description |
|---|---|
| `Shared Function SelfTest() As Boolean` | checks against FIPS-197 appendix C.1–C.3 (encrypting and decrypting) and SP 800-38A F.2.1 (CBC), F.5.1 (CTR). For a check at program start |
| `Shared Function ToBytes(s As String) As UInt8()` | the bytes of a string as an array |
| `Shared Function FromBytes(b() As UInt8, offset, length) As String` | bytes from the array as a string |

## Threads

An object must not be used by two threads at the same time. Several objects (even with the same
key) are independent.
