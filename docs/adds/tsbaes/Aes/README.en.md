# TsbAes – AES in tsbNeoBasic programs

Short guide. The detailed documentation is in [`../docs/`](../docs/README.en.md).

Version 27.0.0 (since 2026-12-30, previously 1.0.1). Prerequisite: tsbNeoBasic 27.0.0 or later. Copy the file `TsbAes.tsbnb`
into the program project (without `Test/`, `build/` and `AesTest.tsbnbproj`). It needs no other file and runs
in console, desktop, web and library projects (verified with `tsbneobasic check`).

```basic
Dim key As String = Crypto.GenerateRandomBytes(32)       ' AES-256
Dim aes As New TsbAes(key)

' CBC with PKCS#7: a new, random IV for every message
Dim iv As String = Crypto.GenerateRandomBytes(16)
Dim geheim As String = aes.EncryptCBC("Hallo Welt", iv)
Dim klar As String = DefineEncoding(aes.DecryptCBC(geheim, iv), Encodings.UTF8)

' CTR: encrypting and decrypting is the same
Dim zaehler As String = Crypto.GenerateRandomBytes(16)
Dim c As String = aes.CTR("Daten", zaehler)
Dim p As String = aes.CTR(c, zaehler)
```

Important: AES alone does not protect against modification. CBC and CTR need a MAC
(`Crypto.HMAC` over IV and ciphertext, verify first, then decrypt). See
`docs/sicherheit.en.md`.
